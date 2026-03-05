# postgres:link

## Uso

```
dokku postgres:link <service> <app> [--alias <alias>] [--no-restart] [--querystring <querystring>]
```

## Descripcion

Enlaza un servicio PostgreSQL a una aplicacion Dokku. El enlace establece una conexion Docker entre el contenedor del servicio y la aplicacion, y configura una variable de entorno con la URL de conexion a la base de datos. Por defecto, la variable se llama `DATABASE_URL`, pero si ya esta en uso se genera automaticamente un alias alternativo con un nombre de color (ej: `DOKKU_POSTGRES_AQUA_URL`). Si se especifica `--alias`, se usa el alias proporcionado.

## Flags y argumentos

| Argumento/Flag | Tipo | Obligatorio | Descripcion |
|----------------|------|-------------|-------------|
| `service` | string | Si | Nombre del servicio PostgreSQL a enlazar |
| `app` | string | Si | Nombre de la aplicacion Dokku a la que enlazar |
| `--alias` / `-a` | string | No | Alias personalizado para la variable de entorno (se convierte a mayusculas y se anade `_URL`) |
| `--no-restart` / `-n` | flag | No | No reiniciar la aplicacion al establecer la variable de configuracion |
| `--querystring` / `-q` | string | No | Querystring a anadir a la URL de conexion (ej: `sslmode=require`) |

## Comandos ejecutados en el servidor

### 1. Verificacion de la aplicacion y el servicio

Se invocan `verify_app_name "$APP"` y `verify_service_name "$SERVICE"` para comprobar que ambos existen y que el usuario tiene permisos.

### 2. Parseo de argumentos

Se invoca `service_parse_args` para procesar los flags `--alias`, `--no-restart` y `--querystring`.

### 3. Verificacion de enlace previo

Se obtiene la configuracion actual de la aplicacion y se busca la URL del servicio. Si ya existe, el comando falla con "Already linked as `<VARIABLE>`".

### 4. Determinacion del alias

- Si se especifico `--alias`: se usa el alias proporcionado (convertido a mayusculas, sin sufijo `_URL`).
- Si no: se comprueba si `DATABASE_URL` esta en uso.
  - Si `DATABASE_URL` esta libre: se usa `DATABASE` como alias.
  - Si `DATABASE_URL` esta en uso: se genera un alias alternativo del tipo `DOKKU_POSTGRES_<COLOR>` usando colores predefinidos (AQUA, BLACK, BLUE, FUCHSIA, GRAY, GREEN, LIME, MAROON, NAVY, OLIVE, PURPLE, RED, SILVER, TEAL, WHITE, YELLOW).

### 5. Registro del enlace en el fichero LINKS

Se invoca `add_to_links_file "$SERVICE" "$APP"` que:

```bash
touch "$LINKS_FILE"
sed -i.bak "/^$APP$/d" "$LINKS_FILE" && rm "$LINKS_FILE.bak"
echo "$APP" >> "$LINKS_FILE"
sort "$LINKS_FILE" -u -o "$LINKS_FILE"
```

Anade la aplicacion al fichero LINKS, eliminando duplicados y ordenando.

### 6. Configuracion de Docker link

```bash
dokku docker-options:add <app> build,deploy,run "--link dokku.postgres.<service>:dokku-postgres-<service>"
```

Anade la opcion `--link` a las fases build, deploy y run de la aplicacion, conectando el contenedor del servicio con un alias DNS.

### 7. Configuracion de la variable de entorno

```bash
dokku config:set <app> <ALIAS>_URL=postgres://postgres:<password>@dokku-postgres-<service>:5432/<database_name>[?<querystring>]
```

O con `--no-restart`:

```bash
dokku config:set --no-restart <app> <ALIAS>_URL=postgres://postgres:<password>@dokku-postgres-<service>:5432/<database_name>[?<querystring>]
```

