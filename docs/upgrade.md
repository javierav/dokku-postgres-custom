# postgres:upgrade

## Uso

```
dokku postgres:upgrade <servicio> [flags]
```

## Descripcion

Actualiza un servicio de Postgres existente a una nueva version de imagen Docker. Descarga la nueva imagen si es necesario, detiene y elimina el contenedor actual, y crea un contenedor nuevo con la imagen actualizada. Opcionalmente puede detener y reiniciar todas las aplicaciones vinculadas al servicio durante el proceso de actualizacion.

Si el servicio ya esta ejecutando la version solicitada, el comando no realiza ninguna accion.

**Nota importante sobre versiones mayores:** Postgres no gestiona automaticamente la actualizacion de datos entre versiones mayores (ej: 11 => 12). Las actualizaciones de version mayor deben realizarse manualmente exportando e importando los datos. Se recomienda actualizar primero a la ultima version menor antes de realizar una actualizacion mayor. Consulte el ejemplo al final de este documento.

## Flags y argumentos

| Argumento/Flag | Obligatorio | Descripcion |
|---|---|---|
| `servicio` | Si | Nombre del servicio de Postgres a actualizar |
| `-c` o `--config-options` | No | Argumentos extra para pasar al comando `docker container create` |
| `-C` o `--custom-env` | No | Variables de entorno separadas por punto y coma para el servicio (ej: `"USER=alpha;HOST=beta"`) |
| `-i` o `--image` | No | Nombre de la imagen Docker a usar |
| `-I` o `--image-version` | No | Version de la imagen Docker a usar |
| `-N` o `--initial-network` | No | Red inicial a la que conectar el contenedor |
| `-P` o `--post-create-network` | No | Lista de redes separadas por comas a conectar despues de la creacion del contenedor |
| `-R` o `--restart-apps` | No | Si es `"true"`, detiene y reinicia todas las apps vinculadas durante la actualizacion (por defecto: `false`) |
| `-S` o `--post-start-network` | No | Lista de redes separadas por comas a conectar despues del inicio del contenedor |
| `-s` o `--shm-size` | No | Tamano de la memoria compartida para el contenedor Docker |

## Comandos ejecutados en el servidor

Los comandos se ejecutan en el siguiente orden:

### 1. Verificacion/descarga de la imagen
```bash
docker image ls -q "$PLUGIN_IMAGE:$PLUGIN_IMAGE_VERSION"
```
- **Proposito:** Comprueba si la imagen ya existe localmente.

Si la imagen no existe:
```bash
docker image pull "$PLUGIN_IMAGE:$PLUGIN_IMAGE_VERSION"
```
- **Proposito:** Descarga la imagen Docker de PostgreSQL desde el registro.
- Si la variable de entorno `POSTGRES_DISABLE_PULL` es `"true"`, no se descarga y el comando falla con un mensaje de advertencia.

### 2. Verificacion de version actual
```bash
docker container inspect -f '{{.Config.Image}}' "dokku.postgres.<servicio>"
```
- **Proposito:** Obtiene la imagen actualmente en uso por el contenedor en ejecucion (via `service_version`). Si coincide con la nueva version, muestra "Service already running $IMAGE" y termina.

### 3. Confirmacion de configuracion
`service_commit_config` escribe los archivos de configuracion:
- `$SERVICE_ROOT/ENV` - Variables de entorno personalizadas
- `$SERVICE_ROOT/CONFIG_OPTIONS` - Opciones de configuracion
- `$SERVICE_ROOT/SERVICE_MEMORY` - Limite de memoria
- `$SERVICE_ROOT/SHM_SIZE` - Tamano de memoria compartida
- `$SERVICE_ROOT/IMAGE` - Nombre de la imagen
- `$SERVICE_ROOT/IMAGE_VERSION` - Version de la imagen
- Propiedades de red via `fn-plugin-property-write`

### 4. Detencion de apps vinculadas (si --restart-apps=true)
```bash
ps_stop "$app"
```
- **Proposito:** Detiene cada aplicacion vinculada al servicio. Itera sobre la lista de apps en el archivo LINKS.

### 5. Eliminacion del contenedor actual (via service_container_rm)

#### 5.1 Pausa del contenedor
```bash
docker container ps -aq --no-trunc --filter "name=^/dokku.postgres.<servicio>$"
docker container stop "dokku.postgres.<servicio>"
docker container stop "dokku.postgres.<servicio>.ambassador"
```

