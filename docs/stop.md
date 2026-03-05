# postgres:stop

## Uso

```
dokku postgres:stop <servicio>
```

## Descripcion

Detiene un servicio de Postgres en ejecucion y elimina el contenedor Docker asociado. A diferencia de `postgres:pause` (que solo detiene el contenedor sin eliminarlo), este comando elimina completamente el contenedor tras detenerlo. Tambien deshabilita la politica de reinicio automatico del contenedor antes de eliminarlo. El contenedor ambassador de puertos tambien se detiene si existe.

## Flags y argumentos

| Argumento/Flag | Obligatorio | Descripcion |
|---|---|---|
| `servicio` | Si | Nombre del servicio de Postgres a detener |

## Comandos ejecutados en el servidor

Los comandos se ejecutan en el siguiente orden:

### Fase 1: Pausa del contenedor (via service_pause)

#### 1.1 Busqueda del contenedor
```bash
docker container ps -aq --no-trunc --filter "name=^/dokku.postgres.<servicio>$"
```
- **Proposito:** Localiza el contenedor del servicio. Si no existe, muestra "Service is already paused" y continua.

#### 1.2 Detencion del contenedor principal
```bash
docker container stop "dokku.postgres.<servicio>"
```
- **Proposito:** Envia SIGTERM al proceso principal (PostgreSQL) para un apagado limpio.

#### 1.3 Verificacion e intencion de parar ambassador
```bash
docker container inspect "$ID"
docker container stop "dokku.postgres.<servicio>.ambassador"
```
- **Proposito:** Inspecciona el contenedor y detiene el ambassador si existe. El comando stop del ambassador se ejecuta con `|| true`.

### Fase 2: Eliminacion del contenedor (service_container_rm)

#### 2.1 Busqueda del contenedor tras la pausa
```bash
docker container ps -aq --no-trunc --filter "name=^/dokku.postgres.<servicio>$"
```
- **Proposito:** Obtiene el ID del contenedor detenido. Si esta vacio, retorna sin hacer nada mas.

#### 2.2 Desactivacion del reinicio automatico
```bash
docker container update --restart=no "dokku.postgres.<servicio>"
```
- **Proposito:** Cambia la politica de reinicio del contenedor a `no` para evitar que Docker lo reinicie automaticamente antes de eliminarlo. La salida se redirige a `/dev/null`.

#### 2.3 Eliminacion del contenedor
```bash
docker container rm "dokku.postgres.<servicio>"
```
- **Proposito:** Elimina definitivamente el contenedor Docker. Si falla, el comando termina con un error fatal "Unable to remove container for service $SERVICE". La salida se redirige a `/dev/null`.

## Variables utilizadas

| Variable | Origen | Contenido |
|---|---|---|
| `SERVICE` | Primer argumento (`$1`) | Nombre del servicio de Postgres |
| `SERVICE_NAME` | Resultado de `get_service_name($SERVICE)` | Nombre del contenedor Docker: `dokku.postgres.<servicio>` |
| `SERVICE_ROOT` | Calculada: `$PLUGIN_DATA_ROOT/$SERVICE` | Ruta al directorio de datos del servicio |
| `ID` | Resultado de `docker container ps` | ID completo del contenedor. Se obtiene dos veces: una en `service_pause` y otra en `service_container_rm` |
| `PLUGIN_DATA_ROOT` | Archivo `config` | Ruta base: `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_COMMAND_PREFIX` | Archivo `config` | Valor: `"postgres"` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

### `verify_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Verifica que el servicio existe y el usuario tiene permisos de acceso.

### `service_container_rm(SERVICE)`
- **Ubicacion:** `functions`
- **Descripcion:** Funcion principal invocada por el subcomando. Primero llama a `service_pause` para detener el contenedor, luego busca el contenedor detenido, deshabilita su reinicio automatico, y finalmente lo elimina con `docker container rm`.

### `service_pause(SERVICE)`
- **Ubicacion:** `functions`
- **Descripcion:** Detiene el contenedor principal y el ambassador. Invocada internamente por `service_container_rm`.

### `get_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Genera el nombre del contenedor: `dokku.${PLUGIN_COMMAND_PREFIX}.${SERVICE}`.

## Herramientas y dependencias externas

- **docker:** Usado para listar contenedores (`ps`), detenerlos (`stop`), inspeccionarlos (`inspect`), actualizar la politica de reinicio (`update`), y eliminarlos (`rm`).
- **bash:** Interprete de comandos.
- **plugn:** Sistema de triggers de Dokku (via `verify_service_name`).

## Archivos del sistema de ficheros afectados

| Archivo/Directorio | Operacion | Descripcion |
|---|---|---|
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Verificacion de existencia del servicio. El directorio NO se elimina, solo el contenedor Docker |

**Nota importante:** Este comando no elimina los datos persistentes del servicio (directorio `$PLUGIN_DATA_ROOT/$SERVICE/data`). Solo elimina el contenedor Docker. Los datos se conservan y el servicio puede ser reiniciado con `postgres:start`.

## Triggers emitidos

| Trigger | Condicion | Parametros |
|---|---|---|
| `user-auth-service` | Via `verify_service_name` si hay plugin de autorizacion | `$SSH_USER`, `$SSH_NAME`, `$PLUGIN_COMMAND_PREFIX`, `$SERVICE` |
