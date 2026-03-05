# postgres:backup-set-encryption

## Uso

```
dokku postgres:backup-set-encryption <servicio> <clave-de-cifrado>
```

## Descripcion

Configura una clave de cifrado simetrico para los backups de un servicio Postgres. Cuando se ejecute `postgres:backup`, esta clave sera utilizada por la imagen `dokku/s3backup` para cifrar la copia de seguridad antes de subirla a S3. La clave se almacena en un archivo dentro del directorio `backup-encryption/` del servicio.

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `servicio` | string | Si | Nombre del servicio Postgres al que se configura el cifrado. |
| `clave-de-cifrado` | string | Si | Clave de cifrado simetrico que se usara para cifrar los backups. |

## Comandos ejecutados en el servidor

### 1. Creacion del directorio de cifrado

```bash
mkdir -p "$PLUGIN_DATA_ROOT/$SERVICE/backup-encryption/"
```

Crea el directorio `backup-encryption/` si no existe (usando `-p` para crear directorios padres si es necesario y no fallar si ya existe).

### 2. Escritura de la clave de cifrado

```bash
echo "$ENCRYPTION_KEY" > "$PLUGIN_DATA_ROOT/$SERVICE/backup-encryption/ENCRYPTION_KEY"
```

Almacena la clave de cifrado en un archivo de texto plano.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Primer argumento posicional | Nombre del servicio Postgres |
| `ENCRYPTION_KEY` | Segundo argumento posicional | Clave de cifrado simetrico |
| `SERVICE_ROOT` | `$PLUGIN_DATA_ROOT/$SERVICE` | Directorio raiz del servicio: `/var/lib/dokku/services/postgres/<servicio>` |
| `SERVICE_BACKUP_ENCRYPTION_ROOT` | `$SERVICE_ROOT/backup-encryption/` | Directorio donde se almacena la configuracion de cifrado |
| `PLUGIN_DATA_ROOT` | Archivo `config` | `/var/lib/dokku/services/postgres` |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name "$SERVICE"` | Verifica que el servicio existe en disco y que el usuario tiene permisos de acceso. |
| `service_backup_set_encryption` | Funcion principal definida en `common-functions`. Crea el directorio y escribe la clave de cifrado. |

## Herramientas y dependencias externas

- **bash**: Interprete de comandos.
- **mkdir**: Utilidad del sistema para crear directorios.

No se requiere Docker ni ninguna otra herramienta externa.

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$PLUGIN_DATA_ROOT/$SERVICE/backup-encryption/` | Creacion (directorio) | Directorio de configuracion de cifrado de backup. Se crea con `mkdir -p`. |
| `$PLUGIN_DATA_ROOT/$SERVICE/backup-encryption/ENCRYPTION_KEY` | Escritura | Archivo que almacena la clave de cifrado simetrico en texto plano. |

Ruta tipica: `/var/lib/dokku/services/postgres/<servicio>/backup-encryption/ENCRYPTION_KEY`

## Triggers emitidos

Este subcomando no emite ningun trigger de plugn.
