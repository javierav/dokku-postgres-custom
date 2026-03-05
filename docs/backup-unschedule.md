# postgres:backup-unschedule

## Uso

```
dokku postgres:backup-unschedule <servicio>
```

## Descripcion

Elimina la programacion de backups automaticos de un servicio Postgres. Borra el archivo cron previamente creado por `postgres:backup-schedule` en `/etc/cron.d/`. Tras ejecutar este comando, no se realizaran mas backups automaticos del servicio hasta que se programe uno nuevo.

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `servicio` | string | Si | Nombre del servicio Postgres del cual se desea eliminar la programacion de backup. |

## Comandos ejecutados en el servidor

### 1. Eliminacion del archivo cron

```bash
sudo /bin/rm -f "/etc/cron.d/dokku-postgres-$SERVICE"
```

Elimina el archivo cron del servicio. Se utiliza `sudo` porque `/etc/cron.d/` requiere permisos de root. El flag `-f` evita errores si el archivo no existe.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Primer argumento posicional | Nombre del servicio Postgres |
| `CRON_FILE` | `/etc/cron.d/dokku-${PLUGIN_COMMAND_PREFIX}-${SERVICE}` | Ruta al archivo cron a eliminar: `/etc/cron.d/dokku-postgres-<servicio>` |
| `PLUGIN_COMMAND_PREFIX` | Archivo `config` | Valor `postgres` |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name "$SERVICE"` | Verifica que el servicio existe en disco y que el usuario tiene permisos de acceso (invocada en el subcomando). |
| `service_backup_unschedule` | Funcion principal definida en `common-functions`. Elimina el archivo cron. |

## Herramientas y dependencias externas

- **bash**: Interprete de comandos.
- **sudo**: Para ejecutar `rm` con permisos de root.
- **rm** (`/bin/rm`): Utilidad del sistema para eliminar archivos.

No se requiere Docker ni ninguna otra herramienta externa.

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `/etc/cron.d/dokku-postgres-<servicio>` | Eliminacion | Archivo cron que contenia la programacion del backup automatico. |

## Triggers emitidos

Este subcomando no emite ningun trigger de plugn.