Establece la variable de entorno con la URL de conexion completa. Si se especifico `--querystring`, se anade al final de la URL.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Argumento `$1` | Nombre del servicio PostgreSQL |
| `APP` | Argumento `$2` | Nombre de la aplicacion Dokku |
| `SERVICE_URL` | `service_url` | URL de conexion: `postgres://postgres:<password>@<hostname>:5432/<db>` |
| `SERVICE_NAME` | `get_service_name` | `dokku.postgres.<service>` |
| `SERVICE_ROOT` | Calculada | `$PLUGIN_DATA_ROOT/$SERVICE` |
| `SERVICE_DNS_HOSTNAME` | `service_dns_hostname` | Hostname DNS del servicio (`.` y `_` reemplazados por `-`) |
| `EXISTING_CONFIG` | `config_all "$APP"` | Configuracion actual completa de la aplicacion |
| `LINK` | Calculada | Variable existente que contiene la URL del servicio (si ya esta enlazado) |
| `LINKS_FILE` | Calculada | `$SERVICE_ROOT/LINKS` |
| `ALIAS` | Calculada | Alias para la variable de entorno: `DATABASE`, alias personalizado, o `DOKKU_POSTGRES_<COLOR>` |
| `SERVICE_ALIAS` | Flag `--alias` | Alias personalizado proporcionado por el usuario |
| `SERVICE_QUERYSTRING` | Flag `--querystring` | Querystring a anadir a la URL |
| `SERVICE_RESTART_APPS` | Flag `--no-restart` | `"false"` si se paso `--no-restart` |
| `DOKKU_GLOBAL_FLAGS` | Entorno Dokku | Flags globales de Dokku (puede contener `--no-restart`) |
| `PLUGIN_DEFAULT_ALIAS` | Fichero `config` | `"DATABASE"` |
| `PLUGIN_ALT_ALIAS` | Fichero `config` | `"DOKKU_POSTGRES"` |
| `PLUGIN_SCHEME` | Fichero `config` / app config | `"postgres"` (puede sobrescribirse por `POSTGRES_DATABASE_SCHEME` de la app) |
| `PLUGIN_DATA_ROOT` | Fichero `config` | `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_COMMAND_PREFIX` | Fichero `config` | `"postgres"` |
| `PLUGIN_DATASTORE_PORTS` | Fichero `config` | `(5432)` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_app_name` | Verifica que la aplicacion Dokku existe |
| `verify_service_name` | Verifica que el servicio existe y que el usuario tiene acceso |
| `service_parse_args` | Parsea los flags de linea de comandos |
| `service_link` | Funcion principal que gestiona todo el proceso de enlace |
| `update_plugin_scheme_for_app` | Comprueba si la aplicacion tiene configurada `POSTGRES_DATABASE_SCHEME` y actualiza `PLUGIN_SCHEME` en consecuencia |
| `service_url` | Construye la URL de conexion completa del servicio |
| `get_service_name` | Devuelve `dokku.postgres.<service>` |
| `service_dns_hostname` | Genera el hostname DNS reemplazando `.` y `_` por `-` |
| `service_alternative_alias` | Busca un alias alternativo disponible entre los colores predefinidos |
| `add_to_links_file` | Anade la aplicacion al fichero LINKS del servicio |
| `config_all` | Obtiene toda la configuracion de la aplicacion (funcion de Dokku) |
| `config_set` | Establece una variable de configuracion en la aplicacion (funcion de Dokku) |
| `service_password` | Lee la contrasena del servicio |
| `get_database_name` | Lee el nombre de la base de datos |

## Herramientas y dependencias externas

| Herramienta | Uso |
|-------------|-----|
| `docker` | Indirectamente via `dokku docker-options:add` para configurar el `--link` del contenedor |
| `dokku` | `docker-options:add` para anadir el link Docker; `config:set` para establecer la variable de entorno |

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$SERVICE_ROOT/LINKS` | Lectura/Escritura | Se anade el nombre de la aplicacion al fichero de enlaces |
| `$SERVICE_ROOT/PASSWORD` | Lectura | Contrasena del servicio (para construir la URL) |
| `$SERVICE_ROOT/DATABASE_NAME` | Lectura | Nombre de la base de datos (para construir la URL) |

Ademas, `dokku docker-options:add` modifica los ficheros de opciones Docker de la aplicacion, y `config_set` modifica la configuracion de la aplicacion.

## Triggers emitidos

| Trigger | Momento | Argumentos |
|---------|---------|------------|
| `service-action pre-link` | Antes de registrar el enlace | `postgres`, `<service>`, `<app>` |
| `service-action post-link` | Despues de registrar el enlace y las opciones Docker, antes de `config_set` | `postgres`, `<service>`, `<app>` |
| `service-action post-link-complete` | Despues de establecer la variable de configuracion | `postgres`, `<service>`, `<app>` |
