# Arquitectura del sistema

```mermaid
flowchart LR
  J[JavaFX] -->|HTTP JSON| A[API FastAPI]
  U[Unity] -->|HTTP JSON| A
  D[Android] -->|HTTP JSON| A
  D <--> R[Room local del móvil]
  A --> S[Servicio de alumnado e integración]
  S --> M[MariaDB central]
  S --> Q[SQLite central y OUTBOX]
  S --> O[Oracle / H2 / HSQLDB / Derby]
  Q --> W[Worker de refrescos]
  W --> M
  W --> Q
```

| Capa | Código | Responsabilidad |
|---|---|---|
| Clientes | `gestorhogwartsjavafx/`, `gestorhogwartsmovil/`, `Omni3_Hogwarts_Unity/` | Interfaz y llamadas HTTP; ninguna conexión directa a las bases del servidor. |
| Rutas | `api/src/proyecto_reto1/api/alumnos.py` | Validar entrada HTTP, versiones y respuestas. |
| Servicio | `api/src/proyecto_reto1/services/alumnos.py` | Importación, fuente autoritativa, concurrencia, reservas y refrescos. |
| Repositorios | `api/src/proyecto_reto1/db/` | SQL parametrizado, transacciones y adaptación de cada motor. |
| Arranque | `scripts/start-local.ps1`, `scripts/seed-origins.py` | Preparar configuración, tablas/datos y comprobar la instalación. |

Oracle usa `oracledb`, MariaDB PyMySQL, y H2/HSQLDB/Derby JDBC mediante JayDeBeApi/JPype. El protocolo común y el repositorio JDBC reutilizan operaciones entre motores.

En una importación, la API lee el origen, adapta su ficha y registra el refresco de las centrales. Las consultas habituales leen MariaDB; si falla, consultan SQLite. `GET /alumnos?lectura=sqlite` permite verificar explícitamente esa copia, conservando el `origen` original.

Las escrituras se confirman en su fuente autoritativa y después se propagan. El worker replica datos confirmados; no ejecuta posteriormente escrituras rechazadas contra fuentes caídas. No existe una transacción distribuida: la coherencia puede ser temporal y su estado se expone por HTTP.

[Detalle de recuperación](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/05-Persistencia-de-Datos) · [Código de la API](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/api/README.md)
