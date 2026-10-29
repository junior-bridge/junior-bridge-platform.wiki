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


### Herramienta complementaria
 
| Elemento | Configuración |
|---|---|
| Herramienta | axe-core 4.14, mediante `@axe-core/playwright` |
| Ejecución | Playwright, proyecto `chromium`, dentro de la suite E2E existente |
| Entorno | Aplicación local: frontend en `http://127.0.0.1:3000` y backend en `http://localhost:8000` |
| Fecha | Corrida inicial: [25/10/2026]. Corrida final: 27/10/2026 |
| Sesión | Pantallas públicas y pantallas autenticadas del rol Emprendedor |
 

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
## 6. Verificación automatizada con axe-core
 
### 6.1 Objetivo y relación con Lighthouse
 
Lighthouse utiliza axe-core internamente, pero evalúa solo un subconjunto de sus reglas y devuelve un puntaje. Para ampliar la cobertura y dejar la verificación repetible, los casos TC-ACC se complementaron con axe-core integrado en las pruebas E2E de Playwright. Para cada violación, axe-core informa el elemento afectado, su HTML, los colores medidos y las reglas WCAG asociadas, y el resultado completo queda adjunto como evidencia.
 
### 6.2 Configuración
 
| Elemento | Configuración |
|---|---|
| Reglas evaluadas | Etiquetas `wcag2a`, `wcag2aa`, `wcag21a` y `wcag21aa` |
| Criterio de aprobación | Cero violaciones por pantalla o estado |
| Evidencia | JSON completo de axe-core adjunto a cada test en el reporte HTML de Playwright |
| Código | `frontend/e2e/utils/a11y.ts` |
 
La función `checkA11y` se invoca desde cada test, una vez que la pantalla terminó de cargar. Usa `expect.soft`, de modo que el test falla si hay violaciones pero continúa y las informa todas:
 
```ts
export async function checkA11y(page: Page, testInfo: TestInfo, label: string) {
    const results = await new AxeBuilder({ page })
        .withTags(["wcag2a", "wcag2aa", "wcag21a", "wcag21aa"])
        .analyze();
 
    await testInfo.attach(`axe-${label}`, {
        body: JSON.stringify(results, null, 2),
        contentType: "application/json",
    });
 
    const resumen = results.violations.flatMap((violation) =>
        violation.nodes.map((node, index) =>
            [
                `[${violation.impact}] ${violation.id}: ${violation.help}`,
                `  Elemento ${index + 1}: ${node.target.join(", ")}`,
                `  HTML: ${node.html}`,
                `  Detalle: ${node.failureSummary ?? "Axe no proporcionó detalles adicionales."}`,
            ].join("\n"),
        ),
    );
 
    expect
        .soft(results.violations.length, `Violaciones en "${label}":\n${resumen.join("\n")}`)
        .toBe(0);
}
```
 
### 6.3 Pantallas y estados evaluados
 
| Pantalla | Estados evaluados (etiqueta en el reporte) |
|---|---|
| Registro | `registro-emprendedor`, `registro-tester-junior` |
| Login | `login-formulario`, `login-credenciales-invalidas` |
| Dashboard del Emprendedor | `dashboard-cliente` |
| Recuperar contraseña | `recuperacion-formulario`, `recuperacion-correo-vacio` |
| Nuevo proyecto | `nuevo-proyecto-formulario`, `nuevo-proyecto-campos-vacios`, `nuevo-proyecto-url-invalida`, `nuevo-proyecto-error`, `nuevo-proyecto-confirmacion` |
| Proyectos del Emprendedor | `proyectos-listado-cliente` |
| Postulaciones | `postulacion-pendiente` y su confirmación posterior |
 
Se evaluaron los estados de error y confirmación, y no solo la carga inicial, porque suelen incorporar elementos con problemas propios (mensajes de validación, ventanas modales).
 
### 6.4 Hallazgos iniciales
 
| Hallazgo | Regla axe | Criterio WCAG | Nivel | Valor medido | Pantallas |
|---|---|---|---|---|---|
| Texto gris claro (`text-gray-400`, `#99a1af`) | `color-contrast` | 1.4.3 Contraste mínimo | AA | 2,6:1 (2,29:1 sobre fondo beige) | Registro, Login, Dashboard, Nuevo proyecto, Postulaciones |
| Naranja de marca (`#e07b39`) con texto blanco, o como color de enlace sobre blanco | `color-contrast` | 1.4.3 Contraste mínimo | AA | 2,97:1 (3,98:1 en hover, `#c9622a`) | Registro, Login, Recuperar contraseña, Dashboard, Nuevo proyecto |
| Rojo de mensajes de error (`text-red-500`, `#fb2c36`) | `color-contrast` | 1.4.3 Contraste mínimo | AA | 3,8:1 | Login, Nuevo proyecto |
| Botón "Aceptar" de la ventana modal | `color-contrast` | 1.4.3 Contraste mínimo | AA | 4,04:1 | Nuevo proyecto |
| Texto gris (`text-gray-500`, `#6a7282`) sobre fondo beige (`#f5f0eb`) | `color-contrast` | 1.4.3 Contraste mínimo | AA | 4,27:1 | Dashboard, Proyectos del Emprendedor |
| Botón de notificaciones sin nombre accesible | `button-name` | 4.1.2 Nombre, función y valor | A | Impacto crítico | Dashboard, Nuevo proyecto, Proyectos (encabezado compartido) |
 
