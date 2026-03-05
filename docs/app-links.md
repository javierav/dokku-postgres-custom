# postgres:app-links

## Uso

```
dokku postgres:app-links <app>
```

## Descripcion

Lista todos los servicios Postgres que estan vinculados (linked) a una aplicacion determinada. Recorre todos los servicios existentes y comprueba sus archivos de enlaces para encontrar cuales estan asociados a la aplicacion proporcionada.

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `app` | string | Si | Nombre de la aplicacion de Dokku para la cual se quieren listar los servicios vinculados. Si se ejecuta dentro del contexto de una app, se puede utilizar `DOKKU_APP_NAME` como valor por defecto. |

## Comandos ejecutados en el servidor

Este subcomando no ejecuta ningun comando Docker ni comando shell externo directamente. Toda su logica se basa en la lectura de archivos del sistema de ficheros.

La operacion principal es:

1. Se itera sobre todos los servicios devueltos por `fn-services-list true` (lista filtrada por autorizacion del usuario).
2. Para cada servicio, se lee el archivo `LINKS` ubicado en `$PLUGIN_DATA_ROOT/$SERVICE/LINKS`.
3. Se compara cada linea del archivo LINKS con el nombre de la aplicacion proporcionada.
4. Si coincide, se imprime el nombre del servicio por stdout.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `APP` | Primer argumento posicional (`$1`) o `$DOKKU_APP_NAME` | Nombre de la aplicacion de Dokku |
| `SERVICE` | Iteracion sobre `fn-services-list true` | Nombre de cada servicio Postgres existente |
| `SERVICE_ROOT` | Calculada: `$PLUGIN_DATA_ROOT/$SERVICE` | Directorio raiz de datos del servicio, tipicamente `/var/lib/dokku/services/postgres/<servicio>` |
| `PLUGIN_DATA_ROOT` | Archivo `config`: equivale a `$POSTGRES_ROOT` | Directorio raiz de todos los servicios Postgres: `/var/lib/dokku/services/postgres` |
| `LINKED_APP` | Lectura linea a linea de `$SERVICE_ROOT/LINKS` | Nombre de una aplicacion vinculada al servicio |
| `DOKKU_APP_NAME` | Contexto de Dokku | Nombre de la app actual si el comando se ejecuta dentro del contexto de una app |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_app_name "$APP"` | Valida que la aplicacion existe en Dokku. Funcion proporcionada por el core de Dokku. |
| `service_app_links "$APP"` | Funcion principal definida en `common-functions`. Itera todos los servicios, lee sus archivos LINKS y muestra aquellos vinculados a la app. |
| `fn-services-list true` | Devuelve la lista de todos los servicios Postgres existentes, filtrada por autorizacion de usuario (a traves de `auth_service_filter`). Lista los directorios en `$PLUGIN_DATA_ROOT`. |
| `auth_service_filter` | Filtra los servicios segun permisos del usuario. Si no hay plugin de autorizacion, devuelve todos los servicios. Si existe un plugin `user-auth-service`, invoca el trigger `user-auth-service` para filtrar. |

## Herramientas y dependencias externas

- **bash**: Interprete de comandos donde se ejecuta el script.
- No se requiere Docker, psql ni ninguna otra herramienta externa para este subcomando.

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$PLUGIN_DATA_ROOT/$SERVICE/LINKS` | Lectura | Archivo de texto plano que contiene un nombre de aplicacion por linea. Se lee para cada servicio existente con el fin de determinar si la app esta vinculada. |

Ruta tipica: `/var/lib/dokku/services/postgres/<servicio>/LINKS`

## Triggers emitidos

Este subcomando no emite ningun trigger de plugn directamente.

Sin embargo, la funcion `fn-services-list true` puede invocar internamente el trigger `user-auth-service` (a traves de `auth_service_filter`) si existen plugins de autorizacion de usuario instalados, para filtrar los servicios a los que el usuario tiene acceso.
