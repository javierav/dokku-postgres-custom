# postgres:unexpose

## Uso

```
dokku postgres:unexpose <servicio>
```

## Descripcion

Elimina la exposicion de puertos de un servicio de Postgres que fue previamente expuesto con `postgres:expose`. Elimina el archivo PORT del servicio y reconcilia el estado del contenedor ambassador, deteniendo y eliminando el contenedor ambassador que gestionaba el mapeo de puertos desde la interfaz publica (0.0.0.0). Tras ejecutar este comando, el servicio solo sera accesible desde los contenedores vinculados mediante la red interna de Docker.

## Flags y argumentos

| Argumento/Flag | Obligatorio | Descripcion |
|---|---|---|
| `servicio` | Si | Nombre del servicio de Postgres al que quitar la exposicion de puertos |

## Comandos ejecutados en el servidor

Los comandos se ejecutan en el siguiente orden:

### 1. Eliminacion del archivo PORT
```bash
rm -rf "$SERVICE_ROOT/PORT"
```
- **Proposito:** Elimina el archivo que contiene los puertos mapeados del servicio. Este archivo es el indicador de que un servicio esta expuesto.
- `$SERVICE_ROOT` es `$PLUGIN_DATA_ROOT/$SERVICE`, tipicamente `/var/lib/dokku/services/postgres/<servicio>`.

### 2. Reconciliacion de estado del ambassador (via service_port_reconcile_status)

Como el archivo PORT ya no existe, `service_port_reconcile_status` ejecuta los siguientes comandos si encuentra un contenedor ambassador:

#### 2.1 Verificacion de existencia del ambassador
```bash
docker container inspect "dokku.postgres.<servicio>.ambassador"
```
- **Proposito:** Comprueba si existe un contenedor ambassador para este servicio.

#### 2.2 Detencion del ambassador
```bash
docker container stop "dokku.postgres.<servicio>.ambassador"
```
- **Proposito:** Detiene el contenedor ambassador. Se ejecuta con `|| true` para que no falle si ya esta detenido. La salida se redirige a `/dev/null`.

#### 2.3 Eliminacion del ambassador
```bash
docker container rm "dokku.postgres.<servicio>.ambassador"
```
- **Proposito:** Elimina el contenedor ambassador. La salida se suprime con `suppress_output`.

## Variables utilizadas

| Variable | Origen | Contenido |
|---|---|---|
| `SERVICE` | Primer argumento (`$1`) | Nombre del servicio de Postgres |
| `SERVICE_ROOT` | Calculada: `$PLUGIN_DATA_ROOT/$SERVICE` | Ruta al directorio del servicio. Ejemplo: `/var/lib/dokku/services/postgres/mi-servicio` |
| `PORT_FILE` | Calculada: `$SERVICE_ROOT/PORT` | Ruta al archivo que contiene los puertos expuestos |
| `SERVICE_NAME` | Resultado de `get_service_name($SERVICE)` | Nombre del contenedor Docker: `dokku.postgres.<servicio>` |
| `EXPOSED_NAME` | Calculada: `$SERVICE_NAME.ambassador` | Nombre del contenedor ambassador: `dokku.postgres.<servicio>.ambassador` |
| `PLUGIN_DATA_ROOT` | Archivo `config` | Ruta base: `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_COMMAND_PREFIX` | Archivo `config` | Valor: `"postgres"` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

### `verify_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Verifica que el servicio existe y el usuario tiene permisos de acceso.

### `service_port_unexpose(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Funcion principal. Elimina el archivo PORT y llama a `service_port_reconcile_status` para limpiar el ambassador. Al finalizar muestra "Service $SERVICE unexposed".

### `service_port_reconcile_status(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Comprueba el estado del archivo PORT y del contenedor ambassador. Si PORT no existe (como en este caso), detecta y elimina el contenedor ambassador si existe. Si PORT existe, se asegura de que el ambassador este corriendo.

### `get_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Genera el nombre del contenedor: `dokku.postgres.<servicio>`.

### `suppress_output(COMMAND...)`
- **Ubicacion:** Core de Dokku
- **Descripcion:** Ejecuta un comando suprimiendo toda su salida (stdout y stderr).

## Herramientas y dependencias externas

- **docker:** Usado para inspeccionar, detener y eliminar el contenedor ambassador.
- **bash:** Interprete de comandos.
- **rm:** Eliminacion del archivo PORT.
- **plugn:** Sistema de triggers de Dokku (via `verify_service_name`).

## Archivos del sistema de ficheros afectados

| Archivo/Directorio | Operacion | Descripcion |
|---|---|---|
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Verificacion de existencia del servicio |
| `$PLUGIN_DATA_ROOT/$SERVICE/PORT` | Eliminacion | Archivo que contenia los puertos expuestos del servicio (ej: `5432`). Se elimina con `rm -rf` |

## Triggers emitidos

| Trigger | Condicion | Parametros |
|---|---|---|
| `user-auth-service` | Via `verify_service_name` si hay plugin de autorizacion | `$SSH_USER`, `$SSH_NAME`, `$PLUGIN_COMMAND_PREFIX`, `$SERVICE` |
