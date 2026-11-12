# Backend y API principal

Entrada: `proyecto_reto1.main:app`. Swagger en `/docs`, contrato JSON en `/openapi.json`. Todos los clientes acceden por HTTP. Las rutas `/students` son alias de `/alumnos`.

| Operación | Resultado esperado |
|---|---|
| `GET /health` | Identificación `reto=R01`, centrales, conectores y cola; estado general `ok` o `degraded`. |
| `GET /connectors` | Estado y conteo de cada origen. |
| `GET /connectors/h2/alumnos` | Lectura real de H2 sin confundirla con una consulta central. |
| `POST /sync` | Importa snapshots; acepta `origenes` e `ids` para un caso selectivo. |
| `GET /alumnos` | Activos desde MariaDB, con fallback SQLite. |
| `GET /alumnos?lectura=sqlite` | Activos desde SQLite, manteniendo el origen. |
| `GET /alumnos/{dni}` | Ficha y ETag; 404 si no existe o está inactiva. |
| `GET /patronus` | Catálogo admitido para las altas y ediciones. |
| `POST /alumnos` | 201; DNI, nombre y Patronus obligatorios. |
| `PUT /alumnos/{dni}` | 200 con `version` o `If-Match`; 409 si quedó obsoleto. |
| `DELETE /alumnos/{dni}` | 204 con versión; baja lógica para nuevos. |
| `GET /alumnos/{dni}/sync` | Seguimiento individual del refresco. |
| `GET /admin/refresh-queue` | Tareas pendientes o fallidas. |
| `POST /admin/refresh-queue/{seq}/retry` | Relanza una tarea fallida. |
| `POST /admin/retry` | Reintento administrativo global. |
| `GET /admin/coherence` | Conteos, huellas y divergencias de ambas centrales. |

Los ejemplos comunes usan **`Otter`**, presente en el catálogo inicial y en el seeder actual. Durante el arranque, `start-local.ps1` consulta `GET /patronus`. La demo envía `Otter` en el alta y comprueba que la API devuelve 201. El recorrido ejecutable está en [Demo funcional](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/07-Demo-Funcional) y es el mismo al que enlaza el README.

Validaciones: DNI de ocho cifras y letra mayúscula; nombre de 2–80 caracteres tras recortar espacios; sexo H/M/S o nulo; Patronus del catálogo en POST y PUT. Un histórico importado puede carecer de Patronus, aunque la semilla actual lo completa. PUT no permite cambiar ID, origen, tipo, casa ni activo.

Errores: 409 duplicado o conflicto, 422 datos inválidos, 428 versión ausente, 503 dependencia necesaria no disponible. Un alta nueva requiere MariaDB; no se acepta como escritura pendiente en SQLite. Si un origen cae, la escritura dirigida a él se rechaza y no se ejecuta al recuperarlo.

Cada respuesta lleva `request-id`. `/health` ofrece latencias, conteos, ocupación y tareas fallidas; `/admin/coherence` compara también contenido mediante SHA-256. Estos mecanismos permiten explicar la demo, pero no constituyen una plataforma externa de monitorización ni alertas.

[Contrato HTTP y comandos de pruebas](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/api/README.md)
