# postgres:create

## Uso

```
dokku postgres:create <service> [--config-options <opciones>] [--custom-env <env>] [--database <nombre>] [--image <imagen>] [--image-version <version>] [--initial-network <red>] [--memory <memoria>] [--password <password>] [--post-create-network <red>] [--post-start-network <red>] [--root-password <password>] [--shm-size <tamano>]
```

## Descripcion

Crea un nuevo servicio PostgreSQL gestionado por Dokku. El proceso incluye: descargar la imagen Docker de PostgreSQL, crear la estructura de directorios necesaria, generar una contrasena aleatoria, crear el contenedor Docker, esperar a que PostgreSQL este listo, crear la base de datos, configurar SSL con certificados autogenerados, y finalmente reiniciar el contenedor con SSL habilitado.

## Flags y argumentos

| Argumento/Flag | Tipo | Obligatorio | Descripcion |
|----------------|------|-------------|-------------|
| `service` | string | Si | Nombre del servicio PostgreSQL a crear. Debe contener solo caracteres alfanumericos, guiones y guiones bajos |
| `--config-options` / `-c` | string | No | Opciones de configuracion adicionales para PostgreSQL |
| `--custom-env` / `-C` | string | No | Variables de entorno personalizadas separadas por `;` |
| `--database` / `-d` | string | No | Nombre personalizado para la base de datos |
| `--image` / `-i` | string | No | Imagen Docker alternativa para PostgreSQL |
| `--image-version` / `-I` | string | No | Version de la imagen Docker |
| `--initial-network` / `-N` | string | No | Red Docker inicial a la que conectar el servicio |
| `--memory` / `-m` | string | No | Limite de memoria para el contenedor |
| `--password` / `-p` | string | No | Contrasena personalizada (por defecto se genera aleatoriamente) |
| `--post-create-network` / `-P` | string | No | Red Docker a conectar tras la creacion del contenedor |
| `--post-start-network` / `-S` | string | No | Red Docker a conectar tras el inicio del contenedor |
| `--root-password` / `-r` | string | No | Contrasena del usuario root |
| `--shm-size` / `-s` | string | No | Tamano de la memoria compartida (`/dev/shm`) del contenedor |

## Comandos ejecutados en el servidor

### 1. Descarga de la imagen Docker

```bash
docker image pull <PLUGIN_IMAGE>:<PLUGIN_IMAGE_VERSION>
```

Descarga la imagen Docker de PostgreSQL configurada. Por defecto utiliza la imagen y version definidas en el `Dockerfile` del plugin.

### 2. Creacion de directorios

```bash
mkdir -p "$PLUGIN_DATA_ROOT/$SERVICE" "$PLUGIN_DATA_ROOT/$SERVICE/data"
```

Crea el directorio raiz del servicio y el subdirectorio `data` que almacenara los datos de PostgreSQL.

### 3. Generacion de contrasena

```bash
openssl rand -hex 16
```

Genera una contrasena aleatoria de 32 caracteres hexadecimales (16 bytes). El resultado se guarda en `$SERVICE_ROOT/PASSWORD`.

### 4. Creacion del contenedor Docker

```bash
docker container create \
  --cidfile "$SERVICE_ROOT/ID" \
  --env-file "$SERVICE_ROOT/ENV" \
  --env "POSTGRES_PASSWORD=<password>" \
  --hostname "dokku-postgres-<service>" \
  --label "dokku=service" \
  --label "dokku.service=postgres" \
  --name "dokku.postgres.<service>" \
  --restart always \
  --volume "$SERVICE_HOST_ROOT/data:<DATA_DIR>" \
  [--memory <SERVICE_MEMORY>] \
  [--shm-size <SERVICE_SHM_SIZE>] \
  [--network <INITIAL_NETWORK>] \
  <PLUGIN_IMAGE>:<PLUGIN_IMAGE_VERSION> \
  <CONFIG_OPTIONS>
```

- `--cidfile`: almacena el ID del contenedor en el fichero `ID`.
- `--env-file`: carga variables de entorno desde el fichero `ENV`.
- `--env POSTGRES_PASSWORD`: establece la contrasena de PostgreSQL.
- `DATA_DIR`: `/var/lib/postgresql/data` para versiones < 18, `/var/lib/postgresql` para versiones >= 18.
- Los flags opcionales `--memory`, `--shm-size` y `--network` solo se anaden si se especifican los valores correspondientes.

### 5. Conexion a red post-creacion

Si se especifico `--post-create-network`:

```bash
docker network connect <post-create-network> "dokku.postgres.<service>"
```

### 6. Inicio del contenedor

```bash
docker container start "<container_id>"
```

Inicia el contenedor creado en el paso anterior usando el ID almacenado en `$SERVICE_ROOT/ID`.

### 7. Reconciliacion de puertos

