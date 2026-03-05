# postgres:backup-auth

## Uso

```
dokku postgres:backup-auth <servicio> <aws-access-key-id> <aws-secret-access-key> [<aws-default-region>] [<aws-signature-version>] [<endpoint-url>]
```

## Descripcion

Configura las credenciales de autenticacion AWS (o compatibles con S3) necesarias para realizar backups de un servicio Postgres. Los valores se almacenan como archivos individuales dentro del directorio `backup/` del servicio. Estas credenciales seran utilizadas posteriormente por el comando `postgres:backup` al subir la copia de seguridad a S3.

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `servicio` | string | Si | Nombre del servicio Postgres al que se le configuran las credenciales de backup. |
| `aws-access-key-id` | string | Si | Identificador de clave de acceso AWS. |
| `aws-secret-access-key` | string | Si | Clave secreta de acceso AWS. |
| `aws-default-region` | string | No | Region AWS por defecto (ej: `us-east-1`). |
| `aws-signature-version` | string | No | Version de firma AWS (ej: `s3v4`). Util para proveedores compatibles con S3. |
| `endpoint-url` | string | No | URL del endpoint personalizado. Util para servicios S3-compatible como MinIO, DigitalOcean Spaces, etc. |

## Comandos ejecutados en el servidor

### 1. Creacion del directorio de backup

```bash
mkdir "$PLUGIN_DATA_ROOT/$SERVICE/backup"
```

Crea el directorio `backup/` dentro del directorio raiz del servicio. Si ya existe, el comando fallara (usa `mkdir` sin `-p`).

### 2. Escritura de AWS_ACCESS_KEY_ID

```bash
echo "$AWS_ACCESS_KEY_ID" > "$PLUGIN_DATA_ROOT/$SERVICE/backup/AWS_ACCESS_KEY_ID"
```

### 3. Escritura de AWS_SECRET_ACCESS_KEY

```bash
echo "$AWS_SECRET_ACCESS_KEY" > "$PLUGIN_DATA_ROOT/$SERVICE/backup/AWS_SECRET_ACCESS_KEY"
```

### 4. Escritura de AWS_DEFAULT_REGION (condicional)

```bash
echo "$AWS_DEFAULT_REGION" > "$PLUGIN_DATA_ROOT/$SERVICE/backup/AWS_DEFAULT_REGION"
```

Solo se ejecuta si el argumento `aws-default-region` no esta vacio.

### 5. Escritura de AWS_SIGNATURE_VERSION (condicional)

```bash
echo "$AWS_SIGNATURE_VERSION" > "$PLUGIN_DATA_ROOT/$SERVICE/backup/AWS_SIGNATURE_VERSION"
```

Solo se ejecuta si el argumento `aws-signature-version` no esta vacio.

### 6. Escritura de ENDPOINT_URL (condicional)

```bash
echo "$ENDPOINT_URL" > "$PLUGIN_DATA_ROOT/$SERVICE/backup/ENDPOINT_URL"
```

Solo se ejecuta si el argumento `endpoint-url` no esta vacio.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Primer argumento posicional | Nombre del servicio Postgres |
| `AWS_ACCESS_KEY_ID` | Segundo argumento posicional | Identificador de clave de acceso AWS |
| `AWS_SECRET_ACCESS_KEY` | Tercer argumento posicional | Clave secreta de acceso AWS |
| `AWS_DEFAULT_REGION` | Cuarto argumento posicional (opcional) | Region AWS por defecto |
| `AWS_SIGNATURE_VERSION` | Quinto argumento posicional (opcional) | Version de firma AWS |
| `ENDPOINT_URL` | Sexto argumento posicional (opcional) | URL del endpoint S3 personalizado |
| `SERVICE_BACKUP_ROOT` | `$PLUGIN_DATA_ROOT/$SERVICE/backup` | Directorio donde se almacenan las credenciales de backup |
| `PLUGIN_DATA_ROOT` | Archivo `config` | `/var/lib/dokku/services/postgres` |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name "$SERVICE"` | Verifica que el servicio existe en disco y que el usuario tiene permisos de acceso. |
| `service_backup_auth` | Funcion principal definida en `common-functions`. Crea el directorio de backup y escribe los archivos de credenciales. |

## Herramientas y dependencias externas

- **bash**: Interprete de comandos.
- **mkdir**: Utilidad del sistema para crear directorios.

No se requiere Docker ni ninguna otra herramienta externa.

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/` | Creacion (directorio) | Directorio raiz de configuracion de backup del servicio |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/AWS_ACCESS_KEY_ID` | Escritura | Almacena el Access Key ID de AWS |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/AWS_SECRET_ACCESS_KEY` | Escritura | Almacena el Secret Access Key de AWS |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/AWS_DEFAULT_REGION` | Escritura (condicional) | Almacena la region AWS por defecto |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/AWS_SIGNATURE_VERSION` | Escritura (condicional) | Almacena la version de firma AWS |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/ENDPOINT_URL` | Escritura (condicional) | Almacena la URL del endpoint S3 personalizado |

Ruta tipica: `/var/lib/dokku/services/postgres/<servicio>/backup/`

## Triggers emitidos

Este subcomando no emite ningun trigger de plugn.
