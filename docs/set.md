# postgres:set

## Uso

```
dokku postgres:set <servicio> <clave> [<valor>]
```

## Descripcion

Establece o elimina una propiedad de configuracion de red para un servicio de Postgres. Las propiedades de red controlan a que redes Docker se conecta el contenedor del servicio en diferentes fases de su ciclo de vida. Si se proporciona un valor, la propiedad se establece; si el valor se omite, la propiedad se elimina.

## Flags y argumentos

| Argumento/Flag | Obligatorio | Descripcion |
|---|---|---|
| `servicio` | Si | Nombre del servicio de Postgres |
| `clave` | Si | Nombre de la propiedad a establecer. Valores validos: `initial-network`, `post-create-network`, `post-start-network` |
| `valor` | No | Valor a asignar a la propiedad. Si se omite, la propiedad se elimina. Para multiples redes, separar con comas (ej: `red1,red2`) |

### Claves validas

| Clave | Descripcion |
|---|---|
| `initial-network` | Red Docker a la que se conecta el contenedor al momento de su creacion (flag `--network` en `docker container create`) |
| `post-create-network` | Lista de redes Docker (separadas por comas) a las que se conecta el contenedor despues de ser creado (`docker network connect`) |
| `post-start-network` | Lista de redes Docker (separadas por comas) a las que se conecta el contenedor despues de ser iniciado (`docker network connect`) |

## Comandos ejecutados en el servidor

Este comando no ejecuta comandos Docker. Solo interactua con el sistema de propiedades de Dokku a traves de ficheros.

### Caso 1: Establecer un valor
```
fn-plugin-property-write "postgres" "<servicio>" "<clave>" "<valor>"
```
- **Proposito:** Escribe el valor de la propiedad en el directorio de propiedades de Dokku.
- Internamente escribe en: `$PLUGIN_CONFIG_ROOT/<servicio>/<clave>`

### Caso 2: Eliminar un valor (valor vacio)
```
fn-plugin-property-delete "postgres" "<servicio>" "<clave>"
```
- **Proposito:** Elimina el archivo de propiedad del directorio de propiedades.
- **Excepcion:** Si la clave es `rev-env-var`, se usa `fn-plugin-property-write` con un valor vacio en lugar de eliminar el archivo.

## Variables utilizadas

| Variable | Origen | Contenido |
|---|---|---|
| `SERVICE` | Primer argumento (`$1`) | Nombre del servicio de Postgres |
| `KEY` | Segundo argumento (`$2`) | Nombre de la propiedad a establecer |
| `VALUE` | Tercer argumento (`$3`) | Valor a asignar (puede estar vacio) |
| `VALID_KEYS` | Definida localmente como array | Array con las claves validas: `("initial-network" "post-create-network" "post-start-network")` |
| `PLUGIN_COMMAND_PREFIX` | Archivo `config` | Valor: `"postgres"` |
| `PLUGIN_CONFIG_ROOT` | Archivo `config` | Ruta de propiedades: `$DOKKU_LIB_ROOT/config/postgres` |
| `PLUGIN_DATA_ROOT` | Archivo `config` | Ruta base del servicio: `$DOKKU_LIB_ROOT/services/postgres` |

## Funciones internas invocadas

### `verify_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Verifica que el servicio existe y el usuario tiene permisos.

### `fn-in-array(KEY, VALID_KEYS...)`
- **Ubicacion:** Core de Dokku
- **Descripcion:** Comprueba si el valor `KEY` esta presente en el array `VALID_KEYS`. Si no lo esta, el comando falla con un mensaje indicando las claves validas.

### `fn-plugin-property-write(PLUGIN, SERVICE, KEY, VALUE)`
- **Ubicacion:** Core de Dokku (`common/property-functions`)
- **Descripcion:** Escribe un valor de propiedad en el sistema de ficheros. Crea el directorio de propiedades si no existe y escribe el valor en un archivo con el nombre de la clave.

### `fn-plugin-property-delete(PLUGIN, SERVICE, KEY)`
- **Ubicacion:** Core de Dokku (`common/property-functions`)
- **Descripcion:** Elimina el archivo de propiedad correspondiente del sistema de ficheros.

### `dokku_log_info2_quiet(MESSAGE)`
- **Ubicacion:** Core de Dokku (`common/functions`)
- **Descripcion:** Muestra un mensaje informativo formateado. Se usa para confirmar la accion realizada ("Setting X to Y" o "Unsetting X").

### `dokku_log_fail(MESSAGE)`
- **Ubicacion:** Core de Dokku (`common/functions`)
- **Descripcion:** Muestra un mensaje de error y termina la ejecucion con codigo de salida 1.

## Herramientas y dependencias externas

- **bash:** Interprete de comandos.
- **plugn:** Sistema de triggers de Dokku (via `verify_service_name`).

**Nota:** Este comando no utiliza Docker directamente. Los cambios de red tendran efecto la proxima vez que se cree o inicie el contenedor del servicio.

## Archivos del sistema de ficheros afectados

| Archivo/Directorio | Operacion | Descripcion |
|---|---|---|
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Verificacion de existencia del servicio |
| `$PLUGIN_CONFIG_ROOT/$SERVICE/<clave>` | Escritura/Eliminacion | Archivo de propiedad. Se crea/sobreescribe al establecer un valor, o se elimina al limpiar la propiedad. Ruta tipica: `/var/lib/dokku/config/postgres/mi-servicio/initial-network` |
| `$PLUGIN_CONFIG_ROOT/$SERVICE/` | Escritura | Directorio de propiedades del servicio. Se crea si no existe |

## Triggers emitidos

| Trigger | Condicion | Parametros |
|---|---|---|
| `user-auth-service` | Via `verify_service_name` si hay plugin de autorizacion | `$SSH_USER`, `$SSH_NAME`, `$PLUGIN_COMMAND_PREFIX`, `$SERVICE` |
