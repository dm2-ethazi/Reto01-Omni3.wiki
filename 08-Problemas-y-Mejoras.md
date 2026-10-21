# Problemas y mejoras

## Resueltos en `integration`

| Hallazgo verificable | Acción |
|---|---|
| Ramas con historias parcialmente independientes y archivos raíz en conflicto. | Rama huérfana y merges de dos padres para cada punta; proyectos conservados en directorios separados. |
| JavaFX no compilaba: `Screen.getVisualBounds()` devuelve `Rectangle2D`, pero `Ventanas.java` usaba `Bounds`. | Sustitución de tipo; 100 pruebas Maven correctas. |
| Android tenía un túnel ngrok fijo en `ApiClient.kt`. | URL desacoplada del cliente HTTP, configurable por Gradle/entorno y editable desde la interfaz; la rama actual conserva un túnel como valor inicial de compilación. |
| API sin esquema MariaDB en la rama principal. | DDL de `ALUMNOS` y `PATRONUS_IMG` montado en inicialización de un volumen nuevo. |

## Pendientes por prioridad

1. **Alta — cinco motores reproducibles.** Añadir DDL y datos coherentes para Oracle, H2, HSQLDB y Derby; probar `DB_ENGINES` completo. El SQL del prototipo usa `ESTUDIANTE` y no cumple este contrato.
2. **Alta — seguridad de la API.** Añadir autenticación y autorización antes de exposición pública; revisar los mensajes 503 que incorporan detalles de excepciones.
3. **Alta — consistencia multi motor.** PUT/DELETE pueden actualizar unas fuentes y fallar en otra; definir política de transacciones, idempotencia y recuperación.
4. **Media — validación de patronus.** PUT no comprueba que el nombre exista en `PATRONUS_IMG`; alinear con POST y valorar una FK física donde proceda.
5. **Media — pruebas integradas.** Crear CI con MariaDB efímera y pruebas de contratos JSON y clientes; documentar el entorno y los casos de las pruebas manuales en dispositivos confirmadas por el equipo, y automatizar el recorrido conjunto. La importación batch de Unity pasó una vez. El primer intento instrumentado Android de la integración falló por memoria; su README documenta después 9 pruebas correctas el 21/10/2026. Esa evidencia posterior no sustituye una prueba conjunta de los tres clientes contra esta instalación MariaDB.
6. **Media — configuración de producción.** URLs y credenciales por entorno, TLS, límites de acceso y configuración de imágenes reales. La URL de Android queda embebida en el APK al compilar.
7. **Alta — cumplimiento del contrato JavaFX.** Implementar control de concurrencia con estado previo, baja lógica de nuevos alumnos y las funciones de salud, conectores y sincronización, o incorporar cambios de requisitos aprobados por el cliente. La documentación actual diferencia esos requisitos de lo implementado y no acredita tal aprobación.
8. **Media — eventos y métricas.** Añadir registro estructurado y correlación de `request-id`, auditoría de cambios y métricas de peticiones, errores y latencia. Hoy existen registros de diagnóstico y estados HTTP, pero no un sistema de monitorización persistente ni alertas.
9. **Media — Maven Site.** Corregir la incompatibilidad de `maven-project-info-reports-plugin` y Doxia que omite `dependency-info`. `BUILD SUCCESS` no significa que se hayan generado todos los informes. La solución requiere editar el POM y repetir la generación.
10. **Media — accesibilidad JavaFX.** Añadir mnemónicos a Buscar, Limpiar, Nuevo alumno, Editar y Dar de baja; documentar la cobertura de teclado, tamaños mínimos, escalado e idiomas en las pruebas manuales del equipo y medir el contraste. Los tooltips y atajos existentes no acreditan todos esos puntos.

## Corrección documental local del 21/10/2026

Se ha incorporado la confirmación del equipo de pruebas manuales en dispositivos. Se han corregido las instrucciones de instalación de Maven, los enlaces a la entrega en `main`, el recuento de 150 claves por bundle, los créditos y la distinción entre pruebas realizadas y pendientes. La demo usa un identificador con el formato que acepta JavaFX. Se ha retirado la referencia a una copia inexistente en `docs/wiki` y se han anotado las diferencias con el contrato sin modificar sus requisitos originales. Esta edición no cambia código, configuración de compilación ni historial Git; los pendientes anteriores siguen abiertos.

No se atribuyen estas incidencias a experiencias personales del equipo. Son deducciones de código, compilaciones y pruebas ejecutadas durante la integración. Continuar: [conclusión](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/09-Conclusion).
