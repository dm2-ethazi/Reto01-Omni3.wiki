# Reto01 · Omni3 — Gestor Hogwarts

Wiki de la aplicación principal en [`main`](https://github.com/dm2-ethazi/Reto01-Omni3/tree/main), actualizada el **12/11/2026** para atender el feedback documental del 23/10/2026. La referencia aceptada es la propuesta v6. `prototipo/` es una implementación histórica independiente.

## Recorrido recomendado

1. [Descripción](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/01-Descripcion-del-Proyecto): alcance y aplicación principal.
2. [Arquitectura](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/02-Arquitectura-del-Sistema): clientes HTTP, servicio y repositorios.
3. [Modelo de datos](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/03-Modelo-de-Datos): fuentes, centrales y cola.
4. [Backend](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/04-Backend): rutas, validaciones y concurrencia.
5. [Persistencia](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/05-Persistencia-de-Datos): DDL, semillas, recuperación y datos persistentes.
6. [Ejecución](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/06-Ejecucion-del-Proyecto): instalación limpia y direcciones de clientes.
7. [Demo funcional](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/07-Demo-Funcional): datos conocidos, comandos y resultados esperados.
8. [Feedback y límites](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/08-Problemas-y-Mejoras): correspondencia con las observaciones del profesor.
9. [Conclusión](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/09-Conclusion): alcance de lo demostrado.

## Qué se ha comprobado en esta revisión

- API principal: **55 pruebas correctas y 8 omitidas** (perfil de integración no activado).
- Demo HTTP real: **18 comprobaciones correctas**, incluidas las cuatro fuentes, importación, ambas centrales, validación, conflicto y baja lógica.
- Estado: Oracle 203, H2 212, HSQLDB 267, Derby 303; centrales disponibles y coherentes en la instalación revisada.
- Las caídas y el reinicio no se repitieron hoy. Se incluye el procedimiento y se enlaza la evidencia histórica con su fecha.
- El equipo ha probado JavaFX, Android y Unity. Las [cinco capturas de validación](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/Capturas-de-validacion) documentan la carga de las fuentes, el estado R01 en JavaFX, el registro de Aamir en JavaFX y Android y la búsqueda de Luna en Unity.

[Informe de demo](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/docs/evidence/wiki-demo-adat-2026-11-12.json) · [README principal](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/README.md) · [README API](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/api/README.md) · [Registro manual](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/docs/manual-validation.md)

La wiki se versiona en `https://github.com/dm2-ethazi/Reto01-Omni3.wiki.git`. La demo también se conserva en `docs/demo-adat.md` para que el README y esta wiki utilicen el mismo recorrido. Las credenciales y los archivos privados de la instalación no se publican.
