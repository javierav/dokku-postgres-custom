# postgres:links

## Uso

```
dokku postgres:links <service>
```

## Descripcion

Lista todas las aplicaciones Dokku que estan enlazadas a un servicio PostgreSQL. Muestra los nombres de las aplicaciones, uno por linea. Si no hay aplicaciones enlazadas, el comando no produce ninguna salida.

## Flags y argumentos

| Argumento | Tipo | Obligatorio | Descripcion |
|-----------|------|-------------|-------------|
| `service` | string | Si | Nombre del servicio PostgreSQL del que listar los enlaces |

No acepta flags adicionales.

## Comandos ejecutados en el servidor

### 1. Verificacion del servicio

Se invoca `verify_service_name "$SERVICE"` para comprobar que el servicio existe y que el usuario tiene permisos.

### 2. Lectura del fichero LINKS

```bash
touch "$SERVICE_ROOT/LINKS"
cat "$SERVICE_ROOT/LINKS"
```

- Primero se ejecuta `touch` para asegurar que el fichero existe (creandolo vacio si no existe).
- Se verifica si el fichero tiene contenido. Si esta vacio, el comando retorna sin salida.
- Si tiene contenido, se muestra con `cat`, listando una aplicacion por linea.

## Variables utilizadas

| Variable | Origen | Contenido |
|----------|--------|-----------|
| `SERVICE` | Argumento `$1` | Nombre del servicio PostgreSQL |
| `SERVICE_ROOT` | Calculada | `$PLUGIN_DATA_ROOT/$SERVICE` |
| `LINKS_FILE` | Calculada | `$SERVICE_ROOT/LINKS` |
| `PLUGIN_DATA_ROOT` | Fichero `config` | `$DOKKU_LIB_ROOT/services/postgres` |

## Funciones internas invocadas

| Funcion | Descripcion |
|---------|-------------|
| `verify_service_name` | Verifica que el servicio existe y que el usuario tiene acceso |
| `service_links` | Funcion principal que lee y muestra el contenido del fichero LINKS |

## Herramientas y dependencias externas

| Herramienta | Uso |
|-------------|-----|
| `cat` | Lectura y salida del contenido del fichero LINKS |
| `touch` | Creacion del fichero LINKS si no existe |

No se ejecutan comandos Docker en este subcomando.

## Archivos del sistema de ficheros afectados

| Archivo | Operacion | Descripcion |
|---------|-----------|-------------|
| `$SERVICE_ROOT/LINKS` | Lectura (creacion si no existe) | Fichero que contiene los nombres de las aplicaciones enlazadas, una por linea. Se crea vacio con `touch` si no existe |
| `$PLUGIN_DATA_ROOT/$SERVICE/` | Lectura | Verificacion de existencia del directorio del servicio |

No se modifica el contenido de ningun fichero existente.

## Triggers emitidos

Este comando no emite ningun trigger de `plugn`.
