# postgres:unlink

## Uso

```
dokku postgres:unlink <servicio> <app>
```

## Descripcion

Desvincula un servicio de Postgres de una aplicacion Dokku. Elimina la conexion Docker link entre el contenedor del servicio y la aplicacion, elimina las variables de entorno de configuracion de la base de datos de la app, y actualiza el archivo de enlaces del servicio. Por defecto, reinicia la aplicacion al finalizar para que los cambios tengan efecto.

**Nota:** Este comando reiniciara la aplicacion y eliminara las variables de entorno relacionadas.

## Flags y argumentos

| Argumento/Flag | Obligatorio | Descripcion |
|---|---|---|
| `servicio` | Si | Nombre del servicio de Postgres a desvincular |
| `app` | Si | Nombre de la aplicacion Dokku de la que desvincular. Acepta `$DOKKU_APP_NAME` como valor por defecto |
| `-n` o `--no-restart` | No | Si se especifica, no reinicia la aplicacion despues de desvincular |

## Comandos ejecutados en el servidor

Los comandos se ejecutan en el siguiente orden:

### 1. Obtencion de la configuracion actual de la app
```bash
config_all "$APP"
```
- **Proposito:** Obtiene todas las variables de entorno de la aplicacion para buscar cuales contienen la URL del servicio.

### 2. Obtencion del esquema de la base de datos
```bash
config_get "$APP" "POSTGRES_DATABASE_SCHEME"
```
- **Proposito:** Comprueba si hay un esquema personalizado configurado para la app (via `update_plugin_scheme_for_app`).

### 3. Eliminacion de la opcion Docker link
```bash
dokku docker-options:remove "$APP" build,deploy,run "--link dokku.postgres.<servicio>:dokku-postgres-<servicio>"
```
- **Proposito:** Elimina la opcion `--link` de las fases build, deploy y run de la aplicacion. Esto rompe la conexion de red directa entre el contenedor de la app y el del servicio.

### 4. Eliminacion de las variables de entorno
```bash
config_unset "$APP" "${LINK[@]}"
```
O con `--no-restart`:
```bash
config_unset --no-restart "$APP" "${LINK[@]}"
```
- **Proposito:** Elimina las variables de entorno de la app que contenian la URL del servicio (por ejemplo `DATABASE_URL`, `DOKKU_POSTGRES_BLUE_URL`, etc.).
- `${LINK[@]}` es un array con los nombres de todas las variables que contienen la URL del servicio.
- Si se paso el flag `--no-restart` o `$DOKKU_GLOBAL_FLAGS` contiene `--no-restart`, se anade el flag para evitar el reinicio automatico de la app.

## Variables utilizadas

| Variable | Origen | Contenido |
|---|---|---|
| `SERVICE` | Primer argumento (`$1`) | Nombre del servicio de Postgres |
| `APP` | Segundo argumento (`$2`) o `$DOKKU_APP_NAME` | Nombre de la aplicacion Dokku |
| `SERVICE_URL` | Resultado de `service_url($SERVICE)` | URL completa del servicio. Formato: `postgres://postgres:<password>@dokku-postgres-<servicio>:5432/<database>` |
| `SERVICE_NAME` | Resultado de `get_service_name($SERVICE)` | Nombre del contenedor Docker: `dokku.postgres.<servicio>` |
| `SERVICE_DNS_HOSTNAME` | Resultado de `service_dns_hostname($SERVICE)` | Hostname DNS del servicio: `dokku-postgres-<servicio>` |
| `EXISTING_CONFIG` | Resultado de `config_all($APP)` | Toda la configuracion actual de la app |
| `LINK` | Extraido con grep del `$EXISTING_CONFIG` | Array con los nombres de las variables de entorno que contienen `$SERVICE_URL` (ej: `DATABASE_URL`, `DOKKU_POSTGRES_BLUE_URL`) |
| `SERVICE_ROOT` | Calculada: `$PLUGIN_DATA_ROOT/$SERVICE` | Ruta al directorio del servicio |
| `LINKS_FILE` | Calculada: `$SERVICE_ROOT/LINKS` | Ruta al archivo de enlaces del servicio |
| `PLUGIN_DATA_ROOT` | Archivo `config` | Ruta base: `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_COMMAND_PREFIX` | Archivo `config` | Valor: `"postgres"` |
| `PLUGIN_SCHEME` | Archivo `config` o personalizado | Esquema de la URL. Por defecto: `"postgres"` |
| `PLUGIN_VARIABLE` | Archivo `config` | Valor: `"POSTGRES"` |
| `PLUGIN_DATASTORE_PORTS` | Archivo `config` | Array de puertos: `(5432)` |
| `DOKKU_GLOBAL_FLAGS` | Entorno Dokku | Flags globales pasados al comando. Se comprueba si contiene `--no-restart` |
| `SERVICE_RESTART_APPS` | Flag `--no-restart` | Se establece a `"false"` si se pasa `-n` o `--no-restart` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

