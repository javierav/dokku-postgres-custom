# postgres:destroy

## Uso

```
dokku postgres:destroy <service> [--force]
```

## Descripcion

Destruye completamente un servicio PostgreSQL. El proceso incluye: verificar que no haya aplicaciones enlazadas, eliminar la programacion de backups si existe, detener y eliminar el contenedor Docker, limpiar los permisos de los datos y configuracion, eliminar el directorio del servicio del sistema de ficheros, y destruir las propiedades del plugin. Si no se proporciona `--force`, se solicita confirmacion por teclado antes de proceder.

## Flags y argumentos

| Argumento/Flag | Tipo | Obligatorio | Descripcion |
|----------------|------|-------------|-------------|
| `service` | string | Si | Nombre del servicio PostgreSQL a destruir |
| `--force` | flag | No | Omite la confirmacion interactiva y fuerza la eliminacion |

## Comandos ejecutados en el servidor

### 1. Verificacion del servicio y enlaces

Se invoca `verify_service_name` para comprobar que el servicio existe. Se comprueba que el fichero `LINKS` no contiene aplicaciones enlazadas; si las tiene, el comando falla con un error.

### 2. Confirmacion interactiva

Si no se pasa `--force`, se solicita al usuario que confirme la eliminacion escribiendo el nombre del servicio.

### 3. Eliminacion de backups programados

```bash
sudo /bin/rm -f /etc/cron.d/dokku-postgres-<service>
```

Se invoca `service_backup_unschedule` que elimina el fichero cron de backups si existe.

### 4. Pausa del contenedor

```bash
docker container stop "dokku.postgres.<service>"
docker container stop "dokku.postgres.<service>.ambassador"
```

Se invoca `service_pause` que detiene el contenedor principal y el contenedor ambassador si existe.

### 5. Actualizacion de politica de reinicio

```bash
docker container update --restart=no "dokku.postgres.<service>"
```

Desactiva el reinicio automatico del contenedor para evitar que Docker lo reinicie.

### 6. Eliminacion del contenedor

```bash
docker container rm "dokku.postgres.<service>"
```

Elimina el contenedor Docker del servicio.

### 7. Limpieza de permisos de datos

```bash
docker container run --rm \
  -v "$SERVICE_HOST_ROOT/data:/data" \
  -v "$SERVICE_HOST_ROOT/data:/config" \
  busybox:1.37.0-uclibc chmod 777 -R /config /data
```

Ejecuta un contenedor busybox temporal para cambiar los permisos de los directorios de datos y configuracion a 777, permitiendo su eliminacion posterior por el usuario del sistema.

### 8. Eliminacion del directorio del servicio

```bash
rm -rf "$SERVICE_ROOT"
```

Elimina completamente el directorio del servicio y todo su contenido (datos, configuracion, ficheros de estado).

### 9. Eliminacion de propiedades del plugin

Se invoca `fn-plugin-property-destroy` para limpiar las propiedades almacenadas del plugin (redes configuradas, etc.).

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Argumento `$1` | Nombre del servicio a destruir |
| `FORCE_FLAG` | Argumento `$2` | `--force` si se quiere omitir confirmacion |
| `SERVICE_ROOT` | Calculada | `$PLUGIN_DATA_ROOT/$SERVICE` |
| `SERVICE_HOST_ROOT` | Calculada | `$PLUGIN_DATA_HOST_ROOT/$SERVICE` |
| `SERVICE_NAME` | `get_service_name` | `dokku.postgres.<service>` |
| `LINKS_FILE` | Calculada | `$SERVICE_ROOT/LINKS` |
| `PLUGIN_DATA_ROOT` | Fichero `config` | `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_DATA_HOST_ROOT` | Fichero `config` | `$DOKKU_LIB_HOST_ROOT/services/postgres` |
| `PLUGIN_COMMAND_PREFIX` | Fichero `config` | `"postgres"` |
| `PLUGIN_BUSYBOX_IMAGE` | Fichero `config` | `busybox:1.37.0-uclibc` |
| `PLUGIN_CONFIG_SUFFIX` | Fichero `config` | `"data"` |
| `DOCKER_BIN` | Entorno Dokku | Ruta al binario de Docker |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name` | Verifica que el servicio existe y que el usuario tiene acceso |
| `get_service_name` | Devuelve `dokku.postgres.<service>` |
| `service_backup_unschedule` | Elimina el fichero cron de backups programados: `/etc/cron.d/dokku-postgres-<service>` |
| `service_container_rm` | Detiene el contenedor (via `service_pause`), desactiva el reinicio automatico y elimina el contenedor Docker |
| `service_pause` | Detiene el contenedor Docker del servicio y el ambassador si existe |
| `fn-plugin-property-destroy` | Elimina todas las propiedades almacenadas del plugin para el servicio |

## Herramientas y dependencias externas

| Herramienta | Uso |
|-------------|-----|
| `docker` | Detencion, actualizacion de politica de reinicio, eliminacion de contenedores. Ejecucion de contenedor busybox para limpieza de permisos |
| `busybox` | Imagen Docker ligera usada para cambiar permisos de ficheros antes de la eliminacion |
| `sudo` | Eliminacion del fichero cron de backups en `/etc/cron.d/` |

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$SERVICE_ROOT/` | Eliminacion | Directorio completo del servicio incluyendo todos sus contenidos |
| `$SERVICE_ROOT/data/` | Eliminacion | Datos de PostgreSQL |
| `$SERVICE_ROOT/LINKS` | Lectura/Eliminacion | Se lee para verificar que no hay enlaces; se elimina con el directorio |
| `$SERVICE_ROOT/ID` | Lectura/Eliminacion | ID del contenedor Docker |
| `$SERVICE_ROOT/PASSWORD` | Eliminacion | Contrasena del servicio |
| `$SERVICE_ROOT/DATABASE_NAME` | Eliminacion | Nombre de la base de datos |
| `$SERVICE_ROOT/ENV` | Eliminacion | Variables de entorno |
| `$SERVICE_ROOT/CONFIG_OPTIONS` | Eliminacion | Opciones de configuracion |
| `/etc/cron.d/dokku-postgres-<service>` | Eliminacion | Fichero cron de backups programados (si existe) |
| `$PLUGIN_CONFIG_ROOT/postgres/$SERVICE/` | Eliminacion | Propiedades del plugin |

## Triggers emitidos

| Trigger | Momento | Argumentos |
|---------|---------|------------|
| `service-action pre-delete` | Antes de iniciar el proceso de eliminacion | `postgres`, `<service>` |
| `service-action post-delete` | Despues de completar la eliminacion | `postgres`, `<service>` |
