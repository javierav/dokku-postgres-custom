# postgres:backup-unset-public-key-encryption

## Uso

```
dokku postgres:backup-unset-public-key-encryption <servicio>
```

## Descripcion

Elimina la configuracion de cifrado con clave publica GPG de los backups de un servicio Postgres. Borra el archivo `ENCRYPT_WITH_PUBLIC_KEY_ID` del directorio `backup-encryption/` del servicio. Tras ejecutar este comando, los futuros backups no seran cifrados con clave publica GPG (a menos que tambien este configurado el cifrado simetrico con `ENCRYPTION_KEY`, que permanece inalterado).

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `servicio` | string | Si | Nombre del servicio Postgres al que se elimina el cifrado con clave publica GPG. |

## Comandos ejecutados en el servidor

### 1. Eliminacion del archivo de ID de clave publica

```bash
rm "$PLUGIN_DATA_ROOT/$SERVICE/backup-encryption/ENCRYPT_WITH_PUBLIC_KEY_ID"
```

Elimina el archivo que contiene el ID de la clave publica GPG. Nota: se usa `rm` sin `-f`, por lo que fallara si el archivo no existe.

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
| `service_backup_unset_public_key_encryption` | Funcion principal definida en `common-functions`. Elimina el archivo de ID de clave publica GPG. |

## Herramientas y dependencias externas

- **bash**: Interprete de comandos.
- **rm**: Utilidad del sistema para eliminar archivos.

No se requiere Docker ni ninguna otra herramienta externa.

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$PLUGIN_DATA_ROOT/$SERVICE/backup-encryption/ENCRYPT_WITH_PUBLIC_KEY_ID` | Eliminacion | Archivo que contenia el ID de la clave publica GPG. |

Ruta tipica: `/var/lib/dokku/services/postgres/<servicio>/backup-encryption/ENCRYPT_WITH_PUBLIC_KEY_ID`

Nota: El directorio `backup-encryption/` no se elimina, solo el archivo `ENCRYPT_WITH_PUBLIC_KEY_ID`.

## Triggers emitidos

Este subcomando no emite ningun trigger de plugn.
