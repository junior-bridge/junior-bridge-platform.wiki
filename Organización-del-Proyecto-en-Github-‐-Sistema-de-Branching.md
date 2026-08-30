# 🌿 Organización del Proyecto en GitHub – Sistema de Branching

Para mantener una organización clara durante el desarrollo de **JuniorBridge**, implementamos una estrategia de branching **basada en Git Flow**, adaptada a la dinámica de trabajo del equipo y al desarrollo por Sprints.

Esta estrategia permite trabajar sobre distintas funcionalidades en paralelo, controlar su integración y mantener separados los cambios en desarrollo de los estados consolidados del producto.

---

## 🌳 Estructura de ramas

🔹 **`main`**  
Contiene los estados consolidados, revisados y aprobados del producto. Al cierre de cada Sprint, el estado validado que se integra en esta rama constituye una **baseline** o línea base de JuniorBridge.

🔸 **`release`**  
Se utiliza para preparar versiones candidatas para entrega, realizando las validaciones y ajustes necesarios antes de su integración en `main`.

Una release no implica necesariamente alcanzar una versión estable `1.0.0`, ya que durante la etapa de desarrollo pueden existir releases previas.

🔶 **`develop`**  
Es la rama de integración del trabajo en curso. Recibe las funcionalidades desarrolladas y aprobadas durante el Sprint.

🔧 **`feature/*`**  
Ramas utilizadas para desarrollar cada funcionalidad, historia de usuario o tarea de manera independiente.

---

## 🚀 Flujo de Trabajo

Cada integrante desarrolla sus tareas en ramas independientes.

Posteriormente:

1. Se desarrolla la funcionalidad en una rama `feature/*`.
2. Se realiza un **Pull Request**.
3. Se realiza **Code Review**.
4. Los cambios aprobados se integran en `develop`.
5. Se realizan las pruebas y validaciones correspondientes.
6. Cuando corresponde preparar una entrega, se utiliza `release`.
7. Al cierre del Sprint, el estado validado se fusiona a `main`.

### Flujo general

`feature/*` → **Pull Request / Code Review** → `develop` → **Pruebas** → `release` → `main`

De esta manera mantenemos la estabilidad, trazabilidad y control de los cambios durante la evolución del producto.

---

## 🏷️ Convención para nombres de ramas

Las ramas se nombran de forma que permitan identificar fácilmente el trabajo que contienen.

Para nuevas funcionalidades se utiliza:

`feature/nombre-de-la-funcionalidad`

Ejemplos:

`feature/login-usuarios`

`feature/gestion-proyectos`

`feature/reporte-bugs`

Los nombres se escriben en minúsculas y las palabras se separan mediante guiones.

---

## 💬 Convención de Commits

Para mantener un historial de cambios claro y trazable, adoptamos la estructura de **Conventional Commits**:

`tipo(alcance): descripción breve`

Tipos utilizados:

| Tipo | Uso |
|---|---|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de errores |
| `docs` | Cambios en documentación |
| `refactor` | Modificación interna del código sin alterar su funcionalidad |
| `test` | Incorporación o modificación de pruebas |
| `chore` | Tareas de mantenimiento o configuración |

Ejemplos:

`feat(auth): agregar inicio de sesión`

`fix(projects): corregir validación de formulario`

`docs(wiki): actualizar sistema de branching`

Cada commit debe representar un cambio concreto y utilizar un mensaje que permita comprender fácilmente la modificación realizada.

---

## 🔀 Pull Requests y Code Review

Los **Pull Requests (PR)** son utilizados para proponer e integrar los cambios realizados en las ramas de trabajo.

Antes de integrar los cambios se realiza una revisión del código (**Code Review**) para verificar que la implementación corresponda con la tarea desarrollada y pueda integrarse correctamente con el resto del proyecto.

Una vez aprobado el Pull Request y realizada la integración en `develop`, la rama `feature/*` correspondiente **se elimina**, ya que cumplió su propósito y sus cambios quedan incorporados en la rama de integración.

Este proceso permite mantener el repositorio organizado, evitar la acumulación de ramas de trabajo finalizadas y conservar la trazabilidad de los cambios mediante los commits y Pull Requests registrados en GitHub.

---

## 👥 Responsabilidades del equipo

La gestión del repositorio es una responsabilidad compartida por los integrantes de JuniorBridge.

Cada integrante es responsable de:

- trabajar en la rama correspondiente a su tarea;
- realizar commits que permitan identificar los cambios realizados;
- generar Pull Requests para proponer la integración de su trabajo;
- participar en la revisión de cambios cuando corresponda;
- mantener su trabajo actualizado respecto de las ramas compartidas;
- resolver posibles conflictos antes de completar la integración.

La integración y validación de los cambios requiere la coordinación del equipo, especialmente durante el cierre de cada Sprint y la preparación de releases.