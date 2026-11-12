# Descripción del proyecto

**R01 · Omni3 / Gestor Hogwarts** reúne una API Python y tres clientes HTTP: JavaFX gestiona alumnado; Android consulta y conserva una caché Room; Unity busca y presenta fichas e imágenes. Esta revisión documental corresponde a `main`, a 12/11/2026, y atiende el feedback de documentación del 23/10/2026.

La aplicación principal es **`api/src/proyecto_reto1/main.py`**, entrada `proyecto_reto1.main:app`. Integra Oracle/Ravenclaw, H2/Hufflepuff, HSQLDB/Slytherin y Derby/Gryffindor. MariaDB conserva nuevos y una vista central de históricos; SQLite central mantiene una copia de lectura y una cola persistente. Room Android es otra base, situada en el cliente.

El flujo evaluable es leer mediante un conector, importar a MariaDB y SQLite y consultar después por la API. Basta demostrar casos seleccionados: no se exige replicar íntegramente las cuatro fuentes. El arranque de demo importa los 985 históricos por comodidad.

La referencia aceptada es la **propuesta v6**, según la confirmación del equipo. Sus reglas de persistencia, concurrencia y fallos se documentan en [Backend](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/04-Backend) y [Persistencia](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/05-Persistencia-de-Datos).

`prototipo/` conserva otra implementación, con backend, infraestructura y tablas propios (`ESTUDIANTE`). No se ejecuta ni se necesita en esta instalación. Sus tests y funciones no prueban el funcionamiento de `api/`. Tampoco se usa `main_tareas.py` como entrada del servicio principal.

Empieza por [Ejecución](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/06-Ejecucion-del-Proyecto) y continúa con la [demo con datos conocidos](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/07-Demo-Funcional).