### `verify_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Verifica que el servicio existe y el usuario tiene permisos.

### `verify_app_name(APP)`
- **Ubicacion:** Core de Dokku (`common/functions`)
- **Descripcion:** Verifica que la aplicacion existe en Dokku.

### `service_unlink(SERVICE, APP)`
- **Ubicacion:** `functions`
- **Descripcion:** Funcion principal. Obtiene la URL del servicio, busca las variables de la app que la contienen, elimina el enlace Docker, y elimina las variables de configuracion.

### `update_plugin_scheme_for_app(APP)`
- **Ubicacion:** `functions`
- **Descripcion:** Actualiza `$PLUGIN_SCHEME` si la app tiene un esquema de base de datos personalizado configurado.

### `service_url(SERVICE)`
- **Ubicacion:** `functions`
- **Descripcion:** Genera la URL del servicio: `$PLUGIN_SCHEME://postgres:$PASSWORD@$SERVICE_DNS_HOSTNAME:${PLUGIN_DATASTORE_PORTS[0]}/$DATABASE_NAME`.

### `get_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Genera el nombre del contenedor: `dokku.postgres.<servicio>`.

### `service_dns_hostname(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Genera el hostname DNS reemplazando puntos y guiones bajos por guiones: `dokku-postgres-<servicio>`.

### `remove_from_links_file(SERVICE, APP)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Elimina la app del archivo `LINKS` del servicio. Usa `sed` para borrar la linea que coincide con el nombre de la app, y luego ordena el archivo con `sort -u`.

### `config_all(APP)`
- **Ubicacion:** Plugin `config` de Dokku
- **Descripcion:** Devuelve todas las variables de entorno de la aplicacion.

### `config_unset(APP, VARS...)`
- **Ubicacion:** Plugin `config` de Dokku
- **Descripcion:** Elimina variables de entorno de la aplicacion. Provoca un reinicio a menos que se pase `--no-restart`.

### `service_password(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Lee la contrasena del servicio desde `$SERVICE_ROOT/PASSWORD`.

### `get_database_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Lee el nombre de la base de datos desde `$SERVICE_ROOT/DATABASE_NAME`.

## Herramientas y dependencias externas

- **docker:** Usado indirectamente por `config_all`, `config_unset`, y el manejo de docker-options.
- **bash:** Interprete de comandos.
- **grep:** Busqueda de la URL del servicio en la configuracion de la app.
- **cut:** Extraccion de nombres de variables de entorno.
- **sed:** Edicion del archivo LINKS para eliminar la app.
- **sort:** Ordenacion del archivo LINKS.
- **plugn:** Sistema de triggers de Dokku.

## Archivos del sistema de ficheros afectados

| Archivo/Directorio | Operacion | Descripcion |
|---|---|---|
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Verificacion de existencia del servicio |
| `$PLUGIN_DATA_ROOT/$SERVICE/LINKS` | Lectura/Escritura | Se elimina la linea con el nombre de la app. Se reordena con `sort -u` |
| `$PLUGIN_DATA_ROOT/$SERVICE/PASSWORD` | Lectura | Contrasena para construir la URL del servicio |
| `$PLUGIN_DATA_ROOT/$SERVICE/DATABASE_NAME` | Lectura | Nombre de la base de datos para construir la URL |
| Opciones Docker de la app (gestionadas por Dokku) | Escritura | Se elimina la opcion `--link` de las fases build, deploy, run |
| Configuracion de la app (gestionada por Dokku) | Lectura/Escritura | Se leen las variables de entorno para buscar la URL, y se eliminan las que la contengan |

## Triggers emitidos

| Trigger | Condicion | Parametros |
|---|---|---|
| `user-auth-service` | Via `verify_service_name` si hay plugin de autorizacion | `$SSH_USER`, `$SSH_NAME`, `$PLUGIN_COMMAND_PREFIX`, `$SERVICE` |
| `service-action pre-unlink` | Siempre, antes de desvincular | `$PLUGIN_COMMAND_PREFIX`, `$SERVICE`, `$APP` |
| `service-action post-unlink` | Siempre, despues de eliminar las docker-options | `$PLUGIN_COMMAND_PREFIX`, `$SERVICE`, `$APP` |
| `service-action post-unlink-complete` | Siempre, despues de eliminar las variables de configuracion | `$PLUGIN_COMMAND_PREFIX`, `$SERVICE`, `$APP` |
