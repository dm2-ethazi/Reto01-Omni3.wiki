# Modelo de datos

| Almacén | Tablas y función |
|---|---|
| Oracle, H2, HSQLDB y Derby | `ALUMNOS`: ID, nombre, apellido, sexo, Patronus, imagen y metadatos históricos. |
| MariaDB | `ALUMNOS`: nuevos y vista de históricos; `PATRONUS_IMG`: catálogo de nombres ingleses e imágenes. |
| SQLite central | `ALUMNOS`, `PATRONUS_IMG`, `OUTBOX` (reservas/refrescos durables), `SYNC_STATE` (seguimiento individual). |
| Android | Room, caché independiente en el dispositivo. |

La ficha central añade `origen`, `tipo`, `version`, `activo` y `actualizado_en`. El identificador es texto: los datos actuales usan DNI, y se conserva compatibilidad con UUID antiguos. `desde_cache` describe la procedencia de una lectura; `sincronizacion` y `sincronizado_en` exponen el estado del refresco. No convierten el origen del alumno en SQLite.

```mermaid
flowchart LR
  O[ALUMNOS en origen] -->|snapshot confirmado| M[ALUMNOS MariaDB]
  O -->|snapshot confirmado| S[ALUMNOS SQLite]
  Q[OUTBOX SQLite] -->|ALUMNO_ID| S
  E[SYNC_STATE SQLite] -->|ALUMNO_ID| S
  P[PATRONUS_IMG] -. validación de catálogo por API .-> M
```

Las flechas de seguimiento representan relaciones lógicas, no una afirmación de claves foráneas entre motores. POST exige Patronus del catálogo y PUT valida el Patronus si se proporciona. La baja de un nuevo conserva `activo=false` en las centrales; las consultas habituales lo excluyen y su DNI sigue reservado. La baja de un histórico elimina su registro en la fuente y conserva la marca inactiva central.

Los datos versionados de [database/origins/data](https://github.com/dm2-ethazi/Reto01-Omni3/tree/main/database/origins/data) contienen 985 alumnos del RAR normalizados en `alumnos.json`, cuatro CSV con metadatos y `patronus.json`. Se respetan los DNI del RAR. Los Patronus vacíos se completan mediante una asignación estable basada en UUID; esa asignación es de prueba y no una relación canónica del universo narrativo. El catálogo preparado reúne 152 nombres. Algunas imágenes no tienen URL y las externas dependen de su disponibilidad.

Los DDL de las fuentes están en [database/origins](https://github.com/dm2-ethazi/Reto01-Omni3/tree/main/database/origins); las tablas y migraciones centrales se implementan en [central_mariadb.py](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/api/src/proyecto_reto1/db/central_mariadb.py) y [sqlite.py](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/api/src/proyecto_reto1/db/sqlite.py).
