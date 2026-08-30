# 📦 Plan de Gestión de la Configuración

El presente **Plan de Gestión de la Configuración (PGC)** establece los criterios adoptados por el equipo de **JuniorBridge** para identificar, organizar y controlar los elementos que conforman el producto y su evolución durante el desarrollo.

---

## 🗂️ Organización del repositorio

JuniorBridge utiliza **Git** como sistema de control de versiones y **GitHub** como plataforma para centralizar el repositorio y facilitar el desarrollo colaborativo.

El proyecto adopta una estrategia de **monorepo**, manteniendo dentro de un único repositorio el código y los distintos artefactos que forman parte del producto.

Esta elección resulta adecuada para JuniorBridge por tratarse de un equipo de tamaño reducido que trabaja sobre un mismo producto y cuyos módulos requieren coordinación entre sí.

El monorepo permite mantener una visión integral del proyecto, centralizar la documentación y gestionar de manera conjunta los cambios que puedan afectar a diferentes partes del sistema.

---

## 🧩 Componentes del producto

A los efectos de la gestión de configuración, el equipo identifica los componentes funcionales que conforman JuniorBridge y los artefactos asociados necesarios para reproducir los distintos estados del producto.

Actualmente se identifican los siguientes componentes:

| Componente | Responsabilidad |
|---|---|
| **Gestión de usuarios y autenticación** | Registro, autenticación y administración de los diferentes tipos de usuarios de la plataforma. |
| **Gestión de proyectos** | Publicación, aprobación, postulación y seguimiento de proyectos dentro de JuniorBridge. |
| **Gestión de reportes de bugs** | Registro y administración de los errores detectados durante las actividades de testing. |
| **Sistema de reputación** | Gestión de calificaciones e historial de desempeño de los usuarios. |
| **Sistema de notificaciones** | Gestión de las comunicaciones generadas por eventos y cambios de estado dentro de la plataforma. |

Junto con estos componentes se gestionan como **elementos de configuración** el código fuente, archivos de configuración, dependencias, documentación, pruebas y demás artefactos necesarios para construir y reproducir un estado determinado de JuniorBridge.

---

## 🏷️ Gestión de versiones

JuniorBridge se encuentra actualmente en **etapa de desarrollo** y todavía no posee una primera versión estable `1.0.0`.

Para identificar la evolución futura del producto, el equipo adopta **Versionado Semántico (SemVer)** mediante el esquema:

`MAJOR.MINOR.PATCH`

El criterio acordado es:

- **MAJOR:** cambios incompatibles o modificaciones significativas del producto.
- **MINOR:** incorporación de nuevas funcionalidades compatibles con las existentes.
- **PATCH:** correcciones de errores sin incorporación de nuevas funcionalidades.

Mientras JuniorBridge permanezca en desarrollo previo a su primera versión estable, podrán utilizarse versiones `0.x.x` para identificar **releases de desarrollo**.

La versión `1.0.0` será establecida cuando el producto alcance el estado funcional y de estabilidad definido por el equipo.

Por este motivo, un **release de desarrollo no implica necesariamente una versión `1.0.0`**.

---

## 📌 Líneas base — Baselines

El equipo establece sus **baselines** a partir de estados significativos y validados del producto.

Durante cada Sprint, las funcionalidades son desarrolladas en sus correspondientes ramas de trabajo e integradas posteriormente en `develop`.

Una vez finalizado el Sprint y luego de realizar las revisiones y validaciones correspondientes, el estado aprobado se integra a `main`.

Por lo tanto:

> **Cada estado aprobado e integrado en `main` al cierre de un Sprint constituye una línea base de JuniorBridge.**

`develop` mantiene el estado de integración del desarrollo en curso, mientras que `main` conserva los estados consolidados utilizados como referencia para continuar la evolución del producto.

### Flujo de establecimiento de una baseline

`feature/*`  
↓  
`develop`  
↓  
**Revisión y validación**  
↓  
**Cierre del Sprint**  
↓  
`main`  
↓  
**BASELINE**

Una baseline no implica necesariamente que JuniorBridge haya alcanzado una versión estable `1.0.0` ni que el producto se encuentre desplegado en producción.

---

## 🌿 Control de cambios y desarrollo colaborativo

Los cambios sobre JuniorBridge se gestionan mediante una **estrategia de branching**, evitando realizar modificaciones directamente sobre los estados consolidados del producto.

El trabajo de cada funcionalidad se desarrolla en ramas específicas y su integración se realiza mediante **Pull Requests**, permitiendo efectuar **code review** antes de incorporar los cambios.

El equipo utiliza además convenciones comunes para la nomenclatura de ramas y mensajes de commit, con el objetivo de mantener un historial comprensible y trazable.

La definición detallada de la estrategia de branching, Pull Requests, revisión e integración de cambios se encuentra documentada en la página **“Organización del Proyecto en GitHub – Sistema de Branching”** de esta Wiki.

---

## 📝 Registro de cambios

Los cambios significativos en la evolución del producto se registran en el archivo **`CHANGELOG.md`** ubicado en la raíz del repositorio.

Su organización sigue el criterio de **Keep a Changelog**, agrupando los cambios relevantes de manera legible y asociándolos a las versiones o releases correspondientes.

El historial detallado continúa disponible mediante los commits del repositorio, mientras que el CHANGELOG funciona como registro resumido de la evolución significativa del producto.