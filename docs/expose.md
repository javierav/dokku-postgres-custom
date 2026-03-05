# postgres:expose

## Uso

```
dokku postgres:expose <service> [<puerto>...]
```

## Descripcion

Expone los puertos del servicio PostgreSQL al host, haciendolos accesibles desde fuera de la red Docker. Si no se especifican puertos, se generan puertos aleatorios disponibles. El mecanismo utiliza un contenedor "ambassador" que actua como proxy entre el host y el contenedor del servicio PostgreSQL.

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `service` | string | Si | Nombre del servicio PostgreSQL a exponer |
| `puerto` | integer(s) | No | Puerto(s) del host a mapear. Si no se especifican, se generan puertos aleatorios. Se necesita 1 puerto (para el puerto 5432 de PostgreSQL) |

## Comandos ejecutados en el servidor

### 1. Verificacion del servicio

Se invoca `verify_service_name "$SERVICE"` para comprobar que el servicio existe y que el usuario tiene permisos.

### 2. Verificacion de exposicion previa

Se comprueba si el fichero `PORT` ya existe y tiene contenido. Si el servicio ya esta expuesto, el comando falla indicando los puertos actuales.

### 3. Limpieza de contenedor ambassador sin seguimiento

Si existe un contenedor ambassador previo sin seguimiento:

```bash
docker container inspect "dokku.postgres.<service>.ambassador"
docker container stop "dokku.postgres.<service>.ambassador"
docker container rm "dokku.postgres.<service>.ambassador"
```

### 4. Escritura del fichero de puertos

Los puertos (proporcionados o generados aleatoriamente) se escriben en `$SERVICE_ROOT/PORT`.

### 5. Inicio del servicio

Se invoca `service_start "$SERVICE" "true"` para asegurar que el contenedor del servicio esta en ejecucion.

### 6. Creacion del contenedor ambassador

Se invoca `service_port_reconcile_status` que crea el contenedor ambassador:

```bash
docker container run -d \
  --link "dokku.postgres.<service>:postgres" \
  --name "dokku.postgres.<service>.ambassador" \
  -p <puerto_host>:5432 \
  --restart always \
  --label dokku=ambassador \
  --label "dokku.ambassador=postgres" \
  dokku/ambassador:0.8.2
```

- `--link`: conecta el contenedor ambassador al contenedor del servicio PostgreSQL.
- `-p <puerto_host>:5432`: mapea el puerto del host al puerto 5432 de PostgreSQL.
- `--restart always`: asegura que el ambassador se reinicie automaticamente.
- `--label`: etiquetas para identificar el contenedor como ambassador de Dokku.

### 7. Generacion de puertos aleatorios (si no se especifican)

Si no se proporcionan puertos, se invoca `get_random_ports` que:

```bash
netstat -an | grep <puerto>
```

Busca puertos aleatorios no utilizados verificando contra la salida de `netstat`.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Argumento `$1` | Nombre del servicio PostgreSQL |
| `PORTS` | Argumentos `${@:2}` o `get_random_ports` | Lista de puertos del host a mapear |
| `SERVICE_ROOT` | Calculada | `$PLUGIN_DATA_ROOT/$SERVICE` |
| `PORT_FILE` | Calculada | `$SERVICE_ROOT/PORT` |
| `SERVICE_NAME` | `get_service_name` | `dokku.postgres.<service>` |
| `EXPOSED_NAME` | Calculada | `dokku.postgres.<service>.ambassador` |
| `PLUGIN_DATA_ROOT` | Fichero `config` | `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_COMMAND_PREFIX` | Fichero `config` | `"postgres"` |
| `PLUGIN_DATASTORE_PORTS` | Fichero `config` | `(5432)` - array con los puertos internos de PostgreSQL |
| `PLUGIN_AMBASSADOR_IMAGE` | Fichero `config` | `dokku/ambassador:0.8.2` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name` | Verifica que el servicio existe y que el usuario tiene acceso |
| `service_port_expose` | Funcion principal que gestiona la exposicion de puertos: valida, genera puertos si es necesario, escribe el fichero PORT y delega en `service_port_reconcile_status` |
| `service_port_reconcile_status` | Crea, inicia o detiene el contenedor ambassador segun el estado del fichero PORT |
| `get_service_name` | Devuelve `dokku.postgres.<service>` |
| `get_random_ports` | Genera puertos aleatorios no utilizados consultando `netstat` |
| `docker_ports_options` | Genera las opciones `-p` para Docker mapeando puertos internos a puertos del host |
| `service_start` | Asegura que el contenedor del servicio esta en ejecucion |
| `service_exposed_ports` | Genera una cadena legible de los puertos expuestos en formato `5432-><puerto_host>` |

## Herramientas y dependencias externas

| Herramienta | Uso |
|-------------|-----|
| `docker` | `container run` para crear el ambassador, `container inspect/stop/rm` para limpieza de ambassadors previos |
| `dokku/ambassador` | Imagen Docker que actua como proxy de puertos entre el host y el contenedor del servicio |
| `netstat` | Consulta de puertos en uso para la generacion de puertos aleatorios |

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$SERVICE_ROOT/PORT` | Creacion/Escritura | Almacena los puertos del host mapeados al servicio |
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Verificacion de existencia del directorio del servicio |

## Triggers emitidos

Este comando no emite ningun trigger de `plugn`.
