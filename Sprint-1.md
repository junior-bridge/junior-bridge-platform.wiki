# Sprint 1 — Fundamentos técnicos y documentales

## Objetivo del Sprint

Establecer los fundamentos técnicos y documentales de JuniorBridge, definiendo la arquitectura inicial del sistema, el modelo de datos, la estructura base del frontend y backend, la configuración del entorno de desarrollo con Docker y la planificación de calidad, riesgos y sostenibilidad requerida por la cátedra.

Durante esta etapa, el equipo transformó los requerimientos relevados en el Sprint 0 en una estructura técnica inicial. Se revisaron las Historias de Usuario priorizadas en el Product Backlog y los principales casos de uso para identificar dependencias y componentes críticos.

También se definieron la organización del repositorio, la estrategia de trabajo colaborativo y los documentos necesarios para acompañar el desarrollo del proyecto.

---

## Estimación del esfuerzo

El equipo utilizó Planning Poker con escala Fibonacci para estimar las tareas:

- 1 punto: complejidad baja.
- 3 puntos: complejidad baja-media.
- 5 puntos: complejidad media.
- 8 puntos: complejidad alta.
- 13 puntos: complejidad muy alta y necesidad de dividir la tarea.

Como referencia se tomó la implementación de la arquitectura base y la configuración de Docker, debido a su impacto sobre el resto del proyecto.

---

## Actividades planificadas

- Diseñar el modelo de datos inicial.
- Definir las entidades principales: Usuario, Proyecto, Postulación, Reporte de Bug y Calificación.
- Configurar el repositorio y la estrategia de ramas.
- Crear la estructura inicial del backend con Django y Django REST Framework.
- Crear la estructura inicial del frontend con React y Next.js.
- Configurar Docker y Docker Compose.
- Elaborar el Plan de Gestión de Riesgos.
- Elaborar el Plan de Gestión de Calidad.
- Desarrollar la Evaluación de Impacto Ambiental.
- Aplicar las 4R y definir medidas de eficiencia energética.
- Actualizar el Product Backlog.
- Crear la Matriz de Trazabilidad.
- Elaborar el Diagrama de Casos de Uso.
- Definir la Definition of Done.

---

## Definition of Done acordada

Una tarea se considera terminada cuando:

- Cumple los criterios de aceptación definidos.
- Se encuentra documentada.
- Fue integrada correctamente al repositorio.
- Fue revisada por al menos un integrante del equipo.
- No presenta conflictos pendientes.
- Cumple las convenciones de código y nomenclatura acordadas.
- Se encuentra actualizada en GitHub Projects.
- Puede ejecutarse correctamente en el entorno Docker definido por el equipo.

---

## Impedimentos y riesgos identificados

Se identificó como principal riesgo la disponibilidad horaria de algunos integrantes para mantener reuniones sincrónicas.

Como medida preventiva, el equipo acordó utilizar Discord, WhatsApp y GitHub Projects para sostener la comunicación y registrar el avance de las tareas.

También se detectó una curva de aprendizaje asociada a Docker, MongoDB y Redis. Para reducir este riesgo se planificaron pruebas tempranas, investigación y documentación compartida.

---

# Seguimiento del Sprint

## Seguimiento — 20/05/2026

- **Avances:** revisión de requerimientos, alcance del MVP, entidades principales y organización inicial del Product Backlog.
- **Decisiones:** utilizar Django y DRF para el backend, Next.js para el frontend, PostgreSQL como base relacional y MongoDB para los reportes de bugs.
- **Problemas:** no se registraron impedimentos.
- **Próximos pasos:** avanzar con la arquitectura y el modelo de datos.

## Seguimiento — 27/05/2026

- **Avances:** definición de la arquitectura, estructura de carpetas, repositorio y estrategia de ramas.
- **Decisiones:** adoptar ramas `main`, `develop` y ramas de trabajo; utilizar Pull Requests antes de integrar cambios.
- **Problemas:** algunos integrantes presentaron dificultades iniciales con Docker.
- **Próximos pasos:** documentar la instalación y realizar pruebas compartidas del entorno.

## Seguimiento — 03/06/2026

- **Avances:** elaboración del diagrama de casos de uso, Matriz de Trazabilidad, Definition of Done y documentos de calidad.
- **Decisiones:** relacionar requisitos, casos de uso e Historias de Usuario, e incorporar revisiones cruzadas.
- **Problemas:** no se registraron nuevos impedimentos.
- **Próximos pasos:** revisar los entregables y cerrar la documentación del sprint.

## Seguimiento — 10/06/2026

- **Avances:** revisión final de la documentación, Product Backlog, cronograma y arquitectura.
- **Decisiones:** aprobar la arquitectura inicial y orientar el Sprint 2 hacia autenticación y primeros endpoints.
- **Problemas:** no se registraron impedimentos.
- **Próximos pasos:** iniciar el desarrollo funcional del backend y frontend.

---

## Resultados del Sprint

Durante el Sprint 1 se completaron los siguientes entregables:

- Arquitectura general inicial.
- Modelo de datos inicial.
- Estructura base del frontend y backend.
- Configuración inicial de Docker y Docker Compose.
- Repositorio y estrategia de ramas.
- Plan de Gestión de Riesgos.
- Plan de Gestión de Calidad.
- Evaluación de Impacto Ambiental.
- Aplicación de las 4R.
- Diagrama de Casos de Uso.
- Product Backlog actualizado.
- Definition of Done.
- Matriz de Trazabilidad.

---

## Pendientes para el siguiente Sprint

- Implementar el modelo de usuarios.
- Desarrollar el registro y el inicio de sesión.
- Incorporar autenticación y permisos por rol.
- Crear los primeros endpoints de la API.
- Conectar las primeras vistas del frontend con el backend.
- Continuar actualizando la documentación y la trazabilidad.

---

## Cierre del Sprint

El Sprint 1 permitió establecer una base técnica y organizativa para JuniorBridge. El equipo logró definir la arquitectura, las tecnologías principales, la estrategia de trabajo y los documentos necesarios para comenzar el desarrollo funcional.

Los riesgos técnicos relacionados con las nuevas tecnologías quedaron identificados y se definieron medidas de mitigación para los siguientes sprints.