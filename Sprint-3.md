# Sprint 3 — Funcionalidades avanzadas

**Período:** 01/09/2026 al 05/10/2026  
**Responsable PM:** [Completar con el nombre correspondiente]

> El período incluye la instancia de mejora realizada durante los primeros días de octubre para completar los objetivos del Sprint 3.

## Objetivo del Sprint

Incorporar funcionalidades avanzadas a JuniorBridge, fortalecer la lógica de negocio, mejorar las validaciones y el manejo de errores, consolidar el uso de MongoDB e implementar notificaciones en tiempo real mediante WebSockets.

También se planificó avanzar en operaciones CRUD, pruebas, refactorización y documentación técnica.

---

## Actividades planificadas

- Completar operaciones CRUD pendientes.
- Consolidar MongoDB para los reportes de bugs.
- Implementar lógica de negocio con múltiples estados y actores.
- Incorporar validaciones y manejo de errores.
- Mejorar la experiencia de usuario.
- Implementar notificaciones en tiempo real.
- Incorporar Redis.
- Refactorizar el frontend.
- Agregar pruebas para las nuevas funcionalidades.
- Actualizar la documentación técnica.
- Realizar revisiones de código y requerimientos.

---

## Funcionalidades desarrolladas

### Estadísticas administrativas

- Integración del endpoint de estadísticas.
- Conexión de las estadísticas con la vista administrativa.
- Presentación de información general sobre usuarios, proyectos y reportes.
- Gestión de usuarios desde el dashboard administrativo.
- Incorporación de estadísticas sobre testers.

### Validaciones y manejo de errores

- Incorporación de validaciones y mensajes de error en formularios.
- Corrección del mensaje mostrado ante credenciales inválidas.
- Correcciones en variables de entorno y rutas.
- Ajustes en el flujo de autenticación OAuth.
- Validaciones y permisos sobre proyectos y postulaciones.
- Mensajes de confirmación y éxito para acciones importantes.

### Notificaciones en tiempo real

- Implementación de WebSockets.
- Incorporación de Django Channels.
- Incorporación de Redis.
- Desarrollo de la lógica de notificaciones en tiempo real.
- Creación de un hook del frontend para administrar la conexión.
- Integración de las notificaciones con el frontend.

### Reportes con MongoDB

- Migración de los reportes de bugs a MongoDB.
- Adaptación de la estructura de los reportes al modelo NoSQL.
- Modificación del frontend para consumir la nueva estructura.
- Pruebas de creación y persistencia de reportes.
- Correcciones en el formulario de reportes.
- Eliminación de mensajes de depuración innecesarios.

### Gestión de proyectos

- Ampliación de las operaciones CRUD.
- Gestión de estados del proyecto.
- Cierre del ciclo de proyectos.
- Integración del cierre del proyecto con el frontend.
- Incorporación del sistema de calificación al finalizar un proyecto.

### Gestión de postulaciones

- Ampliación del flujo de postulaciones.
- Visualización del detalle de una postulación.
- Retiro de postulaciones.
- Aceptación y rechazo por parte del emprendedor.
- Validación de permisos según el usuario y el proyecto.
- Correcciones en el manejo del rol Tester.

### Reputación y calificaciones

- Actualización de la reputación del Tester.
- Integración de la calificación con el cierre del proyecto.
- Validaciones para evitar calificaciones inválidas.
- Presentación de información de reputación en el frontend.

### Notificaciones por email

- Incorporación de notificaciones por email ante cambios relevantes.
- Integración de notificaciones con el flujo de postulaciones.
- Configuración inicial del servicio de correo.

### Refactorización y experiencia de usuario

- Reorganización del código del frontend.
- Corrección de imports.
- Ajustes en variables de entorno.
- Correcciones visuales.
- Correcciones en el flujo OAuth.
- Mejoras responsive.
- Incorporación de indicadores de carga.
- Mejora de mensajes y nombres mostrados al usuario.
- Incorporación de alertas de confirmación mediante SweetAlert.

---

