# postgres:backup

## Uso

```
dokku postgres:backup <servicio> <bucket-name> [--use-iam|-u]
```

## Descripcion

Crea una copia de seguridad de un servicio Postgres y la sube a un bucket de Amazon S3 (o compatible). El proceso consiste en exportar la base de datos del servicio en formato PostgreSQL custom (`pg_dump -Fc`), almacenarla en un directorio temporal y luego ejecutar un contenedor Docker con la imagen `dokku/s3backup` que se encarga de subir el archivo al bucket S3 indicado.

El comando soporta dos modos de autenticacion:
- **Credenciales AWS almacenadas**: Lee `AWS_ACCESS_KEY_ID` y `AWS_SECRET_ACCESS_KEY` desde archivos en disco (configurados previamente con `postgres:backup-auth`).
- **IAM Role**: Usando el flag `--use-iam` o `-u`, se omite la lectura de credenciales y se delega la autenticacion al rol IAM de la instancia.

Adicionalmente soporta cifrado de backups mediante clave simetrica (`ENCRYPTION_KEY`) o clave publica GPG (`ENCRYPT_WITH_PUBLIC_KEY_ID`), si se han configurado previamente.

## Flags y argumentos

| Argumento/Flag | Tipo | Obligatorio | Descripcion |
|----------------|------|-------------|-------------|
| `servicio` | string | Si | Nombre del servicio Postgres del cual se desea hacer backup. |
| `bucket-name` | string | Si | Nombre del bucket S3 donde se almacenara la copia de seguridad. |
| `--use-iam` / `-u` | flag | No | Si se proporciona, utiliza el rol IAM de la instancia en lugar de credenciales AWS almacenadas en disco. |

## Comandos ejecutados en el servidor

### 1. Inspeccion del contenedor del servicio

```bash
docker container inspect "$ID" >/dev/null 2>&1
```

Verifica que el contenedor Docker del servicio existe. `$ID` se lee del archivo `$SERVICE_ROOT/ID`. Si falla, el comando aborta con error.

### 2. Verificacion del estado del contenedor

```bash
docker container inspect -f "{{.State.Running}}" "$ID"
```

Ejecutada internamente por `is_container_status "$ID" "Running"`. Comprueba que el contenedor esta en estado "Running". Si no lo esta, aborta con error.

### 3. Creacion de directorio temporal

```bash
mktemp -d --tmpdir
```

Crea un directorio temporal para almacenar la exportacion. Se registra un `trap` para eliminarlo automaticamente al finalizar.

### 4. Exportacion de la base de datos (service_export)

```bash
docker container exec "dokku.postgres.$SERVICE" env PGPASSWORD="$PASSWORD" pg_dump -Fc --no-acl --no-owner -h localhost -U postgres -w "$DATABASE_NAME"
```

Se ejecuta `pg_dump` dentro del contenedor del servicio con las siguientes opciones:
- `-Fc`: Formato custom de PostgreSQL (comprimido).
- `--no-acl`: No incluye permisos (GRANT/REVOKE).
- `--no-owner`: No incluye instrucciones de propietario.
- `-h localhost`: Conecta al servidor local dentro del contenedor.
- `-U postgres`: Usuario de conexion.
- `-w`: No solicita password interactivamente (se pasa via `PGPASSWORD`).

La salida se redirige al archivo `$BACKUP_TMPDIR/export`.

### 5. Ejecucion del contenedor de backup S3

```bash
docker container run --rm $BACKUP_PARAMETERS "$PLUGIN_S3BACKUP_IMAGE"
```

Donde `$BACKUP_PARAMETERS` se construye dinamicamente e incluye:
- `-e AWS_ACCESS_KEY_ID=<valor>` (si no se usa IAM)
- `-e AWS_SECRET_ACCESS_KEY=<valor>` (si no se usa IAM)
- `-e BUCKET_NAME=<bucket>`
- `-e BACKUP_NAME=postgres-<servicio>`
- `-v <tmpdir>:/backup` (monta el directorio temporal con la exportacion)
- `-e AWS_DEFAULT_REGION=<valor>` (opcional, si esta configurado)
- `-e AWS_SIGNATURE_VERSION=<valor>` (opcional, si esta configurado)
- `-e ENDPOINT_URL=<valor>` (opcional, si esta configurado)
- `-e ENCRYPTION_KEY=<valor>` (opcional, si esta configurado)
- `-e ENCRYPT_WITH_PUBLIC_KEY_ID=<valor>` (opcional, si esta configurado)