Se invoca `service_port_reconcile_status` para gestionar el contenedor ambassador si hay puertos expuestos.

### 8. Conexion a red post-inicio

Si se especifico `--post-start-network`:

```bash
docker network connect <post-start-network> "dokku.postgres.<service>"
```

### 9. Espera de disponibilidad

```bash
docker container run --rm <LINK_CONTAINER_DOCKER_ARGS> dokku/wait:0.9.3 -c "<network_alias>:5432"
```

Ejecuta el contenedor `dokku/wait` para esperar a que el puerto 5432 de PostgreSQL este aceptando conexiones.

### 10. Creacion de la base de datos

```bash
docker container exec "dokku.postgres.<service>" su - postgres -c "createdb -E utf8 <database_name>"
```

Crea la base de datos con codificacion UTF-8 dentro del contenedor.

### 11. Pausa del servicio para configuracion SSL

```bash
docker container stop "dokku.postgres.<service>"
```

Se detiene el contenedor para poder manipular los ficheros de configuracion.

### 12. Generacion de certificados SSL

```bash
scripts/create_ssl_certs.sh "$SERVICE_ROOT"
```

Dentro del script:

```bash
cd "$SERVICE_ROOT"
mkdir certs && cd certs
openssl req -new -newkey rsa:4096 -x509 -days 365000 -nodes -out server.crt -keyout server.key -batch
```

Genera un certificado autofirmado RSA de 4096 bits con validez de 365000 dias.

### 13. Habilitacion de SSL en PostgreSQL

```bash
docker container run --rm -i \
  -v "$SERVICE_HOST_ROOT/data:<DATA_DIR>" \
  -v "$SERVICE_HOST_ROOT/certs:/var/lib/postgresql/certs" \
  <PLUGIN_IMAGE>:<PLUGIN_IMAGE_VERSION> \
  bash -s < scripts/enable_ssl.sh
```

El script `enable_ssl.sh`:
- Copia los certificados al directorio de datos de PostgreSQL.
- Ajusta los permisos de `server.key` (propietario: postgres, permisos: 600).
- Modifica `postgresql.conf` para activar SSL y configurar los cifrados.

### 14. Limpieza de certificados temporales

```bash
rm -rf "$SERVICE_HOST_ROOT/certs"
```

### 15. Reinicio del contenedor con SSL

```bash
docker container start "<container_id>"
```

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Argumento `$1` | Nombre del servicio a crear |
| `SERVICE_ROOT` | Calculada | `$PLUGIN_DATA_ROOT/$SERVICE` - directorio raiz del servicio |
| `SERVICE_HOST_ROOT` | Calculada | `$PLUGIN_DATA_HOST_ROOT/$SERVICE` - ruta en el host para volumenes Docker |
| `LINKS_FILE` | Calculada | `$SERVICE_ROOT/LINKS` - fichero de enlaces con aplicaciones |
| `PASSWORD` | `openssl rand -hex 16` | Contrasena aleatoria generada para PostgreSQL |
| `SERVICE_NAME` | `get_service_name` | `dokku.postgres.<service>` |
| `DATABASE_NAME` | `get_database_name` | Nombre de la base de datos (normalizado, sin `.` ni `-`) |
| `PLUGIN_DATA_ROOT` | Fichero `config` | `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_DATA_HOST_ROOT` | Fichero `config` | `$DOKKU_LIB_HOST_ROOT/services/postgres` |
| `PLUGIN_IMAGE` | Fichero `config` / flag `--image` | Imagen Docker de PostgreSQL |
| `PLUGIN_IMAGE_VERSION` | Fichero `config` / flag `--image-version` | Version de la imagen Docker |
| `PLUGIN_COMMAND_PREFIX` | Fichero `config` | `"postgres"` |
| `PLUGIN_DATASTORE_WAIT_PORT` | Fichero `config` | `5432` |
| `PLUGIN_WAIT_IMAGE` | Fichero `config` | `dokku/wait:0.9.3` |
| `PLUGIN_CONFIG_SUFFIX` | Fichero `config` | `"data"` |
| `CONFIG_OPTIONS` | `service_parse_args` / `POSTGRES_CONFIG_OPTIONS` | Opciones de configuracion adicionales para PostgreSQL |
| `SERVICE_MEMORY` | Flag `--memory` | Limite de memoria del contenedor |
| `SERVICE_SHM_SIZE` | Flag `--shm-size` | Tamano de `/dev/shm` |
| `SERVICE_INITIAL_NETWORK` | Flag `--initial-network` | Red Docker inicial |
| `SERVICE_POST_CREATE_NETWORK` | Flag `--post-create-network` | Red Docker post-creacion |
| `SERVICE_POST_START_NETWORK` | Flag `--post-start-network` | Red Docker post-inicio |
| `SERVICE_CUSTOM_ENV` | Flag `--custom-env` | Variables de entorno personalizadas |
| `PG_MAJOR` | Calculada | Numero de version principal de PostgreSQL, extraido de `PLUGIN_IMAGE_VERSION` |
| `DATA_DIR` | Calculada | `/var/lib/postgresql/data` (< PG 18) o `/var/lib/postgresql` (>= PG 18) |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `is_valid_service_name` | Valida que el nombre del servicio solo contenga caracteres alfanumericos, guiones y guiones bajos |
| `service_parse_args` | Parsea los flags de linea de comandos y establece las variables correspondientes |
| `service_commit_config` | Escribe la configuracion del servicio en ficheros: `ENV`, `CONFIG_OPTIONS`, `SERVICE_MEMORY`, `SHM_SIZE`, `IMAGE`, `IMAGE_VERSION`, y propiedades de red |
| `write_database_name` | Escribe el nombre de la base de datos normalizado (reemplazando `.` y `-` por `_`) en `$SERVICE_ROOT/DATABASE_NAME` |
| `service_create_container` | Crea y arranca el contenedor Docker, espera disponibilidad, crea la base de datos, configura SSL |
| `get_service_name` | Devuelve `dokku.postgres.<service>` |
| `get_database_name` | Lee el nombre de la base de datos desde `$SERVICE_ROOT/DATABASE_NAME` |
| `service_password` | Lee la contrasena desde `$SERVICE_ROOT/PASSWORD` |
| `service_dns_hostname` | Genera el hostname DNS del servicio reemplazando `.` y `_` por `-` |
| `service_port_reconcile_status` | Gestiona el contenedor ambassador para puertos expuestos |
| `service_pause` | Detiene el contenedor Docker del servicio |

