# postgres:linked

## Uso

```
dokku postgres:linked <service> <app>
```

## Descripcion

Comprueba si un servicio PostgreSQL esta enlazado a una aplicacion Dokku especifica. Si el servicio esta enlazado, muestra un mensaje informativo y retorna con codigo de salida 0. Si no esta enlazado, muestra una advertencia y retorna con codigo de salida 1. La verificacion se realiza buscando la URL del servicio en la configuracion actual de la aplicacion.

Este comando es util en scripts para verificar la existencia de un enlace antes de realizar operaciones como `link` o `unlink`.

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `service` | string | Si | Nombre del servicio PostgreSQL |
| `app` | string | Si | Nombre de la aplicacion Dokku |

No acepta flags adicionales.

## Comandos ejecutados en el servidor

### 1. Verificacion de la aplicacion y el servicio

Se invocan `verify_app_name "$APP"` y `verify_service_name "$SERVICE"` para comprobar que ambos existen.

### 2. Actualizacion del esquema del plugin

Se invoca `update_plugin_scheme_for_app "$APP"` que comprueba si la aplicacion tiene configurada la variable `POSTGRES_DATABASE_SCHEME`. Si existe, actualiza el esquema del plugin (por defecto `postgres`).

### 3. Construccion de la URL del servicio

Se construye la URL de conexion del servicio mediante `service_url`:

```
postgres://postgres:<password>@<service_dns_hostname>:5432/<database_name>
```

### 4. Obtencion de la configuracion de la aplicacion

```bash
dokku config:show <app>
```

Se obtiene toda la configuracion actual de la aplicacion mediante `config_all "$APP"`.

### 5. Busqueda de la URL en la configuracion

```bash
echo "$EXISTING_CONFIG" | grep "$SERVICE_URL" | cut -d: -f1
```

Se busca la URL del servicio en la configuracion de la aplicacion. Si se encuentra, se extrae el nombre de la variable que la contiene.

### 6. Resultado

- **Enlazado**: muestra "Service `<service>` is linked to `<app>`" y retorna codigo 0.
- **No enlazado**: muestra "Service `<service>` is not linked to `<app>`" como advertencia y retorna codigo 1.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Argumento `$1` | Nombre del servicio PostgreSQL |
| `APP` | Argumento `$2` | Nombre de la aplicacion Dokku |
| `SERVICE_URL` | `service_url` | URL de conexion: `postgres://postgres:<password>@<hostname>:5432/<db>` |
| `EXISTING_CONFIG` | `config_all "$APP"` | Configuracion completa de la aplicacion |
| `LINK` | Calculada | Nombre de la variable que contiene la URL del servicio (si existe el enlace) |
| `PLUGIN_SCHEME` | Fichero `config` / app config | `"postgres"` (puede sobrescribirse) |
| `PLUGIN_DATA_ROOT` | Fichero `config` | `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_COMMAND_PREFIX` | Fichero `config` | `"postgres"` |
| `PLUGIN_VARIABLE` | Fichero `config` | `"POSTGRES"` |
| `PLUGIN_DATASTORE_PORTS` | Fichero `config` | `(5432)` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_app_name` | Verifica que la aplicacion Dokku existe |
| `verify_service_name` | Verifica que el servicio existe y que el usuario tiene acceso |
| `service_is_linked` | Funcion principal que busca la URL del servicio en la configuracion de la app |
| `update_plugin_scheme_for_app` | Comprueba si la app tiene un esquema de base de datos personalizado (`POSTGRES_DATABASE_SCHEME`) |
| `service_url` | Construye la URL de conexion completa del servicio |
| `config_all` | Obtiene toda la configuracion de la aplicacion (funcion de Dokku) |
| `config_get` | Obtiene una variable especifica de configuracion (usada por `update_plugin_scheme_for_app`) |
| `service_password` | Lee la contrasena del servicio |
| `get_database_name` | Lee el nombre de la base de datos |
| `service_dns_hostname` | Genera el hostname DNS del servicio |

## Herramientas y dependencias externas

| Herramienta | Uso |
|-------------|-----|
| `dokku` | Indirectamente via `config_all` y `config_get` para leer la configuracion de la aplicacion |
| `grep` | Busqueda de la URL del servicio en la configuracion de la aplicacion |

No se ejecutan comandos Docker directamente en este subcomando.

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$PLUGIN_DATA_ROOT/$SERVICE/PASSWORD` | Lectura | Contrasena del servicio (para construir la URL) |
| `$PLUGIN_DATA_ROOT/$SERVICE/DATABASE_NAME` | Lectura | Nombre de la base de datos (para construir la URL) |
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Verificacion de existencia del directorio del servicio |

No se modifica ningun fichero.

## Triggers emitidos

Este comando no emite ningun trigger de `plugn`.