La imagen utilizada es `dokku/s3backup:0.18.0` (por defecto).

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Primer argumento posicional | Nombre del servicio Postgres |
| `BUCKET_NAME` | Segundo argumento posicional | Nombre del bucket S3 |
| `USE_IAM_OPTIONAL_FLAG` | Tercer argumento posicional | Flag `--use-iam` o `-u`, o vacio |
| `SERVICE_ROOT` | `$PLUGIN_DATA_ROOT/$SERVICE` | Directorio raiz del servicio: `/var/lib/dokku/services/postgres/<servicio>` |
| `SERVICE_BACKUP_ROOT` | `$PLUGIN_DATA_ROOT/$SERVICE/backup` | Directorio de configuracion de backup del servicio |
| `BACKUP_ENCRYPTION_CONFIG_ROOT` | `$PLUGIN_DATA_ROOT/$SERVICE/backup-encryption` | Directorio de configuracion de cifrado de backup |
| `ID` | Lectura de `$SERVICE_ROOT/ID` | ID del contenedor Docker del servicio |
| `AWS_ACCESS_KEY_ID` | Lectura de `$SERVICE_BACKUP_ROOT/AWS_ACCESS_KEY_ID` | Clave de acceso AWS |
| `AWS_SECRET_ACCESS_KEY` | Lectura de `$SERVICE_BACKUP_ROOT/AWS_SECRET_ACCESS_KEY` | Clave secreta AWS |
| `BACKUP_TMPDIR` | `mktemp -d --tmpdir` | Ruta del directorio temporal para la exportacion |
| `BACKUP_PARAMETERS` | Construida dinamicamente | Cadena con todos los parametros `-e` y `-v` para `docker run` |
| `PLUGIN_S3BACKUP_IMAGE` | Archivo `config` | Imagen Docker para S3 backup: `dokku/s3backup:0.18.0` |
| `PLUGIN_COMMAND_PREFIX` | Archivo `config` | Valor `postgres` |
| `SERVICE_NAME` | `get_service_name()` | Nombre del contenedor Docker: `dokku.postgres.<servicio>` |
| `DATABASE_NAME` | `get_database_name()` | Nombre de la base de datos, leido de `$SERVICE_ROOT/DATABASE_NAME` |
| `PASSWORD` | `service_password()` | Password del servicio, leida de `$SERVICE_ROOT/PASSWORD` |
| `PLUGIN_DATA_ROOT` | Archivo `config` | `/var/lib/dokku/services/postgres` |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name "$SERVICE"` | Verifica que el servicio existe en disco y que el usuario tiene permisos de acceso. |
| `service_backup "$SERVICE" "$BUCKET_NAME" "$USE_IAM_OPTIONAL_FLAG"` | Funcion principal que orquesta todo el proceso de backup. |
| `service_export "$SERVICE"` | Ejecuta `pg_dump` dentro del contenedor del servicio y devuelve el dump por stdout. |
| `get_service_name "$SERVICE"` | Devuelve el nombre del contenedor Docker: `dokku.postgres.<servicio>`. |
| `get_database_name "$SERVICE"` | Lee y devuelve el nombre de la base de datos desde `$SERVICE_ROOT/DATABASE_NAME`. |
| `service_password "$SERVICE"` | Lee y devuelve la password desde `$SERVICE_ROOT/PASSWORD`. |
| `is_container_status "$ID" "Running"` | Verifica si el contenedor esta en estado Running inspeccionando Docker. |
| `dokku_log_fail` | Imprime un mensaje de error y aborta la ejecucion (exit 1). |

## Herramientas y dependencias externas

- **Docker**: Se utiliza para inspeccionar contenedores, ejecutar `pg_dump` dentro del contenedor del servicio y lanzar el contenedor de backup S3.
- **pg_dump**: Herramienta de PostgreSQL ejecutada dentro del contenedor del servicio para exportar la base de datos.
- **dokku/s3backup:0.18.0**: Imagen Docker que contiene las herramientas necesarias para subir archivos a S3.
- **mktemp**: Utilidad del sistema para crear directorios temporales.
- **bash**: Interprete de comandos.

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$PLUGIN_DATA_ROOT/$SERVICE/ID` | Lectura | ID del contenedor Docker del servicio |
| `$PLUGIN_DATA_ROOT/$SERVICE/PASSWORD` | Lectura | Password de la base de datos PostgreSQL |
| `$PLUGIN_DATA_ROOT/$SERVICE/DATABASE_NAME` | Lectura | Nombre de la base de datos |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/AWS_ACCESS_KEY_ID` | Lectura | Clave de acceso AWS (si no se usa IAM) |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/AWS_SECRET_ACCESS_KEY` | Lectura | Clave secreta AWS (si no se usa IAM) |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/AWS_DEFAULT_REGION` | Lectura | Region AWS (opcional) |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/AWS_SIGNATURE_VERSION` | Lectura | Version de firma AWS (opcional) |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/ENDPOINT_URL` | Lectura | URL del endpoint S3 personalizado (opcional) |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup-encryption/ENCRYPTION_KEY` | Lectura | Clave de cifrado simetrico (opcional) |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup-encryption/ENCRYPT_WITH_PUBLIC_KEY_ID` | Lectura | ID de clave publica GPG para cifrado (opcional) |
| `$BACKUP_TMPDIR/export` | Escritura (temporal) | Archivo temporal con el dump de la base de datos. Se elimina automaticamente via `trap`. |

Rutas tipicas: `/var/lib/dokku/services/postgres/<servicio>/`

## Triggers emitidos

Este subcomando no emite triggers de plugn directamente.