## Herramientas y dependencias externas

| Herramienta | Uso |
|-------------|-----|
| `docker` | Descarga de imagen, creacion/inicio/parada de contenedores, ejecucion de comandos, conexion a redes |
| `openssl` | Generacion de contrasena aleatoria y certificados SSL autofirmados |
| `psql` / `createdb` | Creacion de la base de datos (ejecutados dentro del contenedor) |
| `dokku/wait` | Imagen Docker que espera a que un puerto este disponible |
| `sed` | Modificacion de `postgresql.conf` para habilitar SSL (dentro del contenedor) |

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$SERVICE_ROOT/` | Creacion | Directorio raiz del servicio |
| `$SERVICE_ROOT/data/` | Creacion | Directorio de datos de PostgreSQL (montado como volumen) |
| `$SERVICE_ROOT/PASSWORD` | Creacion/Escritura | Contrasena del servicio (permisos 640) |
| `$SERVICE_ROOT/LINKS` | Creacion | Fichero vacio para registrar aplicaciones enlazadas |
| `$SERVICE_ROOT/DATABASE_NAME` | Creacion/Escritura | Nombre de la base de datos normalizado |
| `$SERVICE_ROOT/ENV` | Creacion/Escritura | Variables de entorno personalizadas |
| `$SERVICE_ROOT/CONFIG_OPTIONS` | Creacion/Escritura | Opciones de configuracion de PostgreSQL |
| `$SERVICE_ROOT/SERVICE_MEMORY` | Creacion/Escritura | Limite de memoria (solo si se especifica) |
| `$SERVICE_ROOT/SHM_SIZE` | Creacion/Escritura | Tamano de shm (solo si se especifica) |
| `$SERVICE_ROOT/IMAGE` | Creacion/Escritura | Nombre de la imagen Docker utilizada |
| `$SERVICE_ROOT/IMAGE_VERSION` | Creacion/Escritura | Version de la imagen Docker utilizada |
| `$SERVICE_ROOT/ID` | Creacion/Escritura | ID del contenedor Docker (creado por `--cidfile`) |
| `$SERVICE_ROOT/certs/` | Creacion/Eliminacion | Directorio temporal con certificados SSL (se elimina tras configuracion) |
| `$SERVICE_ROOT/certs/server.crt` | Creacion/Eliminacion | Certificado SSL autofirmado |
| `$SERVICE_ROOT/certs/server.key` | Creacion/Eliminacion | Clave privada del certificado SSL |
| `$PLUGIN_CONFIG_ROOT/postgres/$SERVICE/` | Escritura | Propiedades del plugin (redes) via `fn-plugin-property-write` |

## Triggers emitidos

| Trigger | Momento | Argumentos |
|---------|---------|------------|
| `service-action pre-create` | Antes de crear el directorio del servicio | `postgres`, `<service>` |
| `service-action post-create` | Despues de escribir la configuracion, antes de crear el contenedor | `postgres`, `<service>` |
| `service-action post-create-complete` | Despues de que el contenedor este completamente creado y operativo | `postgres`, `<service>` |