#### 5.2 Desactivacion de reinicio y eliminacion
```bash
docker container ps -aq --no-trunc --filter "name=^/dokku.postgres.<servicio>$"
docker container update --restart=no "dokku.postgres.<servicio>"
docker container rm "dokku.postgres.<servicio>"
```

### 6. Inicio del servicio con la nueva imagen (via service_start)

Como no existe contenedor previo, `service_start` ejecuta `service_create_container`:

#### 6.1 Creacion del nuevo contenedor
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
  [--shm-size=<tamano>] \
  [--network=<red_inicial>] \
  [--network-alias=<alias_dns>] \
  $PLUGIN_IMAGE:$PLUGIN_IMAGE_VERSION \
  $CONFIG_OPTIONS
```

**Nota sobre PostgreSQL 18+:** Si la version mayor de la imagen es 18 o superior, el directorio de datos dentro del contenedor cambia de `/var/lib/postgresql/data` a `/var/lib/postgresql`.

#### 6.2 Conexion a redes post-creacion (si configurado)
```bash
docker network connect --alias "<alias_dns>" "<red>" "dokku.postgres.<servicio>"
```

#### 6.3 Inicio del contenedor
```bash
docker container start "$(cat $SERVICE_ROOT/ID)"
```

#### 6.4 Reconciliacion de puertos ambassador
Si existe archivo PORT:
```bash
docker container run -d --link "dokku.postgres.<servicio>:postgres" --name "dokku.postgres.<servicio>.ambassador" -p <puerto_host>:5432 --restart always --label dokku=ambassador --label "dokku.ambassador=postgres" dokku/ambassador:0.8.2
```

#### 6.5 Conexion a redes post-inicio (si configurado)
```bash
docker network connect --alias "<alias_dns>" "<red>" "dokku.postgres.<servicio>"
```

#### 6.6 Espera de disponibilidad
```bash
docker container run --rm --link "dokku.postgres.<servicio>:<alias_dns>" dokku/wait:0.9.3 -c "<alias_dns>:5432"
```

#### 6.7 Creacion de base de datos (si no existe)
```bash
docker container exec "dokku.postgres.<servicio>" su - postgres -c "createdb -E utf8 <database_name>"
```

#### 6.8 Configuracion SSL
Se pausa el contenedor, se generan certificados SSL, se habilita SSL en la configuracion de PostgreSQL, y se reinicia.

### 7. Reinicio de apps vinculadas (si --restart-apps=true)
```bash
ps_start "$app"
```
- **Proposito:** Reinicia cada aplicacion vinculada al servicio.

## Variables utilizadas

| Variable | Origen | Contenido |
|---|---|---|
| `SERVICE` | Primer argumento (`$1`) | Nombre del servicio de Postgres |
| `UPGRADE_FLAGS_LIST` | Argumentos restantes (`${@:2}`) | Array con todos los flags pasados al comando |
| `SERVICE_ROOT` | Calculada: `$PLUGIN_DATA_ROOT/$SERVICE` | Ruta al directorio del servicio |
| `SERVICE_HOST_ROOT` | Calculada: `$PLUGIN_DATA_HOST_ROOT/$SERVICE` | Ruta del host para volumenes |
| `SERVICE_NAME` | Resultado de `get_service_name($SERVICE)` | Nombre del contenedor: `dokku.postgres.<servicio>` |
| `PLUGIN_IMAGE` | Archivo `config` o flag `-i` | Imagen Docker. Por defecto: valor de `POSTGRES_IMAGE` del Dockerfile |
| `PLUGIN_IMAGE_VERSION` | Archivo `config` o flag `-I` | Version de la imagen. Por defecto: valor de `POSTGRES_IMAGE_VERSION` del Dockerfile |
| `PLUGIN_DISABLE_PULL` | Variable de entorno `POSTGRES_DISABLE_PULL` | Si es `"true"`, no se descargan imagenes |
| `PLUGIN_DISABLE_PULL_VARIABLE` | Archivo `config` | Valor: `"POSTGRES_DISABLE_PULL"` |
| `NEW_PLUGIN_IMAGE_TAG` | Calculada: `$PLUGIN_IMAGE:$PLUGIN_IMAGE_VERSION` | Tag completo de la nueva imagen |
| `SERVICE_RESTART_APPS` | Flag `-R` o `--restart-apps` | Si es `"true"`, detiene/reinicia apps vinculadas |
| `PASSWORD` | Leido de `$SERVICE_ROOT/PASSWORD` | Contrasena del servicio |
| `DATABASE_NAME` | Leido de `$SERVICE_ROOT/DATABASE_NAME` | Nombre de la base de datos |
| `CONFIG_OPTIONS` | Leido de `$SERVICE_ROOT/CONFIG_OPTIONS` o flag `-c` | Opciones extra para PostgreSQL |
| `SERVICE_CUSTOM_ENV` | Flag `-C` | Variables de entorno personalizadas |
| `SERVICE_MEMORY` | Flag `-m` o `$SERVICE_ROOT/SERVICE_MEMORY` | Limite de memoria del contenedor |
| `SERVICE_SHM_SIZE` | Flag `-s` o `$SERVICE_ROOT/SHM_SIZE` | Tamano de memoria compartida |
| `SERVICE_INITIAL_NETWORK` | Flag `-N` | Red inicial para el contenedor |
| `SERVICE_POST_CREATE_NETWORK` | Flag `-P` | Redes post-creacion |
| `SERVICE_POST_START_NETWORK` | Flag `-S` | Redes post-inicio |
| `PLUGIN_DATA_ROOT` | Archivo `config` | Ruta base: `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_DATA_HOST_ROOT` | Archivo `config` | Ruta base del host |
| `PLUGIN_COMMAND_PREFIX` | Archivo `config` | Valor: `"postgres"` |
| `PLUGIN_SERVICE` | Archivo `config` | Valor: `"Postgres"` |
| `PLUGIN_VARIABLE` | Archivo `config` | Valor: `"POSTGRES"` |
| `PLUGIN_DATASTORE_PORTS` | Archivo `config` | Array: `(5432)` |
| `PLUGIN_DATASTORE_WAIT_PORT` | Archivo `config` | Valor: `5432` |
| `PLUGIN_WAIT_IMAGE` | Archivo `config` | Valor: `dokku/wait:0.9.3` |
| `PLUGIN_AMBASSADOR_IMAGE` | Archivo `config` | Valor: `dokku/ambassador:0.8.2` |
| `PLUGIN_SCHEME` | Archivo `config` | Valor: `"postgres"` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

### `verify_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Verifica existencia del servicio y permisos del usuario.

