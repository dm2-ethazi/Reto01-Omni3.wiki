# Feedback de documentación y límites

| Feedback del 23/10/2026 | Corrección documental actual | Cómo comprobarlo |
|---|---|---|
| Ejemplo con Patronus ausente del catálogo | Ejemplo común con `Otter`; se documenta la preparación de catálogo. | Demo de alta 201; sin Patronus y PUT inválido 422. |
| Dirección inicial Unity contradictoria | Ngrok es el valor inicial de escena/código; localhost vacío es un placeholder, no una selección automática. | README Unity y [Ejecución](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/06-Ejecucion-del-Proyecto). |
| No se podían preparar las cuatro fuentes | Se enlazan DDL, datos versionados, seeder y arranque completo. | Cuatro lecturas reales con sus conteos y DNI conocidos. |
| Prototipo mezclado con aplicación entregada | Entrada única `proyecto_reto1.main:app`; prototipo explícitamente histórico. | Rutas, tablas y configuración de `api/`. |
| Faltaba recorrido completo | [Demo compartida con README](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/docs/demo-adat.md): conector, ambas centrales y consulta posterior. | Cuatro fichas coincidentes y `/admin/coherence`. |
| Tests JavaFX usados como evidencia del conjunto | Evidencias separadas de API, demo HTTP, fallos y clientes gráficos. | 55 pruebas API correctas y 18 comprobaciones reales en esta revisión; 8 tests omitidos identificados. |

La wiki anterior describía el estado de octubre. Sus afirmaciones de que no había semillas, SQLite central, cola, control de versiones o validación de PUT ya no describen `main`. Los informes históricos conservan fecha y contexto; no se usan como instrucciones actuales.

Límites: la sincronización puede ser temporal; `FAILED` requiere intervención; las imágenes externas pueden fallar; Ngrok depende de un túnel activo. El [registro de clientes](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/docs/manual-validation.md) recoge las pruebas manuales y las capturas del 12/11. La demo HTTP de esa fecha se ejecutó sin reiniciar los servicios.

La revisión se limita a ADAT y documentación de ejecución: no reabre la evaluación de los clientes ya aprobados.
