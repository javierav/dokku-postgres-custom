# postgres:pause

## Uso

```
dokku postgres:pause <servicio>
```

## Descripcion

Pausa (detiene) el contenedor Docker en ejecucion de un servicio de Postgres. Tambien detiene el contenedor ambassador asociado si existe (utilizado para la exposicion de puertos). El contenedor no se elimina, por lo que puede ser reiniciado posteriormente con `postgres:start`.

## Flags y argumentos

| Argumento/Flag | Obligatorio | Descripcion |
|---|---|---|
| `servicio` | Si | Nombre del servicio de Postgres a pausar |

## Comandos ejecutados en el servidor

Los comandos se ejecutan en el siguiente orden:

### 1. Busqueda del contenedor
```bash
docker container ps -aq --no-trunc --filter "name=^/dokku.postgres.<servicio>$"
```
- **Proposito:** Busca el contenedor del servicio por su nombre. El flag `-a` incluye contenedores detenidos, `-q` devuelve solo el ID, `--no-trunc` devuelve el ID completo.
- Si no se encuentra ningun contenedor (`$ID` vacio), muestra "Service is already paused" y retorna sin error.

### 2. Detencion del contenedor principal
```bash
docker container stop "dokku.postgres.<servicio>"
```
- **Proposito:** Detiene el contenedor principal del servicio de Postgres enviando una senal SIGTERM seguida de SIGKILL tras el timeout.
- La salida se redirige a `/dev/null`.

### 3. Verificacion de existencia del contenedor (para ambassador)
```bash
docker container inspect "$ID"
```
- **Proposito:** Verifica que el contenedor existe antes de intentar detener el ambassador.

### 4. Detencion del contenedor ambassador
```bash
docker container stop "dokku.postgres.<servicio>.ambassador"
```
- **Proposito:** Detiene el contenedor ambassador que gestiona la exposicion de puertos del servicio. Este comando se ejecuta con `|| true` para que no falle si el contenedor ambassador no existe.
- La salida de stderr se redirige a `/dev/null`.

## Variables utilizadas

| Variable | Origen | Contenido |
|---|---|---|
| `SERVICE` | Primer argumento del comando (`$1`) | Nombre del servicio de Postgres |
| `SERVICE_ROOT` | Calculada: `$PLUGIN_DATA_ROOT/$SERVICE` | Ruta al directorio de datos del servicio |
| `SERVICE_NAME` | Resultado de `get_service_name($SERVICE)` | Nombre del contenedor Docker: `dokku.postgres.<servicio>` |
| `ID` | Resultado del comando `docker container ps` | ID completo del contenedor Docker del servicio. Puede estar vacio si no existe contenedor |
| `PLUGIN_DATA_ROOT` | Archivo `config` | Ruta base: `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_COMMAND_PREFIX` | Archivo `config` | Valor: `"postgres"` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

### `verify_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Verifica que el servicio existe comprobando el directorio `$PLUGIN_DATA_ROOT/$SERVICE` y aplica el filtro de autorizacion de usuario.

### `service_pause(SERVICE)`
- **Ubicacion:** `functions`
- **Descripcion:** Funcion principal. Busca el contenedor por nombre, lo detiene con `docker container stop`, y tambien detiene el contenedor ambassador si existe.

### `get_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Genera el nombre del contenedor Docker concatenando `dokku.${PLUGIN_COMMAND_PREFIX}.${SERVICE}`. Ejemplo: `dokku.postgres.mi-servicio`.

### `auth_service_filter(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Filtra servicios segun permisos de usuario (invocada via `verify_service_name`).

## Herramientas y dependencias externas

- **docker:** Se utiliza para listar contenedores (`ps`), detenerlos (`stop`) e inspeccionarlos (`inspect`).
- **bash:** Interprete de comandos.
- **plugn:** Sistema de triggers de Dokku (usado indirectamente por `verify_service_name`).

## Archivos del sistema de ficheros afectados

| Archivo/Directorio | Operacion | Descripcion |
|---|---|---|
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Se verifica la existencia del directorio del servicio |

**Nota:** Este comando no modifica ningun archivo en disco. Solo interactua con contenedores Docker.

## Triggers emitidos

| Trigger | Condicion | Parametros |
|---|---|---|
| `user-auth-service` | Solo si existe un plugin de autorizacion (via `verify_service_name`) | `$SSH_USER`, `$SSH_NAME`, `$PLUGIN_COMMAND_PREFIX`, `$SERVICE` |