### `service_parse_args(ARGS...)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Parsea los flags del comando y exporta las variables correspondientes (`PLUGIN_IMAGE`, `PLUGIN_IMAGE_VERSION`, `SERVICE_MEMORY`, etc.).

### `service_image_exists(SERVICE, IMAGE, VERSION)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Comprueba si la imagen Docker existe localmente.

### `service_version(SERVICE)`
- **Ubicacion:** `functions`
- **Descripcion:** Obtiene la imagen actualmente en uso por el contenedor del servicio via `docker container inspect`.

### `service_commit_config(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Persiste la configuracion en ficheros: ENV, CONFIG_OPTIONS, SERVICE_MEMORY, SHM_SIZE, IMAGE, IMAGE_VERSION, y propiedades de red.

### `service_linked_apps(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Lee el archivo LINKS y devuelve la lista de apps vinculadas al servicio.

### `ps_stop(APP)` y `ps_start(APP)`
- **Ubicacion:** Plugin `ps` de Dokku (`$PLUGIN_AVAILABLE_PATH/ps/functions`)
- **Descripcion:** Detienen e inician respectivamente una aplicacion Dokku.

### `service_container_rm(SERVICE)`
- **Ubicacion:** `functions`
- **Descripcion:** Pausa y elimina el contenedor del servicio.

### `service_start(SERVICE, ARGS...)`
- **Ubicacion:** `functions`
- **Descripcion:** Inicia el servicio. Como el contenedor fue eliminado, ejecuta `service_create_container`.

### `service_create_container(SERVICE)`
- **Ubicacion:** `functions`
- **Descripcion:** Crea un nuevo contenedor Docker con todas las configuraciones, redes, base de datos y SSL.

### `service_pause(SERVICE)`
- **Ubicacion:** `functions`
- **Descripcion:** Detiene el contenedor principal y el ambassador.

### `service_port_reconcile_status(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Gestiona el estado del contenedor ambassador.

### `get_service_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Genera el nombre del contenedor: `dokku.postgres.<servicio>`.

### `service_password(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Lee la contrasena del servicio.

### `get_database_name(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Lee el nombre de la base de datos.

