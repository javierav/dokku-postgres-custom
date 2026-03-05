# postgres:list

## Uso

```
dokku postgres:list
```

## Descripcion

Lista todos los servicios de Postgres registrados en el sistema junto con su estado. Si no existen servicios, muestra un mensaje de advertencia indicando que no hay servicios de Postgres. La lista puede ser filtrada por permisos de usuario si existe un plugin de autorizacion instalado.

## Flags y argumentos

Este comando no acepta ningun flag ni argumento.

## Comandos ejecutados en el servidor

Este subcomando no ejecuta directamente comandos Docker. Sin embargo, la funcion `fn-services-list` recorre los directorios del sistema de ficheros para obtener la lista de servicios. No se invocan comandos de shell externos mas alla de la navegacion de directorios (`pushd`, `popd`) y operaciones basicas de lectura de ficheros.

## Variables utilizadas

| Variable | Origen | Contenido |
|---|---|---|
| `PLUGIN_DATA_ROOT` | Archivo `config` (`$POSTGRES_ROOT`) | Ruta base donde se almacenan los datos de todos los servicios. Por defecto: `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_SERVICE` | Archivo `config` | Nombre legible del plugin. Valor: `"Postgres"` |
| `PLUGIN_COMMAND_PREFIX` | Archivo `config` | Prefijo del comando. Valor: `"postgres"` |
| `PLUGIN_PATH` | Entorno Dokku | Ruta a los plugins instalados |
| `SSH_USER` | Entorno del sistema o `$USER` | Nombre del usuario SSH conectado. Usado en el filtro de autorizacion |
| `SSH_NAME` | Entorno (`$NAME`) o `"default"` | Nombre de la conexion SSH. Usado en el filtro de autorizacion |
| `FILTER` | Parametro de `fn-services-list` | Booleano (`"true"` o `"false"`). Cuando es `"true"`, aplica el filtro de autorizacion |

## Funciones internas invocadas

### `service_list()`
- **Ubicacion:** `functions`
- **Descripcion:** Funcion principal del comando. Obtiene la lista de servicios llamando a `fn-services-list true`, y si la lista esta vacia muestra un mensaje de advertencia. Si hay servicios, imprime un encabezado con `dokku_log_info2_quiet` y luego itera sobre cada servicio imprimiendolo por pantalla.

### `fn-services-list(FILTER)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Navega al directorio `$PLUGIN_DATA_ROOT` y recoge todos los subdirectorios (cada subdirectorio representa un servicio). Si el parametro `FILTER` es `"true"`, pasa la lista a `auth_service_filter` para filtrar por permisos de usuario. Si es `"false"`, devuelve todos los servicios sin filtrar.

### `auth_service_filter(SERVICES...)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Comprueba si existe algun plugin `user-auth-service` habilitado. Si no hay ningun plugin de autorizacion (o solo existe el plugin `20_events` del core), devuelve todos los servicios tal cual. Si existe un plugin de autorizacion, dispara el trigger `user-auth-service` con los parametros `$SSH_USER`, `$SSH_NAME`, `$PLUGIN_COMMAND_PREFIX` y la lista de servicios, delegando en el plugin la decision de que servicios puede ver el usuario.

## Herramientas y dependencias externas

- **bash:** Interprete de comandos que ejecuta el script.
- **find:** Usado internamente por `auth_service_filter` para buscar plugins `user-auth-service` habilitados en `$PLUGIN_PATH/enabled/*/user-auth-service`.
- **plugn:** Sistema de triggers de Dokku. Solo se invoca si existe un plugin de autorizacion de usuario.
- **wc:** Usado para contar los plugins de autorizacion encontrados.
- **mapfile:** Built-in de bash para leer lineas en un array.

## Archivos del sistema de ficheros afectados

| Archivo/Directorio | Operacion | Descripcion |
|---|---|---|
| `$PLUGIN_DATA_ROOT/` | Lectura | Se listan los subdirectorios. Cada subdirectorio es un servicio. Ruta tipica: `/var/lib/dokku/services/postgres/` |
| `$PLUGIN_PATH/enabled/*/user-auth-service` | Lectura | Se comprueba la existencia de plugins de autorizacion |

## Triggers emitidos

| Trigger | Condicion | Parametros |
|---|---|---|
| `user-auth-service` | Solo si existe un plugin de autorizacion de usuario habilitado (distinto de `20_events`) | `$SSH_USER`, `$SSH_NAME`, `$PLUGIN_COMMAND_PREFIX`, `${SERVICES[@]}` |
