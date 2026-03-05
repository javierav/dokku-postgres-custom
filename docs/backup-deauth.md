# postgres:backup-deauth

## Uso

```
dokku postgres:backup-deauth <servicio>
```

## Descripcion

Elimina las credenciales de autenticacion AWS (o compatibles con S3) configuradas previamente para el backup de un servicio Postgres. Borra completamente el directorio `backup/` del servicio, incluyendo todos los archivos de credenciales (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`, `AWS_SIGNATURE_VERSION`, `ENDPOINT_URL`).

Despues de ejecutar este comando, no sera posible realizar backups del servicio a S3 a menos que se reconfiguren las credenciales con `postgres:backup-auth` o se utilice el flag `--use-iam`.

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `servicio` | string | Si | Nombre del servicio Postgres al que se le eliminan las credenciales de backup. |

## Comandos ejecutados en el servidor

### 1. Eliminacion del directorio de backup

```bash
rm -rf "$PLUGIN_DATA_ROOT/$SERVICE/backup/"
```

Elimina recursivamente el directorio `backup/` del servicio y todo su contenido. El flag `-rf` asegura que no se solicita confirmacion y que se eliminan subdirectorios si existen.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Primer argumento posicional | Nombre del servicio Postgres |
| `SERVICE_ROOT` | `$PLUGIN_DATA_ROOT/$SERVICE` | Directorio raiz del servicio: `/var/lib/dokku/services/postgres/<servicio>` |
| `SERVICE_BACKUP_ROOT` | `$SERVICE_ROOT/backup/` | Directorio de credenciales de backup que sera eliminado |
| `PLUGIN_DATA_ROOT` | Archivo `config` | `/var/lib/dokku/services/postgres` |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name "$SERVICE"` | Verifica que el servicio existe en disco y que el usuario tiene permisos de acceso (invocada en el subcomando antes de llamar a `service_backup_deauth`). |
| `service_backup_deauth` | Funcion principal definida en `common-functions`. Elimina el directorio de backup completo. |

## Herramientas y dependencias externas

- **bash**: Interprete de comandos.
- **rm**: Utilidad del sistema para eliminar archivos y directorios.

No se requiere Docker ni ninguna otra herramienta externa.

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/` | Eliminacion (directorio completo) | Se elimina recursivamente todo el directorio, incluyendo: |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/AWS_ACCESS_KEY_ID` | Eliminacion | Archivo con el Access Key ID de AWS |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/AWS_SECRET_ACCESS_KEY` | Eliminacion | Archivo con el Secret Access Key de AWS |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/AWS_DEFAULT_REGION` | Eliminacion (si existe) | Archivo con la region AWS |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/AWS_SIGNATURE_VERSION` | Eliminacion (si existe) | Archivo con la version de firma AWS |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup/ENDPOINT_URL` | Eliminacion (si existe) | Archivo con la URL del endpoint S3 |

Ruta tipica: `/var/lib/dokku/services/postgres/<servicio>/backup/`

## Triggers emitidos

Este subcomando no emite ningun trigger de plugn.
