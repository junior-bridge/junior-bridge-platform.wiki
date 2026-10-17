# Informe de Accesibilidad — JuniorBridge

## 1. Objetivo

El objetivo de esta auditoría fue evaluar la accesibilidad de las principales pantallas de JuniorBridge, identificar barreras para personas que utilizan tecnologías de asistencia y relacionar los hallazgos con los criterios de las Pautas de Accesibilidad para el Contenido Web, WCAG 2.2.

La auditoría forma parte de las actividades de integración y calidad correspondientes al Sprint 4.

---

## 2. Herramienta y entorno

| Elemento | Configuración |
|---|---|
| Herramienta | Google Lighthouse 13.4.1 |
| Navegador | Chromium 155 |
| Modalidad | Escritorio emulado |
| Entorno | Aplicación desplegada en Vercel |
| URL | `https://junior-bridge-platform-jahb.vercel.app` |
| Fecha | 16/10/2026 |
| Tipo de carga | Carga inicial de cada página |
| Sesión | Usuarios autenticados según cada rol |

Los reportes completos se encuentran disponibles en:

📁 [Carpeta de reportes Lighthouse](https://drive.google.com/drive/folders/1GEmZAwwD7IoEZJmT6m2RUJf7sKZMVcmi?usp=sharing)

---

## 3. Alcance

Se auditaron diez pantallas correspondientes a los roles Administrador, Emprendedor y Tester.

| Rol | Pantalla |
|---|---|
| Administrador | Dashboard |
| Administrador | Proyectos |
| Administrador | Estadísticas |
| Emprendedor | Dashboard |
| Emprendedor | Nuevo proyecto |
| Tester | Dashboard |
| Tester | Proyectos |
| Tester | Reportes |
| Tester | Nuevo reporte |
| Tester | Notificaciones |

---

## 4. Resultados Lighthouse

| Rol | Pantalla | Accesibilidad |
|---|---|---:|
| Administrador | Dashboard | 90 |
| Administrador | Proyectos | 89 |
| Administrador | Estadísticas | 88 |
| Emprendedor | Dashboard | 96 |
| Emprendedor | Nuevo proyecto | 96 |
| Tester | Dashboard | 96 |
| Tester | Proyectos | 86 |
| Tester | Reportes | 89 |
| Tester | Nuevo reporte | 96 |
| Tester | Notificaciones | 94 |

### Resumen

- **Promedio:** 92/100.
- **Puntaje máximo:** 96/100.
- **Puntaje mínimo:** 86/100.
- **Pantalla con menor puntuación:** Proyectos del Tester.
- **Problema más frecuente:** contraste insuficiente entre texto y fondo.

Los resultados muestran un nivel general alto de accesibilidad automática, aunque se detectaron problemas que deben ser corregidos y verificados nuevamente.

Lighthouse aclara que las pruebas automáticas solamente detectan una parte de los problemas posibles. Por este motivo, los resultados no reemplazan una revisión manual.

---

## 5. Hallazgos principales

### 5.1 Botones sin nombre accesible

Lighthouse detectó controles que no poseen un nombre accesible para lectores de pantalla.

El problema se presenta principalmente en botones representados únicamente mediante iconos. Aunque una persona puede reconocer visualmente su función, un lector de pantalla no puede comunicar correctamente qué acción realiza el control.

- **Criterio relacionado:** WCAG 4.1.2 — Nombre, función y valor.
- **Nivel:** A.
- **Impacto:** usuarios de lectores de pantalla no pueden identificar la función del botón.
- **Estado:** pendiente de corrección.
- **Issue:** [BUG-ACC-001 — Botones de notificaciones sin nombre accesible](https://github.com/junior-bridge/junior-bridge-platform/issues/175)

#### Corrección propuesta

Incorporar un nombre accesible en los botones que contienen únicamente iconos:

```tsx
<button aria-label="Ver notificaciones">
    <Bell aria-hidden="true" />
</button>
```

Cuando sea necesario, también puede incorporarse un texto oculto visualmente:

```tsx
<button>
    <Bell aria-hidden="true" />
    <span className="sr-only">Ver notificaciones</span>
</button>
```

#### Justificación

El atributo `aria-label` o un texto disponible para lectores de pantalla permite comunicar la finalidad del botón sin modificar su apariencia visual.

---

### 5.2 Contraste insuficiente

Lighthouse detectó combinaciones de texto y fondo con una relación de contraste inferior a la recomendada.

Este problema se repite en distintas pantallas, principalmente en textos secundarios, etiquetas y elementos con colores grises o tonos claros.

- **Criterio relacionado:** WCAG 1.4.3 — Contraste mínimo.
- **Nivel:** AA.
- **Impacto:** dificulta la lectura para personas con baja visión o dificultades para distinguir colores.
- **Estado:** pendiente de corrección.
- **Issue:** [BUG-ACC-002 — Textos con contraste insuficiente en el dashboard](https://github.com/junior-bridge/junior-bridge-platform/issues/176)

#### Corrección propuesta

- Reemplazar colores de texto demasiado claros por tonos más oscuros.
- Verificar una relación mínima de:
  - 4.5:1 para texto normal.
  - 3:1 para texto grande.
- Mantener consistencia en los colores utilizados por los componentes compartidos.
- Ejecutar nuevamente Lighthouse después de modificar los estilos.

#### Justificación

Aumentar el contraste mejora la lectura sin modificar la funcionalidad ni la estructura de las pantallas. Aunque este criterio pertenece al nivel AA, su corrección mejora la accesibilidad general del producto.

---

### 5.3 Jerarquía incorrecta de encabezados

En la vista de proyectos del Tester, Lighthouse detectó encabezados que no siguen un orden jerárquico secuencial.

Por ejemplo, puede aparecer un encabezado de tercer nivel sin que exista previamente uno de segundo nivel.

- **Criterio relacionado:** WCAG 1.3.1 — Información y relaciones.
- **Nivel:** A.
- **Impacto:** dificulta la comprensión y navegación de la página mediante lectores de pantalla.
- **Estado:** pendiente de corrección.
- **Issue:** [BUG-ACC-003 — Jerarquía incorrecta de encabezados en Proyectos del Tester](https://github.com/junior-bridge/junior-bridge-platform/issues/177)

#### Corrección propuesta

Revisar los encabezados para mantener una estructura lógica:

```text
h1 — Título principal de la página
└── h2 — Sección
    └── h3 — Elemento o subsección
```

Los niveles de encabezado deben representar la organización del contenido y no utilizarse únicamente para aplicar estilos visuales.

#### Justificación

Una jerarquía correcta permite que los usuarios de lectores de pantalla comprendan la estructura y naveguen entre secciones.

---

## 6. Observaciones adicionales

Además de los tres problemas registrados como Issues, Lighthouse informó las siguientes oportunidades de mejora:

### Ausencia del elemento principal

Algunas pantallas no poseen un punto de referencia principal mediante `<main>`.

**Corrección propuesta:** envolver el contenido principal de cada pantalla dentro de un elemento semántico `<main>`.

### Encabezados de tablas

En la vista de reportes se detectaron encabezados de tabla cuya relación con las celdas de datos debe revisarse.

**Corrección propuesta:** utilizar correctamente `<table>`, `<thead>`, `<tbody>`, `<th>` y el atributo `scope`.


### Pruebas manuales

Lighthouse indicó que existen comprobaciones que no pueden resolverse únicamente mediante una auditoría automática y que requieren una revisión manual.

Como complemento, se realizó una revisión sobre una muestra de pantallas críticas en el entorno local, utilizando Chrome y la aplicación ejecutada mediante Docker Compose.

Las comprobaciones realizadas incluyeron:

- Navegación mediante teclado.
- Orden lógico y visibilidad del foco.
- Etiquetas de formularios.
- Mensajes de error comprensibles.
- Zoom y adaptación del contenido al 200 %.

También se consideraron los resultados automáticos relacionados con nombres accesibles, estructura semántica y jerarquía de encabezados.

---

## 7. Cumplimiento WCAG y plan de mejora

La auditoría automática obtuvo un promedio de **92 puntos sobre 100**, con resultados comprendidos entre 86 y 96 puntos.

Los hallazgos fueron relacionados con los criterios de WCAG 2.2 y se definieron las siguientes acciones:

| Hallazgo | Criterio y nivel | Estado | Acción propuesta |
|---|---|---|---|
| Botones sin nombre accesible | 4.1.2 Nombre, función y valor — Nivel A | Pendiente | Agregar `aria-label` o texto disponible para lectores de pantalla |
| Contraste insuficiente | 1.4.3 Contraste mínimo — Nivel AA | Pendiente | Utilizar colores que alcancen una relación mínima de 4.5:1 |
| Jerarquía incorrecta de encabezados | 1.3.1 Información y relaciones — Nivel A | Pendiente | Ordenar los encabezados mediante una estructura `h1`, `h2` y `h3` |
| Ausencia de región principal | Relacionado con 1.3.1 — Nivel A | Propuesta de mejora | Incorporar el elemento semántico `<main>` |
| Relaciones incorrectas en tablas | 1.3.1 Información y relaciones — Nivel A | Propuesta de mejora | Revisar `<th>`, `scope` y la relación con las celdas de datos |

En la auditoría se detectaron problemas relacionados con criterios de nivel A. Por este motivo, el cumplimiento integral de WCAG 2.2 nivel A queda pendiente de una nueva verificación después de aplicar las correcciones.

El problema de contraste corresponde al nivel AA. Aunque supera el nivel mínimo solicitado, fue incluido para mejorar la legibilidad general de la aplicación.

Después de implementar las mejoras se deberá:

1. Ejecutar nuevamente Lighthouse.
2. Repetir las comprobaciones manuales principales.
3. Actualizar las Issues con evidencia posterior.
4. Registrar el resultado final de cumplimiento.

---

## 8. Conclusión

JuniorBridge obtuvo resultados automáticos de accesibilidad comprendidos entre 86 y 96 puntos, con un promedio general de 92.

La auditoría permitió identificar problemas concretos relacionados con nombres accesibles, contraste, jerarquía de encabezados y estructura semántica.

Los hallazgos fueron documentados mediante Issues y se definieron correcciones justificadas para cada uno. Una vez aplicadas, será necesario repetir la auditoría y completar las comprobaciones manuales para confirmar el cumplimiento de WCAG 2.2 nivel A.