# postgres:export

## Uso

```
dokku postgres:export <service> > backup.dump
```

## Descripcion

Exporta una copia de seguridad de la base de datos PostgreSQL del servicio indicado. La exportacion se realiza mediante `pg_dump` en formato custom (`-Fc`) ejecutado dentro del contenedor Docker del servicio. La salida se envia a stdout en formato binario, lo que permite redirigirla a un fichero o encadenarla con otros comandos. Si la conexion es via SSH, se ajustan las opciones del terminal para manejar correctamente la salida binaria.

El fichero resultante contiene datos binarios de PostgreSQL. Para convertirlo a texto plano se puede usar:

```shell
pg_restore data.dump -f plain.sql
```

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `service` | string | Si | Nombre del servicio PostgreSQL a exportar |

No acepta flags adicionales. La salida debe redirigirse a un fichero mediante `>`.

## Comandos ejecutados en el servidor

### 1. Verificacion del servicio

Se invoca `verify_service_name "$SERVICE"` para comprobar que el servicio existe y que el usuario tiene permisos.

### 2. Ajuste de terminal SSH (condicional)

Si se detecta una conexion SSH (variable `$SSH_TTY` no vacia):

```bash
stty -opost
```

Desactiva el post-procesamiento de salida del terminal para evitar la corrupcion de datos binarios.

### 3. Exportacion de la base de datos

```bash
docker container exec "dokku.postgres.<service>" env PGPASSWORD="<password>" pg_dump -Fc --no-acl --no-owner -h localhost -U postgres -w "<database_name>"
```

- `env PGPASSWORD="<password>"`: establece la contrasena de PostgreSQL como variable de entorno para autenticacion no interactiva.
- `pg_dump -Fc`: genera un volcado en formato custom de PostgreSQL (comprimido y portable).
- `--no-acl`: omite los permisos (GRANT/REVOKE) en la exportacion.
- `--no-owner`: omite la informacion de propietario de los objetos.
- `-h localhost`: conexion al servidor local.
- `-U postgres`: se conecta como usuario `postgres`.
- `-w`: no solicita contrasena interactivamente (usa `PGPASSWORD`).
- `"<database_name>"`: nombre de la base de datos a exportar.

### 4. Restauracion de terminal SSH (condicional)

Si se detecta una conexion SSH:

```bash
stty opost
```

Reactiva el post-procesamiento de salida del terminal.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Argumento `$1` | Nombre del servicio PostgreSQL |
| `SERVICE_ROOT` | Calculada | `$PLUGIN_DATA_ROOT/$SERVICE` |
| `SERVICE_NAME` | `get_service_name` | `dokku.postgres.<service>` |
| `DATABASE_NAME` | `get_database_name` | Nombre de la base de datos, leido desde `$SERVICE_ROOT/DATABASE_NAME` |
| `PASSWORD` | `service_password` | Contrasena del servicio, leida desde `$SERVICE_ROOT/PASSWORD` |
| `SSH_TTY` | Entorno del sistema | Ruta al TTY de la sesion SSH (vacio si no es conexion SSH) |
| `PLUGIN_DATA_ROOT` | Fichero `config` | `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_COMMAND_PREFIX` | Fichero `config` | `"postgres"` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name` | Verifica que el servicio existe y que el usuario tiene acceso |
| `service_export` | Funcion principal que ejecuta `pg_dump` dentro del contenedor y gestiona la configuracion del terminal |
| `get_service_name` | Devuelve `dokku.postgres.<service>` |
| `get_database_name` | Lee el nombre de la base de datos desde `$SERVICE_ROOT/DATABASE_NAME` |
| `service_password` | Lee la contrasena desde `$SERVICE_ROOT/PASSWORD` |

## Herramientas y dependencias externas

| Herramienta | Uso |
|-------------|-----|
| `docker` | `container exec` para ejecutar `pg_dump` dentro del contenedor del servicio |
| `pg_dump` | Herramienta de PostgreSQL para exportar bases de datos (ejecutada dentro del contenedor) |
| `stty` | Ajuste de opciones del terminal para conexiones SSH |

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$PLUGIN_DATA_ROOT/$SERVICE/DATABASE_NAME` | Lectura | Nombre de la base de datos a exportar |
| `$PLUGIN_DATA_ROOT/$SERVICE/PASSWORD` | Lectura | Contrasena para la autenticacion con PostgreSQL |
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Verificacion de existencia del directorio del servicio |

La salida (dump) se envia a stdout, no se escribe en ningun fichero del servidor directamente.

## Triggers emitidos

Este comando no emite ningun trigger de `plugn`.
