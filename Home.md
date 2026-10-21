# Reto01 · Omni3 — Gestor Hogwarts

Esta Wiki documenta la entrega integrada en [`main` de Reto01-Omni3](https://github.com/dm2-ethazi/Reto01-Omni3/tree/main), preparada originalmente en `integration`. El proyecto reúne una API de alumnado distribuido y tres clientes. El prototipo histórico permanece en `prototipo/` como implementación distinta. La revisión JavaFX del 21/10/2026 corresponde a la base de código [`d8c26cb`](https://github.com/dm2-ethazi/Reto01-Omni3/commit/d8c26cbf5f430ad76754037d9aa492d28fac2f6a); las evidencias anteriores se conservan en el informe de integración.

## Repositorio de entrega

El código se encuentra en `https://github.com/dm2-ethazi/Reto01-Omni3.git` y esta documentación en el repositorio independiente `https://github.com/dm2-ethazi/Reto01-Omni3.wiki.git`. Ambos pertenecen al mismo proyecto; `.wiki` se intercala antes de `.git`.

```bash
git clone https://github.com/dm2-ethazi/Reto01-Omni3.wiki.git
```

La documentación general se mantiene en esta Wiki: portada y nueve apartados, con índice lateral y créditos al pie. No existe una copia duplicada en `docs/wiki`. El repositorio de código conserva los README, contratos e informes específicos. Los nombres `_Sidebar.md` y `_Footer.md` son los archivos especiales que GitHub usa para mostrar esos elementos en todas las páginas.

## Recorrido recomendado

1. [Descripción del proyecto](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/01-Descripcion-del-Proyecto): problema, objetivo y alcance.
2. [Arquitectura del sistema](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/02-Arquitectura-del-Sistema): esquema, responsabilidades y decisiones.
3. [Modelo de datos](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/03-Modelo-de-Datos): entidades, relaciones y datos almacenados o calculados.
4. [Backend](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/04-Backend): endpoints, validaciones, flujo, eventos y métricas.
5. [Persistencia de datos](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/05-Persistencia-de-Datos): motores, almacenamiento, recuperación e integridad.
6. [Ejecución del proyecto](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/06-Ejecucion-del-Proyecto): requisitos y arranque desde cero.
7. [Demo funcional](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/07-Demo-Funcional): casos, resultados esperados y guion de exposición.
8. [Problemas y mejoras](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/08-Problemas-y-Mejoras): dificultades y prioridades pendientes.
9. [Conclusión](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/09-Conclusion): aprendizajes y valoración técnica.

## Evidencias disponibles al 21/10/2026

| Componente | Resultado en este entorno |
|---|---|
| API y MariaDB | CRUD real con TestClient y contenedor aislado: `200, 200, 201, 200, 200, 204, 404`. |
| JavaFX | `mvn verify` correcto: 100 pruebas y JAR generado. Javadoc generado; Site omite un informe por incompatibilidad de plugins. Las cuatro vistas cargaron desde el JAR en ES/EU/EN. El equipo confirma pruebas manuales en dispositivos; Docker no se probó en esta revisión. |
| Android | El README del componente documenta APK, 17 pruebas unitarias, lint y 9 instrumentadas correctas el 21/10/2026; también recoge pruebas físicas del equipo. Sustituye el resultado incompleto del intento de integración anterior. |
| Unity | Importación batch con Editor 6000.3.25f1 correcta. El registro de integración no incluye una sesión Play; las pruebas manuales comunicadas por el equipo se recogen debajo. |
| Cinco motores a la vez | Pendiente: la rama principal no incluye esquemas y semillas compatibles para Oracle, H2, HSQLDB y Derby. |

El equipo confirma pruebas manuales en dispositivos. El [registro de validación manual](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/docs/manual-validation.md) recoge las pruebas físicas Android en Redmi Note 11 y Redmi Pad SE y la cobertura documentada del resto de comprobaciones.

Las evidencias de API y Unity proceden del [informe de integración del 20/10/2026](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/docs/integration-audit.md). La actualización Android procede de su [README versionado](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/gestorhogwartsmovil/README.md). La [revisión de JavaFX del 21/10/2026](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/docs/javafx-review.md) identifica el entorno de las comprobaciones posteriores, realizadas antes de esta corrección documental. Editar la Wiki no implica repetir pruebas.

El [contrato técnico de JavaFX](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/gestorhogwartsjavafx/docs/00-contrato-tecnico.md) exige funciones todavía pendientes. Su matriz diferencia requisitos originales e implementación; esta documentación no acredita que el cliente haya aprobado esos cambios de alcance.

La documentación describe el alcance implementado y sus límites. La demostración mínima reproducible utiliza MariaDB; el alcance de la prueba conjunta de los tres clientes debe detallarse y la puesta en marcha completa de cinco motores conserva los pendientes indicados en [demo](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/07-Demo-Funcional) y [mejoras](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/08-Problemas-y-Mejoras).
