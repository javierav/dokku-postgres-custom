# postgres:backup-set-public-key-encryption

## Uso

```
dokku postgres:backup-set-public-key-encryption <servicio> <id-clave-publica-gpg>
```

## Descripcion

Configura el cifrado de backups mediante clave publica GPG para un servicio Postgres. Cuando se ejecute `postgres:backup`, el ID de la clave publica GPG sera pasado a la imagen `dokku/s3backup` para cifrar la copia de seguridad con cifrado asimetrico antes de subirla a S3. El ID de la clave se almacena en un archivo dentro del directorio `backup-encryption/` del servicio.

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `servicio` | string | Si | Nombre del servicio Postgres al que se configura el cifrado con clave publica. |
| `id-clave-publica-gpg` | string | Si | Identificador de la clave publica GPG que se usara para el cifrado asimetrico de los backups. |

## Comandos ejecutados en el servidor

### 1. Creacion del directorio de cifrado

```bash
mkdir -p "$PLUGIN_DATA_ROOT/$SERVICE/backup-encryption/"
```

Crea el directorio `backup-encryption/` si no existe.

### 2. Escritura del ID de clave publica

```bash
echo "$ENCRYPT_WITH_PUBLIC_KEY_ID" > "$PLUGIN_DATA_ROOT/$SERVICE/backup-encryption/ENCRYPT_WITH_PUBLIC_KEY_ID"
```

Almacena el ID de la clave publica GPG en un archivo de texto plano.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Primer argumento posicional | Nombre del servicio Postgres |
| `ENCRYPT_WITH_PUBLIC_KEY_ID` | Segundo argumento posicional | ID de la clave publica GPG |
| `SERVICE_ROOT` | `$PLUGIN_DATA_ROOT/$SERVICE` | Directorio raiz del servicio: `/var/lib/dokku/services/postgres/<servicio>` |
| `SERVICE_BACKUP_ENCRYPTION_ROOT` | `$SERVICE_ROOT/backup-encryption/` | Directorio donde se almacena la configuracion de cifrado |
| `PLUGIN_DATA_ROOT` | Archivo `config` | `/var/lib/dokku/services/postgres` |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name "$SERVICE"` | Verifica que el servicio existe en disco y que el usuario tiene permisos de acceso. |
| `service_backup_set_public_key_encryption` | Funcion principal definida en `common-functions`. Crea el directorio y escribe el ID de la clave publica GPG. |

## Herramientas y dependencias externas

- **bash**: Interprete de comandos.
- **mkdir**: Utilidad del sistema para crear directorios.

No se requiere Docker ni ninguna otra herramienta externa.

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$PLUGIN_DATA_ROOT/$SERVICE/backup-encryption/` | Creacion (directorio) | Directorio de configuracion de cifrado. Se crea con `mkdir -p`. |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup-encryption/ENCRYPT_WITH_PUBLIC_KEY_ID` | Escritura | Archivo que almacena el ID de la clave publica GPG. |

Ruta tipica: `/var/lib/dokku/services/postgres/<servicio>/backup-encryption/ENCRYPT_WITH_PUBLIC_KEY_ID`

## Triggers emitidos

Este subcomando no emite ningun trigger de plugn.
