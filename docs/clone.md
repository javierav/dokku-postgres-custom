# postgres:clone

## Uso

```
dokku postgres:clone <servicio> <nuevo-servicio> [flags...]
```

## Descripcion

Clona un servicio Postgres existente creando un nuevo servicio con la misma imagen, version y datos. El proceso consiste en:

1. Verificar que el servicio origen existe y esta en ejecucion.
2. Detectar la imagen y version Docker del servicio origen.
3. Crear un nuevo servicio con la misma configuracion (y cualquier flag adicional proporcionado).
4. Exportar los datos del servicio origen e importarlos en el nuevo servicio.

El nuevo servicio es una copia independiente: tras la clonacion, los cambios en un servicio no afectan al otro.

## Flags y argumentos

| Argumento/Flag | Tipo | Obligatorio | Descripcion |
|----------------|------|-------------|-------------|
| `servicio` | string | Si | Nombre del servicio Postgres origen que se desea clonar. |
| `nuevo-servicio` | string | Si | Nombre para el nuevo servicio Postgres que se creara como clon. |
| `--config-options` / `-c` | string | No | Opciones de configuracion para el nuevo servicio. |
| `--custom-env` / `-C` | string | No | Variables de entorno personalizadas para el nuevo servicio. |
| `--database` / `-d` | string | No | Nombre de la base de datos para el nuevo servicio. |
| `--image` / `-i` | string | No | Imagen Docker personalizada (sobreescribe la detectada del origen). |
| `--image-version` / `-I` | string | No | Version de la imagen Docker (sobreescribe la detectada del origen). |
| `--initial-network` / `-N` | string | No | Red Docker inicial para el nuevo servicio. |
| `--memory` / `-m` | string | No | Limite de memoria para el contenedor del nuevo servicio. |
| `--password` / `-p` | string | No | Password personalizada para el nuevo servicio. |
| `--post-create-network` / `-P` | string | No | Red(es) Docker a conectar despues de crear el nuevo servicio. |
| `--post-start-network` / `-S` | string | No | Red(es) Docker a conectar despues de iniciar el nuevo servicio. |
| `--shm-size` / `-s` | string | No | Tamano de la memoria compartida del contenedor. |

## Comandos ejecutados en el servidor

### 1. Lectura del ID del contenedor origen

```bash
cat "$PLUGIN_DATA_ROOT/$SERVICE/ID"
```

Obtiene el ID del contenedor Docker del servicio origen.

### 2. Verificacion del estado del contenedor origen

```bash
docker container inspect -f "{{.State.Running}}" "$ID"
```

Ejecutada internamente por `is_container_status`. Verifica que el contenedor del servicio origen esta en estado "Running".

### 3. Deteccion de imagen y version del servicio origen

```bash
docker container inspect -f '{{.Config.Image}}' "dokku.postgres.$SERVICE"
```

Ejecutada por `service_version`. Devuelve la imagen completa (ej: `postgres:16.2`). El resultado se parsea con `grep` y `sed`:
- `PLUGIN_IMAGE`: Se extrae la parte antes de `:` (ej: `postgres`).
- `PLUGIN_IMAGE_VERSION`: Se extrae la parte despues de `:` (ej: `16.2`).

### 4. Creacion del nuevo servicio (service_create)

Se ejecuta `service_create "$NEW_SERVICE" "${@:3}"`, que internamente realiza multiples operaciones Docker incluyendo:

```bash
docker container run -d --name "dokku.postgres.$NEW_SERVICE" [opciones...] "$PLUGIN_IMAGE:$PLUGIN_IMAGE_VERSION"
```

Este paso crea un nuevo contenedor Postgres completo con su propia configuracion, password, y volumen de datos. Consulta la documentacion de `postgres:create` para mas detalles.

### 5. Exportacion de datos del servicio origen (service_export)

```bash
docker container exec "dokku.postgres.$SERVICE" env PGPASSWORD="$PASSWORD" pg_dump -Fc --no-acl --no-owner -h localhost -U postgres -w "$DATABASE_NAME"
```

Ejecuta `pg_dump` dentro del contenedor del servicio origen para obtener un dump completo de la base de datos en formato custom de PostgreSQL.

### 6. Importacion de datos en el nuevo servicio (service_import)

La salida de `service_export` se canaliza (pipe) a `service_import`, que tipicamente ejecuta:

```bash
docker container exec -i "dokku.postgres.$NEW_SERVICE" env PGPASSWORD="$PASSWORD" pg_restore -h localhost -cO -d "$DATABASE_NAME" -U postgres -w
```

