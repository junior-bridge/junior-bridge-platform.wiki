# Sprint 1 - Planning

## Registro y Novedades del Equipo

### Objetivo del Sprint

Establecer los fundamentos técnicos y documentales de JuniorBridge, definiendo la arquitectura inicial del sistema, el modelado de datos, la estructura base del frontend y backend, la configuración del entorno de desarrollo con Docker y la planificación de calidad, riesgos y sostenibilidad exigida por la cátedra.

Durante esta etapa, el equipo se enfocó en transformar los requerimientos relevados durante el Sprint 0 en una estructura técnica concreta. Se revisaron las Historias de Usuario priorizadas en el Product Backlog y se analizaron los principales casos de uso del sistema para identificar dependencias y componentes críticos.

Se definieron los modelos iniciales de la base de datos, la arquitectura general del proyecto, la organización del repositorio y la estrategia de trabajo colaborativo basada en Git Flow. También se inició la elaboración de la documentación requerida para la primera entrega, incluyendo gestión de riesgos, calidad, impacto ambiental, matriz de trazabilidad y diagrama de casos de uso.

Las funcionalidades de mayor complejidad técnica fueron divididas en subtareas para facilitar su planificación en futuros sprints, manteniendo el foco de este sprint en la construcción de la base sobre la cual evolucionará el sistema.

### Estimación del esfuerzo

El equipo realizó la estimación de las tareas utilizando la técnica de Planning Poker con escala Fibonacci.

Se definieron las siguientes equivalencias:

* 1 punto → Baja complejidad
* 3 puntos → Complejidad baja-media
* 5 puntos → Complejidad media
* 8 puntos → Alta complejidad
* 13 puntos → Muy alta complejidad (requiere división en subtareas)

Como referencia principal se tomó la implementación de la arquitectura base y la configuración de Docker, debido a su impacto sobre el resto del proyecto.

### Actividades planificadas

* Diseño del modelo de datos inicial.
* Definición de entidades principales: Usuario, Proyecto, Postulación, Reporte de Bug y Calificación.
* Configuración del repositorio GitHub y estrategia de ramas.
* Estructuración inicial del backend con Django y Django REST Framework.
* Estructuración inicial del frontend con React y Next.js.
* Configuración de Docker y Docker Compose.
* Elaboración del Plan de Gestión de Riesgos.
* Elaboración del Plan de Gestión de Calidad.
* Desarrollo de la Evaluación de Impacto Ambiental (EIA).
* Aplicación de las 4R y definición de medidas de eficiencia energética.
* Actualización del Product Backlog y Matriz de Trazabilidad.

### Impedimentos identificados

Se detectó como principal riesgo la disponibilidad horaria de algunos integrantes para reuniones sincrónicas. Como medida preventiva, el equipo acordó reforzar la comunicación mediante Discord, WhatsApp y GitHub Projects para garantizar la continuidad del trabajo colaborativo.

También se identificó la curva de aprendizaje asociada a algunas tecnologías del stack (Docker, MongoDB y Redis), por lo que se planificaron actividades de investigación y pruebas tempranas para reducir riesgos futuros.

---

## 05/06/2026 - Finalización de la Sprint Planning

Con la participación de todo el equipo se completó la planificación del Sprint 1.

Se definieron los entregables correspondientes a la primera etapa del proyecto:

* Arquitectura general del sistema.
* Modelado inicial de base de datos.
* Plan de Gestión de Riesgos.
* Plan de Gestión de Calidad.
* Evaluación de Impacto Ambiental.
* Aplicación de las 4R.
* Diagrama de Casos de Uso.
* Product Backlog actualizado.
* Definition of Done.
* Matriz de Trazabilidad de Requisitos.

Asimismo, se distribuyeron responsabilidades según los perfiles de cada integrante y se acordaron los criterios mínimos para considerar una tarea como finalizada.

### Definition of Done acordada

Una tarea se considera terminada cuando:

* Cumple los criterios de aceptación definidos.
* Se encuentra documentada.
* Fue integrada correctamente al repositorio.
* Posee revisión por al menos un integrante del equipo.
* No presenta conflictos pendientes.
* Cumple las convenciones de código y nomenclatura acordadas.
* Se encuentra actualizada en GitHub Projects.
* Puede ejecutarse correctamente en el entorno Docker definido por el equipo.
