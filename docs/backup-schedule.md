# postgres:backup-schedule

## Uso

```
dokku postgres:backup-schedule <servicio> <schedule> <bucket-name> [--use-iam|-u]
```

## Descripcion

Programa una tarea cron para realizar backups automaticos de un servicio Postgres a un bucket S3. Crea un archivo cron en `/etc/cron.d/` que ejecuta el comando `postgres:backup` segun la programacion especificada. La programacion utiliza el formato estandar de cron (5 campos: minuto, hora, dia del mes, mes, dia de la semana).

## Flags y argumentos

| Argumento/Flag | Tipo | Obligatorio | Descripcion |
|----------------|------|-------------|-------------|
| `servicio` | string | Si | Nombre del servicio Postgres a programar. |
| `schedule` | string | Si | Expresion cron de 5 campos (ej: `0 3 * * *` para las 3 AM diariamente). |
| `bucket-name` | string | Si | Nombre del bucket S3 donde se almacenaran los backups. |
| `--use-iam` / `-u` | flag | No | Si se proporciona, el backup programado usara IAM en lugar de credenciales almacenadas. Solo se acepta `--use-iam` o `-u`; cualquier otro valor genera un error. |

## Comandos ejecutados en el servidor

### 1. Escritura del archivo cron temporal

```bash
echo "${SCHEDULE} dokku ${DOKKU_BIN} ${PLUGIN_COMMAND_PREFIX}:backup ${SERVICE} ${BUCKET_NAME} ${USE_IAM_OPTIONAL_FLAG}" > "$PLUGIN_DATA_ROOT/.TMP_CRON_FILE"
```

Escribe la linea cron en un archivo temporal dentro del directorio de datos del plugin. El contenido resultante tiene el formato:

```
0 3 * * * dokku /usr/bin/dokku postgres:backup <servicio> <bucket> [--use-iam]
```

### 2. Mover el archivo cron a su ubicacion final

```bash
sudo /bin/mv "$PLUGIN_DATA_ROOT/.TMP_CRON_FILE" "/etc/cron.d/dokku-postgres-$SERVICE"
```

Mueve el archivo temporal a `/etc/cron.d/` usando `sudo`, ya que ese directorio requiere permisos de root.

### 3. Cambio de propietario del archivo cron

```bash
sudo /bin/chown root:root "/etc/cron.d/dokku-postgres-$SERVICE"
```

Establece el propietario y grupo a `root:root`, requisito de cron para archivos en `/etc/cron.d/`.

### 4. Cambio de permisos del archivo cron

```bash
sudo /bin/chmod 644 "/etc/cron.d/dokku-postgres-$SERVICE"
```

Establece permisos `644` (lectura/escritura para root, lectura para grupo y otros), requisito de cron para ejecutar archivos en `/etc/cron.d/`.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Primer argumento posicional | Nombre del servicio Postgres |
| `SCHEDULE` | Segundo argumento posicional | Expresion cron de 5 campos |
| `BUCKET_NAME` | Tercer argumento posicional | Nombre del bucket S3 |
| `USE_IAM_OPTIONAL_FLAG` | Cuarto argumento posicional (opcional) | Flag `--use-iam` o `-u`, o vacio |
| `DOKKU_BIN` | `$(which dokku)` | Ruta absoluta al binario de Dokku (tipicamente `/usr/bin/dokku`) |
| `CRON_FILE` | `/etc/cron.d/dokku-${PLUGIN_COMMAND_PREFIX}-${SERVICE}` | Ruta al archivo cron del servicio: `/etc/cron.d/dokku-postgres-<servicio>` |
| `TMP_CRON_FILE` | `${PLUGIN_DATA_ROOT}/.TMP_CRON_FILE` | Ruta del archivo cron temporal antes de moverlo |
| `PLUGIN_COMMAND_PREFIX` | Archivo `config` | Valor `postgres` |
| `PLUGIN_DATA_ROOT` | Archivo `config` | `/var/lib/dokku/services/postgres` |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name "$SERVICE"` | Verifica que el servicio existe en disco y que el usuario tiene permisos de acceso. |
| `service_backup_schedule` | Funcion principal definida en `common-functions`. Crea el archivo cron y lo instala con los permisos correctos. |
| `dokku_log_fail` | Imprime un mensaje de error y aborta si se proporciona un flag invalido. |

## Herramientas y dependencias externas

- **bash**: Interprete de comandos.
- **which**: Para localizar la ruta al binario de Dokku.
- **sudo**: Para ejecutar `mv`, `chown` y `chmod` con permisos de root.
- **mv** (`/bin/mv`): Para mover el archivo cron temporal a `/etc/cron.d/`.
- **chown** (`/bin/chown`): Para cambiar el propietario del archivo cron.
- **chmod** (`/bin/chmod`): Para cambiar los permisos del archivo cron.
- **cron**: El demonio cron del sistema que ejecutara el backup programado.

No se requiere Docker directamente en este subcomando (Docker se usara cuando cron ejecute `postgres:backup`).

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$PLUGIN_DATA_ROOT/.TMP_CRON_FILE` | Escritura temporal | Archivo cron temporal. Se crea y se mueve inmediatamente. |
| `/etc/cron.d/dokku-postgres-<servicio>` | Escritura | Archivo cron final que programa el backup automatico. Contiene una unica linea con la programacion y el comando. |

Ruta tipica del archivo cron: `/etc/cron.d/dokku-postgres-mi-servicio`

## Triggers emitidos

Este subcomando no emite ningun trigger de plugn directamente.

Nota: Cuando el cron ejecute `postgres:backup`, ese comando podra emitir sus propios triggers segun su implementacion.
