# 🧪 Verificación y Validación — JuniorBridge

Esta página centraliza la documentación correspondiente al proceso de Verificación y Validación de Programas aplicado al proyecto **JuniorBridge**, desarrollado por el equipo **El Palomar**.

El objetivo es documentar la planificación, diseño, automatización, ejecución y seguimiento de las pruebas realizadas sobre el sistema, manteniendo la trazabilidad entre Historias de Usuario, casos de prueba, tests automatizados, resultados, evidencias y defectos.

---

## 📚 Documentación de Testing

### 1. Plan de Pruebas

Documento que establece los objetivos, alcance, estrategia, módulos involucrados, tipos de pruebas, entorno, recursos, criterios de aceptación, riesgos y planificación.

🔗 [Plan de Pruebas](https://docs.google.com/document/d/1uzcBxlygmOSdT_CP_MurqJIpEyJkSJeu/edit?usp=drive_link&ouid=111312269671874165454&rtpof=true&sd=true)

---

### 2. Casos de Prueba

Planilla que contiene los casos diseñados para validar los diferentes módulos funcionales de JuniorBridge.

Para el Sprint 4 se incorporaron las siguientes columnas:

- Tipo de testing.
- Capa de la pirámide.
- Decisión de automatización justificada.
- Herramienta utilizada.
- Identificador del test automatizado.

🔗 [Planilla de Test Cases](https://docs.google.com/spreadsheets/d/1Sa0SA3bQq_TJco0IbyDjbKdNG7LCylJL/edit?usp=sharing&ouid=111312269671874165454&rtpof=true&sd=true)

---

## 🤖 Estrategia de automatización

La automatización de JuniorBridge sigue la pirámide de testing: una base amplia de pruebas rápidas del backend, pruebas de contrato de la API y una cantidad menor de pruebas E2E destinadas a los flujos críticos.

| Capa | Herramienta | Cantidad actual | Cobertura |
|---|---|---:|---|
| Backend | Django TestCase, DRF APITestCase y coverage.py | 191 tests | Modelos, serializers, vistas, permisos y validaciones |
| API | Postman y Newman | 30 requests / 105 assertions | Autenticación, proyectos y notificaciones |
| UI/E2E | Playwright con Page Object Model | 17 tests | Formularios y flujos críticos con navegador |
| Accesibilidad | axe-core, Lighthouse y revisión manual | Pendiente de completar | Pantallas principales y WCAG 2.2 AA |

La automatización se seleccionó teniendo en cuenta la repetitividad, el resultado determinista y el costo de automatizar cada caso.

Las pruebas exploratorias, de usabilidad y aquellas dependientes de servicios externos, como determinados flujos OAuth, se mantienen manuales cuando la automatización no resulta conveniente.

---

## ⚙️ Cómo ejecutar las pruebas

### Requisitos generales

- Docker Desktop iniciado.
- Archivo `.env` creado a partir de `.env.example`.
- Variables de entorno requeridas configuradas.
- Node.js y dependencias del frontend instaladas para Playwright.
- PostgreSQL, MongoDB y Redis disponibles mediante Docker Compose.

Las credenciales y variables sensibles no deben incorporarse al repositorio.

### Backend y cobertura

La suite utiliza una base PostgreSQL temporal creada por Django. Esta base es independiente de la base de desarrollo y se elimina al finalizar la ejecución.

```bash
docker compose build backend
docker compose run --rm backend coverage run --rcfile=.coveragerc manage.py test apps
docker compose run --rm backend coverage report --rcfile=.coveragerc -m
docker compose run --rm backend coverage html --rcfile=.coveragerc
```

El reporte HTML se genera localmente en:

```text
backend/htmlcov/index.html
```

### API — Postman/Newman

Para la ejecución local se utilizan las siguientes variables:

```env
SEED_TEST_USERS=true
AUTH_COOKIE_SECURE=false
CSRF_COOKIE_SECURE=false
```

En producción deben utilizarse valores seguros:

```env
SEED_TEST_USERS=false
AUTH_COOKIE_SECURE=true
CSRF_COOKIE_SECURE=true
```

Comando:

```bash
docker compose --profile tests run --rm newman
```

Los reportes se generan en:

```text
reportes/newman.html
reportes/newman.xml
```

### UI/E2E — Playwright

La suite E2E utiliza Page Object Model y un ambiente Docker aislado.

Desde PowerShell:

```powershell
./frontend/e2e/support/run-e2e.ps1 -Action Test -All -RuntimeDir "<RUTA_LOCAL_PARA_EVIDENCIAS>"
```

La documentación específica se encuentra en:

🔗 [Guía de ejecución E2E](https://github.com/junior-bridge/junior-bridge-platform/blob/develop/frontend/e2e/README.md)

---

## 📊 Resultados de la última ejecución

| Suite | Último resultado | Evidencia |
|---|---|---|
| Backend | ✅ 191/191 tests aprobados | PostgreSQL 17, MongoDB y Redis |
| Cobertura backend | ✅ 80 % total | [Reporte de cobertura](https://drive.google.com/file/d/1TAb4uCi_MZ3OTWbj0hZrlVT9WEaHzE3I/view?usp=sharing) |
| Newman | ✅ 30 requests y 105/105 assertions | [HTML](https://github.com/junior-bridge/junior-bridge-platform/blob/develop/reportes/newman.html) · [JUnit XML](https://github.com/junior-bridge/junior-bridge-platform/blob/develop/reportes/newman.xml) |
| Playwright | ✅ 17/17 tests aprobados | [Informe E2E](https://github.com/junior-bridge/junior-bridge-platform/blob/develop/docs/informe-e2e-flujos-criticos.md) |
| Accesibilidad | ⏳ Pendiente de completar | Se incorporará el informe de axe-core, Lighthouse y revisión manual |

### Resultado del backend

La suite completa fue ejecutada el 16/10/2026:

```text
191 tests ejecutados
191 tests aprobados
Cobertura total: 80 %
```

Se utilizó Docker con PostgreSQL 17, MongoDB y Redis. Los tests del backend respetan el patrón AAA mediante las secciones Arrange, Act y Assert.

### Resultado de Postman/Newman

La colección incluye pruebas positivas y negativas de:

- Autenticación.
- Proyectos.
- Notificaciones.
- Validaciones de payload.
- Solicitudes sin autenticación.

La última ejecución finalizó sin fallos ni errores.

### Resultado de Playwright

La suite integrada ejecutó 17 tests:

- 6 escenarios E2E con backend y bases reales.
- 11 tests existentes de formularios y navegación.
- Cero fallos.
- Cero tests omitidos.
- Cero resultados intermitentes.

Los flujos reales incluyen:

- Creación y persistencia de reportes.
- Exportación en CSV, XLSX y PDF.
- Finalización de proyecto, calificación y actualización de reputación.

---

## ♿ Accesibilidad

La evaluación de accesibilidad se realizará sobre las pantallas principales conforme a WCAG 2.2 nivel AA.

Debe incluir:

- Resultados de axe-core.
- Reportes Lighthouse.
- Checklist de navegación mediante teclado.
- Revisión de formularios, etiquetas y mensajes.
- Contraste.
- Textos alternativos e iconos.
- Estructura semántica.
- Zoom y reflow.
- Revisión de al menos un flujo con lector de pantalla.
- Issues de accesibilidad encontrados o justificación documentada si no se detectaron.

> Estado actual: pendiente de incorporar los resultados y enlaces definitivos.

---

## 📁 Evidencias de ejecución

Las evidencias incluyen capturas de pantalla, videos, reportes y archivos generados por las herramientas de automatización.

📁 [Carpeta de evidencias de Testing](https://drive.google.com/drive/folders/1LV8q8SsJrT5bWJ0IbZDJJGTDoL1O1lR7?usp=drive_link)

Evidencias principales:

- [Reporte de cobertura backend](https://drive.google.com/file/d/1TAb4uCi_MZ3OTWbj0hZrlVT9WEaHzE3I/view?usp=sharing)
- [Reporte Newman HTML](https://github.com/junior-bridge/junior-bridge-platform/blob/develop/reportes/newman.html)
- [Reporte Newman JUnit XML](https://github.com/junior-bridge/junior-bridge-platform/blob/develop/reportes/newman.xml)
- [Informe de ejecución E2E](https://github.com/junior-bridge/junior-bridge-platform/blob/develop/docs/informe-e2e-flujos-criticos.md)

---

## 🐛 Reporte de Bugs

Los defectos encontrados se registran mediante Issues y se relacionan con el caso de prueba que permitió detectarlos.

🐛 [Bugs detectados — GitHub Issues y Kanban](https://github.com/orgs/junior-bridge/projects/2)

Los bugs corregidos permanecen vinculados en la Planilla de Test Cases y la Matriz de Trazabilidad para conservar el historial de detección y regresión.

---

## 🔗 Matriz de Trazabilidad

La documentación mantiene la siguiente relación:

```text
Historia de Usuario
→ Caso de prueba
→ Test automatizado
→ Resultado de la última ejecución
→ Bug asociado
```

🔗 [Matriz de trazabilidad](https://docs.google.com/spreadsheets/d/1bTXNXyt1a_trIY8IY9B0HVvVWFjKMrOV8CYUieIE4YA/edit?usp=sharing)

---

## 📖 Asignatura

**Verificación y Validación de Programas**  
Tecnicatura Superior en Desarrollo de Software — ISPC