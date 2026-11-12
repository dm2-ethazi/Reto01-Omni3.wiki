# Capturas de validación del 12 de noviembre de 2026

### Arranque y carga de las fuentes

La terminal muestra los cinco contenedores en estado Healthy y un catálogo de 152 Patronus. El cargador inserta y vuelve a leer 203 alumnos en Oracle, 212 en H2, 267 en HSQLDB y 303 en Derby. La última línea visible anuncia el comienzo de la importación a las centrales.

![Arranque y carga de las fuentes](https://raw.githubusercontent.com/wiki/dm2-ethazi/Reto01-Omni3/evidence/arranque-fuentes.png)

### Estado de la API en JavaFX

En System status, JavaFX muestra el identificador R01, el estado OK y la hora de respuesta del servidor (19:25:24 UTC).

![Estado de la API en JavaFX](https://raw.githubusercontent.com/wiki/dm2-ethazi/Reto01-Omni3/evidence/javafx-estado.png)

### Alumnado en JavaFX

Con All sources seleccionado, la tabla muestra 985 alumnos. La primera fila corresponde a Aamir Loonat (`10000000Z`), de Gryffindor, con el Patronus Mastiff y origen Derby.

![Alumnado en JavaFX](https://raw.githubusercontent.com/wiki/dm2-ethazi/Reto01-Omni3/evidence/javafx-alumnos.png)

### Alumnado en Android

A las 20:07 la aplicación muestra 986 alumnos cargados e indica un 100 % de coincidencia entre el servidor y su caché SQLite. La primera fila muestra el mismo DNI y nombre de Aamir que JavaFX. El total corresponde a la consulta de cada captura.

![Alumnado en Android](https://raw.githubusercontent.com/wiki/dm2-ethazi/Reto01-Omni3/evidence/android-alumnos.jpg)

### Búsqueda por nombre en Unity

La búsqueda `luna` devuelve una alumna. La ficha muestra a Luna Scamander (née Lovegood), de Ravenclaw, con el Patronus Hare y su imagen. El campo de la API contiene `https://curator-caliber-magma.ngrok-free.dev`.

![Búsqueda por nombre en Unity](https://raw.githubusercontent.com/wiki/dm2-ethazi/Reto01-Omni3/evidence/unity-luna.png)

## Comprobación desde un clon nuevo · 12/11/2026

Se clonó `main` en `comprobacion-final` (commit `d39f014`) y se ejecutó el bloque completo del README para Windows. Se crearon el entorno Python y el JAR de JavaFX. El arranque reutilizó la configuración, los datos y la API local de la instalación compartida. Los cuatro orígenes sumaron 985 históricos ya existentes. JavaFX recibió el estado R01/OK y se cerró tras capturar su ventana.

El recorrido manual verificó los cuatro DNI conocidos en MariaDB y SQLite. La demo HTTP completó 18 comprobaciones y conservó el alumno de prueba con baja lógica. Pytest registró 55 pruebas aprobadas, 8 omitidas y un aviso. Esta ejecución cubre el arranque y la demo ordinaria. Las pruebas de caída y reinicio quedan fuera de esta ejecución.

La imagen de JavaFX captura la ventana abierta por este clon. Las demás imágenes muestran los registros de salida de esta ejecución.

![Clon y servicios existentes](https://raw.githubusercontent.com/wiki/dm2-ethazi/Reto01-Omni3/evidence/clon/01-clon.png)

![Instalación y artefactos de JavaFX](https://raw.githubusercontent.com/wiki/dm2-ethazi/Reto01-Omni3/evidence/clon/02-instalacion.png)

![Preparación de fuentes y arranque](https://raw.githubusercontent.com/wiki/dm2-ethazi/Reto01-Omni3/evidence/clon/03-fuentes.png)

![Respuesta R01 en JavaFX](https://raw.githubusercontent.com/wiki/dm2-ethazi/Reto01-Omni3/evidence/clon/05-javafx.png)

![Consultas y demo HTTP](https://raw.githubusercontent.com/wiki/dm2-ethazi/Reto01-Omni3/evidence/clon/04-demo.png)

![Resultado de pytest](https://raw.githubusercontent.com/wiki/dm2-ethazi/Reto01-Omni3/evidence/clon/06-tests.png)

[Registros completos e informe HTTP del clon](https://github.com/dm2-ethazi/Reto01-Omni3/tree/main/docs/evidence/clon)
