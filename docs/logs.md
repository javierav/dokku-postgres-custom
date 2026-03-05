# postgres:logs

## Uso

```
dokku postgres:logs <servicio> [-t|--tail [<cantidad>]]
```

## Descripcion

Muestra los logs mas recientes del contenedor Docker que ejecuta el servicio de Postgres indicado. Por defecto, imprime todos los logs y termina. Si se pasa el flag `-t` o `--tail`, los logs se siguen en tiempo real (modo follow). Opcionalmente se puede especificar un numero inicial de lineas a mostrar.

## Flags y argumentos

| Argumento/Flag | Obligatorio | Descripcion |
|---|---|---|
| `servicio` | Si | Nombre del servicio de Postgres del cual se quieren ver los logs |
| `-t` o `--tail` | No | Activa el modo follow (seguir los logs en tiempo real) |
| `<cantidad>` | No | Numero de lineas iniciales a mostrar. Por defecto: `all` (todas las lineas) |

## Comandos ejecutados en el servidor

Los comandos se ejecutan en el siguiente orden:

### 1. Inspeccion del contenedor
```bash
docker container inspect "$ID"
```
- **Proposito:** Verifica que el contenedor del servicio existe. Si no existe, el comando falla con el mensaje "Service container does not exist".
- `$ID` es el ID del contenedor leido del archivo `$SERVICE_ROOT/ID`.

### 2. Verificacion de estado del contenedor
```bash
docker container inspect -f "{{.State.Running}}" "$ID"
```
- **Proposito:** Comprueba si el contenedor esta en estado "Running". Si no lo esta, muestra una advertencia (no un error fatal): "Service logs may not be output as service is not running". El comando continua igualmente.

### 3. Obtencion de los logs
```bash
docker container logs --tail <cantidad> [--follow] "$ID"
```
- **Proposito:** Obtiene los logs del contenedor Docker.
- El argumento `--tail` siempre esta presente con el valor de `TAIL_COUNT` (por defecto `all`).
- El argumento `--follow` se anade solo si se paso el flag `-t` o `--tail`.
- La salida de stderr se redirige a stdout con `2>&1`.

## Variables utilizadas

| Variable | Origen | Contenido |
|---|---|---|
| `SERVICE` | Primer argumento del comando (`$1`) | Nombre del servicio de Postgres |
| `TAIL_FLAG` | Segundo argumento del comando (`$2`) | Flag opcional: `-t` o `--tail` |
| `TAIL_NUM_OPTIONAL` | Tercer argumento del comando (`$3`) | Numero de lineas a mostrar. Por defecto: `all` |
| `TAIL_COUNT` | Parametro `$3` de `service_logs` | Numero de lineas a mostrar en el log |
| `SERVICE_ROOT` | Calculada: `$PLUGIN_DATA_ROOT/$SERVICE` | Ruta al directorio de datos del servicio. Ejemplo: `/var/lib/dokku/services/postgres/mi-servicio` |
| `ID` | Leido de `$SERVICE_ROOT/ID` | ID completo del contenedor Docker del servicio |
| `DOKKU_LOGS_ARGS` | Construida internamente | Cadena con los argumentos para `docker container logs`. Ejemplo: `--tail all --follow` |
| `PLUGIN_DATA_ROOT` | Archivo `config` | Ruta base de datos de servicios: `$DOKKU_LIB_ROOT/services/postgres` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker. Normalmente `docker` |
| `RE_INTEGER` | Definida localmente | Expresion regular `^[0-9]+$` (definida pero no utilizada activamente en el flujo principal) |

## Funciones internas invocadas

### `verify_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Verifica que el servicio existe comprobando que el directorio `$PLUGIN_DATA_ROOT/$SERVICE` existe. Ademas, pasa el nombre del servicio por `auth_service_filter` para verificar que el usuario actual tiene permisos de acceso.

### `service_logs(SERVICE, TAIL_FLAG, TAIL_COUNT)`
- **Ubicacion:** `functions`
- **Descripcion:** Lee el ID del contenedor, construye los argumentos de logs, verifica el estado del contenedor y ejecuta `docker container logs`.

### `is_container_status(CID, STATUS)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Ejecuta `docker container inspect -f "{{.State.$STATUS}}" $CID` y devuelve 0 si el resultado es `"true"`, 1 en caso contrario.

### `auth_service_filter(SERVICES...)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Filtra servicios segun permisos de usuario. Invocada indirectamente a traves de `verify_service_name`.

## Herramientas y dependencias externas

- **docker:** Se utiliza para inspeccionar el contenedor y obtener sus logs.
- **bash:** Interprete de comandos.
- **cat:** Lectura del archivo ID.
- **plugn:** Sistema de triggers de Dokku (usado indirectamente por `verify_service_name` via `auth_service_filter`).

## Archivos del sistema de ficheros afectados

| Archivo/Directorio | Operacion | Descripcion |
|---|---|---|
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Se verifica la existencia del directorio del servicio |
| `$PLUGIN_DATA_ROOT/$SERVICE/ID` | Lectura | Contiene el ID completo del contenedor Docker del servicio |

## Triggers emitidos

| Trigger | Condicion | Parametros |
|---|---|---|
| `user-auth-service` | Solo si existe un plugin de autorizacion (via `verify_service_name` -> `auth_service_filter`) | `$SSH_USER`, `$SSH_NAME`, `$PLUGIN_COMMAND_PREFIX`, `$SERVICE` |
