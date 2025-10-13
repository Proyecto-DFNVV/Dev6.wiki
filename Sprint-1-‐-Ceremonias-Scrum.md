# Sprint 1 – Ceremonias Scrum

## Sprint 1 Planning

* **Fecha:** 10/09/2025
* **Participantes:** Todo el equipo Dev6

### Objetivo del Sprint
Construir un prototipo navegable del sitio web (frontend) y establecer las bases del backend con conexión a la base de datos, con el fin de entregar un primer MVP funcional. El objetivo incluye la entrega del modelo relacional (`docs/schema.sql`).

### Historias de Usuario Seleccionadas (Sprint Backlog)

| ID | Título | Historia de Usuario | Story Points | Responsable |
| :--- | :--- | :--- | :--- | :--- |
| **HU-01** | Navegar sitio | Como Usuario, quiero navegar el sitio para explorar las propiedades. | 5 | Alejandro Corvalan |
| **HU-02** | Ver detalle de propiedades | Como Usuario, quiero ver el detalle de las propiedades para conocer más de ellas. | 2 | Valeria Ruzzi |
| **HU-03** | Formulario de contacto | Como Usuario, quiero enviar un formulario de contacto para comunicarme con un asesor. | 5 | Daniela Salvo |
| **HU-04** | Guardar favoritos | Como Usuario, quiero guardar propiedades favoritas para tener una lista de las que me gustan. | 3 | Gonzalo Velasco |
| **HU-05** | Ver reseñas | Como Usuario, quiero ver reseñas de propiedades para tener más confianza en la elección. | 2 | Jonathan Guillén |

**Enlace al Backlog Completo en Google Sheets:** [Product Backlog - Dev6](https://docs.google.com/spreadsheets/d/1Kp1DKsy8N1ubMoLdLvDve8G5GEpLTiSvWCnp-JkGc40/edit?pli=1&gid=1099442861#gid=1099442861)

### Guía de Estimación de Story Points (Escala 1-5)
*La estimación refleja complejidad y esfuerzo, no tiempo.*
* **1 Punto:** Tarea mínima, trivial y completamente entendida.
* **2 Puntos:** Tarea pequeña, pero requiere un poco más de trabajo que una de 1 punto.
* **3 Puntos:** Tarea mediana. Es la "medida estándar", bien definida y de complejidad moderada.
* **4 Puntos:** Tarea grande, con una complejidad considerable o varias partes móviles.
* **5 Puntos:** Tarea muy grande o compleja. Es el límite y una señal para considerar si puede dividirse en historias más pequeñas.

### Criterio de Éxito
Tener un prototipo navegable con listado de propiedades y un formulario de contacto funcional a nivel de backend (prueba por consola).

---
## Sprint Review

* **Fecha:** 14/09/2025
* **Participantes:** Todo el equipo.

### Entregables Mostrados
* Prototipo del sitio web con listado de propiedades funcional.
* Formulario de contacto operativo, enviando datos a la consola del backend.
* Documento `schema.sql` y diagramas de base de datos actualizados en la carpeta `/docs`.

### Observaciones y Decisiones
* **Observación:** Se detectó una ambigüedad en el manejo de fechas para contratos ("rescindido" vs. "finalizado").
* **Decisión:** Se acordó que "rescindido" requiere un campo de fecha propio. Esta modificación se planifica para el Sprint 2 para no alterar el alcance del Sprint 1.

---
## Sprint Retrospective

* **Fecha:** 15/09/2025

### Qué salió bien
* La comunicación del equipo a través de WhatsApp fue fluida y efectiva.
* Se logró un avance significativo en las funcionalidades principales del frontend, cumpliendo el objetivo principal.

### Qué mejorar
* **Proceso de Git:** Es fundamental adoptar el flujo de trabajo de `commits` desde la terminal y `Pull Requests` para la revisión de código, en lugar de subir archivos directamente. Se debe seguir la estructura de ramas (`develop`, `feature`).
* **Estimaciones:** Abandonar las estimaciones en horas y adoptar formalmente el uso de **Story Points** para reflejar la complejidad real de las tareas.
* **Sincronización de Documentación:** Se debe mantener una coherencia estricta entre el Backlog, el `IEEE830`, los `Issues` y la Wiki.