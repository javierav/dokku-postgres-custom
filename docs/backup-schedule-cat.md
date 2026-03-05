# postgres:backup-schedule-cat

## Uso

```
dokku postgres:backup-schedule-cat <servicio>
```

## Descripcion

Muestra el contenido del archivo cron configurado para los backups programados de un servicio Postgres. Permite verificar la programacion actual del backup, incluyendo la expresion cron, el bucket S3 de destino y si se utiliza IAM para la autenticacion.

Si no existe un backup programado para el servicio, el comando aborta con un mensaje de error.

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `servicio` | string | Si | Nombre del servicio Postgres del cual se desea ver la programacion de backup. |

## Comandos ejecutados en el servidor

### 1. Verificacion de existencia del archivo cron

```bash
[[ ! -f "/etc/cron.d/dokku-postgres-$SERVICE" ]]
```

Comprueba si existe el archivo cron para el servicio. Si no existe, aborta con el mensaje: `"There is no scheduled backup for <servicio>."`.

### 2. Lectura del archivo cron

```bash
cat "/etc/cron.d/dokku-postgres-$SERVICE"
```

Muestra el contenido completo del archivo cron por stdout. La salida tipica tiene el formato:

```
0 3 * * * dokku /usr/bin/dokku postgres:backup <servicio> <bucket> [--use-iam]
```

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Primer argumento posicional | Nombre del servicio Postgres |
| `CRON_FILE` | `/etc/cron.d/dokku-${PLUGIN_COMMAND_PREFIX}-${SERVICE}` | Ruta al archivo cron del servicio: `/etc/cron.d/dokku-postgres-<servicio>` |
| `PLUGIN_COMMAND_PREFIX` | Archivo `config` | Valor `postgres` |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name "$SERVICE"` | Verifica que el servicio existe en disco y que el usuario tiene permisos de acceso (invocada en el subcomando). |
| `service_backup_schedule_cat` | Funcion principal definida en `common-functions`. Verifica la existencia del archivo cron y muestra su contenido. |
| `dokku_log_fail` | Imprime un mensaje de error y aborta si no existe el archivo cron. |

## Herramientas y dependencias externas

- **bash**: Interprete de comandos.
- **cat**: Utilidad del sistema para mostrar el contenido de archivos.

No se requiere Docker ni ninguna otra herramienta externa.

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `/etc/cron.d/dokku-postgres-<servicio>` | Lectura | Archivo cron que contiene la programacion del backup automatico del servicio. |

## Triggers emitidos

Este subcomando no emite ningun trigger de plugn.
