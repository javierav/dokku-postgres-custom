# postgres:import

## Uso

```
dokku postgres:import <service> < backup.dump
```

## Descripcion

Importa un volcado de base de datos PostgreSQL en el servicio indicado. Los datos se leen desde stdin, lo que permite encadenar el comando con ficheros o con la salida de `postgres:export`. La importacion utiliza `pg_restore` con las opciones de limpieza (`-c`) y restauracion sin propietario (`-O`), lo que primero elimina los objetos existentes y luego recrea la base de datos a partir del volcado.

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `service` | string | Si | Nombre del servicio PostgreSQL donde importar los datos |

No acepta flags adicionales. Los datos deben proporcionarse a traves de stdin (redireccion con `<` o pipe `|`).

## Comandos ejecutados en el servidor

### 1. Verificacion del servicio

Se invoca `verify_service_name "$SERVICE"` para comprobar que el servicio existe y que el usuario tiene permisos.

### 2. Verificacion de datos en stdin

```bash
[[ -t 0 ]]
```

Comprueba si stdin esta conectado a un terminal (es decir, no se han proporcionado datos). Si es asi, el comando falla con el error "No data provided on stdin."

### 3. Restauracion de la base de datos

```bash
docker container exec -i "dokku.postgres.<service>" env PGPASSWORD="<password>" pg_restore -h localhost -cO --if-exists -d "<database_name>" -U postgres -w
```

- `-i`: mantiene stdin abierto para recibir los datos del volcado.
- `env PGPASSWORD="<password>"`: establece la contrasena para autenticacion no interactiva.
- `pg_restore`: herramienta de PostgreSQL para restaurar volcados en formato custom.
- `-h localhost`: conexion al servidor local.
- `-c`: limpia (elimina) los objetos de la base de datos antes de recrearlos.
- `-O`: no restaura la informacion de propietario de los objetos.
- `--if-exists`: usa `IF EXISTS` al eliminar objetos, evitando errores si un objeto no existe.
- `-d "<database_name>"`: base de datos destino de la restauracion.
- `-U postgres`: se conecta como usuario `postgres`.
- `-w`: no solicita contrasena interactivamente.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Argumento `$1` | Nombre del servicio PostgreSQL |
| `SERVICE_ROOT` | Calculada | `$PLUGIN_DATA_ROOT/$SERVICE` |
| `SERVICE_HOST_ROOT` | Calculada | `$PLUGIN_DATA_HOST_ROOT/$SERVICE` |
| `SERVICE_NAME` | `get_service_name` | `dokku.postgres.<service>` |
| `DATABASE_NAME` | `get_database_name` | Nombre de la base de datos, leido desde `$SERVICE_ROOT/DATABASE_NAME` |
| `PASSWORD` | `service_password` | Contrasena del servicio, leida desde `$SERVICE_ROOT/PASSWORD` |
| `PLUGIN_DATA_ROOT` | Fichero `config` | `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_DATA_HOST_ROOT` | Fichero `config` | `$DOKKU_LIB_HOST_ROOT/services/postgres` |
| `PLUGIN_COMMAND_PREFIX` | Fichero `config` | `"postgres"` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name` | Verifica que el servicio existe y que el usuario tiene acceso |
| `service_import` | Funcion principal que valida la existencia de datos en stdin y ejecuta `pg_restore` dentro del contenedor |
| `get_service_name` | Devuelve `dokku.postgres.<service>` |
| `get_database_name` | Lee el nombre de la base de datos desde `$SERVICE_ROOT/DATABASE_NAME` |
| `service_password` | Lee la contrasena desde `$SERVICE_ROOT/PASSWORD` |

## Herramientas y dependencias externas

| Herramienta | Uso |
|-------------|-----|
| `docker` | `container exec` para ejecutar `pg_restore` dentro del contenedor del servicio |
| `pg_restore` | Herramienta de PostgreSQL para restaurar volcados en formato custom (ejecutada dentro del contenedor) |

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$PLUGIN_DATA_ROOT/$SERVICE/DATABASE_NAME` | Lectura | Nombre de la base de datos destino |
| `$PLUGIN_DATA_ROOT/$SERVICE/PASSWORD` | Lectura | Contrasena para la autenticacion con PostgreSQL |
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Verificacion de existencia del directorio del servicio |

Los datos se reciben a traves de stdin y se restauran directamente en la base de datos PostgreSQL dentro del contenedor. No se escriben ficheros en el sistema de ficheros del host.

## Triggers emitidos

Este comando no emite ningun trigger de `plugn`.