Restaura el dump en el nuevo servicio. Los errores se suprimen (`|| true`) para permitir que el comando se complete incluso si hay advertencias menores durante la restauracion.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Primer argumento posicional | Nombre del servicio Postgres origen |
| `NEW_SERVICE` | Segundo argumento posicional | Nombre del nuevo servicio Postgres a crear |
| `CLONE_FLAGS_LIST` | Argumentos posicionales desde el tercero en adelante (`${@:3}`) | Array de flags opcionales para la creacion del nuevo servicio |
| `SERVICE_ROOT` | `$PLUGIN_DATA_ROOT/$SERVICE` | Directorio raiz del servicio origen |
| `ID` | Lectura de `$SERVICE_ROOT/ID` | ID del contenedor Docker del servicio origen |
| `PLUGIN_IMAGE` | Detectada de `service_version` o flag `--image` | Imagen Docker a usar (ej: `postgres`) |
| `PLUGIN_IMAGE_VERSION` | Detectada de `service_version` o flag `--image-version` | Version de la imagen (ej: `16.2`) |
| `PLUGIN_DATA_ROOT` | Archivo `config` | `/var/lib/dokku/services/postgres` |
| `PLUGIN_COMMAND_PREFIX` | Archivo `config` | Valor `postgres` |
| `SERVICE_NAME` | `get_service_name()` | Nombre del contenedor Docker: `dokku.postgres.<servicio>` |
| `DATABASE_NAME` | `get_database_name()` | Nombre de la base de datos, leido de `$SERVICE_ROOT/DATABASE_NAME` |
| `PASSWORD` | `service_password()` | Password del servicio, leida de `$SERVICE_ROOT/PASSWORD` |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name "$SERVICE"` | Verifica que el servicio origen existe y que el usuario tiene permisos. |
| `is_container_status "$ID" "Running"` | Verifica que el contenedor del servicio origen esta en ejecucion. |
| `service_version "$SERVICE"` | Obtiene la imagen Docker completa (`imagen:version`) del servicio origen inspeccionando el contenedor. |
| `service_parse_args "${@:3}"` | Parsea los flags opcionales (como `--image`, `--password`, etc.) y los asigna a las variables de entorno correspondientes. |
| `service_create "$NEW_SERVICE" "${@:3}"` | Crea el nuevo servicio Postgres completo con su contenedor Docker, password, base de datos, etc. |
| `service_export "$SERVICE"` | Exporta los datos del servicio origen ejecutando `pg_dump` dentro de su contenedor. |
| `service_import "$NEW_SERVICE"` | Importa los datos en el nuevo servicio ejecutando `pg_restore` dentro de su contenedor. |
| `get_service_name` | Genera el nombre del contenedor Docker: `dokku.postgres.<servicio>`. |
| `get_database_name` | Obtiene el nombre de la base de datos desde `$SERVICE_ROOT/DATABASE_NAME`. |
| `service_password` | Obtiene la password del servicio desde `$SERVICE_ROOT/PASSWORD`. |

## Herramientas y dependencias externas

- **Docker**: Se utiliza extensivamente para inspeccionar contenedores, ejecutar comandos dentro de contenedores (`exec`), crear nuevos contenedores (`run`), y gestionar el ciclo de vida de los contenedores.
- **pg_dump**: Herramienta de PostgreSQL ejecutada dentro del contenedor del servicio origen para exportar la base de datos.
- **pg_restore**: Herramienta de PostgreSQL ejecutada dentro del contenedor del nuevo servicio para importar la base de datos.
- **grep / sed**: Utilizados para parsear la imagen y version del contenedor origen.
- **bash**: Interprete de comandos.

## Archivos del sistema de ficheros afectados

### Lectura (servicio origen)

| Archivo | Descripcion |
|---------|-------------|
| `$PLUGIN_DATA_ROOT/$SERVICE/ID` | ID del contenedor Docker del servicio origen |
| `$PLUGIN_DATA_ROOT/$SERVICE/PASSWORD` | Password de la base de datos del servicio origen |
| `$PLUGIN_DATA_ROOT/$SERVICE/DATABASE_NAME` | Nombre de la base de datos del servicio origen |

### Escritura (nuevo servicio, creados por `service_create`)

| Archivo | Descripcion |
|---------|-------------|
| `$PLUGIN_DATA_ROOT/$NEW_SERVICE/` | Directorio raiz del nuevo servicio (creado) |
| `$PLUGIN_DATA_ROOT/$NEW_SERVICE/ID` | ID del contenedor Docker del nuevo servicio |
| `$PLUGIN_DATA_ROOT/$NEW_SERVICE/PASSWORD` | Password generada para el nuevo servicio |
| `$PLUGIN_DATA_ROOT/$NEW_SERVICE/ROOTPASSWORD` | Password de root generada para el nuevo servicio |
| `$PLUGIN_DATA_ROOT/$NEW_SERVICE/DATABASE_NAME` | Nombre de la base de datos del nuevo servicio |
| `$PLUGIN_DATA_ROOT/$NEW_SERVICE/LINKS` | Archivo de enlaces (creado vacio) |
| `$PLUGIN_DATA_ROOT/$NEW_SERVICE/IMAGE` | Imagen Docker del nuevo servicio |
| `$PLUGIN_DATA_ROOT/$NEW_SERVICE/IMAGE_VERSION` | Version de la imagen Docker |
| `$PLUGIN_DATA_ROOT/$NEW_SERVICE/CONFIG_OPTIONS` | Opciones de configuracion |
| `$PLUGIN_DATA_ROOT/$NEW_SERVICE/ENV` | Variables de entorno personalizadas |
| `$PLUGIN_DATA_ROOT/$NEW_SERVICE/data/` | Directorio de datos de PostgreSQL (volumen Docker) |

Rutas tipicas: `/var/lib/dokku/services/postgres/<servicio>/`

## Triggers emitidos

Los triggers son emitidos por `service_create` durante la creacion del nuevo servicio:

| Trigger | Descripcion |
|---------|-------------|
| `service-action pre-create` | Emitido antes de crear el nuevo servicio. Argumentos: `postgres`, `$NEW_SERVICE`. |
| `service-action post-create` | Emitido despues de crear el contenedor del nuevo servicio. Argumentos: `postgres`, `$NEW_SERVICE`. |
| `service-action post-create-complete` | Emitido al completar la creacion del nuevo servicio. Argumentos: `postgres`, `$NEW_SERVICE`. |
