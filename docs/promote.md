# postgres:promote

## Uso

```
dokku postgres:promote <servicio> <app>
```

## Descripcion

Promueve un servicio de Postgres secundario como la variable de entorno principal `DATABASE_URL` en una aplicacion. Cuando una aplicacion tiene varios servicios de Postgres vinculados, solo uno de ellos ocupa la variable `DATABASE_URL`. Este comando permite cambiar cual servicio es el principal.

Si ya existia un servicio como `DATABASE_URL`, se genera automaticamente una variable alternativa con un nombre de color (por ejemplo `DOKKU_POSTGRES_BLUE_URL`) para preservar la URL anterior, evitando la perdida de referencia.

**Nota:** Este comando reiniciara la aplicacion al cambiar la configuracion.

## Flags y argumentos

| Argumento/Flag | Obligatorio | Descripcion |
|---|---|---|
| `servicio` | Si | Nombre del servicio de Postgres a promover |
| `app` | Si | Nombre de la aplicacion Dokku donde se promovera el servicio. Tambien acepta `$DOKKU_APP_NAME` como valor por defecto |

## Comandos ejecutados en el servidor

Este comando no ejecuta directamente comandos Docker. Interactua con Docker indirectamente a traves de funciones de Dokku.

### 1. Obtencion de la configuracion actual de la app
```bash
config_all "$APP"
```
- **Proposito:** Obtiene todas las variables de entorno configuradas para la aplicacion. Se usa para buscar la URL del servicio en las variables existentes.

### 2. Obtencion del esquema personalizado (si existe)
```bash
config_get "$APP" "POSTGRES_DATABASE_SCHEME"
```
- **Proposito:** Comprueba si la aplicacion tiene un esquema de base de datos personalizado. Si lo tiene, reemplaza el esquema por defecto (`postgres`) por el personalizado.

### 3. Establecimiento de las nuevas variables de configuracion
```bash
config_set "$APP" [DOKKU_POSTGRES_<COLOR>_URL=<url_anterior>] DATABASE_URL=<nueva_url>
```
- **Proposito:** Establece la nueva `DATABASE_URL` con la URL del servicio promovido. Si habia una URL anterior en `DATABASE_URL` que no tiene otra variable apuntando a ella, genera un alias alternativo con nombre de color.
- Este comando provoca el reinicio de la aplicacion.

## Variables utilizadas

| Variable | Origen | Contenido |
|---|---|---|
| `SERVICE` | Primer argumento (`$1`) | Nombre del servicio de Postgres a promover |
| `APP` | Segundo argumento (`$2`) o `$DOKKU_APP_NAME` | Nombre de la aplicacion Dokku |
| `PLUGIN_DEFAULT_CONFIG_VAR` | Calculada: `${PLUGIN_DEFAULT_ALIAS}_URL` | Nombre de la variable de entorno principal. Valor: `DATABASE_URL` |
| `PLUGIN_DEFAULT_ALIAS` | Archivo `config` | Alias por defecto. Valor: `"DATABASE"` |
| `PLUGIN_ALT_ALIAS` | Archivo `config` | Alias alternativo. Valor: `"DOKKU_POSTGRES"` |
| `EXISTING_CONFIG` | Resultado de `config_all "$APP"` | Toda la configuracion actual de la app como texto (pares clave:valor) |
| `SERVICE_URL` | Resultado de `service_url "$SERVICE"` | URL completa del servicio. Formato: `postgres://postgres:<password>@dokku-postgres-<servicio>:5432/<database>` |
| `CONFIG_VARS` | Extraida del grep de `$EXISTING_CONFIG` | Array con los nombres de las variables de entorno que contienen la URL del servicio |
| `PREVIOUS_DEFAULT_URL` | Resultado de `get_url_from_config` | URL que estaba previamente en `DATABASE_URL` |
| `NEW_CONFIG_VARS` | Construida internamente | Cadena con las nuevas variables a establecer. Puede incluir un alias de color para la URL anterior |
| `ALIAS` | Resultado de `service_alternative_alias` | Alias alternativo generado con nombre de color (ej: `DOKKU_POSTGRES_BLUE`) |
| `PROMOTE_URL` | Extraida de la configuracion existente | URL del servicio que se va a promover |
| `PLUGIN_SCHEME` | Archivo `config` o personalizado | Esquema de la URL. Por defecto: `"postgres"` |
| `PLUGIN_DATASTORE_PORTS` | Archivo `config` | Array de puertos. Valor: `(5432)` |
| `PLUGIN_VARIABLE` | Archivo `config` | Valor: `"POSTGRES"` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

