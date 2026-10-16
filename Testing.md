# 🧪 Verificación y Validación — JuniorBridge

Esta página centraliza la documentación correspondiente al proceso de
Verificación y Validación de Programas aplicado al proyecto **JuniorBridge**,
desarrollado por el equipo **El Palomar**.

El objetivo es documentar la planificación, diseño, ejecución y seguimiento
de las pruebas realizadas sobre los módulos funcionales del sistema,
manteniendo la trazabilidad entre los requerimientos, criterios de aceptación,
casos de prueba, evidencias y defectos detectados.

---

## 📚 Documentación de Testing

### 1. Plan de Pruebas

Documento que establece la estrategia de pruebas aplicada a JuniorBridge,
incluyendo objetivos, alcance, módulos involucrados, tipos de pruebas,
entorno, recursos, criterios de entrada y salida, riesgos y planificación.

🔗 [Plan de Pruebas](https://docs.google.com/document/d/1uzcBxlygmOSdT_CP_MurqJIpEyJkSJeu/edit?usp=drive_link&ouid=111312269671874165454&rtpof=true&sd=true)

---

### 2. Casos de Prueba

Planilla que contiene los casos de prueba diseñados para validar los
diferentes módulos funcionales de JuniorBridge.

Cada Test Case se encuentra relacionado con la Historia de Usuario y
los criterios de aceptación correspondientes.

🔗 [Planilla de Test Cases](https://docs.google.com/spreadsheets/d/1Sa0SA3bQq_TJco0IbyDjbKdNG7LCylJL/edit?usp=sharing&ouid=111312269671874165454&rtpof=true&sd=true)

---

### 3. Evidencias de Ejecución

Repositorio de evidencias obtenidas durante la ejecución de los casos
de prueba.

Las evidencias incluyen capturas de pantalla, GIFs o micro-videos
y se encuentran referenciadas desde la Planilla de Test Cases.

📁 [Carpeta de evidencias de Testing](https://drive.google.com/drive/folders/1LV8q8SsJrT5bWJ0IbZDJJGTDoL1O1lR7?usp=drive_link)

####  Postman / Newman 

#### I. Estrategia de automatización

| Capa | Herramienta | Tests | Qué cubre |
|---|---|---|---|
| **API** | Postman + Newman | 30 requests · 105 assertions | TC-API-01 a 07, TC-L-01/02/04, TC-D-01/02/05 |


#### II.. Cómo ejecutar las pruebas

**Requisitos:** Docker Desktop iniciado, `.env` creado a partir de `.env.example`, y Node 20 + Python 3.12 (solo para Playwright).

**Variables de entorno (solo local):**

```env
SEED_TEST_USERS=true       # crea client@juniorbridge.test y tester@juniorbridge.test
AUTH_COOKIE_SECURE=false   # cookies por HTTP (necesario para Newman)
CSRF_COOKIE_SECURE=false
```

> ⚠️ En producción: `SEED_TEST_USERS=false`, `AUTH_COOKIE_SECURE=true`, `CSRF_COOKIE_SECURE=true`.

| Suite | Comando |
|---|---|
| API (Newman) | `docker compose --profile tests run --rm newman` → `reportes/newman.html` y `reportes/newman.xml` |


#### III. Resultados

| Suite | Último resultado | Reporte |
|---|---|---|
| Newman | ✅ 105/105 assertions OK | `<link newman.html>` · `<link newman.xml>` |




---

### 4. Reporte de Bugs

Registro de los defectos encontrados durante la ejecución de las pruebas.

Cada Bug Report se encuentra relacionado con el Test Case que permitió
detectar el defecto e incluye la evidencia correspondiente.

🐛 [Bugs detectados — GitHub Issues - Backlog] (https://github.com/orgs/junior-bridge/projects/2)

---


## 🔗 Trazabilidad

La documentación mantiene la siguiente relación:

**Historia de Usuario → Criterio de Aceptación → Test Case → Ejecución → Evidencia → Bug Report**

Esta trazabilidad permite verificar la cobertura de los requerimientos
funcionales del sistema y documentar los resultados obtenidos durante
el proceso de pruebas.

[Matriz de trazabilidad] (https://docs.google.com/spreadsheets/d/1bTXNXyt1a_trIY8IY9B0HVvVWFjKMrOV8CYUieIE4YA/edit?gid=1486406925#gid=1486406925)
---

## 📖 Asignatura

**Verificación y Validación de Programas**  
Tecnicatura Superior en Desarrollo de Software — ISPC