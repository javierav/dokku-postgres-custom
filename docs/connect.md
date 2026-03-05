# postgres:connect

## Uso

```
dokku postgres:connect <service>
```

## Descripcion

Abre una sesion interactiva de `psql` contra la base de datos PostgreSQL del servicio indicado. El comando se ejecuta dentro del contenedor Docker del servicio mediante `docker container exec`, estableciendo las variables de entorno de locale a `C.UTF-8` para garantizar compatibilidad de caracteres. Si el terminal actual posee un TTY, se activa el modo interactivo con la flag `-t`.

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `service` | string | Si | Nombre del servicio PostgreSQL al que conectarse |

No acepta flags adicionales.

## Comandos ejecutados en el servidor

### 1. Verificacion del servicio

Se invoca `verify_service_name "$SERVICE"` para comprobar que el servicio existe y que el usuario tiene permisos sobre el.

### 2. Ejecucion de psql dentro del contenedor

```bash
docker container exec --env=LANG=C.UTF-8 --env=LC_ALL=C.UTF-8 -i [-t] "dokku.postgres.<service>" psql -v ON_ERROR_STOP=1 -h localhost -U postgres "<database_name>"
```

- `--env=LANG=C.UTF-8 --env=LC_ALL=C.UTF-8`: establece la configuracion regional dentro del contenedor para evitar problemas de codificacion.
- `-i`: mantiene stdin abierto para la sesion interactiva.
- `-t`: (opcional) asigna un pseudo-TTY. Solo se anade si `has_tty` retorna verdadero.
- `psql -v ON_ERROR_STOP=1`: ejecuta el cliente psql configurado para detenerse ante errores.
- `-h localhost -U postgres`: conexion local como usuario `postgres`.
- `"<database_name>"`: nombre de la base de datos obtenido desde el fichero `DATABASE_NAME`.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Argumento `$1` del comando | Nombre del servicio PostgreSQL |
| `SERVICE_NAME` | `get_service_name "$SERVICE"` | Nombre del contenedor Docker: `dokku.postgres.<service>` |
| `DATABASE_NAME` | `get_database_name "$SERVICE"` | Nombre de la base de datos, leido desde `$SERVICE_ROOT/DATABASE_NAME`. Si no existe el fichero, se usa el nombre del servicio |
| `SERVICE_TTY_OPTS` | Resultado de `has_tty` | Contiene `-t` si hay TTY disponible, vacio en caso contrario |
| `PLUGIN_DATA_ROOT` | Fichero `config` | `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_COMMAND_PREFIX` | Fichero `config` | `"postgres"` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name` | Verifica que el directorio del servicio existe en `$PLUGIN_DATA_ROOT/$SERVICE` y que el usuario tiene acceso al servicio a traves de `auth_service_filter` |
| `service_connect` | Funcion principal que construye y ejecuta el comando `docker container exec` con psql |
| `get_service_name` | Devuelve el nombre del contenedor Docker con formato `dokku.postgres.<service>` |
| `get_database_name` | Lee el nombre de la base de datos desde `$SERVICE_ROOT/DATABASE_NAME`. Si el fichero no existe, escribe el nombre del servicio en el y lo devuelve |
| `has_tty` | Comprueba si el terminal actual tiene un TTY asignado |

## Herramientas y dependencias externas

| Herramienta | Uso |
|-------------|-----|
| `docker` | Ejecuta `container exec` para abrir una sesion psql dentro del contenedor del servicio |
| `psql` | Cliente de linea de comandos de PostgreSQL (ejecutado dentro del contenedor) |

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$PLUGIN_DATA_ROOT/$SERVICE/DATABASE_NAME` | Lectura | Contiene el nombre de la base de datos a la que conectarse |
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Se verifica la existencia del directorio del servicio |

## Triggers emitidos

Este comando no emite ningun trigger de `plugn`.