### `verify_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Verifica que el servicio existe y el usuario tiene permisos.

### `verify_app_name(APP)`
- **Ubicacion:** Core de Dokku (`common/functions`)
- **Descripcion:** Verifica que la aplicacion especificada existe en Dokku.

### `service_promote(SERVICE, APP)`
- **Ubicacion:** `functions`
- **Descripcion:** Funcion principal. Obtiene la configuracion actual, determina que variable apunta al servicio, verifica que no esta ya promovido, y establece la nueva configuracion.

### `update_plugin_scheme_for_app(APP)`
- **Ubicacion:** `functions`
- **Descripcion:** Comprueba si la app tiene un esquema de base de datos personalizado (`POSTGRES_DATABASE_SCHEME`). Si existe, actualiza `$PLUGIN_SCHEME` con ese valor.

### `service_url(SERVICE)`
- **Ubicacion:** `functions`
- **Descripcion:** Genera la URL completa del servicio: `$PLUGIN_SCHEME://postgres:$PASSWORD@$SERVICE_DNS_HOSTNAME:${PLUGIN_DATASTORE_PORTS[0]}/$DATABASE_NAME`.

### `get_url_from_config(EXISTING_CONFIG, CONFIG_VAR)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Extrae el valor de una variable especifica del volcado de configuracion. Usa `grep` y `sed` para parsear el texto.

### `service_alternative_alias(EXISTING_CONFIG)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Genera un alias alternativo usando una lista de colores predefinidos: AQUA, BLACK, BLUE, FUCHSIA, GRAY, GREEN, LIME, MAROON, NAVY, OLIVE, PURPLE, RED, SILVER, TEAL, WHITE, YELLOW. Itera sobre ellos y devuelve el primero que no este en uso (ej: `DOKKU_POSTGRES_BLUE`).

### `config_all(APP)`
- **Ubicacion:** Plugin `config` de Dokku
- **Descripcion:** Devuelve todas las variables de entorno de la aplicacion.

### `config_set(APP, VARS...)`
- **Ubicacion:** Plugin `config` de Dokku
- **Descripcion:** Establece variables de entorno en la aplicacion. Provoca un reinicio de la app.

### `service_password(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Lee la contrasena del servicio desde el archivo `$SERVICE_ROOT/PASSWORD`.

### `service_dns_hostname(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Genera el hostname DNS del servicio transformando puntos y guiones bajos en guiones. Ejemplo: `dokku-postgres-mi-servicio`.

### `get_database_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Lee el nombre de la base de datos desde `$SERVICE_ROOT/DATABASE_NAME`.

## Herramientas y dependencias externas

- **docker:** Usado indirectamente por `config_all`, `config_set`, y la generacion de URLs.
- **bash:** Interprete de comandos.
- **grep:** Busqueda de URLs en la configuracion existente.
- **sed:** Parseo de valores de configuracion.
- **cut:** Extraccion de nombres de variables.
- **xargs:** Limpieza de espacios en los valores de configuracion.
- **plugn:** Sistema de triggers de Dokku.

## Archivos del sistema de ficheros afectados

| Archivo/Directorio | Operacion | Descripcion |
|---|---|---|
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Verificacion de existencia del servicio |
| `$PLUGIN_DATA_ROOT/$SERVICE/PASSWORD` | Lectura | Contrasena del servicio para construir la URL |
| `$PLUGIN_DATA_ROOT/$SERVICE/DATABASE_NAME` | Lectura | Nombre de la base de datos para la URL |
| Configuracion de la app (gestionada por Dokku) | Lectura/Escritura | Las variables de entorno de la app se leen y modifican via `config_all`/`config_set` |

## Triggers emitidos

| Trigger | Condicion | Parametros |
|---|---|---|
| `user-auth-service` | Via `verify_service_name` si hay plugin de autorizacion | `$SSH_USER`, `$SSH_NAME`, `$PLUGIN_COMMAND_PREFIX`, `$SERVICE` |

**Nota:** `config_set` puede emitir triggers propios del core de Dokku (como `post-config-update`) que provocan el reinicio de la aplicacion.
