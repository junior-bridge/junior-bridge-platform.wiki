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

| Capa | Herramienta | Último resultado | Cobertura |
|---|---|---:|---|
| Backend | Django TestCase, DRF APITestCase y coverage.py | 191/191 tests aprobados | 80 % de cobertura sobre modelos, serializers, vistas, permisos y validaciones |
| API | Postman y Newman | 30/30 requests y 105/105 assertions aprobadas | Autenticación, proyectos y notificaciones |
| UI/E2E | Playwright con Page Object Model | 17/17 tests aprobados | Formularios y flujos críticos |
| Accesibilidad | Lighthouse | 10 pantallas auditadas | Roles Tester, Emprendedor y Administrador. Se implementó axe-core, después de correcciones pasaron 24 de 24 test. Pendientes checklist manual y lector de pantalla |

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

## ♿ Accesibilidad

Se evaluaron diez pantallas principales de JuniorBridge mediante Lighthouse, incluyendo vistas de administrador, emprendedor y tester.

Los resultados y evidencias se encuentran disponibles en la carpeta:

📁 [Reportes Lighthouse](https://drive.google.com/drive/folders/1GEmZAwwD7IoEZJmT6m2RUJf7sKZMVcmi?usp=sharing)

### Resultados

Las puntuaciones de accesibilidad obtenidas se encuentran entre 86 y 96 puntos.

La evaluación permitió detectar los siguientes problemas:

- [BUG-ACC-001 - Botones de notificaciones sin nombre accesible](ENLACE_ISSUE_1)
- [BUG-ACC-002 - Textos con contraste insuficiente en el dashboard](ENLACE_ISSUE_2)
- [BUG-ACC-003 - Jerarquía incorrecta de encabezados en Proyectos del Tester](ENLACE_ISSUE_3)

Los defectos también fueron registrados en la Planilla de Test Cases mediante los casos:

- `TC-ACC-01`: nombres accesibles de los botones.
- `TC-ACC-02`: contraste entre texto y fondo.
- `TC-ACC-03`: jerarquía de encabezados.

### Estado

Los tres casos se encuentran en estado `FAIL` y las Issues permanecen abiertas hasta que se implementen las correcciones y se repitan las auditorías.

Los tres casos ya fueron corregidos y sus respectivos test pasaron.

Lighthouse realiza verificaciones automáticas y no cubre por sí solo todos los criterios de accesibilidad. 

---

## 📁 Evidencias de ejecución

Las evidencias incluyen capturas de pantalla, videos, reportes y archivos generados por las herramientas de automatización.

📁 [Carpeta de evidencias de Testing](https://drive.google.com/drive/folders/1LV8q8SsJrT5bWJ0IbZDJJGTDoL1O1lR7?usp=drive_link)

Evidencias principales:

- [Reporte de cobertura backend](https://drive.google.com/file/d/1TAb4uCi_MZ3OTWbj0hZrlVT9WEaHzE3I/view?usp=sharing)
- [Reporte Newman HTML](https://github.com/junior-bridge/junior-bridge-platform/blob/develop/reportes/newman.html)
- [Reporte Newman JUnit XML](https://github.com/junior-bridge/junior-bridge-platform/blob/develop/reportes/newman.xml)
- [Reporte Playwright-Test-Report](https://drive.google.com/file/d/1dyOXmPlPdMmGnzcSEBw_IB5hbuBoZ7st/view?usp=drive_link)
- [Reportes de Playwright con axe-core](https://drive.google.com/drive/folders/16VQOE2Qz3TLzuhqO2746W-Up6O5K3IFa?usp=drive_link)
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

🔗 [Link al Poster](https://canva.link/mb1y1hpuaybegzj)

🔗 [Link al ABP](https://docs.google.com/document/d/1NC-DLz63REaMz_xOEks1E5i5Mucv9DqpdktqniyxyFg/edit?usp=sharing)

🔗 [Link a Diapositivas](https://gamma.app/docs/Pruebas-de-Junior-Bridge-Platform-0hkkmgpajq3jamt)

🔗 [Link a Demo](https://drive.google.com/drive/folders/1L08sd7xO0lIiE474b9_EKrWOsDCDtld3?usp=drive_link)

## 📖 Asignatura

**Verificación y Validación de Programas**  
Tecnicatura Superior en Desarrollo de Software — ISPC