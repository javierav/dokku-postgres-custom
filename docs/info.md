# postgres:info

## Uso

```
dokku postgres:info <service> [<flag>]
```

## Descripcion

Muestra informacion detallada sobre un servicio PostgreSQL. Sin ningun flag, presenta toda la informacion disponible en formato tabulado. Si se proporciona un flag especifico, devuelve unicamente el valor solicitado (util para scripting).

## Flags y argumentos

| Argumento/Flag | Tipo | Obligatorio | Descripcion |
|----------------|------|-------------|-------------|
| `service` | string | Si | Nombre del servicio PostgreSQL |
| `flag` | string | No | Flag para obtener un dato especifico. Valores validos a continuacion |

### Flags de informacion disponibles

| Flag | Descripcion |
|------|-------------|
| `--config-dir` | Directorio de configuracion del servicio (`$SERVICE_ROOT/data`) |
| `--config-options` | Opciones de configuracion de PostgreSQL (contenido de `CONFIG_OPTIONS`) |
| `--data-dir` | Directorio de datos del servicio (`$SERVICE_ROOT/data`) |
| `--dsn` | URL de conexion completa (DSN) del servicio |
| `--exposed-ports` | Puertos expuestos en formato `5432-><puerto_host>` o `-` si no hay |
| `--id` | ID del contenedor Docker |
| `--internal-ip` | Direccion IP interna del contenedor dentro de la red Docker |
| `--initial-network` | Red Docker inicial configurada |
| `--links` | Aplicaciones enlazadas al servicio (separadas por espacios) o `-` si no hay |
| `--post-create-network` | Red Docker post-creacion configurada |
| `--post-start-network` | Red Docker post-inicio configurada |
| `--service-root` | Ruta al directorio raiz del servicio |
| `--status` | Estado actual del contenedor (running, exited, missing, etc.) |
| `--version` | Imagen Docker en uso (ej: `postgres:17.2`) |

## Comandos ejecutados en el servidor

### 1. Verificacion del servicio

Se invoca `verify_service_name "$SERVICE"` para comprobar que el servicio existe y que el usuario tiene permisos.

### 2. Obtencion del ID del contenedor

```bash
cat "$SERVICE_ROOT/ID"
```

Lee el ID del contenedor Docker almacenado en el fichero `ID`.

### 3. Obtencion de la URL del servicio

Internamente `service_url` construye la URL:

```
postgres://postgres:<password>@<service_dns_hostname>:5432/<database_name>
```

### 4. Obtencion de la IP interna

```bash
docker container inspect --format '{{ .NetworkSettings.IPAddress }}' "<container_id>"
```

### 5. Obtencion del estado

```bash
docker container inspect -f "{{.State.Status}}" "<container_id>"
```

### 6. Obtencion de la version

```bash
docker container inspect -f '{{.Config.Image}}' "dokku.postgres.<service>"
```

### 7. Obtencion de puertos expuestos

Lee el fichero `$SERVICE_ROOT/PORT` y formatea los puertos como `5432-><puerto_host>`.

### 8. Lectura de propiedades del plugin

Se invoca `fn-plugin-property-get` para leer `initial-network`, `post-create-network` y `post-start-network`.

### 9. Lectura de aplicaciones enlazadas

Se lee el fichero `$SERVICE_ROOT/LINKS` y se formatea como lista separada por espacios.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Argumento `$1` | Nombre del servicio PostgreSQL |
| `INFO_FLAG` | Argumento `$2` | Flag especifico para obtener un dato concreto |
| `SERVICE_ROOT` | Calculada | `$PLUGIN_DATA_ROOT/$SERVICE` |
| `SERVICE_URL` | `service_url` | URL de conexion completa: `postgres://postgres:<password>@<hostname>:5432/<db>` |
| `SERVICE_CONTAINER_ID` | `cat "$SERVICE_ROOT/ID"` | ID del contenedor Docker |
| `PORT_FILE` | Calculada | `$SERVICE_ROOT/PORT` |
| `PLUGIN_DATA_ROOT` | Fichero `config` | `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_COMMAND_PREFIX` | Fichero `config` | `"postgres"` |
| `PLUGIN_CONFIG_SUFFIX` | Fichero `config` | `"data"` |
| `PLUGIN_SCHEME` | Fichero `config` | `"postgres"` |
| `PLUGIN_DATASTORE_PORTS` | Fichero `config` | `(5432)` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name` | Verifica que el servicio existe y que el usuario tiene acceso |
| `service_info` | Funcion principal que recopila y muestra la informacion del servicio |
| `service_url` | Construye la URL de conexion completa del servicio |
| `get_container_ip` | Obtiene la IP interna del contenedor via `docker container inspect` |
| `service_exposed_ports` | Lee el fichero PORT y formatea los puertos expuestos |
| `service_linked_apps` | Lee el fichero LINKS y devuelve las aplicaciones enlazadas separadas por espacios |
| `service_status` | Obtiene el estado del contenedor via `docker container inspect` |
| `service_version` | Obtiene la imagen Docker en uso via `docker container inspect` |
| `fn-plugin-property-get` | Lee propiedades del plugin (redes configuradas) desde el directorio de propiedades |
| `get_service_name` | Devuelve `dokku.postgres.<service>` |
| `get_database_name` | Lee el nombre de la base de datos |
| `service_password` | Lee la contrasena del servicio |
| `service_dns_hostname` | Genera el hostname DNS del servicio |

## Herramientas y dependencias externas

| Herramienta | Uso |
|-------------|-----|
| `docker` | `container inspect` para obtener IP interna, estado y version de la imagen del contenedor |

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$SERVICE_ROOT/ID` | Lectura | ID del contenedor Docker |
| `$SERVICE_ROOT/PASSWORD` | Lectura | Contrasena del servicio (para construir la URL) |
| `$SERVICE_ROOT/DATABASE_NAME` | Lectura | Nombre de la base de datos (para construir la URL) |
| `$SERVICE_ROOT/PORT` | Lectura | Puertos expuestos del servicio |
| `$SERVICE_ROOT/LINKS` | Lectura | Aplicaciones enlazadas al servicio |
| `$SERVICE_ROOT/CONFIG_OPTIONS` | Lectura | Opciones de configuracion de PostgreSQL |
| `$PLUGIN_CONFIG_ROOT/postgres/$SERVICE/` | Lectura | Propiedades del plugin (redes) |

No se modifica ningun fichero.

## Triggers emitidos

Este comando no emite ningun trigger de `plugn`.
