# postgres:start

## Uso

```
dokku postgres:start <servicio>
```

## Descripcion

Inicia un servicio de Postgres previamente detenido. Si el contenedor existe en estado "exited", lo arranca directamente. Si no existe ningun contenedor pero la imagen Docker y la contrasena del servicio estan disponibles, crea un contenedor nuevo mediante `service_create_container`. Si el contenedor ya esta en ejecucion, muestra una advertencia y no realiza ninguna accion.

## Flags y argumentos

| Argumento/Flag | Obligatorio | Descripcion |
|---|---|---|
| `servicio` | Si | Nombre del servicio de Postgres a iniciar |

## Comandos ejecutados en el servidor

Los comandos se ejecutan en el siguiente orden:

### 1. Busqueda de contenedor en ejecucion
```bash
docker container ps -aq --no-trunc --filter "status=running" --filter "name=^/dokku.postgres.<servicio>$"
```
- **Proposito:** Comprueba si el contenedor ya esta corriendo.
- Si se encuentra un contenedor en ejecucion, se verifica si el ID almacenado en `$SERVICE_ROOT/ID` coincide. Si no coincide, se actualiza el archivo ID. Luego retorna sin hacer mas.

### 2. Busqueda de contenedor detenido
```bash
docker container ps -aq --no-trunc --filter "status=exited" --filter "name=^/dokku.postgres.<servicio>$"
```
- **Proposito:** Busca un contenedor existente que este detenido.

### Caso A: Existe un contenedor detenido

#### 3a. Inicio del contenedor existente
```bash
docker container start "$PREVIOUS_ID"
```
- **Proposito:** Arranca el contenedor detenido. La salida se redirige a `/dev/null`.

#### 4a. Reconciliacion de puertos
Se ejecuta `service_port_reconcile_status` que gestiona el contenedor ambassador:

Si existe archivo PORT y no hay ambassador corriendo:
```bash
docker container run -d --link "dokku.postgres.<servicio>:postgres" --name "dokku.postgres.<servicio>.ambassador" -p <puerto_host>:5432 --restart always --label dokku=ambassador --label "dokku.ambassador=postgres" dokku/ambassador:0.8.2
```

Si no existe archivo PORT pero hay ambassador:
```bash
docker container stop "dokku.postgres.<servicio>.ambassador"
docker container rm "dokku.postgres.<servicio>.ambassador"
```

### Caso B: No existe contenedor pero hay imagen y contrasena

Se ejecuta `service_create_container` que incluye un flujo completo:

#### 3b. Creacion del contenedor
```bash
docker container create \
  --cidfile=$SERVICE_ROOT/ID \
  --env-file=$SERVICE_ROOT/ENV \
  --env=POSTGRES_PASSWORD=$PASSWORD \
  --hostname=dokku.postgres.<servicio> \
  --label=dokku.service=postgres \
  --label=dokku=service \
  --name=dokku.postgres.<servicio> \
  --restart=always \
  --volume=$SERVICE_HOST_ROOT/data:/var/lib/postgresql/data \
  [--memory=<memoria>m] \
  [--shm-size=<tamaño>] \
  [--network=<red_inicial>] \
  [--network-alias=<alias_dns>] \
  $PLUGIN_IMAGE:$PLUGIN_IMAGE_VERSION \
  $CONFIG_OPTIONS
```

#### 4b. Conexion a redes post-creacion (si configurado)
```bash
docker network connect --alias "<alias_dns>" "<red>" "dokku.postgres.<servicio>"
```

#### 5b. Inicio del contenedor
```bash
docker container start "$(cat $SERVICE_ROOT/ID)"
```

#### 6b. Espera de disponibilidad
```bash
docker container run --rm --link "dokku.postgres.<servicio>:<alias_dns>" dokku/wait:0.9.3 -c "<alias_dns>:5432"
```

#### 7b. Creacion de la base de datos
```bash
docker container exec "dokku.postgres.<servicio>" su - postgres -c "createdb -E utf8 <database_name>"
```

#### 8b. Configuracion SSL
Se pausa el contenedor, se crean certificados SSL, se habilita SSL, y se reinicia.

### Caso C: No existe imagen ni contrasena
No se ejecuta ningun comando Docker. Se muestra un mensaje de error indicando que falta la imagen o la configuracion.

## Variables utilizadas

