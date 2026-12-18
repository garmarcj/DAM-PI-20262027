# Sprint 5. Gestión de equipos ágiles, Product Backlog y gobernanza

---

## Semana 13. Acta de constitución, innovación sectorial, Product Backlog grupal y Sprint Backlog 5

---

### Día 13 - 1 sesión

#### Teoría. Del proyecto individual al producto grupal: Acta de Constitución, innovación y Product Backlog

#### 1. Caso guía en AzaharTech

Es viernes 8 de enero de 2027 por la tarde en la sede de **AzaharTech** en Castellón de la Plana. Tras las vacaciones de Navidad, el estudio arranca la **Fase Grupal** del curso: los desarrolladores dejan atrás el trabajo en solitario del primer trimestre y se integran en **ocho equipos** distribuidos entre las divisiones **Aula Y** y **Aula L** sobre un repositorio compartido en GitHub.

Durante las sesiones de ayer y de esta mañana en Entornos de Desarrollo, los equipos ya han configurado sus tableros Kanban en GitHub Projects, han estimado sus primeras tareas técnicas mediante *Story Points* y han abierto sus primeras ramas `feature/...`. En la pizarra digital de Proyecto Intermodular, **Laia Claramunt** proyecta la evolución del caso guía del **IES El Caminàs** —que incorporará colecciones dinámicas en Java (`ArrayList`, `HashMap`, iteradores y bucles `for-each`) junto con validaciones mediante expresiones regulares— y repasa la tabla oficial de equipos constituidos:

| División | Equipo | Proyecto asignado | Tamaño | Roles constituidos |
| :---: | :---: | :--- | :---: | :--- |
| **Aula Y** | **Equipo 01** | **Aventura conversacional** | 4 miembros | Coordinador, Portavoz, Responsable material, Secretario |
| **Aula Y** | **Equipo 02** | **Motor de recomendación** | 3 miembros | Coordinador, Portavoz, Secretario |
| **Aula Y** | **Equipo 03** | **Cotizador cloud** | 3 miembros | Coordinador, Portavoz, Secretario |
| **Aula Y** | **Equipo 04** | **Bóveda de contraseñas** | 3 miembros | Coordinador, Portavoz, Secretario |
| **Aula L** | **Equipo 01** | **Cotizador cloud** | 3 miembros | Coordinador, Portavoz, Secretario |
| **Aula L** | **Equipo 02** | **Aventura conversacional** | 4 miembros | Coordinador, Portavoz, Responsable material, Secretario |
| **Aula L** | **Equipo 03** | **Motor de recomendación** | 4 miembros | Coordinador, Portavoz, Responsable material, Secretario |
| **Aula L** | **Equipo 04** | **Simulador de físicas 2D** | 3 miembros | Coordinador, Portavoz, Secretario |

Junto a ella, **Alba Torres** y **Pau Ferrer** revisan cómo enfocar las nuevas entregas hasta el mes de abril. **Laia Claramunt** inicia la sesión:

> *«En Entornos de Desarrollo habéis montado la infraestructura técnica de colaboración: tablero Kanban, Story Points, ramas remotas y Pull Requests. Pero una consultora profesional no empieza a picar código grupal sin legitimar formalmente al equipo ni estudiar el mercado al que se dirige.*
>
> *En Proyecto Intermodular asumimos la gobernanza y la visión estratégica del producto. Hoy debéis formalizar tres pilares esenciales: primero, firmar vuestra **Acta de Constitución del Equipo** con el reparto de roles de gestión (Matriz RACI) y las normas de convivencia; segundo, realizar un **Análisis de Oportunidades de Innovación en el Sector** que justifique qué valor diferencial aporta vuestro proyecto frente a las soluciones existentes; y tercero, construir, priorizar y temporizar en un **Roadmap** completo (Sprints 5 al 8) vuestro **Product Backlog grupal**.*
>
> *Ese Product Backlog alimentará vuestro tablero Kanban durante todo el segundo trimestre. Hoy lo diseñaremos, lo visualizaremos y abriremos el **Sprint Backlog 5 (7 – 29 de enero)** trabajando siempre desde una rama `feature/...` y Pull Request, sin tocar `main` directamente»*.

---

