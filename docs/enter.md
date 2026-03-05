# postgres:enter

## Uso

```
dokku postgres:enter <service> [<comando>...]
```

## Descripcion

Abre una sesion shell interactiva dentro del contenedor Docker del servicio PostgreSQL indicado. Por defecto ejecuta `/bin/bash`, pero acepta un comando personalizado como argumentos adicionales. El contenedor debe existir y estar en estado "Running" para que el comando funcione.

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `service` | string | Si | Nombre del servicio PostgreSQL al que acceder |
| `comando` | string(s) | No | Comando a ejecutar dentro del contenedor. Por defecto: `/bin/bash` |

## Comandos ejecutados en el servidor

### 1. Verificacion del servicio

Se invoca `verify_service_name "$SERVICE"` para comprobar que el servicio existe y que el usuario tiene permisos.

### 2. Verificacion del contenedor

```bash
docker container inspect "<container_id>"
```

Verifica que el contenedor Docker existe. Si no existe, el comando falla con el error "Service container does not exist".

### 3. Verificacion del estado

Se invoca `is_container_status "$ID" "Running"` que ejecuta internamente:

```bash
docker container inspect -f "{{.State.Running}}" "<container_id>"
```

Si el contenedor no esta en ejecucion, falla con "Service container is not running".

### 4. Ejecucion del comando

```bash
docker container exec [-i -t] <container_id> [<comando>|/bin/bash]
```

- `-i -t`: se anaden si `has_tty` retorna verdadero (hay un terminal interactivo disponible).
- Si no se proporciona ningun comando, se ejecuta `/bin/bash`.
- Si se proporcionan argumentos adicionales, se ejecutan como comando dentro del contenedor.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Argumento `$1` | Nombre del servicio PostgreSQL |
| `SERVICE_ROOT` | Calculada | `$PLUGIN_DATA_ROOT/$SERVICE` |
| `ID` | `cat "$SERVICE_ROOT/ID"` | ID del contenedor Docker del servicio |
| `DOKKU_RUN_OPTS` | Calculada | `-i -t` si hay TTY disponible, vacio en caso contrario |
| `EXEC_CMD` | Vacia | Variable vacia definida internamente (sin uso efectivo) |
| `PLUGIN_DATA_ROOT` | Fichero `config` | `$DOKKU_LIB_ROOT/services/postgres` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name` | Verifica que el directorio del servicio existe y que el usuario tiene acceso via `auth_service_filter` |
| `service_enter` | Funcion principal que inspecciona el contenedor, verifica su estado y ejecuta `docker container exec` |
| `is_container_status` | Comprueba si el contenedor tiene un estado determinado inspeccionando `{{.State.<status>}}` |
| `has_tty` | Comprueba si el terminal actual tiene un TTY asignado |

## Herramientas y dependencias externas

| Herramienta | Uso |
|-------------|-----|
| `docker` | `container inspect` para verificar existencia y estado; `container exec` para ejecutar el comando dentro del contenedor |

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$PLUGIN_DATA_ROOT/$SERVICE/ID` | Lectura | Contiene el ID del contenedor Docker |
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Se verifica la existencia del directorio del servicio |

## Triggers emitidos

Este comando no emite ningun trigger de `plugn`.