| Variable | Origen | Contenido |
|---|---|---|
| `SERVICE` | Primer argumento (`$1`) | Nombre del servicio de Postgres |
| `QUIET` | No se pasa en `start` | Parametro opcional para suprimir mensajes. En este caso es vacio |
| `SERVICE_ROOT` | Calculada: `$PLUGIN_DATA_ROOT/$SERVICE` | Ruta al directorio del servicio |
| `SERVICE_HOST_ROOT` | Calculada: `$PLUGIN_DATA_HOST_ROOT/$SERVICE` | Ruta en el host para volumenes Docker |
| `SERVICE_NAME` | Resultado de `get_service_name($SERVICE)` | Nombre del contenedor: `dokku.postgres.<servicio>` |
| `ID` | Resultado de `docker container ps` (filtro `status=running`) | ID del contenedor en ejecucion (puede estar vacio) |
| `PREVIOUS_ID` | Resultado de `docker container ps` (filtro `status=exited`) | ID del contenedor detenido (puede estar vacio) |
| `PASSWORD` | Leido de `$SERVICE_ROOT/PASSWORD` | Contrasena del servicio PostgreSQL |
| `PLUGIN_DATA_ROOT` | Archivo `config` | Ruta base: `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_DATA_HOST_ROOT` | Archivo `config` | Ruta base del host: `$DOKKU_LIB_HOST_ROOT/services/postgres` |
| `PLUGIN_COMMAND_PREFIX` | Archivo `config` | Valor: `"postgres"` |
| `PLUGIN_IMAGE` | Archivo `config` o `$SERVICE_ROOT/IMAGE` | Imagen Docker de PostgreSQL |
| `PLUGIN_IMAGE_VERSION` | Archivo `config` o `$SERVICE_ROOT/IMAGE_VERSION` | Version de la imagen |
| `PLUGIN_DATASTORE_PORTS` | Archivo `config` | Array de puertos: `(5432)` |
| `PLUGIN_DATASTORE_WAIT_PORT` | Archivo `config` | Puerto de espera: `5432` |
| `PLUGIN_WAIT_IMAGE` | Archivo `config` | Imagen de espera: `dokku/wait:0.9.3` |
| `PLUGIN_AMBASSADOR_IMAGE` | Archivo `config` | Imagen ambassador: `dokku/ambassador:0.8.2` |
| `CONFIG_OPTIONS` | Leido de `$SERVICE_ROOT/CONFIG_OPTIONS` | Opciones extra para el comando de creacion del contenedor |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

### `verify_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Verifica existencia del servicio y permisos del usuario.

### `service_start(SERVICE)`
- **Ubicacion:** `functions`
- **Descripcion:** Funcion principal. Determina el estado actual del contenedor y ejecuta la accion apropiada (nada, iniciar existente, o crear nuevo).

### `get_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Genera el nombre del contenedor Docker: `dokku.postgres.<servicio>`.

### `service_password(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Lee la contrasena del servicio desde `$SERVICE_ROOT/PASSWORD`.

### `service_image_exists(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Verifica si la imagen Docker existe localmente ejecutando `docker image ls -q "$IMAGE"`.

### `service_create_container(SERVICE)`
- **Ubicacion:** `functions`
- **Descripcion:** Crea un contenedor completo incluyendo: creacion del contenedor Docker, conexion a redes, inicio, espera de disponibilidad, creacion de base de datos, y configuracion SSL.

### `service_port_reconcile_status(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Sincroniza el estado del contenedor ambassador con el archivo PORT. Crea, inicia o elimina el ambassador segun sea necesario.

### `fn-plugin-property-get(PLUGIN, SERVICE, KEY)`
- **Ubicacion:** Core de Dokku (`common/property-functions`)
- **Descripcion:** Lee propiedades de red del servicio (`initial-network`, `post-create-network`, `post-start-network`).

### `service_dns_hostname(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Genera el alias DNS del servicio: transforma `dokku.postgres.<servicio>` en `dokku-postgres-<servicio>`.

## Herramientas y dependencias externas

- **docker:** Usado extensivamente para gestionar contenedores (ps, start, create, run, inspect, network connect).
- **bash:** Interprete de comandos.
- **cat:** Lectura de archivos de configuracion (ID, PASSWORD, CONFIG_OPTIONS, ENV, IMAGE, IMAGE_VERSION, etc.).
- **openssl:** Usado por `create_ssl_certs.sh` para generar certificados SSL (solo en el caso de crear un contenedor nuevo).
- **plugn:** Sistema de triggers de Dokku.
- **tr:** Transformacion de caracteres para generar hostnames DNS.

## Archivos del sistema de ficheros afectados

| Archivo/Directorio | Operacion | Descripcion |
|---|---|---|
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Verificacion de existencia del servicio |
| `$PLUGIN_DATA_ROOT/$SERVICE/ID` | Lectura/Escritura | Se lee para comparar con el ID real del contenedor. Se actualiza si ha cambiado. Se crea nuevo si se crea un contenedor nuevo (via `--cidfile`) |
| `$PLUGIN_DATA_ROOT/$SERVICE/PASSWORD` | Lectura | Contrasena del servicio |
| `$PLUGIN_DATA_ROOT/$SERVICE/PORT` | Lectura | Puertos expuestos para la reconciliacion del ambassador |
| `$PLUGIN_DATA_ROOT/$SERVICE/IMAGE` | Lectura | Imagen personalizada del servicio (si existe) |
| `$PLUGIN_DATA_ROOT/$SERVICE/IMAGE_VERSION` | Lectura | Version personalizada de la imagen (si existe) |
| `$PLUGIN_DATA_ROOT/$SERVICE/ENV` | Lectura | Variables de entorno personalizadas para el contenedor |
| `$PLUGIN_DATA_ROOT/$SERVICE/CONFIG_OPTIONS` | Lectura | Opciones de configuracion adicionales para PostgreSQL |
| `$PLUGIN_DATA_ROOT/$SERVICE/SERVICE_MEMORY` | Lectura | Limite de memoria para el contenedor (si configurado) |
| `$PLUGIN_DATA_ROOT/$SERVICE/SHM_SIZE` | Lectura | Tamano de memoria compartida (si configurado) |
| `$PLUGIN_DATA_ROOT/$SERVICE/DATABASE_NAME` | Lectura | Nombre de la base de datos |

## Triggers emitidos

| Trigger | Condicion | Parametros |
|---|---|---|
| `user-auth-service` | Via `verify_service_name` si hay plugin de autorizacion | `$SSH_USER`, `$SSH_NAME`, `$PLUGIN_COMMAND_PREFIX`, `$SERVICE` |
