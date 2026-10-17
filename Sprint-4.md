# Sprint 4 — Integración y despliegue

**Período:** 01/10/2026 al 17/10/2026  

## Objetivo del Sprint

Completar la integración de JuniorBridge, preparar una versión desplegable, ampliar las pruebas automatizadas, realizar la auditoría de accesibilidad y finalizar la documentación necesaria para la demostración del producto.

---

## Actividades planificadas

- Completar las funcionalidades pendientes.
- Atender las observaciones del Sprint 3.
- Preparar el proyecto para despliegue.
- Configurar bases de datos y servicios externos.
- Incorporar paginación, filtros y búsqueda.
- Implementar recuperación de contraseña y emails.
- Incorporar carga y exportación de archivos.
- Ampliar las pruebas automatizadas.
- Realizar una auditoría de accesibilidad.
- Completar la documentación y preparar la demo.

---

## Principales resultados

### Funcionalidades

- Recuperación segura de contraseña.
- Emails transaccionales.
- Landing page.
- Carga de imágenes de perfil y evidencias.
- Google PageSpeed Insights como API externa.
- Paginación de usuarios y proyectos.
- Filtros por texto y fecha.
- Exportación de reportes en CSV, Excel y PDF.
- Mejoras en dashboards, postulaciones, reputación y notificaciones.

### Despliegue

- PostgreSQL configurado en Supabase.
- MongoDB configurado en MongoDB Atlas.
- Backend preparado para Render.
- Frontend preparado para Vercel.
- Configuración de CORS, CSRF, cookies, OAuth y WebSockets para producción.
- Ejecución local mediante Docker Compose.

### Calidad

- Suite de pruebas del backend.
- Pruebas de API con Postman y Newman.
- Pruebas E2E con Playwright y Page Object Model.
- Reporte de cobertura.
- Auditorías de accesibilidad con Lighthouse.
- Issues y casos de prueba para los problemas detectados.

---

## Seguimiento del Sprint

### Seguimiento — 01/10 al 05/10

- Se completó la instancia de mejora correspondiente al Sprint 3.
- Se ampliaron proyectos, postulaciones, calificaciones y reputación.
- Se incorporaron validaciones, pruebas y mejoras del frontend.

### Seguimiento — 09/10 al 14/10

- Se implementaron recuperación de contraseña, emails, landing page, API externa, filtros y paginación.
- Se configuraron Supabase, MongoDB Atlas y almacenamiento de imágenes.
- Se preparó la aplicación para su despliegue.

### Seguimiento — 15/10 al 17/10

- Se ampliaron las pruebas de backend, API y E2E.
- Se generaron reportes de cobertura y accesibilidad.
- Se corrigieron problemas de CORS, CSRF, cookies, OAuth, migraciones y WebSockets en producción.

---

## Problemas técnicos y medidas aplicadas

| Problema detectado | Impacto observado | Corrección aplicada | Resultado |
|---|---|---|---|
| El frontend desplegado en Vercel no podía autenticarse correctamente contra el backend de Render. | El navegador mostraba errores de CORS, CSRF o `Failed to fetch`, aunque el login funcionaba localmente. | Se parametrizaron `ALLOWED_HOSTS`, `CORS_ALLOWED_ORIGINS`, `CSRF_TRUSTED_ORIGINS` y la URL del frontend. También se ajustaron las cookies para conexiones HTTPS y se configuró el proxy de Next.js. | El frontend puede consumir la API desplegada y mantener la sesión del usuario. |
| Google y GitHub OAuth funcionaban de forma diferente en local y producción. | Se producían errores al iniciar sesión, aplicaciones sociales inexistentes, asignaciones incorrectas de rol y bucles de redirección. | Se automatizó la creación de las aplicaciones sociales, se configuró `django.contrib.sites`, se corrigieron los adaptadores de OAuth y se utilizaron URLs de retorno definidas mediante variables de entorno. | El flujo OAuth puede adaptarse al dominio local o productivo sin modificar el código. |
| Las conexiones WebSocket no podían depender de las cookies utilizadas por la API entre dominios diferentes. | Las notificaciones podían funcionar localmente, pero fallaban al conectar frontend y backend desplegados. | Se implementaron tickets temporales de un solo uso para autenticar la conexión WebSocket y se configuró dinámicamente la URL de conexión. | Las notificaciones pueden establecer una conexión autenticada sin exponer el JWT en la URL. |
| El historial de migraciones de `django.contrib.sites` y `django-allauth` era inconsistente. | El backend no podía iniciar porque `socialaccount.0001_initial` figuraba aplicada antes de su dependencia `sites.0001_initial`. | Se incorporaron migraciones correctivas, se revisó el orden de inicialización y se ajustó el comando de arranque utilizado durante el despliegue. | Django puede ejecutar las migraciones respetando las dependencias requeridas por OAuth. |
| Las conexiones locales y remotas de PostgreSQL y MongoDB utilizaban configuraciones diferentes. | Era necesario modificar manualmente la configuración al cambiar entre Docker, Supabase y MongoDB Atlas. | Se parametrizaron las conexiones mediante variables de entorno. Para Supabase se agregó SSL y Session Pooler; para MongoDB Atlas se documentó el uso de `MONGODB_URI`. | El mismo código puede trabajar con bases locales o remotas sin almacenar credenciales en el repositorio. |
| La integración de emails dependía de distintas configuraciones para desarrollo y producción. | Los correos podían mostrarse únicamente en consola o fallar por falta de credenciales SMTP. | Se permitió seleccionar el backend de correo mediante variables de entorno, utilizando consola como alternativa local, Mailtrap para pruebas y SMTP para envíos reales. | La funcionalidad puede probarse localmente y adaptarse al servicio de correo utilizado en producción. |

---

## Resultados de pruebas

| Suite | Resultado |
|---|---|
| Backend | 195 pruebas aprobadas |
| API | Colección Postman y ejecución con Newman |
| E2E | Flujos críticos automatizados con Playwright |
| Cobertura | Reporte de cobertura del backend |
| Accesibilidad | Auditorías Lighthouse y registro de incidencias |

---

## Estado y cierre del Sprint

Durante el Sprint 4 se completó la integración de las principales funcionalidades de JuniorBridge y se prepararon los entornos necesarios para su ejecución local y despliegue.

El sistema cuenta con autenticación, gestión de roles, proyectos, postulaciones, reportes, calificaciones, reputación, notificaciones, recuperación de contraseña, carga de archivos, filtros, exportación de datos y consumo de una API externa.

También se configuraron PostgreSQL, MongoDB y Redis, se incorporaron pruebas automatizadas y se generaron evidencias de cobertura y accesibilidad.

En la etapa final se integrarán los Pull Requests pendientes en `develop` y se realizará una validación completa del sistema. Una vez verificada la estabilidad de la versión, los cambios se fusionarán en `main`.

La versión publicada en `main` será utilizada para realizar el despliegue definitivo y la demostración ante la cátedra.