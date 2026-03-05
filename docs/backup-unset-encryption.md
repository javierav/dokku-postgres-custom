# postgres:backup-unset-encryption

## Uso

```
dokku postgres:backup-unset-encryption <servicio>
```

## Descripcion

Elimina la configuracion de cifrado simetrico de los backups de un servicio Postgres. Borra el archivo `ENCRYPTION_KEY` del directorio `backup-encryption/` del servicio. Tras ejecutar este comando, los futuros backups no seran cifrados con clave simetrica (a menos que tambien este configurado el cifrado con clave publica GPG, que permanece inalterado).

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `servicio` | string | Si | Nombre del servicio Postgres al que se elimina el cifrado simetrico de backup. |

## Comandos ejecutados en el servidor

### 1. Eliminacion del archivo de clave de cifrado

```bash
rm "$PLUGIN_DATA_ROOT/$SERVICE/backup-encryption/ENCRYPTION_KEY"
```

Elimina el archivo que contiene la clave de cifrado simetrico. Nota: se usa `rm` sin `-f`, por lo que fallara si el archivo no existe.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Primer argumento posicional | Nombre del servicio Postgres |
| `SERVICE_ROOT` | `$PLUGIN_DATA_ROOT/$SERVICE` | Directorio raiz del servicio: `/var/lib/dokku/services/postgres/<servicio>` |
| `SERVICE_BACKUP_ENCRYPTION_ROOT` | `$SERVICE_ROOT/backup-encryption/` | Directorio de configuracion de cifrado de backup |
| `PLUGIN_DATA_ROOT` | Archivo `config` | `/var/lib/dokku/services/postgres` |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name "$SERVICE"` | Verifica que el servicio existe en disco y que el usuario tiene permisos de acceso (invocada en el subcomando). |
| `service_backup_unset_encryption` | Funcion principal definida en `common-functions`. Elimina el archivo de clave de cifrado. |

## Herramientas y dependencias externas

- **bash**: Interprete de comandos.
- **rm**: Utilidad del sistema para eliminar archivos.

No se requiere Docker ni ninguna otra herramienta externa.

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$PLUGIN_DATA_ROOT/$SERVICE/backup-encryption/ENCRYPTION_KEY` | Eliminacion | Archivo que contenia la clave de cifrado simetrico. |

Ruta tipica: `/var/lib/dokku/services/postgres/<servicio>/backup-encryption/ENCRYPTION_KEY`

Nota: El directorio `backup-encryption/` no se elimina, solo el archivo `ENCRYPTION_KEY`.

## Triggers emitidos

Este subcomando no emite ningun trigger de plugn.