Estos hallazgos confirman con detalle por elemento los casos **BUG-ACC-001** (botones sin nombre accesible) y **BUG-ACC-002** (contraste insuficiente). Cinco de los seis hallazgos provienen del mismo criterio, 1.4.3, y se concentran en pocos estilos globales (el gris, el naranja de marca y el rojo de error), por lo que la corrección se resolvió en esos estilos compartidos.
 
**Mediciones descartadas.** En algunas corridas, axe-core midió colores intermedios de elementos que estaban en plena transición CSS: los botones de selección de rol del registro y la ventana modal de confirmación (con contrastes de 1,1 a 1,14, correspondientes a grises en animación). Se esperó a que terminara la transición antes de analizar y esas mediciones no se consideraron hallazgos, porque no se repetían en corridas estables.
 
### 6.5 Correcciones aplicadas
 
| Hallazgo | Corrección |
|---|---|
| Gris claro y gris sobre beige | `text-gray-400` y `text-gray-500` reemplazados por `text-gray-600` |
| Naranja de marca | `#e07b39` reemplazado por `#98410f` (≈ 6,8:1 sobre blanco). El color de hover también se oscureció |
| Rojo de errores | `text-red-500` reemplazado por `text-red-700` |
| Botón "Aceptar" de la ventana modal | [describir la corrección aplicada] |
| Botón de notificaciones | Se agregó `aria-label="Notificaciones"`, con el ícono marcado como decorativo (`aria-hidden="true"`) |
 
### 6.6 Resultados después de las correcciones
 
| Etapa | Qué se ejecutó | Resultado |
|---|---|---|
| Antes de corregir | Suite de 24 tests | Fallaron 22, pasaron 2 |
| Después de los cambios de color | Suite de 24 tests | Pasaron 17 y fallaron 7 |
| Ejecución enfocada de reportes y calificación | 3 especificaciones (6 tests) | Pasaron los 6 |
| Ejecución completa final (27/10/2026) | 24 tests, en 8 archivos | Pasaron los 24 |
 
De los 22 tests que fallaban al inicio, 16 correspondían a violaciones de accesibilidad. Los otros 6 (calificación, reportes y exportación) no se podían ejecutar porque requieren un entorno E2E preparado externamente (`E2E_RUNTIME_FILE`), por lo que su falla no estaba relacionada con la accesibilidad. De los 7 que fallaban después de los cambios de color, 6 eran esos mismos tests y 1 era el botón de notificaciones sin nombre accesible, que se resolvió después.
 
El helper y las reglas evaluadas no se modificaron entre la corrida inicial y la final, por lo que el resultado de 24 sobre 24 indica que axe-core ya no detecta violaciones en los estados evaluados y no que se hayan relajado las condiciones de la prueba.
 
### 6.7 Limitaciones
 
- **Cobertura de roles.** axe-core se ejecutó sobre pantallas públicas y del rol Emprendedor. No cubre las pantallas de Administrador ni de Tester (salvo el registro de Tester Junior), que sí fueron evaluadas con Lighthouse.
- **Reglas de buenas prácticas.** La configuración evalúa solo reglas con etiquetas WCAG. La jerarquía de encabezados (`heading-order`, BUG-ACC-003) y la región principal (`landmark-one-main`) son reglas de buenas prácticas y no están incluidas, por lo que esos hallazgos siguen cubiertos únicamente por Lighthouse.
- **Versión de WCAG.** Las etiquetas utilizadas llegan hasta WCAG 2.1. No se evaluaron los criterios incorporados en WCAG 2.2.
- **Estados no evaluados.** No se evaluó el panel de notificaciones desplegado, por lo que los botones internos (marcar como leída y eliminar) no fueron medidos por axe-core.
- **Entorno.** Las pruebas se ejecutaron sobre la aplicación local, mientras que Lighthouse se ejecutó sobre la aplicación desplegada en Vercel. Los resultados pueden diferir entre ambos entornos.
- **Alcance de la automatización.** Como indica Lighthouse, las herramientas automáticas detectan solo una parte de los problemas posibles. No reemplazan la revisión manual con teclado y lector de pantalla.
---

## 7. Observaciones adicionales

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

## 8. Cumplimiento WCAG y plan de mejora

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

## 9. Conclusión

JuniorBridge obtuvo resultados automáticos de accesibilidad comprendidos entre 86 y 96 puntos, con un promedio general de 92.

La auditoría permitió identificar problemas concretos relacionados con nombres accesibles, contraste, jerarquía de encabezados y estructura semántica.

Los hallazgos fueron documentados mediante Issues y se definieron correcciones justificadas para cada uno. Una vez aplicadas, será necesario repetir la auditoría y completar las comprobaciones manuales para confirmar el cumplimiento de WCAG 2.2 nivel A.

Como complemento a la auditoría con Lighthouse, los casos de contraste y nombre accesible se automatizaron con axe-core dentro de las pruebas E2E de Playwright. Tras aplicar las correcciones, la suite completa (24 tests) pasó sin violaciones en las pantallas públicas y del rol Emprendedor. Esta verificación deja una regresión automática ejecutable en cada cambio. Siguen pendientes la corrección y verificación de la jerarquía de encabezados y de la región principal, la repetición de Lighthouse sobre todas las pantallas y la revisión manual con teclado y lector de pantalla.