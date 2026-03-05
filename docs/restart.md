# postgres:restart

## Uso

```
dokku postgres:restart <servicio>
```

## Descripcion

Realiza un apagado controlado (graceful shutdown) y reinicio del contenedor Docker del servicio de Postgres indicado. Internamente llama a `service_pause` para detener el contenedor y luego a `service_start` para volver a arrancarlo. Al finalizar, muestra un mensaje indicando que se deben reiniciar manualmente todas las aplicaciones vinculadas al servicio.

## Flags y argumentos

| Argumento/Flag | Obligatorio | Descripcion |
|---|---|---|
| `servicio` | Si | Nombre del servicio de Postgres a reiniciar |

## Comandos ejecutados en el servidor

Este comando ejecuta los comandos de `service_pause` seguidos de los de `service_start`, en este orden:

### Fase 1: Pausa (service_pause)

#### 1.1 Busqueda del contenedor
```bash
docker container ps -aq --no-trunc --filter "name=^/dokku.postgres.<servicio>$"
```
- **Proposito:** Localiza el contenedor del servicio por nombre.

#### 1.2 Detencion del contenedor principal
```bash
docker container stop "dokku.postgres.<servicio>"
```
- **Proposito:** Envia SIGTERM al contenedor para un apagado limpio de PostgreSQL.

#### 1.3 Detencion del contenedor ambassador
```bash
docker container stop "dokku.postgres.<servicio>.ambassador"
```
- **Proposito:** Detiene el contenedor ambassador de puertos si existe. Se ejecuta con `|| true` para ignorar errores si no existe.

### Fase 2: Inicio (service_start)

#### 2.1 Busqueda de contenedor en ejecucion
```bash
docker container ps -aq --no-trunc --filter "status=running" --filter "name=^/dokku.postgres.<servicio>$"
```
- **Proposito:** Verifica si el contenedor ya esta corriendo (no deberia estarlo tras la pausa).

#### 2.2 Busqueda de contenedor detenido
```bash
docker container ps -aq --no-trunc --filter "status=exited" --filter "name=^/dokku.postgres.<servicio>$"
```
- **Proposito:** Busca un contenedor existente en estado "exited".

#### 2.3a Si existe contenedor detenido: Inicio del contenedor
```bash
docker container start "$PREVIOUS_ID"
```
- **Proposito:** Reinicia el contenedor existente.

#### 2.3b Si no existe contenedor pero la imagen y password existen: `service_create_container`
- Se ejecuta el flujo completo de creacion de contenedor (ver documentacion de `create`).

#### 2.4 Reconciliacion de puertos
Se ejecuta `service_port_reconcile_status` que puede:
```bash
docker container inspect "dokku.postgres.<servicio>.ambassador"
docker container start "dokku.postgres.<servicio>.ambassador"
```
O si el archivo PORT existe pero no hay ambassador:
```bash
docker container run -d --link "dokku.postgres.<servicio>:postgres" --name "dokku.postgres.<servicio>.ambassador" -p <puerto_host>:5432 --restart always --label dokku=ambassador --label "dokku.ambassador=postgres" dokku/ambassador:0.8.2
```

## Variables utilizadas

| Variable | Origen | Contenido |
|---|---|---|
| `SERVICE` | Primer argumento (`$1`) | Nombre del servicio de Postgres |
| `SERVICE_ROOT` | Calculada: `$PLUGIN_DATA_ROOT/$SERVICE` | Ruta al directorio del servicio |
| `SERVICE_NAME` | Resultado de `get_service_name($SERVICE)` | Nombre del contenedor: `dokku.postgres.<servicio>` |
| `ID` | Resultado de `docker container ps` | ID del contenedor encontrado |
| `PREVIOUS_ID` | Resultado de `docker container ps` (filtro `status=exited`) | ID del contenedor detenido |
| `QUIET` | No se pasa en `restart` | Parametro de `service_start`. En este caso es vacio, por lo que se muestran mensajes informativos |
| `PLUGIN_DATA_ROOT` | Archivo `config` | Ruta base: `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_COMMAND_PREFIX` | Archivo `config` | Valor: `"postgres"` |
| `PLUGIN_IMAGE` | Archivo `config` o `$SERVICE_ROOT/IMAGE` | Imagen Docker de PostgreSQL |
| `PLUGIN_IMAGE_VERSION` | Archivo `config` o `$SERVICE_ROOT/IMAGE_VERSION` | Version de la imagen |
| `PLUGIN_AMBASSADOR_IMAGE` | Archivo `config` | Imagen del ambassador: `dokku/ambassador:0.8.2` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

### `verify_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Verifica existencia del servicio y permisos del usuario.

### `service_pause(SERVICE)`
- **Ubicacion:** `functions`
- **Descripcion:** Detiene el contenedor principal y el ambassador. Ver seccion "Fase 1" arriba.

### `service_start(SERVICE)`
- **Ubicacion:** `functions`
- **Descripcion:** Arranca el contenedor del servicio. Si existe un contenedor parado, lo inicia. Si no existe pero hay imagen y contrasena, crea uno nuevo con `service_create_container`. Ver seccion "Fase 2" arriba.

### `get_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Genera el nombre del contenedor: `dokku.postgres.<servicio>`.

### `service_port_reconcile_status(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Gestiona el estado del contenedor ambassador. Si el archivo PORT no existe y hay un ambassador, lo detiene y elimina. Si PORT existe y el ambassador no esta corriendo, lo inicia o crea.

### `service_password(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Lee la contrasena desde `$SERVICE_ROOT/PASSWORD`.

### `service_image_exists(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Comprueba si la imagen Docker existe localmente con `docker image ls -q`.

### `service_create_container(SERVICE)`
- **Ubicacion:** `functions`
- **Descripcion:** Crea un nuevo contenedor para el servicio (solo si no existia uno previo). Incluye la creacion de la base de datos y la configuracion SSL.

## Herramientas y dependencias externas

- **docker:** Usado para detener, iniciar, inspeccionar y crear contenedores.
- **bash:** Interprete de comandos.
- **plugn:** Sistema de triggers de Dokku (via `verify_service_name`).

## Archivos del sistema de ficheros afectados

| Archivo/Directorio | Operacion | Descripcion |
|---|---|---|
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Verificacion de existencia del servicio |
| `$PLUGIN_DATA_ROOT/$SERVICE/ID` | Lectura/Escritura | Se lee para verificar el contenedor actual. Se actualiza si el ID ha cambiado al reiniciar |
| `$PLUGIN_DATA_ROOT/$SERVICE/PASSWORD` | Lectura | Contrasena del servicio (necesaria para `service_start`) |
| `$PLUGIN_DATA_ROOT/$SERVICE/PORT` | Lectura | Puertos expuestos (usado por `service_port_reconcile_status`) |
| `$PLUGIN_DATA_ROOT/$SERVICE/IMAGE` | Lectura | Imagen personalizada del servicio (si existe) |
| `$PLUGIN_DATA_ROOT/$SERVICE/IMAGE_VERSION` | Lectura | Version personalizada de la imagen (si existe) |

## Triggers emitidos

| Trigger | Condicion | Parametros |
|---|---|---|
| `user-auth-service` | Via `verify_service_name` si hay plugin de autorizacion | `$SSH_USER`, `$SSH_NAME`, `$PLUGIN_COMMAND_PREFIX`, `$SERVICE` |

**Nota:** El mensaje final "Please call dokku ps:restart on all linked apps" indica que las aplicaciones vinculadas no se reinician automaticamente y deben reiniciarse manualmente.
