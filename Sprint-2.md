# Sprint 2 — Núcleo funcional

**Período:** 07/08/2026 al 30/08/2026  

## Objetivo del Sprint

Implementar el núcleo funcional de JuniorBridge mediante el desarrollo de los principales endpoints de la API, las primeras vistas funcionales del frontend, el sistema de autenticación, los permisos por rol y la integración inicial con las bases de datos.

El sprint buscó transformar la arquitectura y los modelos definidos durante el Sprint 1 en funcionalidades que permitieran comenzar a utilizar el sistema.

---

## Actividades planificadas

- Configurar el entorno mediante Docker y Docker Compose.
- Configurar PostgreSQL para el backend.
- Implementar el modelo personalizado de usuario.
- Desarrollar el registro y el inicio de sesión.
- Incorporar autenticación mediante JWT.
- Implementar permisos según el rol del usuario.
- Crear los principales endpoints de la API.
- Crear las vistas iniciales del frontend.
- Integrar frontend y backend.
- Documentar la configuración del proyecto.
- Actualizar README y CHANGELOG.
- Revisar los criterios de aceptación del Product Backlog.

---

## Funcionalidades desarrolladas

### Infraestructura y configuración

- Dockerfile para frontend y backend.
- Configuración inicial de Docker Compose.
- Configuración del backend con PostgreSQL.
- Variables de entorno para los servicios.
- Estructura inicial de carpetas del frontend.
- Configuración inicial de MongoDB.
- Configuración de Swagger para documentar la API.

### Usuarios y autenticación

- Modelo personalizado de usuario.
- Serializers de usuarios.
- Registro de emprendedores.
- Inicio y cierre de sesión.
- Autenticación JWT mediante cookies.
- Permisos RBAC según el rol.
- Permisos de ownership sobre los recursos.
- Integración inicial de OAuth con Google y GitHub.
- Normalización de roles de usuarios autenticados mediante OAuth.

### Gestión de proyectos

- Publicación de proyectos por emprendedores.
- Formulario de publicación conectado con el backend.
- Listado de proyectos.
- Listado administrativo de proyectos pendientes.
- Ampliación del listado administrativo a todos los estados.
- Aprobación y rechazo de proyectos por el administrador.
- Confirmación de acciones desde el frontend.

### Postulaciones

- Postulación de testers a proyectos.
- Selección de testers por parte del emprendedor.
- Aceptación y rechazo de postulaciones.
- Correcciones en los estados de las postulaciones.

### Reportes y calificaciones

- Configuración inicial de MongoDB.
- Modelo inicial de reportes de bugs.
- Endpoints para reportes.
- Endpoints iniciales de calificación.
- Validaciones para las calificaciones.
- Integración inicial de reportes, postulaciones y bugs en el dashboard.

### Frontend

- Pantallas de login y recuperación de contraseña.
- Formulario de registro.
- Dashboards diferenciados por rol.
- Integración del login con el backend.
- Integración del formulario de proyectos.
- Componentes y cliente API compartidos.
- Ajustes funcionales en el dashboard.

### Documentación

- Configuración de Swagger.
- Documentación de las aplicaciones del backend.
- Actualización de variables OAuth en `.env.example`.
- Incorporación del archivo `CHANGELOG.md`.

---

## Flujo funcional alcanzado

Al finalizar el Sprint 2 se encontraba implementada una primera versión del flujo principal:

```text
Registro o inicio de sesión
→ Publicación de proyecto
→ Revisión administrativa
→ Aprobación o rechazo
→ Postulación de testers
→ Selección del tester
→ Reporte de bugs
→ Calificación
```

---

## Seguimiento del Sprint

### Seguimiento — 07/08/2026

- **Avances:** creación de la estructura del frontend y configuración inicial de Docker.
- **Problemas:** diferencias en la configuración de los entornos locales.
- **Decisiones:** utilizar Docker Compose para unificar la ejecución del proyecto.
- **Próximos pasos:** configurar PostgreSQL y comenzar el desarrollo de usuarios.

### Seguimiento — 12/08/2026

- **Avances:** modelo personalizado de usuario, modelos principales, permisos por rol y publicación de proyectos.
- **Problemas:** fue necesario ajustar campos y eliminar modelos obsoletos.
- **Decisiones:** centralizar los permisos por rol y aplicar ownership sobre los recursos.
- **Próximos pasos:** conectar las vistas del frontend e implementar postulaciones.

### Seguimiento — 17/08/2026

- **Avances:** formulario de proyectos integrado, endpoints de rating, selección de testers y configuración de OAuth.
- **Problemas:** surgieron diferencias de nomenclatura entre frontend y backend.
- **Decisiones:** utilizar un cliente API compartido y unificar la nomenclatura de roles y proyectos.
- **Próximos pasos:** completar OAuth, reportes y revisión administrativa.

### Seguimiento — 24/08/2026

- **Avances:** OAuth con Google y GitHub, reportes de bugs, MongoDB, dashboards y aprobación de proyectos.
- **Problemas:** se detectaron errores en los estados de postulaciones y en el acceso mediante OAuth.
- **Decisiones:** corregir los estados y normalizar el flujo de cuentas sociales.
- **Próximos pasos:** estabilizar el dashboard y completar la documentación.

### Cierre — 30/08/2026

- **Avances:** integración de los principales módulos, correcciones del dashboard e incorporación del CHANGELOG.
- **Resultado:** se obtuvo una primera versión funcional del núcleo de JuniorBridge.
- **Pendientes:** ampliar pruebas, completar la lógica de reportes, mejorar validaciones y avanzar con funcionalidades en tiempo real.

---

## Impedimentos y problemas encontrados

- Curva de aprendizaje relacionada con Docker, OAuth y permisos.
- Diferencias entre los modelos iniciales y las necesidades reales del sistema.
- Inconsistencias de nomenclatura entre frontend y backend.
- Errores en rutas y estados de postulaciones.
- Necesidad de integrar cambios desarrollados en múltiples ramas.
- Configuración diferente de variables de entorno entre los integrantes.

Las principales medidas adoptadas fueron:

- Uso de Pull Requests.
- Actualización frecuente desde `develop`.
- Centralización de la comunicación con la API.
- Revisión de permisos y roles.
- Documentación de variables de entorno.
- Pruebas manuales de los flujos integrados.

---

## Resultados del Sprint

El Sprint 2 cumplió el objetivo de construir el núcleo funcional de JuniorBridge. Se implementaron los principales modelos, endpoints, permisos y vistas necesarias para recorrer una primera versión del proceso de negocio.

El alcance logrado superó la integración inicial planificada, ya que también incorporó OAuth, MongoDB, Swagger, reportes y calificaciones.

---

## Pendientes para el Sprint 3

- Completar la gestión de reportes de bugs.
- Consolidar MongoDB como almacenamiento de reportes.
- Implementar notificaciones en tiempo real.
- Incorporar Redis.
- Mejorar validaciones y mensajes de error.
- Ampliar las pruebas del backend.
- Mejorar la organización del frontend.
- Revisar el funcionamiento de OAuth en distintos entornos.
- Completar la documentación técnica.