## Arquitectura de notificaciones implementada

El flujo de notificaciones en tiempo real quedó conformado de la siguiente manera:

```text
Acción del usuario
→ Cambio en el backend
→ Generación de notificación
→ Redis
→ Django Channels
→ WebSocket
→ Hook del frontend
→ Actualización de la interfaz
```

Esta funcionalidad permite actualizar las notificaciones sin necesidad de recargar la página.

---

## Uso de MongoDB

MongoDB se consolidó como almacenamiento de los reportes de bugs debido a la naturaleza flexible de su información:

- Título y descripción.
- Pasos para reproducir.
- Severidad.
- Estado.
- Evidencias.
- Fecha de creación.
- Datos relacionados con la postulación.

PostgreSQL continuó utilizándose para almacenar usuarios, proyectos, postulaciones, notificaciones y calificaciones.

La separación entre PostgreSQL y MongoDB permitió utilizar cada tecnología de acuerdo con el tipo de información administrada.

---

## Proceso de negocio alcanzado

Al finalizar el sprint se encontraba implementado el siguiente proceso:

```text
Publicación del proyecto
→ Revisión administrativa
→ Aprobación o rechazo
→ Postulación de testers
→ Selección del tester
→ Ejecución del proyecto
→ Registro de reportes
→ Notificaciones en tiempo real
→ Cierre del proyecto
→ Calificación
→ Actualización de la reputación
```

Este flujo involucra a los roles Administrador, Emprendedor y Tester.

---

## Seguimiento del Sprint

### Seguimiento — 16/09/2026

- **Avances:** integración de estadísticas administrativas y correcciones en la configuración OAuth.
- **Problemas:** se detectó configuración duplicada en el flujo de autenticación social.
- **Decisiones:** centralizar la configuración y revisar las variables de entorno.
- **Próximos pasos:** incorporar validaciones y comenzar las notificaciones en tiempo real.

### Seguimiento — 20/09/2026

- **Avances:** implementación de WebSockets, Redis, hook de notificaciones y migración de reportes a MongoDB.
- **Problemas:** la integración de múltiples servicios aumentó la complejidad del entorno.
- **Decisiones:** utilizar Redis como soporte de Django Channels y mantener MongoDB para los reportes.
- **Próximos pasos:** estabilizar el frontend y verificar los flujos integrados.

### Seguimiento — 27/09/2026

- **Avances:** reorganización del frontend y correcciones en imports y variables de entorno.
- **Problemas:** se detectaron errores después de la reorganización.
- **Decisiones:** priorizar la estabilidad de los flujos existentes antes de incorporar nuevas funcionalidades.
- **Próximos pasos:** realizar correcciones visuales, revisar OAuth y validar el proceso completo.

### Revisión — 30/09/2026

- **Observaciones:** se identificó la necesidad de ampliar el CRUD, las validaciones, la lógica de negocio y las pruebas.
- **Decisión:** reorganizar las tareas y realizar una instancia de mejora.
- **Próximos pasos:** completar los puntos observados y registrar los cambios mediante Pull Requests.

### Cierre — 05/10/2026

- **Avances:** se ampliaron proyectos y postulaciones, se incorporaron validaciones, pruebas, cierre de proyectos, calificaciones, reputación y mejoras del frontend.
- **Resultado:** los objetivos principales del Sprint 3 quedaron cumplidos.
- **Próximos pasos:** iniciar la integración final, el despliegue y la preparación de la documentación del Sprint 4.

---

## Impedimentos y problemas encontrados

Durante el desarrollo se presentaron los siguientes inconvenientes:

- Complejidad de integrar Django Channels, Redis y WebSockets.
- Configuraciones diferentes de OAuth entre entornos.
- Errores de imports y variables de entorno después de reorganizar el frontend.
- Necesidad de adaptar el frontend al almacenamiento NoSQL.
- Concentración de actividades cerca de la fecha de revisión.
- Falta inicial de pruebas para algunas funcionalidades nuevas.
- Operaciones CRUD y validaciones que necesitaron ser ampliadas.

