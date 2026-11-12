# Persistencia y preparación de las cuatro fuentes

Levantar contenedores no basta: **el seeder crea/prepara `ALUMNOS`, carga los datos versionados y verifica su lectura**. No se necesitan los archivos originales de Downloads ni el SQL de `prototipo/`.

| Fuente | Casa | DDL compatible | Datos esperados en instalación limpia |
|---|---|---|---:|
| Oracle | Ravenclaw | [oracle.sql](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/database/origins/oracle.sql) | 203 |
| H2 | Hufflepuff | [h2.sql](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/database/origins/h2.sql) | 212 |
| HSQLDB | Slytherin | [hsqldb.sql](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/database/origins/hsqldb.sql) | 267 |
| Derby | Gryffindor | [derby.sql](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/database/origins/derby.sql) | 303 |

Archivos necesarios: [compose.yaml](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/compose.yaml), [semillas](https://github.com/dm2-ethazi/Reto01-Omni3/tree/main/database/origins/data), [seed-origins.py](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/scripts/seed-origins.py), [plantilla compartida](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/api/.env.demo.example) y [local-environment.py](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/scripts/local-environment.py). MariaDB inicializa su esquema desde [01_schema.sql](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/database/mariadb/01_schema.sql) en volúmenes nuevos; la API prepara/migra sus columnas centrales al arrancar.

La [instalación completa](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/06-Ejecucion-del-Proyecto) ejecuta todos esos pasos. Para repetir únicamente la preparación de fuentes desde la raíz, tras haber creado el entorno compartido:

```powershell
$local = Get-Content api/data/local-environment.json -Raw | ConvertFrom-Json
docker compose --env-file $local.env_file -p $local.compose_project up -d --wait --wait-timeout 240
& api/.venv/Scripts/python.exe scripts/seed-origins.py --env-file $local.env_file
if ($LASTEXITCODE -ne 0) { throw 'No se completó la preparación de fuentes.' }
Invoke-RestMethod http://127.0.0.1:8000/connectors
```

El seeder informa `lectura=203/212/267/303` según el motor. Es repetible y conserva ediciones; los conteos pueden variar si se han hecho bajas o altas de históricos. La migración de UUID antiguos se completa mediante `start-local.ps1`, que también retira sus copias centrales obsoletas e importa los DNI actuales. No usar el seeder aislado como sustituto de ese proceso de migración.

El cargador vuelve a insertar los históricos de semilla ausentes del origen. Si se ha dado de baja uno de esos históricos, su copia central inactiva puede causar un conflicto en la siguiente importación. Para reiniciar una instalación usada y comprobar lo que conserva, sigue el apartado de persistencia de la demo antes de volver a ejecutar el cargador.

La instalación compartida conserva `local.env` y `central.sqlite3` en `%LOCALAPPDATA%/Omni3/R01/`; el proyecto Compose es `r01-adat-validation`. Otros clones reutilizan las credenciales verificadas y la misma SQLite. No regenerar claves sobre volúmenes existentes. `api/data/local-environment.json` indica las rutas efectivas sin publicar contraseñas.

Antes de escribir, la API reserva en SQLite una tarea `PREPARED`. Tras confirmar la fuente, pasa a `PENDING` y refresca las copias. Las reservas abandonadas se recuperan consultando el estado real del origen. Cinco fallos automáticos dejan `FAILED`; un reintento administrativo puede relanzarla. La cola es persistente y tiene capacidad limitada; si no puede reservar, rechaza la escritura antes de tocar la fuente.

Si MariaDB cae, las consultas usan SQLite y devuelven `desde_cache=true` y `X-Data-Source: sqlite-cache`. Los nuevos no admiten escrituras durante esa caída. Un histórico confirmado en su origen puede conservar un refresco pendiente hacia MariaDB. No se promete atomicidad entre bases.

Conservar los volúmenes y SQLite al reiniciar. No usar `docker compose down -v` como paso de instalación o recuperación: elimina los datos que se quiere demostrar que persisten. La [demo](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/07-Demo-Funcional) distingue la prueba de reinicio de las pruebas de caída.
