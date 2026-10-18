# Informe de avance general del proyecto JuniorBridge

**Equipo:** El Palomar  
**Período informado:** Sprints 0 a 4  
**Fecha de actualización:** 17/10/2026

## 1. Avance general

JuniorBridge fue planificado como una plataforma que vincula emprendedores con testers junior para realizar procesos de prueba sobre proyectos reales. El desarrollo se organizó en cinco etapas: definición y planificación inicial, fundamentos técnicos, núcleo funcional, funcionalidades avanzadas e integración y despliegue.

Durante los primeros Sprints se definieron el alcance, la arquitectura, los modelos de datos, los casos de uso, el Product Backlog y el entorno de desarrollo. Posteriormente se implementaron los principales procesos de negocio: autenticación, autorización por roles, publicación y revisión de proyectos, postulaciones, selección de testers, reportes de bugs, cierre de proyectos, calificaciones y reputación.

En las etapas finales se incorporaron notificaciones en tiempo real mediante WebSockets, emails transaccionales, almacenamiento de reportes en MongoDB, exportación de información, búsquedas, filtros, paginación, recuperación de contraseña y paneles diferenciados para Tester, Emprendedor y Administrador.

La solución integra frontend, backend, PostgreSQL, MongoDB y Redis mediante Docker Compose. También se configuraron servicios externos para las bases de datos y el despliegue de la aplicación.

## 2. Resultados alcanzados

Al cierre del período se encuentran implementados los principales flujos funcionales de JuniorBridge:

- Registro, autenticación tradicional y OAuth.
- Control de acceso según rol.
- Publicación, revisión, aprobación y rechazo de proyectos.
- Postulación y selección de testers.
- Ciclo de ejecución y finalización de proyectos.
- Registro de reportes con evidencias.
- Calificación y reputación de testers.
- Notificaciones mediante WebSockets.
- Emails asociados a postulaciones y finalización de proyectos.
- Exportación de reportes en CSV, PDF y XLSX.
- Búsquedas, filtros y paginación en los principales listados.
- Panel administrativo con métricas, proyectos, usuarios y reportes recientes.
- Recuperación segura de contraseña mediante enlaces temporales.

La calidad del producto fue verificada mediante pruebas automatizadas de backend, API y frontend. La suite del backend alcanzó **195 pruebas aprobadas** y se generó un reporte de cobertura. También se incorporaron pruebas con Postman/Newman y Playwright, además de una auditoría de accesibilidad mediante Lighthouse.

El detalle funcional, los casos de prueba y sus evidencias se encuentran documentados en el Product Backlog, la matriz de trazabilidad, la página de Testing y los informes específicos del proyecto.

## 3. Actividades pendientes

El núcleo funcional se encuentra operativo. Los principales pendientes corresponden a funcionalidades complementarias o a criterios que fueron implementados parcialmente:

- Notificación al emprendedor mediante WebSocket y email cuando un tester crea un reporte.
- Geolocalización consentida y recomendaciones por cercanía.
- Emails de aprobación y rechazo administrativo de proyectos.
- Algunos filtros combinados definidos originalmente.
- Corrección de las incidencias de accesibilidad registradas.
- Revisión final de la documentación y preparación de la demostración.

Estos pendientes no impiden recorrer el flujo principal del sistema, pero permanecen identificados en el Product Backlog y en las Issues para futuras iteraciones.

## 4. Problemas encontrados y tratamiento aplicado

Durante el desarrollo se encontraron diferencias entre el entorno local y el entorno desplegado, especialmente en OAuth, CORS, CSRF, cookies y URLs de redirección. Para resolverlas se centralizaron las configuraciones en variables de entorno y se diferenciaron los valores correspondientes a desarrollo y producción.

La integración de PostgreSQL, MongoDB y Redis también generó dificultades de conexión, disponibilidad y migraciones. Se incorporaron verificaciones de salud en Docker Compose, configuración SSL para servicios administrados y procedimientos documentados de migración y puesta en marcha.

La autenticación mediante Google y GitHub requirió registrar las aplicaciones sociales y configurar sus credenciales en cada entorno. Las credenciales y secretos se mantuvieron fuera del repositorio, mientras que las variables necesarias fueron documentadas en `.env.example`.

Durante el Sprint 3 se detectó una distribución desigual del trabajo y una concentración de cambios al final del período. Como medida de recuperación, se dividieron las funcionalidades pendientes en tareas más pequeñas, se asignaron Issues concretas y se reforzaron los Pull Requests, las revisiones cruzadas y las pruebas automatizadas.

La integración de ramas desarrolladas en paralelo produjo diferencias de dependencias y configuración. Estas situaciones se trataron mediante actualización frecuente desde `develop`, resolución controlada de conflictos y ejecución de pruebas antes de aprobar los Pull Requests.

## 5. Estado del cronograma

El Diagrama de Gantt fue actualizado para reflejar la ejecución real desde el Sprint 0 hasta el cierre del Sprint 4. Incluye el período de trabajo, estado y porcentaje de avance de cada actividad.

Las tareas correspondientes al núcleo funcional, bases de datos y pruebas se encuentran completadas. La documentación, el despliegue final y la preparación de la defensa permanecen en curso. Las actividades de geolocalización y notificación al crear reportes continúan pendientes.

🔗 [Consultar Diagrama de Gantt](https://docs.google.com/spreadsheets/d/1mfmwjhq6eVA5HeeYlblT0xpWh7Au3hSKBaAx8kBMC5Y/edit?gid=414387762#gid=414387762)

## 6. Estado del registro de riesgos

| Riesgo concretado o vigente | Tratamiento aplicado | Estado |
|---|---|---|
| Diferencias entre desarrollo local y producción | Variables de entorno y configuración diferenciada de dominios, cookies, CORS y CSRF | Controlado |
| Dependencia de OAuth y servicios de email | Configuración externa documentada y secretos excluidos del repositorio | Controlado |
| Fallos de conexión entre servicios | Docker Compose, health checks y validación individual de PostgreSQL, MongoDB y Redis | Controlado |
| Inconsistencias en migraciones | Revisión del historial y reconstrucción controlada de las bases locales de prueba | Controlado |
| Regresiones durante la integración | Pruebas automatizadas, revisión mediante Pull Requests y reporte de cobertura | Controlado |
| Distribución desigual de tareas | División en Issues más pequeñas y participación mediante ramas y commits individuales | Mitigado |
| Disponibilidad de servicios externos | Documentación de configuración y mantenimiento de alternativas locales | Abierto |
| Incidencias de accesibilidad | Registro de Issues y definición de correcciones propuestas | Abierto |
| Funcionalidades parcialmente implementadas | Registro en el Product Backlog final y planificación para futuras iteraciones | Abierto |

No se incorporaron responsables o fechas que no estuvieran respaldados por el trabajo realizado. El registro se concentra en los riesgos efectivamente observados y en las medidas aplicadas por el equipo.

## 7. Conclusión

JuniorBridge alcanzó una versión funcional, integrada y desplegable que permite demostrar el proceso principal completo entre Administrador, Emprendedor y Tester.

El proyecto cuenta con documentación funcional y técnica, trazabilidad, pruebas automatizadas, evidencias de ejecución y auditoría de accesibilidad. Las funcionalidades pendientes están identificadas y no comprometen el flujo central de la aplicación.

La etapa restante se concentra en integrar los últimos cambios, verificar la versión definitiva desplegada, completar la documentación de cierre y preparar la demostración final.