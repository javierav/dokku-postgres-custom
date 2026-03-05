# postgres:exists

## Uso

```
dokku postgres:exists <service>
```

## Descripcion

Comprueba si un servicio PostgreSQL con el nombre dado existe. Si el servicio existe y el usuario tiene permisos para acceder a el, muestra un mensaje informativo y retorna con codigo de salida 0. Si el servicio no existe o el usuario no tiene acceso, el comando falla con un mensaje de error y codigo de salida distinto de 0.

Este comando es util en scripts para verificar la existencia de un servicio antes de realizar operaciones sobre el.

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `service` | string | Si | Nombre del servicio PostgreSQL a verificar |

No acepta flags adicionales.

## Comandos ejecutados en el servidor

### 1. Verificacion del nombre del servicio

Se invoca `verify_service_name "$SERVICE"` que realiza las siguientes comprobaciones en orden:

1. **Nombre no vacio**: verifica que `$SERVICE` no sea una cadena vacia.
2. **Directorio existe**: comprueba que el directorio `$PLUGIN_DATA_ROOT/$SERVICE` existe en el sistema de ficheros.
3. **Filtro de autorizacion**: ejecuta `auth_service_filter "$SERVICE"` que:
   - Si no hay plugins de autorizacion habilitados, devuelve el servicio directamente.
   - Si hay plugins de autorizacion (distintos del plugin `20_events`), ejecuta el trigger `user-auth-service` con `$SSH_USER`, `$SSH_NAME`, `$PLUGIN_COMMAND_PREFIX` y el nombre del servicio para verificar que el usuario tiene acceso.

### 2. Mensaje de confirmacion

Si la verificacion es exitosa, se muestra:

```
-----> Service <service> exists
```

Mediante `dokku_log_info1`.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Argumento `$1` | Nombre del servicio a verificar |
| `PLUGIN_DATA_ROOT` | Fichero `config` | `$DOKKU_LIB_ROOT/services/postgres` |
| `PLUGIN_SERVICE` | Fichero `config` | `"Postgres"` (nombre legible del servicio) |
| `PLUGIN_COMMAND_PREFIX` | Fichero `config` | `"postgres"` |
| `SSH_USER` | Entorno / `$USER` | Usuario SSH actual, usado para la verificacion de permisos |
| `SSH_NAME` | Entorno / `"default"` | Nombre de la clave SSH, usado para la verificacion de permisos |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name` | Funcion principal de verificacion. Comprueba que el nombre no este vacio, que el directorio del servicio exista, y que el usuario tenga acceso al servicio |
| `auth_service_filter` | Filtra servicios segun permisos de usuario. Si existen plugins de autorizacion, invoca el trigger `user-auth-service` |
| `dokku_log_info1` | Muestra un mensaje informativo con el formato estandar de Dokku |

## Herramientas y dependencias externas

| Herramienta | Uso |
|-------------|-----|
| `plugn` | Solo si hay plugins de autorizacion instalados: ejecuta el trigger `user-auth-service` |

No se ejecutan comandos Docker en este subcomando.

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Se verifica la existencia del directorio del servicio |

No se modifica ningun fichero en el sistema.

## Triggers emitidos

| Trigger | Momento | Argumentos |
|---------|---------|------------|
| `user-auth-service` | Durante la verificacion (solo si hay plugins de autorizacion) | `$SSH_USER`, `$SSH_NAME`, `postgres`, `<service>` |