Las principales medidas adoptadas fueron:

- Corrección de configuraciones duplicadas.
- Revisión de variables de entorno.
- Eliminación de mensajes de depuración.
- Refactorización del frontend.
- Ampliación del CRUD de proyectos y postulaciones.
- Incorporación de validaciones y permisos.
- Incorporación de pruebas para reportes y MongoDB.
- Pruebas manuales de los flujos principales.
- Registro de cambios mediante Pull Requests.
- Reorganización de las tareas durante la instancia de mejora.

---

## Devolución de la cátedra

En la evaluación inicial del Sprint 3, la cátedra consideró que los objetivos previstos todavía no se encontraban completamente alcanzados.

La devolución reconoció como avances principales:

- La implementación de notificaciones mediante WebSockets.
- La incorporación de Django Channels y Redis.
- La integración del hook de notificaciones en el frontend.
- El almacenamiento de los reportes de bugs en MongoDB.
- La integración de PostgreSQL, MongoDB y Redis mediante Docker Compose.

Sin embargo, también se realizaron las siguientes observaciones:

- El backend había avanzado principalmente en WebSockets y MongoDB, pero todavía faltaba completar un CRUD nuevo.
- La lógica principal de negocio necesitaba mayor desarrollo.
- Faltaban validaciones y manejo de errores en la API.
- No se habían incorporado suficientes pruebas de backend para WebSockets y MongoDB.
- La mayoría de los commits se había concentrado en un solo integrante.
- Parte importante del trabajo se había realizado cerca de la fecha de entrega.
- Algunos integrantes no contaban todavía con aportes registrados durante el sprint.

Como indicación para completar el sprint, la cátedra solicitó:

- Completar el CRUD y el proceso principal de negocio.
- Incorporar validaciones y manejo de errores.
- Agregar pruebas para las nuevas funcionalidades.
- Distribuir las tareas entre los integrantes.
- Registrar los aportes mediante commits y Pull Requests.

---

## Instancia de recuperación

A partir de la devolución de la cátedra, el equipo reorganizó las tareas y realizó una instancia de recuperación entre el 01/10/2026 y el 05/10/2026.

Durante esta instancia se incorporaron:

- Ampliación del flujo de postulaciones.
- Detalle, retiro, aceptación y rechazo de postulaciones.
- Validaciones y permisos sobre los recursos.
- Ampliación del CRUD y de la gestión de estados de proyectos.
- Pruebas de creación de reportes y persistencia en MongoDB.
- Correcciones en el manejo de roles.
- Gestión de usuarios y estadísticas administrativas.
- Actualización de la reputación del Tester.
- Cierre del ciclo de proyectos.
- Sistema de calificación.
- Notificaciones por email.
- Correcciones del formulario de reportes.
- Mensajes de confirmación y éxito.
- Mejoras responsive, indicadores de carga y ajustes visuales.

Las actividades quedaron registradas mediante commits y Pull Requests integrados en `develop`.

---

## Resultado final del Sprint

La instancia de recuperación permitió responder a las observaciones realizadas por la cátedra y completar los requerimientos principales del Sprint 3.

Se amplió el CRUD, se completaron partes importantes del proceso de negocio, se incorporaron validaciones, permisos, manejo de errores y pruebas, y se distribuyeron las tareas entre los integrantes del equipo.

La revisión posterior fue favorable y permitió dar por finalizados los objetivos del sprint. Como próximos pasos quedaron la integración final, el despliegue, la documentación completa y la preparación de la demostración.

---

## Pendientes para el Sprint 4

- Preparar la aplicación para el despliegue.
- Configurar los servicios externos y las bases de datos en la nube.
- Completar la documentación del proyecto.
- Actualizar README y CHANGELOG.
- Completar Product Backlog, matriz de trazabilidad y Definition of Done.
- Realizar auditorías de accesibilidad.
- Incorporar filtros, búsquedas y paginación.
- Ampliar las pruebas automatizadas.
- Generar los reportes de cobertura.
- Preparar la demostración final.