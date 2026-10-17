Como equipo definimos las condiciones mínimas que debe cumplir a nivel global, cualquier historia de usuario para considerarse terminada:

# Definition of Done

Como equipo definimos las condiciones mínimas que debe cumplir una historia de usuario, tarea o corrección para considerarse terminada.

## Funcionalidad

- [ ] El desarrollo cumple los criterios de aceptación definidos.
- [ ] Se probaron el caso esperado, los datos inválidos y los escenarios sin autorización cuando corresponda.
- [ ] La funcionalidad fue validada en el entorno local mediante Docker Compose.
- [ ] No afecta negativamente funcionalidades existentes.

## Calidad y pruebas

- [ ] Se incorporaron o actualizaron pruebas automatizadas cuando corresponde.
- [ ] La suite relacionada y las pruebas de regresión se ejecutaron correctamente.
- [ ] El código supera las validaciones aplicables de lint, tipos y configuración del framework.
- [ ] Se revisaron autenticación, autorización y permisos para los recursos protegidos.
- [ ] Los defectos detectados fueron corregidos o registrados mediante Issues.

## Backend y datos

- [ ] Los endpoints nuevos o modificados están documentados mediante Swagger/OpenAPI.
- [ ] Las migraciones necesarias fueron creadas, aplicadas y verificadas.
- [ ] Los cambios fueron probados utilizando el motor de base de datos definido para el proyecto.
- [ ] Las variables de entorno nuevas están documentadas en `.env.example` sin exponer información sensible.

## Frontend y accesibilidad

- [ ] El frontend mantiene la estructura visual y los componentes definidos por el equipo.
- [ ] La interfaz posee validaciones y mensajes comprensibles.
- [ ] Se revisaron los criterios básicos de accesibilidad aplicables.
- [ ] La funcionalidad puede utilizarse en los tamaños de pantalla definidos para el proyecto.

## Documentación y trazabilidad

- [ ] El cambio está relacionado con una Issue, historia de usuario o tarea.
- [ ] La documentación afectada fue actualizada.
- [ ] La tarea se encuentra actualizada en el tablero Kanban.
- [ ] Los commits poseen mensajes descriptivos y respetan la convención acordada.

## Integración y revisión

- [ ] El código fue revisado por al menos un compañero mediante Pull Request.
- [ ] No existen conflictos pendientes con `develop`.
- [ ] La rama fue integrada siguiendo el flujo `rama de trabajo → develop → main`.
- [ ] Antes de una entrega, el funcionamiento fue validado en el entorno desplegado.