### `service_dns_hostname(SERVICE)`
- **Ubicacion:** `common-functions`
- **Descripcion:** Genera el hostname DNS del servicio.

## Herramientas y dependencias externas

- **docker:** Usado extensivamente para pull, create, start, stop, rm, run, inspect, network connect, update, image ls.
- **bash:** Interprete de comandos.
- **openssl:** Generacion de certificados SSL (via `create_ssl_certs.sh` en `service_create_container`).
- **cat:** Lectura de multiples archivos de configuracion.
- **tr:** Transformacion de caracteres para generar hostnames y parsear variables de entorno.
- **awk:** Extraccion de la imagen y version del Dockerfile (en el archivo `config`).
- **plugn:** Sistema de triggers de Dokku.

## Archivos del sistema de ficheros afectados

| Archivo/Directorio | Operacion | Descripcion |
|---|---|---|
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Verificacion de existencia del servicio |
| `$PLUGIN_DATA_ROOT/$SERVICE/ID` | Escritura | Se elimina al destruir el contenedor y se recrea con el nuevo ID (via `--cidfile`) |
| `$PLUGIN_DATA_ROOT/$SERVICE/PASSWORD` | Lectura | Contrasena del servicio |
| `$PLUGIN_DATA_ROOT/$SERVICE/DATABASE_NAME` | Lectura | Nombre de la base de datos |
| `$PLUGIN_DATA_ROOT/$SERVICE/ENV` | Lectura/Escritura | Variables de entorno. Se reescribe por `service_commit_config` y se usa como `--env-file` |
| `$PLUGIN_DATA_ROOT/$SERVICE/CONFIG_OPTIONS` | Lectura/Escritura | Opciones de configuracion. Se reescribe y se usa en la creacion del contenedor |
| `$PLUGIN_DATA_ROOT/$SERVICE/IMAGE` | Lectura/Escritura | Se actualiza con la nueva imagen por `service_commit_config` |
| `$PLUGIN_DATA_ROOT/$SERVICE/IMAGE_VERSION` | Lectura/Escritura | Se actualiza con la nueva version por `service_commit_config` |
| `$PLUGIN_DATA_ROOT/$SERVICE/SERVICE_MEMORY` | Lectura/Escritura | Limite de memoria. Se actualiza si se pasa el flag `-m` |
| `$PLUGIN_DATA_ROOT/$SERVICE/SHM_SIZE` | Lectura/Escritura | Tamano de memoria compartida. Se actualiza si se pasa el flag `-s` |
| `$PLUGIN_DATA_ROOT/$SERVICE/PORT` | Lectura | Puertos expuestos (para reconciliacion del ambassador) |
| `$PLUGIN_DATA_ROOT/$SERVICE/LINKS` | Lectura | Lista de apps vinculadas (para reinicio si `--restart-apps=true`) |
| `$PLUGIN_DATA_ROOT/$SERVICE/data/` | Persistente | Directorio de datos de PostgreSQL. Se monta como volumen en el nuevo contenedor. Los datos se preservan entre actualizaciones |
| Propiedades de red en `$PLUGIN_CONFIG_ROOT/$SERVICE/` | Lectura/Escritura | Propiedades `initial-network`, `post-create-network`, `post-start-network` |

## Triggers emitidos

| Trigger | Condicion | Parametros |
|---|---|---|
| `user-auth-service` | Via `verify_service_name` si hay plugin de autorizacion | `$SSH_USER`, `$SSH_NAME`, `$PLUGIN_COMMAND_PREFIX`, `$SERVICE` |

---

## Ejemplo: Actualizacion manual entre versiones mayores

Postgres no gestiona automaticamente la actualizacion de datos entre versiones mayores (ej: 11 => 12). Se recomienda exportar e importar los datos manualmente:

```shell
# detener las apps vinculadas
dokku ps:stop linked-app

# exportar el contenido de la base de datos
dokku postgres:export lollipop-11 > /tmp/lollipop-11.export

# crear una nueva base de datos con la version deseada
dokku postgres:create lollipop-12 --image-version 12.8

# importar el archivo de exportacion
dokku postgres:import lollipop-12 < /tmp/lollipop-11.export

# ejecutar pruebas SQL contra la nueva base de datos para verificar la importacion

# desvincular la base de datos antigua de las apps
dokku postgres:unlink lollipop-11 linked-app

# vincular la nueva base de datos a las apps
dokku postgres:link lollipop-12 linked-app

# iniciar las apps vinculadas
dokku ps:start linked-app
```