#### 2. Fundamentos de gobernanza, innovación y gestión del producto

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│               GOBERNANZA, INNOVACIÓN Y TEMPORIZACIÓN DEL PRODUCTO GRUPAL               │
├──────────────────────────┬─────────────────────────────┬───────────────────────────────┤
│ 1. Acta y Matriz RACI    │ 2. Innovación Sectorial     │ 3. Backlog MoSCoW y Roadmap   │
├──────────────────────────┼─────────────────────────────┼───────────────────────────────┤
│ Formalizar integrantes,  │ Detectar carencias del      │ Redactar historias INVEST,    │
│ roles oficiales, normas  │ mercado y definir la        │ priorizar con MoSCoW y        │
│ de bloqueo y asignación  │ propuesta de valor          │ temporizar entregas entre los │
│ de responsabilidades.    │ diferencial del proyecto.   │ Sprints 5, 6, 7 y 8.          │
└──────────────────────────┴─────────────────────────────┴───────────────────────────────┘
```

##### A. Acta de constitución del equipo de AzaharTech y Matriz RACI

El **Acta de Constitución** (*Project / Team Charter*) es el documento fundacional que oficializa la creación del equipo de trabajo ante la consultora:

* **Identificación nominal y compromiso.** Recoge el nombre completo de los 3 o 4 integrantes, su usuario de GitHub, su rol oficial (**Coordinador**, **Portavoz**, **Secretario** y, en equipos de 4 miembros, **Responsable material**) y la justificación breve del proyecto seleccionado de la bolsa.
* **Normas operativas internas.** Horarios máximos de respuesta en el canal de comunicación, dinámica de reuniones breves (*Daily Scrum*), criterio para resolver empates y protocolo obligatorio ante bloqueos técnicos (*pedir ayuda tras 30–45 minutos de atasco para activar programación en pareja*).
* **Matriz RACI de responsabilidades.** Cruza los entregables clave del proyecto con los roles del equipo asignando una de cuatro funciones:
    * **R (*Responsible*).** Quien ejecuta la tarea o redacta el entregable.
    * **A (*Accountable*).** Quien aprueba finalmente y responde de la calidad del resultado (solo un rol por fila).
    * **C (*Consulted*).** Quien aporta criterio técnico o realiza revisión cruzada (*Code Review*).
    * **I (*Informed*).** Quien recibe aviso cuando la tarea se completa.

##### B. Análisis de oportunidades de innovación en el sector

Antes de priorizar funcionalidades, el equipo analiza el sector profesional vinculado a su proyecto de la bolsa para detectar **oportunidades de innovación** reales:

* **Diagnóstico de soluciones existentes.** ¿Qué herramientas o aplicaciones similares existen actualmente en el mercado y qué carencias presentan (complejidad excesiva, coste elevado de licencias, falta de personalización, ausencia de trazabilidad o seguridad deficiente)?
* **Tendencias tecnológicas aplicables.** Identificar qué mejoras técnicas progresivas aportan valor real sin salirse del alcance del ciclo (*ejemplo: automatización de cálculos en tiempo real en un cotizador cloud, reglas inteligentes de filtrado en un motor de recomendación o validación estricta de patrones en una bóveda de contraseñas*).
* **Propuesta de valor diferencial.** Sintetizar en una frase clara qué hace que la solución desarrollada por el equipo en AzaharTech sea más útil, accesible o robusta para el cliente final.

##### C. Creación, priorización (MoSCoW) y temporización (*Product Roadmap*)

El **Product Backlog grupal** transforma las necesidades detectadas en **Historias de Usuario (HU)** redactadas desde la perspectiva del usuario:

> **«Como** *[rol de usuario]*, **quiero** *[funcionalidad o acción]* **para** *[beneficio obtenido]*»

Cada historia debe cumplir el criterio **INVEST** (**I**ndependiente, **N**egociable, **V**aliosa, **E**stimable, **P**equeña y **T**estable) e incorporar **Criterios de Aceptación** verificables. Para ordenar su ejecución combinamos dos técnicas:

1. **Priorización MoSCoW:**
    * **M (*Must Have*).** Requisitos nucleares imprescindibles en el Sprint 5 (*ejemplo: entidades base, colecciones `ArrayList` e indexación con `HashMap`*).
    * **S (*Should Have*).** Funcionalidades de alto valor importantes para el sprint (*ejemplo: validaciones de formato mediante expresiones regulares*).
    * **C (*Could Have*).** Mejoras deseables de consultas o estadísticas si el equipo mantiene buen ritmo de entrega.
    * **W (*Won't Have this time*).** Épicas avanzadas que se reservan explícitamente para los sprints siguientes.

2. **Temporización del Product Backlog (*Product Roadmap* Sprints 5–8):**
   Las historias pospuestas no quedan en el limbo; se distribuyen en una hoja de ruta realista alineada con la evolución técnica del segundo trimestre:
    * **Sprint 5 (7 – 29 ene).** Estructuras dinámicas en memoria (`ArrayList`, `HashMap`, iteradores, `for-each`) y validación con expresiones regulares.
    * **Sprint 6 (1 – 19 feb).** Extensión avanzada del dominio (herencia, clases abstractas, interfaces, polimorfismo), batería de pruebas unitarias automatizadas y diseño centrado en el usuario (UX/UI).
    * **Sprint 7 (22 feb – 19 mar).** Interfaces gráficas de usuario (Swing), mejora continua de código y validación directa con el cliente.
    * **Sprint 8 (22 mar – 23 abr).** Persistencia en ficheros (texto, binarios, serialización, JSON/XML), empaquetado automatizado y estudio económico global.

##### D. Conexión con Kanban, Story Points y visualización del Mapa de Producto

En **PI** definimos las épicas, las historias MoSCoW y el *Roadmap*; en **ED**, el equipo toma las historias seleccionadas para el Sprint 5, realiza el *Planning Poker* en **Story Points** (`1, 2, 3, 5, 8`) y las descompone en *Issues* dentro de la columna `To Do` del tablero Kanban en GitHub Projects.

Para representar visualmente el conjunto de épicas, prioridades y su temporización (*User Story Map*) disponemos de dos modalidades:

1. **Mapa declarativo mediante código (Mermaid en Markdown).** A través de un bloque `flowchart TB` integrado en el documento Markdown se agrupan las historias por épica y horizonte de entrega, manteniéndose versionado en texto plano sin conflictos binarios en Git.
2. **Mapa visual con software de diagramación (Draw.io Desktop).** Para construir un *User Story Map* con tarjetas de colores por columnas (épicas) y filas (MoSCoW / Sprints), **Draw.io** es una herramienta libre y multiplataforma. En entornos GNU/Linux puede ejecutarse descargando su paquete portable en formato AppImage en la carpeta personal (`~/bin/` o `~/Descargas/`), otorgando permisos de ejecución con `chmod +x drawio-x86_64.AppImage` y lanzándolo directamente desde el espacio de usuario, exportando la imagen recortada a `pi/docs/img/story-map.png`.

##### E. Fuentes técnicas oficiales y uso ético de la Inteligencia Artificial

* **Marcos de referencia ágil y técnico.** Guía Scrum oficial, *User Story Mapping* (Jeff Patton) y documentación oficial de Oracle Java SE 21 (`ArrayList`, `HashMap`, `Iterator`, `java.util.regex`).
* **Uso ético y crítico de la IA.** La IA puede apoyar el análisis de tendencias de innovación en el sector o ayudar a dividir épicas en historias INVEST. El equipo debe contrastar siempre la viabilidad real de cada propuesta frente a las fechas del *Roadmap* (Sprints 5–8) y registrar cada consulta literal en el *Prompt Log*.

---

#### Laboratorio. Acta de constitución, análisis de innovación, Product Backlog y Sprint Backlog 5

Laia Claramunt coordina las instrucciones prácticas para los equipos:

> *«Trabajaréis en vuestro repositorio grupal compartido respetando siempre el flujo seguro de Git: **nadie realiza commits directos sobre `main`**. Actualizad primero vuestra rama `main` local, cread una rama **`feature/pi-product-backlog`**, redactad entre todo el equipo vuestra **Acta de Constitución**, el **Análisis de Innovación en el Sector** y el **Product Backlog con Roadmap**, abrid el **`sprint5-backlog.md`** y enviad todo mediante **Pull Request** revisada por un compañero»*.

---

##### Paso 1. Creación del Acta de Constitución y Product Backlog (`pi/docs/product-backlog.md`)

1. En **IntelliJ IDEA**, dentro del **repositorio compartido de tu equipo**, asegúrate de estar en `main` y pulsa **`Ctrl + T`** (*Update Project*) para sincronizar los últimos cambios integrados.
2. Desde el widget de Git, crea la nueva rama de trabajo: **`feature/pi-product-backlog`**.
3. En la carpeta `pi/docs/` del repositorio grupal, crea el archivo `product-backlog.md`.
4. Redacta el contenido adaptando la plantilla al proyecto asignado a **tu equipo** y al número real de integrantes (**3 o 4 miembros**):

````markdown
# Acta de Constitución, Innovación Sectorial y Product Backlog Grupal
**Consultora:** AzaharTech Software Consulting  
**Aula y Equipo:** [Aula Y / Aula L] — [Equipo 01 / 02 / 03 / 04]  
**Proyecto Asignado:** [Aventura conversacional / Motor de recomendación / Cotizador cloud / Bóveda de contraseñas / Simulador de físicas 2D]  
**Tamaño del equipo:** [3 miembros / 4 miembros]  
**Fecha de constitución:** 8 de enero de 2027  
**Versión:** 1.0 (Sprint 5)  

---

## 1. Acta de Constitución del Equipo de AzaharTech

### 1.1. Integrantes, roles y compromiso formal
Los abajo firmantes se constituyen formalmente como equipo de desarrollo ágil dentro de AzaharTech para ejecutar el proyecto seleccionado de la bolsa de proyectos hasta su defensa final:

| Nombre y Apellidos | Usuario GitHub | Rol Oficial Asignado | Aceptación del Compromiso |
| :--- | :--- | :--- | :---: |
| [Nombre Apellido 1] | `@usuario1` | **Coordinador** | Aceptado (`08/01/2027`) |
| [Nombre Apellido 2] | `@usuario2` | **Portavoz** | Aceptado (`08/01/2027`) |
| [Nombre Apellido 3] | `@usuario3` | **Secretario** | Aceptado (`08/01/2027`) |
| [Nombre Apellido 4 *(si aplica)*] | `@usuario4` | **Responsable material** *(si 4 miembros)* | Aceptado (`08/01/2027`) |

* **Justificación de la elección:** [Explicar brevemente por qué este proyecto de la bolsa resulta idóneo para el equipo y qué problema principal resuelve para el usuario final].

### 1.2. Normas operativas de convivencia
* **Canal de comunicación:** [Plataforma acordada] con compromiso de respuesta en menos de 24 h lectivas.
* **Protocolo ante bloqueos:** Tras 30–45 minutos de bloqueo técnico o de Git sin avance, el miembro solicita ayuda al Coordinador para resolverlo en *pair programming*.
* **Regla de oro del repositorio:** Rama `main` protegida. Todo cambio entra mediante rama `feature/...` y *Pull Request* revisada por al menos otro compañero.

### 1.3. Matriz de Responsabilidades (RACI)
*(Leyenda: **R** = Ejecuta, **A** = Aprueba y responde del resultado, **C** = Consultado/Revisa, **I** = Informado)*

| Entregable / Proceso Clave | Coordinador | Portavoz | Secretario | Resp. Material *(si 4 miembros)* |
| :--- | :---: | :---: | :---: | :---: |
| Gestión del tablero Kanban y límites WIP | **A / R** | C | I | R *(higiene tablero)* |
| Redacción del Acta, Product Backlog y memoria PI | C | C | **A / R** | I |
| Revisión cruzada (*Code Review*) en Pull Requests | **C** | **A / C** | **C** | **C** |
| Defensa oral (*Sprint Review*) y comunicación externa | C | **A / R** | C | I |
| Desarrollo de código Java en ramas `feature/*` | **R** | **R** | **R** | **R** |
| Estructura de paquetes, `.gitignore` y recursos comunes | **A** *(en eq. 3)* | I | **R** *(en eq. 3)* | **A / R** *(en eq. 4)* |

---

## 2. Análisis de Oportunidades de Innovación en el Sector

* **Situación actual del sector y carencias detectadas:** [Describir qué limitaciones presentan las herramientas actuales en este ámbito: interfaces rígidas, falta de validaciones robustas, ausencia de personalización o procesos manuales lentos].
* **Oportunidades de innovación tecnológica identificadas:** [Señalar 2 o 3 oportunidades concretas que nuestro software puede aprovechar de forma progresiva: estructuración dinámica de datos sin límites fijos, búsquedas instantáneas indexadas, filtrado inteligente o automatización de cálculos y reglas de negocio].
* **Propuesta de valor diferencial de AzaharTech:** [Resumir en 2–3 líneas qué aporta nuestra solución frente a las alternativas tradicionales del sector en términos de agilidad, fiabilidad y experiencia de usuario].

---

## 3. Product Backlog Grupal (Historias de Usuario INVEST y MoSCoW)

| ID | Épica | Historia de Usuario | Criterios de Aceptación Verificables | Prioridad MoSCoW | Estimación | Sprint Previsto |
| :---: | :--- | :--- | :--- | :---: | :---: | :---: |
| **HU-01** | Modelo Base | Como desarrollador del núcleo, quiero disponer de las entidades principales encapsuladas para representar el dominio grupal. | Clases creadas con atributos `private`, constructores validados y métodos de consulta; compila sin errores. | **Must Have** | **2 SP** | Sprint 5 |
| **HU-02** | Colecciones Dinámicas | Como usuario del sistema, quiero almacenar, recorrer y gestionar un número ilimitado de elementos en un `ArrayList` para operar sin límites fijos. | Permite altas, bajas y recorrido seguro con `for-each` o `Iterator` sin desbordamientos ni nulos. | **Must Have** | **3 SP** | Sprint 5 |
| **HU-03** | Indexación | Como usuario, quiero localizar elementos instantáneamente por su identificador único en un `HashMap` para evitar duplicidades y esperas. | Recupera objetos por clave en acceso directo y rechaza claves duplicadas avisando al usuario. | **Must Have** | **3 SP** | Sprint 5 |
| **HU-04** | Validación | Como responsable de calidad, quiero validar entradas clave mediante expresiones regulares (`regex`) para impedir formatos erróneos. | Toda cadena que incumpla el patrón es rechazada con aviso claro y bucle de reintento. | **Should Have** | **3 SP** | Sprint 5 |
| **HU-05** | Consultas | Como usuario avanzado, quiero filtrar o calcular estadísticas sobre los datos almacenados para obtener resúmenes útiles en consola. | Muestra resultados filtrados o métricas agregadas sobre las colecciones sin alterar los datos originales. | **Could Have** | **5 SP** | Sprint 5 / Backlog |
| **HU-06** | Arquitectura Extensible | Como desarrollador, quiero ampliar la jerarquía de entidades mediante herencia, interfaces y polimorfismo junto con pruebas automatizadas para escalar el sistema. | Jerarquía operativa con `@Override`, polimorfismo verificado y batería de pruebas unitarias superada. | **Won't Have (S5)** | **8 SP** | **Sprint 6** |
| **HU-07** | Interfaz Gráfica | Como usuario final, quiero interactuar mediante ventanas, botones y formularios gráficos (Swing) para operar la herramienta sin usar la consola. | Interfaz gráfica operativa conectada al modelo y validada mediante pruebas de aceptación. | **Won't Have (S5)** | **8 SP** | **Sprint 7** |
| **HU-08** | Persistencia | Como usuario final, quiero guardar y recuperar automáticamente los datos en ficheros al cerrar y abrir la aplicación para no perder información. | Los datos permanecen almacenados en disco entre sesiones y la aplicación cuenta con empaquetado `.jar`. | **Won't Have (S5)** | **8 SP** | **Sprint 8** |

---

## 4. Temporización (*Product Roadmap*) y Mapa de Producto

### 4.1. Hoja de ruta de entregas (Sprints 5 a 8)
* **Sprint 5 (7 – 29 ene):** Incremento `v0.5` — Colecciones dinámicas (`ArrayList`, `HashMap`), iteradores y validaciones con expresiones regulares (`HU-01` a `HU-05`).
* **Sprint 6 (1 – 19 feb):** Incremento `v0.6` — POO avanzada (herencia, interfaces, polimorfismo), pruebas automatizadas JUnit y diseño centrado en el usuario UX/UI (`HU-06`).
* **Sprint 7 (22 feb – 19 mar):** Incremento `v0.7` — Interfaz gráfica en Swing, refactorización asistida y validación con el cliente (`HU-07`).
* **Sprint 8 (22 mar – 23 abr):** Entrega final `v1.0` — Persistencia en ficheros, empaquetado automatizado y estudio económico del proyecto (`HU-08`).

### 4.2. Mapa visual de producto (*User Story Map*)

Elige una de las dos modalidades técnicas para visualizar el mapa de épicas y su temporización:

#### Opción A: Mapa declarativo mediante código Mermaid

```mermaid
flowchart TB
    subgraph S5["Sprint 5 (7–29 ene): Colecciones y Validación"]
        HU1["HU-01: Entidades base (Must - 2 SP)"]
        HU2["HU-02: Colección ArrayList (Must - 3 SP)"]
        HU3["HU-03: Índice HashMap (Must - 3 SP)"]
        HU4["HU-04: Validación Regex (Should - 3 SP)"]
        HU5["HU-05: Filtros y estadísticas (Could - 5 SP)"]
    end
    subgraph S6["Sprint 6 (1–19 feb): Extensibilidad y Calidad"]
        HU6["HU-06: Herencia, Polimorfismo y UX/UI (8 SP)"]
    end
    subgraph S7["Sprint 7 (22 feb–19 mar): Experiencia Visual"]
        HU7["HU-07: Interfaz Gráfica Swing (8 SP)"]
    end
    subgraph S8["Sprint 8 (22 mar–23 abr): Almacenamiento y Cierre"]
        HU8["HU-08: Persistencia en Ficheros (8 SP)"]
    end

    S5 --> S6 --> S7 --> S8
```

#### Opción B: Mapa visual exportado desde Draw.io

Si el equipo ha diseñado el *User Story Map* mediante **Draw.io Desktop**, guardad la imagen recortada en `pi/docs/img/story-map.png` y referenciadla aquí:

![Mapa de Historias de Usuario y Roadmap del Proyecto](img/story-map.png)  
*Figura 1. User Story Map grupal organizado por épicas, prioridad MoSCoW y horizonte de entrega (Sprints 5–8).*

---

## 5. Fuentes técnicas y estándares de referencia
* **Scrum Guide (Ken Schwaber & Jeff Sutherland):** Definición del *Product Backlog*, roles y compromiso hacia el objetivo del sprint.
* **User Story Mapping (Jeff Patton):** Organización visual de historias de usuario centradas en el flujo de valor y entregas incrementales.
* **Oracle Java SE 21 Documentation:** Especificaciones oficiales de `java.util.ArrayList`, `java.util.HashMap`, `java.util.Iterator` y `java.util.regex.Pattern`.

---

## 6. Registro ético de uso de Inteligencia Artificial (Prompt Log)

| Fecha | Herramienta | Objetivo de la consulta | Prompt introducido (literal) | Revisión crítica y ajuste aplicado |
| :---: | :---: | :--- | :--- | :--- |
| 08/01/2027 | ChatGPT / Claude | Identificar oportunidades de innovación y redactar historias INVEST | *"Para un proyecto Java sobre [tu dominio], señala qué carencias suelen tener las soluciones actuales del sector y propón 4 historias de usuario con criterios de aceptación para trabajar con ArrayList y HashMap..."* | Se descartaron propuestas con bases de datos externas o servicios web en la nube ajenos al alcance del curso, ajustando la temporización de herencia, Swing y ficheros a los Sprints 6, 7 y 8 respectivamente. |
````

---

##### Paso 2. Apertura del Sprint Backlog 5 grupal (`pi/backlog/sprint5-backlog.md`)

1. En la carpeta `pi/backlog/` del repositorio compartido, cread el archivo `sprint5-backlog.md`.
2. Registrad las tareas transversales del **Sprint 5 (7 – 29 de enero de 2027)** reflejando el reparto real entre los miembros del equipo y los *Story Points* acordados en el *Planning Poker*:

```markdown
# Sprint Backlog 5 — [Nombre del Proyecto del Equipo]
**Aula y Equipo:** [Aula Y / Aula L] — [Equipo 0X]  
**Periodo:** 7 – 29 de enero de 2027  
**Capacidad del equipo:** [3 miembros / 4 miembros]  

## Objetivo general del Sprint 5
Construir el incremento grupal v0.5: constituir formalmente el equipo, analizar oportunidades de innovación sectorial y definir el Product Backlog temporizado en Proyecto Intermodular; coordinar el desarrollo mediante GitHub Projects (Kanban), Story Points, Pull Requests y resolución visual de conflictos en Entornos de Desarrollo; e implementar colecciones dinámicas (`ArrayList`, `HashMap`, iteradores, `for-each`) y validaciones con expresiones regulares en Programación.

---

## Tareas

### Módulo: Proyecto Intermodular (PI)
- [ ] T-PI-18: Formalizar el Acta de Constitución, Matriz RACI, análisis de innovación sectorial y Product Backlog con Roadmap (`pi/docs/product-backlog.md` o `pi/docs/img/story-map.png`) — Responsable: [Secretario / Equipo]
- [ ] T-PI-19: Registrar el uso ético de IA (*Prompt Log*) en la innovación sectorial e historias de usuario — Responsable: [Secretario]
- [ ] T-PI-20: Evaluar métricas de flujo del equipo (*Velocity*, *Burndown*), riesgos colaborativos y retrospectiva intermedia (Semana 14) — Responsable: [Coordinador]
- [ ] T-PI-21: Consolidar el Capítulo 5 en `pi/docs/memoria.md` y preparar la Sprint Review grupal v0.5 (Cierre Sprint 5) — Responsable: [Portavoz / Equipo]

### Módulo: Entornos de Desarrollo (ED)
- [ ] T-ED-14: Configurar el tablero Kanban en GitHub Projects con límite WIP, Issues y Story Points (`2 SP`) — Responsable: [Coordinador / Resp. material]
- [ ] T-ED-15: Aplicar el flujo de ramas compartidas `feature/*`, revisión cruzada (*Code Review*) y Pull Requests hacia `main` (`2 SP`) — Responsable: [Todos los miembros]
- [ ] T-ED-16: Resolver conflictos de fusión de forma visual con *3-Way Merge* en IntelliJ IDEA (Semana 14) (`3 SP`) — Responsable: [Todos los miembros]
- [ ] T-ED-17: Documentar la evolución del trabajo colaborativo en `ed/docs/trabajo-equipo.md` (`1 SP`) — Responsable: [Secretario]

### Módulo: Programación (PR)
- [ ] T-PR-13: Implementar y adaptar las clases entidad del dominio grupal (`HU-01` · `2 SP`) — Responsable: [Miembro asignado]
- [ ] T-PR-14: Gestionar colecciones dinámicas de objetos mediante `ArrayList`, iteradores y bucles `for-each` (`HU-02` · `3 SP`) — Responsable: [Miembro asignado]
- [ ] T-PR-15: Indexar y buscar entidades por clave única utilizando `HashMap` (`HU-03` · `3 SP`) — Responsable: [Miembro asignado]
- [ ] T-PR-16: Validar entradas críticas mediante expresiones regulares (`Pattern` / `Matcher`) (`HU-04` · `3 SP`) — Responsable: [Miembro asignado]
```

---

##### Paso 3. Confirmación en rama, *Pull Request* y sincronización del equipo

Siguiendo estrictamente el protocolo compartido del estudio:

1. **Verificar rama activa.** Comprueba en el widget de Git de IntelliJ IDEA que te encuentras en **`feature/pi-product-backlog`** (nunca en `main`).
2. **Confirmar cambios locales.** Pulsa **`Ctrl + K`** y selecciona:
    * `pi/docs/product-backlog.md`
    * `pi/backlog/sprint5-backlog.md`
    * *(Opcional)* `pi/docs/img/story-map.png` si habéis utilizado Draw.io Desktop.
3. Escribe el mensaje de confirmación aplicando el estándar **Conventional Commits**:

```text
docs(pi): formalizar acta de equipo, innovacion sectorial, product backlog y abrir sprint 5
```

4. **Publicar la rama en remoto.** Pulsa **`Ctrl + Shift + K`** (*Push*), comprueba que el destino es **`origin/feature/pi-product-backlog`** y haz clic en **Push**.
5. **Abrir Pull Request y revisar en equipo.** En GitHub, abre una **Pull Request** (`base: main` $\leftarrow$ `compare: feature/pi-product-backlog`), asigna como **Reviewer** a otro compañero del equipo (por ejemplo, el **Coordinador** o el **Portavoz**) para que verifique las firmas del acta, el análisis de innovación, la temporización de Sprints 5–8 y la Matriz RACI.
6. **Fusión y actualización global.** Una vez aprobada la PR, fusionadla con **Merge pull request**, eliminad la rama remota con **Delete branch** y pedid a todos los miembros del equipo que en IntelliJ IDEA cambien a **`main`** y pulsen **`Ctrl + T`** (*Update Project*) para disponer del documento y backlog actualizados en local.

---

## Semana 14. Seguimiento ágil, riesgos colaborativos y retrospectiva intermedia

---

### Día 14 - 1 sesión

#### Teoría. Métricas de flujo en equipo, riesgos de integración y retrospectiva intermedia

#### 1. Caso guía en AzaharTech

Es viernes 15 de enero de 2027 por la tarde en las oficinas de **AzaharTech** en Castellón de la Plana. El **Sprint 5 (7 – 29 de enero)** avanza hacia su segunda mitad. Durante esta semana, en Entornos de Desarrollo los ocho equipos de **Aula Y** y **Aula L** ya han comprobado qué sucede cuando dos compañeros editan las mismas líneas de un archivo compartido y han aprendido a resolverlo técnicamente mediante el **3-Way Merge** visual en IntelliJ IDEA.

En la sala de seguimiento, **Laia Claramunt** proyecta el tablero Kanban del proyecto piloto del **IES El Caminàs**. Detecta dos señales preocupantes en la pantalla: por un lado, **Pau Ferrer** y **Alba Torres** tuvieron que detenerse media hora el miércoles para fusionar sus cambios en `GestorAccesos.java` porque ninguno avisó en la *Daily* de que estaba modificando la misma colección; por otro lado, hay **tres tarjetas detenidas en la columna `In Review`** desde hace dos días mientras varios miembros ya han empezado nuevas ramas.

Laia reúne a los **Coordinadores**, **Portavoces**, **Secretarios** y **Responsables de material** de los equipos frente al tablero:

> *«En Entornos de Desarrollo habéis aprendido la técnica para resolver un choque en el código: el 3-Way Merge. Pero desde la gestión de proyectos, cuando dos compañeros chocan repetidamente en el mismo archivo o las Pull Requests se atascan en `In Review`, el problema no es de Git: es un **fallo de coordinación y flujo**.*
>
> *Un equipo de 3 o 4 personas necesita medir su velocidad real de entrega hasta la fecha de cierre del **29 de enero**. No basta con tener muchas ramas abiertas; debemos mirar cuántos **Story Points** han llegado realmente a **`Done`** mediante un gráfico **Burndown**, vigilar que no se rompa el límite **WIP**, proteger el alcance del Roadmap evitando adelantar funcionalidades de los Sprints 6–8, anticipar los **riesgos colaborativos** y celebrar una **Retrospectiva Intermedia** para corregir malos hábitos antes de la recta final.*
>
> *Hoy analizaremos vuestras métricas reales de seguimiento, formalizaremos los planes de contingencia de equipo y actualizaremos el **Sprint Backlog 5** trabajando siempre desde una rama `feature/...` y Pull Request»*.

---

#### 2. Fundamentos de control ágil y gestión de riesgos en equipo

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                    CONTROL ÁGIL EN LA MITAD DEL SPRINT GRUPAL                          │
├──────────────────────────┬─────────────────────────────┬───────────────────────────────┤
│ 1. Métricas de Flujo     │ 2. Riesgos Colaborativos    │ 3. Retrospectiva Intermedia   │
├──────────────────────────┼─────────────────────────────┼───────────────────────────────┤
│ Medir Velocity, respetar │ Prevenir cuellos de botella │ Aplicar el ciclo Start - Stop │
│ el límite WIP y trazar   │ en Code Review, conflictos  │ - Continue para ajustar el    │
│ el gráfico Burndown.     │ en archivos y bloqueos.     │ trabajo hasta el 29 de enero. │
└──────────────────────────┴─────────────────────────────┴───────────────────────────────┘
```

##### A. Métricas ágiles del equipo: Velocidad, WIP y Gráfico Burndown

Para evaluar si el equipo alcanzará el objetivo del Sprint 5 el 29 de enero sin agobios de última hora, empleamos tres indicadores objetivos:

* **Velocidad (*Velocity*).** Es la suma de **Story Points** de las tarjetas que ya han alcanzado la columna **`Done`** (fusionadas en `main` y verificadas). No cuentan las tarjetas que siguen en `In Progress` ni en `In Review`. Un equipo de 4 miembros (`Y-01`, `L-02`, `L-03`) maneja una capacidad distinta a uno de 3 miembros; cada equipo evalúa su velocidad exclusivamente respecto a su propio compromiso.
* **Control del *WIP Limit* y *Walk the Board*.** Si hay más tarjetas en `In Progress` que integrantes en el equipo, o si se acumulan tarjetas en `In Review`, el flujo se bloquea. En la *Daily Scrum*, el **Coordinador** debe priorizar desatascar `In Review` antes de abrir tareas nuevas en `To Do`.
* **Gráfico *Burndown*.** Representa los *Story Points* restantes a lo largo del sprint (`7 – 29 de enero`), comparando la **línea ideal** de descenso progresivo con la **línea real** del equipo. Si la línea real se estanca en horizontal durante varios días, evidencia ramas demasiado grandes sin fusionar o bloqueos técnicos sin comunicar.

##### B. Modelado del *Burndown*: código declarativo y hoja de cálculo libre

Para generar y publicar el gráfico *Burndown* de seguimiento en la documentación del equipo disponemos de dos alternativas:

1. **Gráfico declarativo mediante código (Mermaid en Markdown).** A través de un bloque `xychart-beta` embebido en Markdown se describen las fechas de control en el eje horizontal y los *Story Points* pendientes (ritmo ideal frente al real) en el eje vertical. Al ser texto plano, se revisa fácilmente en *Pull Requests* y se renderiza automáticamente en GitHub.
2. **Hoja de cálculo y graficación visual (LibreOffice Calc).** Para quienes prefieran calcular automáticamente los sumatorios de *Story Points*, porcentajes de avance y generar un gráfico de líneas personalizado, **LibreOffice Calc** es una aplicación libre y multiplataforma. En entornos GNU/Linux puede ejecutarse descargando su paquete portable en formato AppImage en la carpeta personal (`~/bin/` o `~/Descargas/`), asignando permisos de ejecución mediante `chmod +x` y lanzándolo directamente desde el espacio de usuario, exportando el gráfico recortado en formato PNG en `pi/docs/img/burndown-sprint5.png`.

##### C. Riesgos específicos del trabajo colaborativo y planes de contingencia

El desarrollo en equipo introduce riesgos organizativos y técnicos propios de compartir código y calendario:

* **Colisiones recurrentes en archivos compartidos.** Varios miembros editan simultáneamente el menú principal o la clase gestora de `ArrayList` y `HashMap`.
    * *Prevención y contingencia:* Repartir responsabilidades por clase, mantener *Pull Requests* pequeñas y frecuentes, y que el **Coordinador** ordene las fusiones en la *Daily* usando el *3-Way Merge* visual en IntelliJ IDEA si llega a producirse choque.
* **Cuello de botella en *Code Review*.** Las ramas terminadas esperan días en `In Review` sin aprobación.
    * *Prevención y contingencia:* Aplicar la rueda de revisión cruzada coordinada por el **Portavoz** al inicio de cada sesión.
* **Desviación del *Roadmap* (*Scope Creep*) o bloqueo silencioso.** Un miembro intenta adelantar elementos de futuros sprints (como interfaz gráfica Swing o persistencia en ficheros) o queda atascado con un iterador o expresión regular sin pedir ayuda.
    * *Prevención y contingencia:* Ceñirse estrictamente a las historias del Sprint 5 (`HU-01` a `HU-05`), respetar la regla del Acta de Constitución (pedir ayuda tras 30–45 minutos de bloqueo) y activar *pair programming*.

##### D. La Retrospectiva Intermedia (*Start - Stop - Continue*)

A diferencia de la *Sprint Review* (orientada al producto), la **Retrospectiva** evalúa la forma de trabajar del equipo como grupo. En el ecuador del sprint celebramos una dinámica estructurada en tres columnas:

* **Stop (Dejar de hacer).** Hábitos perjudiciales detectados (*ejemplo: abrir una rama sin haber ejecutado `Ctrl + T` en `main`, o acumular código varios días sin subir Pull Request*).
* **Start (Empezar a hacer).** Mejoras concretas para la segunda mitad del sprint (*ejemplo: revisar las PRs en `In Review` durante los primeros 10 minutos de cada sesión*).
* **Continue (Seguir haciendo).** Prácticas eficaces que conviene mantener (*ejemplo: mensajes claros de Conventional Commits y coordinación fluida ante dudas*).

##### E. Sinergia con Entornos de Desarrollo y Programación

* En **Entornos de Desarrollo**, las ramas compartidas, el flujo *PR $\rightarrow$ Merge $\rightarrow$ Done $\rightarrow$ Sync* y la resolución visual de conflictos con *3-Way Merge* materializan los planes de mitigación frente a riesgos de integración.
* En **Programación**, aislar adecuadamente las operaciones de `ArrayList` (con `Iterator` y `for-each`), las búsquedas en `HashMap` y las validaciones con `Pattern`/`Matcher` en métodos y clases bien delimitados reduce drásticamente las colisiones en `main`.

---

#### Laboratorio. Métricas del Sprint 5, riesgos grupales y retrospectiva intermedia

Laia Claramunt asigna las tareas prácticas para todos los equipos:

> *«Vais a auditar el estado real de vuestro equipo hacia la mitad del Sprint 5. Desde `main` actualizada, abrid una rama `feature/pi-metricas-riesgos-s5`, cread el documento **`seguimiento-riesgos-s5.md`** con vuestro gráfico **Burndown**, vuestra matriz de **riesgos colaborativos** y las conclusiones de la **Retrospectiva Intermedia**, actualizad el **`sprint5-backlog.md`** y enviad todo mediante **Pull Request** revisada por un compañero»*.

---

##### Paso 1. Creación del documento de seguimiento, riesgos y retrospectiva (`pi/docs/seguimiento-riesgos-s5.md`)

1. En **IntelliJ IDEA**, cambia a `main` y pulsa **`Ctrl + T`** (*Update Project*) para descargar todo lo fusionado por el equipo hasta hoy.
2. Crea la nueva rama de trabajo: **`feature/pi-metricas-riesgos-s5`**.
3. En la carpeta `pi/docs/` del repositorio grupal, crea el archivo `seguimiento-riesgos-s5.md`.
4. Redacta el contenido adaptando la plantilla a las métricas reales y observaciones de **tu equipo**:

````markdown
# Seguimiento ágil, riesgos colaborativos y retrospectiva intermedia (Sprint 5)
**Consultora:** AzaharTech Software Consulting  
**Aula y Equipo:** [Aula Y / Aula L] — [Equipo 01 / 02 / 03 / 04]  
**Proyecto Asignado:** [Aventura conversacional / Motor de recomendación / Cotizador cloud / Bóveda de contraseñas / Simulador de físicas 2D]  
**Periodo del Sprint:** 7 – 29 de enero de 2027  
**Fecha de corte:** 15 de enero de 2027  

---

## 1. Métricas de flujo y avance del equipo

* **Compromiso total del Sprint 5:** `[Ej.: 19 Story Points]`
* **Story Points completados en `Done` hasta hoy (Velocity parcial):** `[Ej.: 6 Story Points]`
* **Story Points en `In Review` / `In Progress`:** `[Ej.: 4 SP en In Review / 5 SP en In Progress]`
* **Estado del límite WIP:** `[Ej.: Cumplido — máximo 1 tarjeta In Progress por integrante]`
* **Alineación con el Product Roadmap:** `[Ej.: Alcance centrado en HU-01..HU-04 sin invadir funcionalidades de Sprints 6–8]`

### Gráfico Burndown de seguimiento (7 – 15 de enero de 2027)

Elige una de las dos modalidades técnicas para representar la evolución de los *Story Points* pendientes:

#### Opción A: Gráfico declarativo mediante código Mermaid

```mermaid
xychart-beta
    title "Burndown Sprint 5 (Story Points pendientes hasta S14)"
    x-axis ["Inicio (07/01)", "Viernes S13 (08/01)", "Miércoles S14 (13/01)", "Viernes S14 (15/01)"]
    y-axis "Story Points" 0 --> 20
    line [19, 17, 14, 12]
    line [19, 18, 15, 13]
```

*(Nota: la primera serie representa la línea ideal de descenso hacia el cierre del 29 de enero y la segunda los Story Points reales pendientes en el tablero Kanban del equipo).*

#### Opción B: Gráfico exportado desde LibreOffice Calc

Si el equipo ha calculado las métricas y trazado el gráfico en **LibreOffice Calc**, guardad la imagen recortada en `pi/docs/img/burndown-sprint5.png` y vinculadla aquí:

![Gráfico Burndown del Sprint 5](img/burndown-sprint5.png)  
*Figura 1. Comparativa entre el ritmo ideal y los Story Points pendientes reales en la Semana 14.*

---

## 2. Matriz de riesgos colaborativos y planes de contingencia

| ID | Riesgo Colaborativo Detectado | Prob. (1-5) | Imp. (1-5) | Severidad | Medida Preventiva y Plan de Contingencia |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **RSK-G1** | Conflictos de fusión recurrentes al editar archivos compartidos (`Main` o gestor de colecciones) | 4 | 4 | **16** | **Prevención:** Separar responsabilidades en clases independientes y ejecutar `Ctrl + T` antes de ramificar.<br>**Contingencia:** Resolver el conflicto en la rama `feature/...` mediante *3-Way Merge* en IntelliJ IDEA y compilar (`Ctrl + F9`) antes de actualizar la PR. |
| **RSK-G2** | Cuello de botella en la columna `In Review` por demora en las revisiones cruzadas | 3 | 4 | **12** | **Prevención:** Aplicar *Walk the Board* de derecha a izquierda en cada *Daily* siguiendo la rueda de revisión del **Portavoz**.<br>**Contingencia:** Dedicar los primeros 10 minutos de cada sesión a revisar, aprobar y fusionar las PRs bloqueadas. |
| **RSK-G3** | Bloqueo técnico en iteradores, `HashMap` o expresiones regulares sin aviso al equipo | 3 | 3 | **9** | **Prevención:** Activar la regla del Acta de Constitución de aviso tras 30–45 minutos de bloqueo.<br>**Contingencia:** Sesiones breves de *pair programming* coordinadas por el **Coordinador** o división de la tarjeta en subtareas más pequeñas. |
| **RSK-G4** | Desviación de alcance (*Scope Creep*) intentando implementar características de Sprints 6–8 | 2 | 4 | **8** | **Prevención:** Revisar el *Product Roadmap* en cada planificación para limitar el sprint a colecciones y validaciones.<br>**Contingencia:** Mover cualquier funcionalidad de herencia, Swing o ficheros al backlog de su sprint asignado (6, 7 u 8). |

---

## 3. Retrospectiva Intermedia (*Start - Stop - Continue*)

| Categoría | Acuerdos reales adoptados por el equipo para la segunda mitad del sprint | Responsable de seguimiento |
| :--- | :--- | :--- |
| **STOP (Dejar de hacer)** | Dejar de abrir tareas nuevas en `To Do` cuando existan Pull Requests sin revisar en `In Review`, y evitar acumular código varios días sin integrarlo. | Coordinador |
| **START (Empezar a hacer)** | Revisar la columna `In Review` al inicio de cada sesión y coordinar en la *Daily* el orden de fusión cuando dos miembros modifiquen archivos comunes. | Portavoz |
| **CONTINUE (Seguir haciendo)** | Mantener los mensajes descriptivos con *Conventional Commits*, la vinculación `Closes #N` en cada PR y la sincronización inmediata con `Ctrl + T` tras cada *merge*. | Secretario / Todo el equipo |

---

## 4. Fuentes técnicas y estándares de referencia
* **Scrum Guide (Ken Schwaber & Jeff Sutherland):** Inspección y adaptación mediante *Daily Scrum* y *Sprint Retrospective*.
* **Kanban Guide for Scrum Teams:** Gestión de flujo, control de *WIP Limits* y métricas de entrega.
* **JetBrains IntelliJ IDEA Documentation:** Resolución visual de conflictos mediante la herramienta *Merge Changes* (*3-Way Merge*).

---

## 5. Registro ético de uso de Inteligencia Artificial (Prompt Log)

| Fecha | Herramienta | Objetivo de la consulta | Prompt introducido (literal) | Revisión crítica y ajuste aplicado |
| :---: | :---: | :--- | :--- | :--- |
| 15/01/2027 | ChatGPT / Claude | Proponer dinámicas y métricas realistas para mitad de sprint | *"Somos un equipo de [3/4] estudiantes desarrollando en Java con GitHub Projects y hemos tenido conflictos de merge y PRs paradas en In Review. Sugiere acciones concretas para nuestra retrospectiva intermedia..."* | Se descartaron métricas complejas de herramientas externas y se adaptaron las acciones al tablero Kanban de GitHub Projects y a nuestra rueda real de *Code Review*. |
````

---

##### Paso 2. Actualización del Sprint Backlog 5 (`pi/backlog/sprint5-backlog.md`)

1. En la misma rama `feature/pi-metricas-riesgos-s5`, abre el archivo `pi/backlog/sprint5-backlog.md`.
2. Marca con `[x]` las tareas ya completadas durante las dos primeras semanas del sprint (ajustándolo al estado real del tablero Kanban de tu equipo):

```markdown
# Sprint Backlog 5 — [Nombre del Proyecto del Equipo]
**Aula y Equipo:** [Aula Y / Aula L] — [Equipo 0X]  
**Periodo:** 7 – 29 de enero de 2027  
**Capacidad del equipo:** [3 miembros / 4 miembros]  

## Objetivo general del Sprint 5
Construir el incremento grupal v0.5: constituir formalmente el equipo, analizar oportunidades de innovación sectorial y definir el Product Backlog temporizado en Proyecto Intermodular; coordinar el desarrollo mediante GitHub Projects (Kanban), Story Points, Pull Requests y resolución visual de conflictos en Entornos de Desarrollo; e implementar colecciones dinámicas (`ArrayList`, `HashMap`, iteradores, `for-each`) y validaciones con expresiones regulares en Programación.

---

## Tareas

### Módulo: Proyecto Intermodular (PI)
- [x] T-PI-18: Formalizar el Acta de Constitución, Matriz RACI, análisis de innovación sectorial y Product Backlog con Roadmap (`pi/docs/product-backlog.md` o `pi/docs/img/story-map.png`) — Responsable: [Secretario / Equipo]
- [x] T-PI-19: Registrar el uso ético de IA (*Prompt Log*) en la innovación sectorial e historias de usuario — Responsable: [Secretario]
- [x] T-PI-20: Evaluar métricas de flujo del equipo (*Velocity*, *Burndown*), riesgos colaborativos y retrospectiva intermedia (`pi/docs/seguimiento-riesgos-s5.md` o `pi/docs/img/burndown-sprint5.png`) — Responsable: [Coordinador]
- [ ] T-PI-21: Consolidar el Capítulo 5 en `pi/docs/memoria.md` y preparar la Sprint Review grupal v0.5 (Cierre Sprint 5) — Responsable: [Portavoz / Equipo]

### Módulo: Entornos de Desarrollo (ED)
- [x] T-ED-14: Configurar el tablero Kanban en GitHub Projects con límite WIP, Issues y Story Points (`2 SP`) — Responsable: [Coordinador / Resp. material]
- [x] T-ED-15: Aplicar el flujo de ramas compartidas `feature/*`, revisión cruzada (*Code Review*) y Pull Requests hacia `main` (`2 SP`) — Responsable: [Todos los miembros]
- [x] T-ED-16: Resolver conflictos de fusión de forma visual con *3-Way Merge* en IntelliJ IDEA (`3 SP`) — Responsable: [Todos los miembros]
- [x] T-ED-17: Documentar la evolución del trabajo colaborativo en `ed/docs/trabajo-equipo.md` (`1 SP`) — Responsable: [Secretario]

### Módulo: Programación (PR)
- [x] T-PR-13: Implementar y adaptar las clases entidad del dominio grupal (`HU-01` · `2 SP`) — Responsable: [Miembro asignado]
- [x] T-PR-14: Gestionar colecciones dinámicas de objetos mediante `ArrayList`, iteradores y bucles `for-each` (`HU-02` · `3 SP`) — Responsable: [Miembro asignado]
- [ ] T-PR-15: Indexar y buscar entidades por clave única utilizando `HashMap` (`HU-03` · `3 SP`) — Responsable: [Miembro asignado]
- [ ] T-PR-16: Validar entradas críticas mediante expresiones regulares (`Pattern` / `Matcher`) (`HU-04` · `3 SP`) — Responsable: [Miembro asignado]
```

---

##### Paso 3. Confirmación en rama, *Pull Request* y sincronización en equipo

1. **Comprobar rama activa.** Verifica en el widget de Git de IntelliJ IDEA que sigues en **`feature/pi-metricas-riesgos-s5`** (nunca en `main`).
2. **Confirmar cambios locales.** Pulsa **`Ctrl + K`** y selecciona:
    * `pi/docs/seguimiento-riesgos-s5.md`
    * `pi/backlog/sprint5-backlog.md`
    * *(Opcional)* `pi/docs/img/burndown-sprint5.png` si habéis utilizado LibreOffice Calc.
3. Escribe el mensaje de confirmación aplicando el estándar **Conventional Commits**:

```text
docs(pi): registrar metricas burndown, riesgos colaborativos y retrospectiva intermedia s5
```

4. **Publicar rama en remoto.** Pulsa **`Ctrl + Shift + K`** (*Push*), comprueba que el destino es **`origin/feature/pi-metricas-riesgos-s5`** y haz clic en **Push**.
5. **Abrir Pull Request y aplicar revisión cruzada.** En GitHub, abre una **Pull Request** (`base: main` $\leftarrow$ `compare: feature/pi-metricas-riesgos-s5`), asigna a un compañero como **Reviewer** siguiendo la rueda de revisión de vuestro equipo (por ejemplo, el **Portavoz** o el **Secretario**), deja al menos un comentario verificando que los *Story Points* coinciden con el tablero Kanban y aprueba la PR.
6. **Fusión y actualización global.** Fusionad en `main` con **Merge pull request**, eliminad la rama remota con **Delete branch** y sincronizad todos los miembros vuestra rama local `main` pulsando **`Ctrl + T`** (*Update Project*) en IntelliJ IDEA.

---

## Semana 15. Consolidación grupal, retrospectiva final y Sprint Review v0.5

---

### Día 15 - 1 sesión

#### Teoría. Consolidación del primer incremento grupal, defensa en equipo y cierre de sprint

#### 1. Caso guía en AzaharTech

Es viernes 29 de enero de 2027 por la tarde en las instalaciones de **AzaharTech** en Castellón de la Plana. Concluye oficialmente el **Sprint 5 (7 – 29 de enero)**, el primer ciclo completo desarrollado en modalidad grupal por los ocho equipos de **Aula Y** y **Aula L**.

En la pantalla principal de la sala de demos, el equipo piloto del **IES El Caminàs** ultima la presentación de su incremento `v0.5`. **Alba Torres** verifica que la rama `main` compila sin errores y muestra en consola el catálogo de usuarios almacenado en `ArrayList` recorrido mediante iteradores y bucles `for-each`, las búsquedas instantáneas indexadas en `HashMap` y el rechazo automático de formatos inválidos gracias a las expresiones regulares (`Pattern` / `Matcher`). A su lado, **Pau Ferrer** confirma en GitHub Projects que todas las tarjetas comprometidas del sprint han alcanzado la columna **`Done`** tras superar sus *Pull Requests* y revisiones cruzadas.

**Laia Claramunt** toma la palabra ante los equipos:

> *«Habéis superado con éxito el salto al trabajo colaborativo: coordinar ramas compartidas, resolver conflictos mediante 3-Way Merge, respetar el límite WIP del tablero Kanban y mantener el rigor mediante revisiones cruzadas. En Entornos de Desarrollo habéis documentado vuestra operativa técnica en `ed/docs/trabajo-equipo.md`.*
>
> *Ahora debemos cerrar formalmente la vertiente de producto y gestión en Proyecto Intermodular. Al igual que en los sprints individuales, no podemos dejar sueltos los documentos de las semanas previas (`product-backlog.md` y `seguimiento-riesgos-s5.md`). Debemos consolidarlos en **`pi/docs/memoria.md`** como **Capítulo 5** —incluyendo el Acta de Constitución, el Análisis de Innovación Sectorial, el Product Backlog con su Roadmap hasta el Sprint 8, el Burndown completo y la Retrospectiva—, redactar el guion de la **Sprint Review grupal (`v0.5`)** liderada por vuestro **Portavoz**, cerrar al 100 % el **`sprint5-backlog.md`** y, tras aprobar y fusionar la Pull Request final en `main`, sellar visualmente la versión **`v0.5`** en IntelliJ IDEA»*.

---

#### 2. Fundamentos de cierre de sprint en equipo y Sprint Review grupal

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                    CIERRE DEL PRIMER SPRINT GRUPAL (INCREMENTO v0.5)                   │
├──────────────────────────┬─────────────────────────────┬───────────────────────────────┤
│ 1. Consolidación Cap. 5  │ 2. Sprint Review en Equipo  │ 3. Cierre PR + Tag v0.5       │
├──────────────────────────┼─────────────────────────────┼───────────────────────────────┤
│ Unificar Acta, RACI,     │ Demostración grupal de 3    │ Fusionar la PR final en main, │
│ Innovación, Roadmap,     │ minutos liderada por el     │ actualizar todos con Ctrl+T y │
│ Burndown y Retrospectiva.│ Portavoz con demo en vivo.  │ publicar el Tag v0.5 en main. │
└──────────────────────────┴─────────────────────────────┴───────────────────────────────┘
```

##### A. Consolidación documental del Capítulo 5 en `memoria.md`

En la fase grupal, el repositorio compartido mantiene una memoria técnica común (`pi/docs/memoria.md`) que recoge la evolución del proyecto colaborativo. El **Capítulo 5** integra los cuatro pilares trabajados durante el Sprint 5:

1. **Gobernanza del equipo.** **Acta de Constitución** nominal (con roles y justificación del proyecto), normas de convivencia y **Matriz RACI** adaptada a equipos de 3 o 4 miembros.
2. **Innovación y producto.** **Análisis de oportunidades de innovación en el sector**, **Product Backlog grupal** (Historias INVEST, prioridad MoSCoW, *Story Points*) y su **Product Roadmap** temporizado entre los Sprints 5, 6, 7 y 8 junto con el *User Story Map*.
3. **Control ágil y calidad.** Métricas finales de flujo (*Velocity* real en `Done`), **Gráfico Burndown completo** hasta el cierre del 29 de enero, matriz de riesgos colaborativos (`RSK-G1` a `RSK-G4`) y acuerdos de la **Retrospectiva**.
4. **Trazabilidad documental.** Fuentes técnicas oficiales y registro acumulativo de consultas a IA (*Prompt Log* literal).

##### B. La *Sprint Review* en equipo (*The 3-Minute Team Demo v0.5*)

En la modalidad grupal cambia la dinámica de exposición respecto a los sprints individuales:

* **Liderazgo del Portavoz y participación coordinada.** El **Portavoz** abre y guía la defensa, mientras que los demás roles (**Coordinador**, **Secretario** y **Responsable material**, en equipos de 4) intervienen brevemente o responden preguntas técnicas sobre su ámbito.
* **Estructura cronometrada en 3 minutos:**
    * **Minuto 1 (Innovación, producto y métricas).** Presentación del equipo y del proyecto elegido, oportunidad de innovación detectada en el sector, historias *Must/Should* completadas y velocidad real obtenida frente al *Burndown*.
    * **Minuto 2 (Demo técnica en vivo).** Ejecución en consola demostrando el funcionamiento real de `ArrayList` (con iteradores/`for-each`), `HashMap` y validaciones con expresiones regulares (*regex*).
    * **Minuto 3 (Gobernanza y salto al Sprint 6).** Cómo aplicó el equipo la Matriz RACI, la resolución de conflictos en Git/Kanban y la retrospectiva, anticipando las historias del **Sprint 6** (herencia, interfaces, polimorfismo, pruebas JUnit y diseño UX/UI).

##### C. Soporte visual para la exposición: código declarativo y herramientas de escritorio

Si el equipo prepara diapositivas breves de apoyo para la *Sprint Review*, cuenta con dos alternativas:

1. **Presentaciones declarativas basadas en código (Marp en Markdown).** Permite generar diapositivas directamente en un archivo Markdown mediante separadores `---`, versionado en el propio repositorio grupal sin conflictos binarios.
2. **Presentaciones mediante software visual de escritorio (LibreOffice Impress).** Aplicación de software libre para maquetar diapositivas visuales con capturas del tablero Kanban o del prototipo. En entornos GNU/Linux puede ejecutarse mediante su paquete portable en formato AppImage descargado en la carpeta del usuario (`~/bin/` o `~/Descargas/`), otorgando permisos de ejecución y lanzándolo directamente desde el espacio de usuario, exportando el resultado a PDF.

##### D. Etiquetado de versión en repositorios con `main` protegida

En un flujo colaborativo donde `main` está protegida y todo entra por *Pull Request*, el etiquetado sigue un orden preciso para evitar errores:

1. Todo el contenido de cierre se redacta y confirma en una rama `feature/...`, se envía a remoto y se fusiona en `main` mediante **Pull Request** revisada y aprobada.
2. Una vez fusionada la PR en GitHub, el **Coordinador** cambia a `main` en IntelliJ IDEA y ejecuta **`Ctrl + T`** (*Update Project*) para tener el último commit real de `main` en local.
3. Sobre ese commit consolidado de `main`, crea visualmente la etiqueta anotada **`v0.5`** (**Git** $\rightarrow$ **New Tag...**) y la publica mediante **`Ctrl + Shift + K`** activando la casilla **Push Tags**.

---

#### Laboratorio. Consolidación del Capítulo 5, cierre del Sprint 5 y demo v0.5

Laia Claramunt coordina las instrucciones finales del sprint:

> *«Un miembro del equipo (preferiblemente el **Secretario** en coordinación con el **Coordinador**) abrirá una rama **`feature/pi-cierre-sprint5`** desde `main` actualizada para consolidar el **Capítulo 5** completo en `pi/docs/memoria.md`, redactar el **`guion-demo-v05.md`** y cerrar al 100 % el **`sprint5-backlog.md`**. Tras la revisión cruzada y fusión de la Pull Request en `main`, el **Coordinador** sincronizará `main` y sellará visualmente la versión **`v0.5`** en IntelliJ IDEA»*.

---

##### Paso 1. Consolidación de la memoria técnica del equipo (`pi/docs/memoria.md`)

1. En **IntelliJ IDEA**, dentro del repositorio compartido de tu equipo, sitúate en `main` y pulsa **`Ctrl + T`** (*Update Project*).
2. Crea la nueva rama de trabajo: **`feature/pi-cierre-sprint5`**.
3. Abre (o crea si iniciáis aquí el dossier grupal en el repositorio compartido) el archivo `pi/docs/memoria.md` e incorpora el **Capítulo 5**, unificando de forma íntegra los contenidos trabajados en `product-backlog.md` y `seguimiento-riesgos-s5.md`:

````markdown

---

# Capítulo 5: Gobernanza de equipo, innovación y métricas del Sprint 5
**Consultora:** AzaharTech Software Consulting  
**Aula y Equipo:** [Aula Y / Aula L] — [Equipo 01 / 02 / 03 / 04]  
**Proyecto Asignado:** [Aventura conversacional / Motor de recomendación / Cotizador cloud / Bóveda de contraseñas / Simulador de físicas 2D]  
**Tamaño del equipo:** [3 miembros / 4 miembros]  
**Periodo del sprint:** 7 – 29 de enero de 2027 (Incremento `v0.5`)  

---

## 5.1. Acta de Constitución del Equipo y Matriz RACI

### Integrantes y compromiso formal
| Nombre y Apellidos | Usuario GitHub | Rol Oficial Asignado | Aceptación |
| :--- | :--- | :--- | :---: |
| [Nombre Apellido 1] | `@usuario1` | **Coordinador** | Aceptado (`08/01/2027`) |
| [Nombre Apellido 2] | `@usuario2` | **Portavoz** | Aceptado (`08/01/2027`) |
| [Nombre Apellido 3] | `@usuario3` | **Secretario** | Aceptado (`08/01/2027`) |
| [Nombre Apellido 4 *(si aplica)*] | `@usuario4` | **Responsable material** *(si 4 miembros)* | Aceptado (`08/01/2027`) |

* **Justificación de la selección y normas:** [Justificación breve del proyecto elegido de la bolsa]. Rama `main` protegida (todo entra por `feature/*` y PR con revisión cruzada) y aviso obligatorio tras 30–45 minutos de bloqueo para activar *pair programming*.

### Matriz de Responsabilidades (RACI)
*(Leyenda: **R** = Ejecuta, **A** = Aprueba y responde del resultado, **C** = Consultado/Revisa, **I** = Informado)*

| Entregable / Proceso Clave | Coordinador | Portavoz | Secretario | Resp. Material *(si 4 miembros)* |
| :--- | :---: | :---: | :---: | :---: |
| Gestión del tablero Kanban y límites WIP | **A / R** | C | I | R *(higiene tablero)* |
| Redacción del Acta, Product Backlog y memoria PI | C | C | **A / R** | I |
| Revisión cruzada (*Code Review*) en Pull Requests | **C** | **A / C** | **C** | **C** |
| Defensa oral (*Sprint Review*) y comunicación | C | **A / R** | C | I |
| Desarrollo Java en ramas `feature/*` | **R** | **R** | **R** | **R** |

---

## 5.2. Análisis de oportunidades de innovación en el sector
* **Carencias detectadas en el sector:** [Resumen de limitaciones de las soluciones tradicionales existentes en este ámbito].
* **Oportunidades tecnológicas aplicadas:** [Cómo el uso de estructuras dinámicas sin límite fijo, búsquedas indexadas y validación estricta mejora la solución].
* **Propuesta de valor diferencial:** [Elemento innovador clave que aporta la aplicación desarrollada por el equipo en AzaharTech].

---

## 5.3. Product Backlog grupal, Roadmap (Sprints 5–8) y Mapa de Producto

| ID | Épica | Historia de Usuario | Criterios de Aceptación | Prioridad MoSCoW | Estimación | Estado / Sprint |
| :---: | :--- | :--- | :--- | :---: | :---: | :---: |
| **HU-01** | Modelo Base | Como desarrollador, quiero disponer de entidades encapsuladas para representar el dominio grupal. | Atributos `private`, constructores y compilación limpia. | **Must Have** | **2 SP** | Completada (`Done` S5) |
| **HU-02** | Colecciones Dinámicas | Como usuario, quiero gestionar un número ilimitado de elementos en un `ArrayList`. | Altas, bajas y recorrido con `for-each`/`Iterator` sin nulos. | **Must Have** | **3 SP** | Completada (`Done` S5) |
| **HU-03** | Indexación | Como usuario, quiero buscar elementos al instante por clave única mediante `HashMap`. | Recuperación directa por clave y rechazo de duplicados. | **Must Have** | **3 SP** | Completada (`Done` S5) |
| **HU-04** | Validación | Como responsable de calidad, quiero validar entradas mediante expresiones regulares (`regex`). | Rechazo de cadenas mal formadas con bucle de reintento. | **Should Have** | **3 SP** | Completada (`Done` S5) |
| **HU-05** | Consultas | Como usuario avanzado, quiero filtrar o calcular estadísticas sobre los datos en memoria. | Resultados filtrados o agregados sin alterar los datos. | **Could Have** | **5 SP** | [Completada / Backlog] |
| **HU-06** | Arquitectura Extensible | Como desarrollador, quiero ampliar entidades con herencia, interfaces y pruebas JUnit. | Jerarquía con `@Override`, polimorfismo y tests verdes. | **Won't Have (S5)** | **8 SP** | Planificada **Sprint 6** |
| **HU-07** | Interfaz Gráfica | Como usuario final, quiero operar mediante ventanas e interfaz gráfica Swing. | Pantallas funcionales validadas con el cliente. | **Won't Have (S5)** | **8 SP** | Planificada **Sprint 7** |
| **HU-08** | Persistencia | Como usuario final, quiero guardar y recuperar los datos en ficheros externos. | Persistencia en disco y empaquetado `.jar`. | **Won't Have (S5)** | **8 SP** | Planificada **Sprint 8** |

*(Incluye aquí el User Story Map en código Mermaid o la referencia a la imagen `img/story-map.png` generada con Draw.io Desktop).*

---

## 5.4. Métricas finales del Sprint 5, Burndown, Riesgos y Retrospectiva

* **Compromiso total del Sprint 5:** `[Ej.: 19 Story Points]`
* **Velocidad final alcanzada (`Done` el 29/01/2027):** `[Ej.: 19 Story Points (100 % completado)]`
* **Incidencias de integración:** `[Ej.: 2 conflictos resueltos limpiamente en local con 3-Way Merge]`

```mermaid
xychart-beta
    title "Burndown Completo Sprint 5 (Story Points pendientes)"
    x-axis ["07/01", "08/01", "13/01", "15/01", "22/01", "29/01"]
    y-axis "Story Points" 0 --> 20
    line [19, 17, 14, 12, 6, 0]
    line [19, 18, 15, 13, 7, 0]
```

*(Si el equipo optó por LibreOffice Calc, inserta aquí `![Gráfico Burndown Sprint 5](img/burndown-sprint5.png)` junto con su pie de figura).*

* **Riesgos colaborativos mitigados:** Se controlaron las colisiones en archivos compartidos (`RSK-G1`) mediante separación en clases y *3-Way Merge*, los cuellos de botella en `In Review` (`RSK-G2`) con la rueda de revisión, los bloqueos técnicos (`RSK-G3`) mediante *pair programming* y las desviaciones del *Roadmap* (`RSK-G4`) manteniendo el alcance dentro del Sprint 5.
* **Síntesis de Retrospectiva (*Start - Stop - Continue*):**
  * **Stop:** No dejar PRs acumuladas sin revisar ni abrir ramas sin actualizar `main` (`Ctrl + T`).
  * **Start:** Coordinar en la *Daily* qué archivos compartidos se modifican en cada sesión y revisar `In Review` al comienzo de clase.
  * **Continue:** Mantener *Conventional Commits*, vinculación `Closes #N` y comunicación ágil ante bloqueos.

---

## 5.5. Fuentes técnicas oficiales y Registro ético de IA (Prompt Log)

### Fuentes técnicas oficiales
* **Scrum Guide (Ken Schwaber & Jeff Sutherland):** *Product Backlog*, *Sprint Review* y *Sprint Retrospective*.
* **Kanban Guide for Scrum Teams:** Flujo continuo, *WIP Limits* y métricas ágiles.
* **User Story Mapping (Jeff Patton):** Organización visual de historias centradas en el flujo de valor y entregas incrementales.
* **Oracle Java SE 21 Documentation:** Especificaciones de `ArrayList`, `HashMap`, `Iterator` y `java.util.regex` (`Pattern` / `Matcher`).
* **JetBrains IntelliJ IDEA Documentation:** Resolución visual de conflictos mediante *3-Way Merge*.

### Registro acumulativo de Inteligencia Artificial (Prompt Log)

| Fecha | Herramienta | Objetivo | Prompt introducido (literal) | Ajuste crítico aplicado |
| :---: | :---: | :--- | :--- | :--- |
| 29/01/2027 | ChatGPT / Claude | Sintetizar métricas y guion de Sprint Review grupal | *"Ayuda a nuestro equipo de [3/4] integrantes a estructurar los 3 minutos de la Sprint Review de nuestro proyecto [nombre] destacando innovación, ArrayList, HashMap y gestión en GitHub Projects..."* | Se ajustaron los tiempos al límite estricto de 180 segundos, se asignó la voz principal al **Portavoz** y se verificó que los próximos pasos apunten al Sprint 6 (POO avanzada y JUnit). |
````

---

##### Paso 2. Redacción del guion de la *Sprint Review* grupal (`pi/docs/guion-demo-v05.md`)

1. En la carpeta `pi/docs/` del repositorio grupal, cread el archivo `guion-demo-v05.md`.
2. Completad el guion cronometrado en **3 minutos**, coordinando la voz del **Portavoz** y el apoyo técnico del equipo:

```markdown
# Guion de la Sprint Review Grupal — Incremento v0.5
**Aula y Equipo:** [Aula Y / Aula L] — [Equipo 0X]  
**Proyecto:** [Nombre del proyecto grupal]  
**Portavoz principal:** [Nombre del Portavoz] *(con apoyo del Coordinador / Secretario / Resp. Material)*  
**Duración límite:** 180 segundos (3 minutos)  
**Fecha de defensa:** 29 de enero de 2027  

---

## Minuto 1: Innovación, Product Backlog y métricas de flujo (00:00 - 01:00)
* **Apertura (Portavoz):** Presentación del equipo, proyecto asignado y oportunidad de innovación detectada en el sector.
* **Product Backlog:** Mostrar las historias *Must/Should* completadas en el *User Story Map* y su encaje en el *Roadmap*.
* **Métricas Kanban:** Enseñar el tablero de GitHub Projects en `Done` y comentar la velocidad real alcanzada frente al *Burndown* (`7 – 29 de enero`).

## Minuto 2: Demostración técnica en vivo (01:00 - 02:00)
* **Ejecución en consola:** Lanzar la aplicación desde `main` en IntelliJ IDEA.
* **Colecciones dinámicas (`ArrayList`, iteradores y `HashMap`):** Dar de alta varios elementos, listarlos mediante recorrido `for-each`/`Iterator` y ejecutar una búsqueda instantánea por clave única comprobando el rechazo de duplicados.
* **Validación `regex`:** Introducir un formato inválido para demostrar en vivo el filtrado con `Pattern`/`Matcher` y la recuperación limpia del flujo.

## Minuto 3: Gobernanza de equipo y salto al Sprint 6 (02:00 - 03:00)
* **Lecciones del trabajo en equipo:** Explicar cómo el Acta de Constitución, la Matriz RACI, las revisiones cruzadas en PR y la resolución visual de conflictos (*3-Way Merge*) permitieron integrar el trabajo de todos sin romper `main`.
* **Próximo incremento (Sprint 6):** Presentar la evolución prevista en el *Roadmap* (`HU-06`: herencia, interfaces, polimorfismo, pruebas unitarias JUnit y diseño UX/UI).
* **Cierre:** Agradecer la atención y abrir turno de preguntas técnicas para todo el equipo.
```

---

##### Paso 3. Cierre al 100 % del Sprint Backlog 5 (`pi/backlog/sprint5-backlog.md`)

1. En la misma rama `feature/pi-cierre-sprint5`, abrid el archivo `pi/backlog/sprint5-backlog.md`.
2. Verificad que todas las tareas planificadas para el sprint están completadas en el tablero Kanban (`Done`) y marcadlas al 100 % con `[x]`:

```markdown
# Sprint Backlog 5 — [Nombre del Proyecto del Equipo]
**Aula y Equipo:** [Aula Y / Aula L] — [Equipo 0X]  
**Periodo:** 7 – 29 de enero de 2027  
**Capacidad del equipo:** [3 miembros / 4 miembros]  
**Estado general:** Completado al 100 %  

## Objetivo general del Sprint 5
Construir el incremento grupal v0.5: constituir formalmente el equipo, analizar oportunidades de innovación sectorial y definir el Product Backlog temporizado en Proyecto Intermodular; coordinar el desarrollo mediante GitHub Projects (Kanban), Story Points, Pull Requests y resolución visual de conflictos en Entornos de Desarrollo; e implementar colecciones dinámicas (`ArrayList`, `HashMap`, iteradores, `for-each`) y validaciones con expresiones regulares en Programación.

---

## Tareas

### Módulo: Proyecto Intermodular (PI)
- [x] T-PI-18: Formalizar el Acta de Constitución, Matriz RACI, análisis de innovación sectorial y Product Backlog con Roadmap (`pi/docs/product-backlog.md` o `pi/docs/img/story-map.png`) — Responsable: [Secretario / Equipo]
- [x] T-PI-19: Registrar el uso ético de IA (*Prompt Log*) en la innovación sectorial e historias de usuario — Responsable: [Secretario]
- [x] T-PI-20: Evaluar métricas de flujo del equipo (*Velocity*, *Burndown*), riesgos colaborativos y retrospectiva intermedia (`pi/docs/seguimiento-riesgos-s5.md` o `pi/docs/img/burndown-sprint5.png`) — Responsable: [Coordinador]
- [x] T-PI-21: Consolidar el Capítulo 5 en `pi/docs/memoria.md` y preparar la Sprint Review grupal v0.5 (`pi/docs/guion-demo-v05.md`) — Responsable: [Portavoz / Equipo]

### Módulo: Entornos de Desarrollo (ED)
- [x] T-ED-14: Configurar el tablero Kanban en GitHub Projects con límite WIP, Issues y Story Points (`2 SP`) — Responsable: [Coordinador / Resp. material]
- [x] T-ED-15: Aplicar el flujo de ramas compartidas `feature/*`, revisión cruzada (*Code Review*) y Pull Requests hacia `main` (`2 SP`) — Responsable: [Todos los miembros]
- [x] T-ED-16: Resolver conflictos de fusión de forma visual con *3-Way Merge* en IntelliJ IDEA (`3 SP`) — Responsable: [Todos los miembros]
- [x] T-ED-17: Documentar la evolución del trabajo colaborativo en `ed/docs/trabajo-equipo.md` (`1 SP`) — Responsable: [Secretario]

### Módulo: Programación (PR)
- [x] T-PR-13: Implementar y adaptar las clases entidad del dominio grupal (`HU-01` · `2 SP`) — Responsable: [Miembro asignado]
- [x] T-PR-14: Gestionar colecciones dinámicas de objetos mediante `ArrayList`, iteradores y bucles `for-each` (`HU-02` · `3 SP`) — Responsable: [Miembro asignado]
- [x] T-PR-15: Indexar y buscar entidades por clave única utilizando `HashMap` (`HU-03` · `3 SP`) — Responsable: [Miembro asignado]
- [x] T-PR-16: Validar entradas críticas mediante expresiones regulares (`Pattern` / `Matcher`) (`HU-04` · `3 SP`) — Responsable: [Miembro asignado]
```

---

##### Paso 4. Pull Request final, sincronización de equipo y etiquetado visual `v0.5`

1. **Confirmar y subir rama.** En IntelliJ IDEA, sobre la rama **`feature/pi-cierre-sprint5`**, pulsa **`Ctrl + K`**, selecciona `pi/docs/memoria.md`, `pi/docs/guion-demo-v05.md` y `pi/backlog/sprint5-backlog.md`, y confirma con el mensaje:

```text
docs(pi): consolidar capitulo 5 en memoria, guion de demo v0.5 y cerrar sprint backlog 5 al 100%
```

2. Pulsa **`Ctrl + Shift + K`** para subir la rama a **`origin/feature/pi-cierre-sprint5`**.
3. **Pull Request y revisión cruzada.** En GitHub, abrid la **Pull Request** (`base: main` $\leftarrow$ `compare: feature/pi-cierre-sprint5`), asignad la revisión cruzada al **Coordinador** o **Portavoz**, aprobadla tras verificar la consolidación íntegra en `memoria.md`, fusionad con **Merge pull request** y eliminad la rama con **Delete branch**.
4. **Sincronización global en `main`.** Todos los miembros del equipo cambian en IntelliJ IDEA a **`main`** y ejecutan **`Ctrl + T`** (*Update Project*) para descargar el cierre del sprint.
5. **Etiquetado visual en IntelliJ IDEA (Coordinador).** Sobre el último commit consolidado en `main`:
    * Accede en el menú superior a **Git** $\rightarrow$ **New Tag...** (o desde **Git / Log** haz clic derecho sobre el último commit de `main` $\rightarrow$ **New Tag...**).
    * En **Tag name**, escribe exactamente: `v0.5`.
    * En **Message**, escribe:  
      `Incremento v0.5: Acta de equipo, innovacion sectorial, Product Backlog grupal, colecciones dinamicas y flujo GitHub Projects`
    * Pulsa en **Create Tag**.
6. **Publicación de la etiqueta.** Pulsa **`Ctrl + Shift + K`** (*Push*), marca la casilla inferior **Push Tags** y haz clic en **Push**.
7. **Verificación final.** Comprobad en GitHub que el tablero Kanban tiene todas las tarjetas del sprint en `Done`, que `v0.5` aparece en la sección **Tags / Releases** y que `pi/docs/memoria.md` contiene integrado el Capítulo 5 completo.