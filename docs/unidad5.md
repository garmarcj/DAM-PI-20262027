# Sprint 5. Constitución del equipo y pila de producto

---

## Semana 13. Acta de equipo y borrador inicial

### Día 13 - 1 sesión

#### Teoría. Constituir el equipo antes de construir el producto

#### 1. Caso guía en AzaharTech

Es jueves 7 de enero de 2027 en la sede de **AzaharTech**, en Castellón de la Plana. La dirección del **IES El Caminàs** ha respondido a la demostración del prototipo de control de acceso mediante QR: quiere que funcione en la puerta principal, con conserjería consultando las entradas del día.

**Alba Torres** enseña en la pizarra tres propuestas distintas para registrar un acceso, cada una con sus propios nombres y prioridades. **Pau Ferrer** añade otro problema: dos personas han preparado la misma pantalla de consulta y nadie se ha ocupado de qué ocurre cuando alguien pierde su código.

**Laia Claramunt** detiene la reunión:

> «A partir de hoy la aplicación ya no es de quien escribió la primera versión: es del equipo. Antes de abrir el editor quiero saber quién coordina, quién habla con el cliente, quién levanta acta y cómo vamos a decidir cuando no haya acuerdo.
>
> Después, cada persona propondrá una necesidad concreta y otra persona del equipo la revisará cara a cara. No busco una lista enorme ni perfecta. Busco un acuerdo que podamos cumplir y un borrador que cualquiera entienda.»

#### 2. Fundamentos de constitución de equipo y requisitos ágiles

##### A. El acta de constitución

El **acta de constitución del equipo** es un acuerdo breve y verificable: propósito común, integrantes, roles, normas de comunicación, forma de decidir, definición de trabajo terminado y protocolo ante incumplimientos. No sustituye a un contrato laboral. Permite resolver desacuerdos acudiendo a algo pactado antes del conflicto.

##### B. Roles de coordinación

| Rol | Coordina | Evidencia en la app QR |
| :--- | :--- | :--- |
| Coordinador | Reparto, plazos y bloqueos | Seguimiento de la consulta de accesos |
| Portavoz | Comunicación con cliente y otros equipos | Dudas de conserjería resueltas |
| Secretario | Actas, decisiones y versiones | Registro del acuerdo sobre QR revocados |
| Responsable material | Equipos, lectores y recursos | Inventario del lector de la puerta |

Con tres miembros, las funciones de Responsable material se reparten entre Coordinador y Secretario. Estos roles organizan el equipo y **no equivalen** a las responsabilidades de Scrum (*Product Owner*, *Scrum Master* y *Developers*) definidas en la [Guía de Scrum](https://scrumguides.org/scrum-guide.html). Ningún rol exime de producir y defender trabajo propio.

##### C. Historias de usuario y criterios de aceptación

Una **historia de usuario** expresa quién necesita algo, qué necesita y para qué. Se completa con criterios de aceptación observables. El modelo [INVEST](https://xp123.com/articles/invest-in-good-stories-and-smart-tasks/) ayuda a comprobar que sea independiente, negociable, valiosa, estimable, pequeña y comprobable.

```mermaid
flowchart LR
    N["Necesidad del centro"] --> H["Historia de usuario"]
    H --> C["Criterios de aceptación"]
    C --> R{"Revisión por otra persona"}
    R -- "Hay dudas" --> H
    R -- "Se entiende" --> B["Borrador listo para priorizar"]
```

| Elemento | Pregunta que responde | Ejemplo en la app QR |
| :--- | :--- | :--- |
| Historia | ¿Quién gana qué? | Como alumna, quiero mostrar mi QR para acceder sin firmar en papel |
| Criterio | ¿Cómo se comprueba? | Un QR revocado se rechaza y se muestra un aviso |
| Tarea técnica | ¿Qué hay que hacer? | Definir los estados posibles de un QR |

##### D. Privacidad, fuentes y uso ético de la IA

La aplicación trata datos de personas, muchas de ellas menores. Desde el borrador se aplica la **minimización de datos** del [artículo 5 del RGPD](https://eur-lex.europa.eu/eli/reg/2016/679/oj), junto con la [LO 3/2018](https://www.boe.es/eli/es/lo/2018/12/05/3): el QR puede contener un identificador opaco, nunca el DNI ni el nombre.

La IA puede sugerir preguntas o detectar ambigüedades, pero no decide roles, no firma acuerdos y no conoce al cliente. No introduzcas datos personales en un *prompt* y registra cada consulta en el ***Prompt Log***, incluido lo que has corregido o descartado.

#### Laboratorio. Acta de constitución y primeras historias de usuario

##### Paso 1. Reparto de roles y compromisos

Reuníos con el equipo asignado y abrid vuestros anteproyectos individuales. Antes de escribir:

1. Cada integrante explica **una fortaleza**, **un aspecto que quiere mejorar** y **una decisión de su anteproyecto** que propone conservar.
2. Asignad los roles de coordinación. Si dos personas quieren el mismo, acordad quién lo asume ahora y cuándo se revisará.
3. Pactad como máximo cinco normas concretas. «Comunicarnos bien» no se puede comprobar; «avisar de un bloqueo durante la misma sesión en que aparece» sí.
4. Decidid cómo se resuelve un desacuerdo: argumentos, comparación con la necesidad del cliente, votación y, si hay empate, consulta al docente como mediador.

!!! warning "Roles no significa reparto de trabajo por especialidades"
    No puede haber una persona que solo redacte, otra que solo dibuje y otra que solo programe. Cada integrante aporta una historia, completa una tarea técnica propia y revisa la historia de otra persona.

##### Paso 2. Redacción del acta de constitución

El Secretario crea `pi/docs/sprint5-constitucion.md` en su proyecto y escribe mientras el equipo decide. El Coordinador comprueba que no falte ningún apartado. La plantilla está resuelta para la app QR; sustituid los nombres y decisiones por los vuestros.

Para el esquema de roles usad **Mermaid** dentro del propio Markdown. Si preferís dibujarlo visualmente, podéis usar **Draw.io Desktop**, exportarlo a `pi/docs/img/roles-equipo.png` y enlazar la imagen.

````markdown title="pi/docs/sprint5-constitucion.md"
# Acta de constitución del equipo AzaharTech

- Fecha: 07/01/2027
- Proyecto: control de acceso mediante QR para el IES El Caminàs
- Propósito: registrar accesos de forma rápida y consultable, tratando los mínimos datos necesarios

## 1. Integrantes y roles

| Integrante | Rol | Responsabilidad de coordinación |
| :--- | :--- | :--- |
| Nerea Soler | Coordinadora | Plazos y bloqueos |
| Marc Vidal | Portavoz | Dudas del cliente |
| Aitana Roig | Secretaria | Actas y versiones |
| Hugo Martí | Responsable material | Lector QR y equipos de prueba |

En un equipo de 3 miembros no figura Hugo: Nerea asume los equipos de prueba
y Aitana el inventario.

## 2. Esquema de coordinación

```mermaid
flowchart TB
    CL["Dirección y conserjería"] <--> PV["Marc: portavoz"]
    PV <--> CO["Nerea: coordinadora"]
    CO <--> SE["Aitana: secretaria"]
    CO <--> RM["Hugo: material"]
```

## 3. Normas de trabajo

1. Cada bloqueo se comunica en la sesión en que aparece.
2. Ninguna historia se da por revisada sin un comentario concreto de otra persona.
3. Las decisiones que cambien el alcance se anotan con fecha y motivo.
4. No se usan datos reales del alumnado en ejemplos, capturas ni consultas a la IA.
5. Quien falte informa de su estado y el equipo anota lo que queda pendiente.

## 4. Decisiones e incumplimientos

Primero se exponen argumentos y se contrasta la necesidad del centro. Si no hay
consenso, se vota; en caso de empate, media el docente. Ante un incumplimiento se
habla en privado, se acuerda una fecha de recuperación y, si se repite, se informa
al docente con las evidencias.

## 5. Trabajo terminado

Una aportación está terminada cuando tiene autor, dos criterios comprobables,
una revisión de otra persona y las correcciones aplicadas.

## 6. Conformidad

| Integrante | Leído y acordado |
| :--- | :---: |
| Nerea Soler | Sí |
| Marc Vidal | Sí |
| Aitana Roig | Sí |
| Hugo Martí | Sí |
````

**Transferencia a vuestro proyecto de la bolsa:** cambiad propósito, cliente, recursos materiales y normas de datos. Por ejemplo, el propósito debe nombrar el problema que resolvéis, no la tecnología que pensáis usar.

##### Paso 3. Borrador de una historia por integrante

Cada integrante elige una necesidad distinta, partiendo de su anteproyecto, y crea en su propio proyecto `pi/docs/sprint5-historias-borrador.md`. Redacta **una historia**, **dos criterios** (un caso correcto y un caso de error) y **una tarea técnica** de análisis: un flujo pequeño con **Mermaid** o **Draw.io Desktop**.

Hoy no estiméis ni prioricéis: primero hay que comprender las necesidades.

````markdown title="pi/docs/sprint5-historias-borrador.md"
# Borrador de historia de usuario

- Autora: Nerea Soler
- Identificador: US-01
- Fecha: 07/01/2027
- Estado: revisada

## Historia

Como **alumna del centro**, quiero **presentar mi QR en la entrada** para
**registrar mi acceso sin firmar en una hoja**.

## Criterios de aceptación

1. **Acceso válido.** Dado un QR activo, cuando el lector lo escanea, entonces
   se registra la fecha y la hora y se muestra «Acceso registrado».
2. **QR revocado.** Dado un QR revocado, cuando el lector lo escanea, entonces
   no se registra la entrada y se muestra «Acude a conserjería».

## Tarea técnica: flujo de validación

```mermaid
flowchart LR
    E["Leer identificador"] --> V{"¿QR activo?"}
    V -- "Sí" --> OK["Registrar acceso"]
    V -- "No" --> AV["Mostrar aviso"]
```

## Dudas para el cliente

- ¿Cuánto tiempo se conserva cada registro y quién puede consultarlo?

## Revisión recibida

| Revisor/a | Observación | Cambio aplicado | Estado |
| :--- | :--- | :--- | :---: |
| Marc Vidal | «Mostrar un aviso» no indicaba qué debe hacer la alumna | Se concreta «Acude a conserjería» | Revisada |

## Prompt Log

| Fecha | Herramienta | Objetivo de la consulta | Prompt introducido | Revisión crítica y ajuste aplicado |
| :---: | :---: | :--- | :--- | :--- |
| 07/01/2027 | ChatGPT | Detectar casos de error no contemplados | «Actúa como revisor de requisitos. Indica casos de error de esta historia sobre acceso con QR en un centro educativo, sin proponer biometría ni datos personales nuevos» | Se añadió el QR revocado. Se descartó guardar una fotografía por no ser necesaria |
````

Si no utilizáis IA, escribid en la tabla «No se ha utilizado»; no inventéis una consulta.

Estas propuestas muestran cómo repartir necesidades sin duplicarlas:

=== "Equipo de 3 miembros"

    | Autor/a | Historia | Caso de error que debe cubrir |
    | :--- | :--- | :--- |
    | Nerea | US-01, registrar una entrada | QR revocado |
    | Marc | US-02, consultar entradas del día desde conserjería | Usuario sin permiso de consulta |
    | Aitana | US-03, revocar un QR perdido | Identificador inexistente |

=== "Equipo de 4 miembros"

    | Autor/a | Historia | Caso de error que debe cubrir |
    | :--- | :--- | :--- |
    | Nerea | US-01, registrar una entrada | QR revocado |
    | Marc | US-02, consultar entradas del día desde conserjería | Usuario sin permiso de consulta |
    | Aitana | US-03, revocar un QR perdido | Identificador inexistente |
    | Hugo | US-04, avisar del fallo del lector | Lector desconectado |

En vuestro proyecto, buscad también un recorrido distinto por integrante. Cuatro variantes de «iniciar sesión» no constituyen cuatro necesidades.

##### Paso 4. Revisión cruzada directa en clase

Cada flecha va de la persona autora a quien revisa su historia:

=== "Equipo de 3 miembros"

    `Coordinador → Portavoz → Secretario → Coordinador`

=== "Equipo de 4 miembros"

    `Coordinador → Portavoz → Resp. material → Secretario → Coordinador`

Sentaos junto a la persona autora y revisad en su pantalla:

1. ¿Se identifica un usuario concreto y el beneficio que obtiene?
2. ¿Puede otra persona decir si cada criterio se cumple o no?
3. ¿Coincide el diagrama con los dos criterios?
4. ¿Solapa la historia con otra o exige datos que no necesita?

La persona revisora formula al menos una observación argumentada. La autora corrige el texto y completa la tabla **Revisión recibida**. Si discrepan, anotan la duda para consultarla con el cliente.

!!! danger "Todavía no hay repositorio grupal"
    No creéis ramas compartidas ni abráis *pull requests* para esta revisión. Se hace directamente en clase. La unificación del repositorio y el flujo colaborativo se prepararán en la próxima sesión técnica del proyecto.

##### Paso 5. Contraste entre equipos

Cada Portavoz lee al grupo-aula una historia y sus criterios sin explicar nada más. Otro equipo responde qué entiende que debe pasar y señala una ambigüedad. El Portavoz la traslada a la persona autora, que decide con el equipo si debe corregirse.

##### Paso 6. Confirmación en tu proyecto

Desde **IntelliJ IDEA**, cada integrante revisa sus cambios con `Ctrl+K`, confirma solo sus archivos de `pi/docs/` y usa **Commit and Push** en su repositorio personal. Mensajes orientativos:

```text
docs(pi): añadir borrador de historia US-01
docs(pi): añadir acta de constitución del equipo
```

El segundo mensaje corresponde al Secretario, que custodia la copia de referencia del acta.

#### Cierre y entregables del día

Antes de salir, completad la evidencia nominal con vuestros nombres:

=== "Equipo de 3 miembros"

    | Autor/a | Historia y archivo propio | Revisor/a | Estado |
    | :--- | :--- | :--- | :---: |
    | Coordinador | US-01, `sprint5-historias-borrador.md` | Portavoz | Revisada |
    | Portavoz | US-02, `sprint5-historias-borrador.md` | Secretario | Revisada |
    | Secretario | US-03, `sprint5-historias-borrador.md` | Coordinador | Revisada |

=== "Equipo de 4 miembros"

    | Autor/a | Historia y archivo propio | Revisor/a | Estado |
    | :--- | :--- | :--- | :---: |
    | Coordinador | US-01, `sprint5-historias-borrador.md` | Portavoz | Revisada |
    | Portavoz | US-02, `sprint5-historias-borrador.md` | Resp. material | Revisada |
    | Resp. material | US-04, `sprint5-historias-borrador.md` | Secretario | Revisada |
    | Secretario | US-03, `sprint5-historias-borrador.md` | Coordinador | Revisada |

Comprobación rápida:

- [ ] El acta incluye roles, normas, decisiones, incumplimientos y conformidad.
- [ ] Cada integrante tiene una historia, dos criterios y un flujo propios.
- [ ] Cada integrante ha revisado una historia y ha recibido una revisión.
- [ ] No aparecen datos personales reales.
- [ ] El *Prompt Log* refleja el uso, o no uso, de IA.
- [ ] La URL del repositorio compartido del equipo está entregada en el aula virtual.

Comprueba que la URL del repositorio compartido del equipo está entregada en la tarea del sprint en el aula virtual. Recuerda que no se suben archivos a la plataforma: la URL se entrega una sola vez por equipo y la evaluación se realiza sobre los documentos y confirmaciones alojados en vuestro repositorio al cierre del sprint.

Conservad las dudas para el cliente: serán el punto de partida de la pila de producto priorizada.

---

## Semana 14. Pila de producto y criterios de aceptación

### Día 14 - 1 sesión

#### Teoría. De propuestas individuales a una sola pila de producto

#### 1. Caso guía en AzaharTech

Es jueves 21 de enero de 2027. El equipo de **AzaharTech** ya trabaja sobre un repositorio unificado y ha abierto su tablero Kanban en la sesión técnica. Sin embargo, al reunir las propuestas para el control de acceso del **IES El Caminàs**, el tablero parece más ordenado que el producto.

**Alba Torres** encuentra dos tarjetas que registran entradas: una habla de «escanear» y otra de «fichar». **Pau Ferrer** abre una tercera, «la consulta debe ir rápida», y pregunta cuántos segundos son «rápida», quién puede consultar y qué sucede si no hay registros.

**Laia Claramunt** señala el tablero:

> «Dos tarjetas para lo mismo son trabajo pagado dos veces. Una tarjeta sin criterio observable es una discusión aplazada hasta el día de la entrega.
>
> Vamos a salir con una sola lista. Fusionad lo repetido sin perder casos, decidid qué necesita el centro para empezar a usar la aplicación y escribid cómo comprobaremos cada historia. Cada persona cuidará un bloque, pero el resultado lo defendemos entre todos.»

#### 2. Fundamentos de la pila de producto

##### A. Fusionar historias

La **pila de producto** (*product backlog*) es una lista ordenada y viva de lo que necesita el producto. Dos propuestas se fusionan cuando comparten usuario y resultado. Se conservan sus criterios útiles y se anota el origen. Si cambia el usuario o el beneficio, son historias distintas. Una historia demasiado amplia, como «gestionar accesos», se divide por resultados comprobables.

##### B. Priorizar por valor

| Prioridad | Pregunta de decisión | Ejemplo en la app QR |
| :--- | :--- | :--- |
| Imprescindible | ¿Sin esto no puede usarse de forma útil y segura? | Revocar un QR perdido |
| Importante | ¿Aporta mucho, aunque existe una alternativa temporal? | Registrar manualmente si falla el lector |
| Deseable | ¿Mejora el producto y puede esperar? | Filtrar entradas por franja |

La prioridad considera valor, riesgo y dependencias, no preferencias de programación. Además de asignar categoría, ordenad la lista: si todo es imprescindible, no se ha priorizado.

##### C. Criterios Dado/Cuando/Entonces

La sintaxis [Gherkin](https://cucumber.io/docs/gherkin/reference/) permite describir ejemplos: **Dado** un contexto, **Cuando** ocurre una acción, **Entonces** se observa un resultado. Cada historia incluye como mínimo un caso correcto y otro de error o límite.

```mermaid
flowchart LR
    P["Propuestas"] --> F["Fusionar duplicados"]
    F --> O["Ordenar por valor"]
    O --> G["Escribir ejemplos"]
    G --> I["Enlazar issue"]
    I --> V{"Revisión"}
    V -- "Ambigüedad" --> G
    V -- "Comprobable" --> L["Pila consensuada"]
```

##### D. Minimización de datos y *Prompt Log*

Los artículos [5 y 25 del RGPD](https://eur-lex.europa.eu/eli/reg/2016/679/oj) exigen minimizar datos y protegerlos desde el diseño. Antes de añadir un campo, preguntad qué criterio deja de cumplirse sin él. El QR usa un identificador opaco y la consulta muestra solo lo necesario a personal autorizado.

La IA puede señalar duplicados o casos límite, pero la prioridad la decide el equipo y debe contrastarse con el cliente. Anotad la consulta y la revisión en el ***Prompt Log***, sin incluir datos reales.

#### Laboratorio. Pila de producto grupal y tablero Kanban

##### Paso 1. Detectar duplicados y huecos

Abrid los borradores del equipo. Para cada propuesta anotad **usuario**, **acción** y **beneficio**:

1. Agrupad las que coincidan en usuario y beneficio.
2. Elegid un título comprensible para cada grupo y conservad los casos de error distintos.
3. Recorred el ciclo completo: emitir un QR, usarlo, consultar, revocarlo y actuar ante un fallo.
4. Apartad las ideas que no respondan a una necesidad del cliente y anotad el motivo.

##### Paso 2. Crear un bloque y un *issue* por integrante

El Coordinador dirige el reparto. Cada integrante abre en el repositorio compartido **un *issue*** para su bloque y lo añade a **GitHub Projects**, en la columna de trabajo pendiente. El Markdown, editado en **IntelliJ IDEA**, conserva el texto acordado; el tablero muestra quién lo cuida y en qué estado se encuentra.

El cuerpo del *issue* contiene los identificadores de sus historias, un enlace a `pi/docs/sprint5-backlog.md` y esta lista: criterios correctos, criterios de error o límite, datos minimizados y revisión cruzada.

Con **4 miembros** se asignan los bloques A-D. Con **3 miembros** se asignan A-C y el bloque D, deseable, permanece en la pila sin responsable ni *issue*. Así cada persona cuida dos historias y revisa otras dos.

##### Paso 3. Redactar y ordenar la pila

Cada responsable completa las dos historias de su bloque. El equipo acuerda después el orden. Esta es la única plantilla del día: está resuelta para la app QR y los números `#1` a `#4` deben sustituirse por los reales de vuestros *issues*.

````markdown title="pi/docs/sprint5-backlog.md"
# Pila de producto: control de acceso mediante QR

## Pila ordenada (equipo de 4)

| Orden | Historia | Prioridad | Bloque | Responsable | Issue |
| :---: | :--- | :--- | :---: | :--- | :---: |
| 1 | HU-01 Registrar entrada | Imprescindible | A | Nerea | #1 |
| 2 | HU-02 Emitir QR | Imprescindible | B | Marc | #2 |
| 3 | HU-03 Revocar QR | Imprescindible | B | Marc | #2 |
| 4 | HU-04 Consultar entradas | Imprescindible | C | Aitana | #3 |
| 5 | HU-05 Evitar duplicados | Importante | A | Nerea | #1 |
| 6 | HU-06 Registrar sin lector | Importante | C | Aitana | #3 |
| 7 | HU-07 Filtrar por franja | Deseable | D | Hugo | #4 |
| 8 | HU-08 Obtener total diario | Deseable | D | Hugo | #4 |

## Historias y criterios

### HU-01 Registrar entrada

Como alumna, quiero presentar mi QR para registrar el acceso sin firmar.

- Correcto: **Dado** un QR activo, **cuando** se escanea, **entonces** se guardan
  identificador, fecha y hora y aparece «Acceso registrado».
- Error: **Dado** un QR revocado, **cuando** se escanea, **entonces** no se
  registra la entrada y aparece «Acude a conserjería».

### HU-02 Emitir QR

Como administrativo, quiero emitir un QR para habilitar a un usuario del centro.

- Correcto: **Dado** un usuario sin QR activo, **cuando** solicito la emisión,
  **entonces** obtiene un identificador único que no contiene DNI ni nombre.
- Límite: **Dado** un usuario con QR activo, **cuando** solicito otro,
  **entonces** no se crea y se indica que primero debe revocarse.

### HU-03 Revocar QR

Como conserje, quiero revocar un QR perdido para impedir su uso.

- Correcto: **Dado** un QR activo, **cuando** confirmo su revocación,
  **entonces** la siguiente lectura se rechaza.
- Error: **Dado** un identificador inexistente, **cuando** intento revocarlo,
  **entonces** aparece «QR no encontrado» y nada cambia.

### HU-04 Consultar entradas

Como conserje, quiero ver las entradas de hoy para resolver incidencias.

- Correcto: **Dado** un conserje autorizado y tres entradas de hoy, **cuando**
  abre la consulta, **entonces** ve las tres ordenadas por hora.
- Error: **Dado** un usuario sin permiso, **cuando** intenta consultar,
  **entonces** se deniega el acceso y no se muestra ningún registro.

### HU-05 Evitar duplicados

Como conserje, quiero ignorar lecturas repetidas para no inflar las entradas.

- Correcto: **Dada** una entrada hace 61 segundos, **cuando** se lee el mismo
  QR, **entonces** se registra una nueva entrada.
- Límite: **Dada** una entrada hace 60 segundos o menos, **cuando** se lee el
  mismo QR, **entonces** no se duplica y aparece «Ya registrado».

### HU-06 Registrar sin lector

Como conserje, quiero anotar una entrada manual si falla el lector.

- Correcto: **Dado** un lector desconectado y un identificador activo,
  **cuando** lo introduzco, **entonces** se registra marcado como «manual».
- Error: **Dado** un identificador revocado, **cuando** lo introduzco,
  **entonces** se rechaza igual que en la lectura automática.

### HU-07 Filtrar por franja

Como conserje, quiero filtrar por horas para localizar una entrada.

- Correcto: **Dadas** entradas a las 08:00 y 10:00, **cuando** filtro de 07:45
  a 08:15, **entonces** solo veo la primera.
- Error: **Dada** una hora final anterior a la inicial, **cuando** filtro,
  **entonces** se pide corregir la franja.

### HU-08 Obtener total diario

Como dirección, quiero conocer el total diario sin ver identidades.

- Correcto: **Dado** un día con 25 entradas, **cuando** solicito el total,
  **entonces** veo «25» sin identificadores.
- Límite: **Dado** un día sin entradas, **cuando** solicito el total,
  **entonces** veo «0» y no se produce un error.

## Decisiones pendientes de validar con el cliente

- Confirmar el margen de 60 segundos para lecturas repetidas.
- Acordar permisos y plazo de conservación de los registros.

## Revisión cruzada

| Bloque | Revisor/a | Observación y cambio aplicado | Estado |
| :---: | :--- | :--- | :---: |
| A | Marc | Se concreta el límite de 60 segundos | Revisado |
| B | Hugo | Se añade el caso de identificador inexistente | Revisado |
| C | Nerea | La entrada manual conserva el control de revocación | Revisado |
| D | Aitana | El total diario no muestra identidades | Revisado |

## Prompt Log

| Fecha | Herramienta | Objetivo de la consulta | Prompt introducido | Revisión crítica y ajuste aplicado |
| :---: | :---: | :--- | :--- | :--- |
| 21/01/2027 | ChatGPT | Buscar casos límite | «Revisa estas historias ficticias de acceso QR y señala casos límite sin añadir datos personales» | Se incorporó la lectura repetida. Se descartó geolocalizar al alumnado |
````

En un equipo de 3, HU-07 y HU-08 muestran «Sin asignar» como responsable e *issue*. No añadáis una fila de revisión D hasta asignar el bloque. Además, el bloque B lo revisa la Secretaria (Aitana).

!!! warning "Un criterio debe poder fallar"
    «Funciona correctamente», «es intuitivo» o «va rápido» no bastan. Indicad el estado inicial, la acción y el resultado observable. Si una cifra es una suposición, registradla como pendiente de validar.

##### Paso 4. Confirmar la pila en Git

Para no sobrescribir cambios, incorporad los bloques por turnos. Cada integrante actualiza el proyecto con `Ctrl+T`, edita solo su bloque, revisa la diferencia con `Ctrl+K` y confirma. La persona anterior publica antes de que empiece la siguiente.

```text
docs(pi): añadir bloque A a la pila de producto

Refs #1
```

Si ya habéis practicado ramas y *pull requests* en la sesión técnica, usad `feature/pi-bloque-a` e integrad mediante *pull request*. En caso contrario, seguid por ahora el procedimiento de confirmación acordado para el repositorio compartido.

##### Paso 5. Revisión cruzada cara a cara

Cada flecha va de la persona autora a quien revisa su bloque:

=== "Equipo de 3 miembros"

    `Coordinador → Portavoz → Secretario → Coordinador`

=== "Equipo de 4 miembros"

    `Coordinador → Portavoz → Resp. material → Secretario → Coordinador`

La persona revisora intenta interpretar los dos escenarios sin ayuda. Comprueba usuario, beneficio, prioridad, resultado observable, datos necesarios y correspondencia con el *issue*. Comenta una mejora concreta en el *issue*; quien es responsable la aplica, confirma y completa la tabla.

!!! danger "Datos ficticios también en el tablero"
    No copiéis nombres de alumnado, códigos QR utilizables ni capturas de registros reales en *issues*, confirmaciones o consultas a la IA.

##### Paso 6. Contraste entre equipos

Cada Portavoz presenta sus dos primeras historias sin revelar la prioridad. Otro equipo las clasifica y propone un caso que podría romper sus criterios. Comparad las respuestas, justificad las diferencias y ajustad la pila si descubrís una dependencia o un caso sin cubrir.

**Transferencia a la bolsa:** repetid el proceso sobre vuestro proyecto asignado. Construid una pila grupal propia, fusionad duplicados y asignad un bloque y un *issue* por integrante. No sustituyáis palabras de las historias QR: partid de vuestros usuarios, riesgos y resultados.

#### Cierre y entregables del día

=== "Equipo de 3 miembros"

    | Autor/a | Bloque, historias e *issue* | Revisor/a | Estado |
    | :--- | :--- | :--- | :---: |
    | Coordinador | A: HU-01 y HU-05, `#1` | Portavoz | Revisado |
    | Portavoz | B: HU-02 y HU-03, `#2` | Secretario | Revisado |
    | Secretario | C: HU-04 y HU-06, `#3` | Coordinador | Revisado |

=== "Equipo de 4 miembros"

    | Autor/a | Bloque, historias e *issue* | Revisor/a | Estado |
    | :--- | :--- | :--- | :---: |
    | Coordinador | A: HU-01 y HU-05, `#1` | Portavoz | Revisado |
    | Portavoz | B: HU-02 y HU-03, `#2` | Resp. material | Revisado |
    | Resp. material | D: HU-07 y HU-08, `#4` | Secretario | Revisado |
    | Secretario | C: HU-04 y HU-06, `#3` | Coordinador | Revisado |

Comprobación rápida:

- [ ] La pila está ordenada y no contiene historias duplicadas.
- [ ] Las ocho historias de ejemplo tienen un caso correcto y otro de error o límite.
- [ ] Cada integrante tiene un bloque, un *issue* y ha revisado otro bloque.
- [ ] Los *issues* enlazan con la pila y aparecen en el tablero.
- [ ] Las suposiciones están identificadas y no hay datos reales.
- [ ] La URL del repositorio compartido del equipo está entregada en el aula virtual.

Comprueba que la URL del repositorio compartido del equipo está entregada en la tarea del sprint en el aula virtual. Recuerda que no se suben archivos a la plataforma: la URL se entrega una sola vez por equipo y la evaluación se realiza sobre los documentos y confirmaciones alojados en vuestro repositorio al cierre del sprint.

Cada integrante identifica en el repositorio su bloque, *issue*, confirmación y revisión realizada.

---

## Semana 15. Marco fiscal, laboral, PRL y ayudas

### Día 15 - 1 sesión

#### Teoría. Viabilidad legal, laboral y organizativa

#### 1. Caso guía en AzaharTech

Es jueves 28 de enero de 2027. El control de acceso mediante QR del **IES El Caminàs** ya tiene historias ordenadas y un tablero donde se ve quién cuida cada bloque. **Alba Torres** prepara la presentación para el cliente y propone incluir el escudo del centro en la portada. **Pau Ferrer** ha encontrado una ayuda a la digitalización y quiere restarla del coste.

**Laia Claramunt** pide revisar antes lo que no aparece en ninguna pantalla:

> «Una aplicación útil también hay que poder ponerla en marcha. Necesito saber cómo facturaremos, qué condiciones laborales tomamos como referencia y cómo vamos a proteger a quienes la construyen y la usan.
>
> No pondremos un logotipo sin permiso ni contaremos con dinero que nadie nos ha concedido. Cada afirmación debe llevar su fuente, y lo que todavía no sepamos quedará escrito como pendiente. Prefiero una duda visible hoy a una promesa imposible delante del cliente.»

#### 2. Fundamentos para poner en marcha el producto

##### A. Marco fiscal de un servicio de software

El **IAE** clasifica la actividad económica; no es el IVA ni el impuesto sobre el beneficio. Están exentas de pagarlo, entre otros casos, las personas físicas y las sociedades con una cifra de negocios inferior a un millón de euros ([artículo 82](https://www.boe.es/buscar/act.php?id=BOE-A-2004-4214)). El **IVA** grava la operación, con un tipo general del 21 % según la [Ley del IVA](https://www.boe.es/buscar/act.php?id=BOE-A-1992-28740). Una persona autónoma tributa sus rendimientos en el **IRPF**; una sociedad limitada, en el **Impuesto sobre Sociedades**.

Según el [Reglamento de facturación](https://www.boe.es/buscar/act.php?id=BOE-A-2012-14696), una factura completa identifica número y serie, fecha, partes, NIF, domicilios, operación, base imponible, tipo y cuota. Con un cliente público hay que confirmar además el canal de factura electrónica.

##### B. Relaciones laborales y convenio

| Situación en la app QR | Clasificación | Referencia |
| :--- | :--- | :--- |
| Programadora contratada por la consultora | Ordinaria | Artículo 1 del Estatuto |
| Personal funcionario o estatutario del centro | Excluida del Estatuto | Artículo 1.3 |
| Representante comercial que venda la app sin asumir el riesgo | Especial, si cumple los requisitos | Artículo 2 |
| Alumnado haciendo este proyecto en clase | No es una relación laboral | Actividad formativa |

El [Estatuto de los Trabajadores](https://www.boe.es/buscar/act.php?id=BOE-A-2015-11430) establece el marco. Como referencia orientativa para la consultora, el [XIX Convenio de consultoría y TI](https://www.boe.es/buscar/doc.php?id=BOE-A-2025-7766) fija una jornada ordinaria máxima de 1.800 horas anuales. Su aplicación real depende de la actividad y el ámbito de la empresa.

##### C. Prevención de riesgos laborales

La [Ley 31/1995](https://www.boe.es/buscar/act.php?id=BOE-A-1995-24292) exige evaluar y prevenir riesgos. El [RD 488/1997](https://www.boe.es/buscar/act.php?id=BOE-A-1997-8671) concreta las condiciones de trabajo con pantallas. Cada riesgo necesita una medida, una persona que la compruebe y una evidencia.

##### D. Marca, datos, ayudas y uso de IA

**AzaharTech** identifica al proveedor; el **IES El Caminàs**, al cliente. Su escudo y los logotipos institucionales requieren autorización. El [RGPD](https://eur-lex.europa.eu/eli/reg/2016/679/oj) obliga a minimizar datos.

Las ayudas se comprueban en la [BDNS](https://www.infosubvenciones.es/bdnstrans/GE/es/convocatorias) e [IVACE+i](https://ivace.gva.es/index.php?lang=es). Una convocatoria abierta no es dinero concedido: **no se descuenta del presupuesto**. La IA puede ayudar a formular preguntas, pero cada norma, plazo y requisito se verifica en la fuente oficial y queda en el *Prompt Log*.

```mermaid
flowchart TB
    QR["Puesta en marcha de la app QR"] --> FI["Fiscalidad y factura"]
    QR --> LA["Personas y convenio"]
    QR --> PR["Prevención"]
    QR --> MD["Marca, datos y ayudas"]
    FI --> DEC["Hechos, supuestos y pendientes"]
    LA --> DEC
    PR --> DEC
    MD --> DEC
```

#### Laboratorio. Marco operativo de la aplicación

##### Paso 1. Repartir los bloques y preparar la consulta

Cread un *issue* por integrante en **GitHub Projects**. Usad este reparto:

=== "Equipo de 3 miembros"

    | Responsable | Bloque | Contenido |
    | :--- | :---: | :--- |
    | Coordinador | A | Fiscalidad y ayudas |
    | Portavoz | B | Relaciones laborales, identidad y datos |
    | Secretario | C | Prevención |

=== "Equipo de 4 miembros"

    | Responsable | Bloque | Contenido |
    | :--- | :---: | :--- |
    | Coordinador | A | Fiscalidad |
    | Portavoz | B | Relaciones laborales y convenio |
    | Resp. material | C | Prevención |
    | Secretario | D | Identidad, datos y ayudas |

Consultad **BOE**, **BDNS** e **IVACE+i** con el navegador y redactad en **IntelliJ IDEA** con Markdown. Comprobad que `pi/docs/sprint5-constitucion.md` está en el repositorio compartido. Si sigue solo en el proyecto personal del Secretario, incorporadlo ahora y confirmadlo.

##### Paso 2. Completar la única plantilla del día

El Secretario crea el archivo y cada persona completa su bloque. Separad **hechos verificados**, **supuestos del ejemplo** y **pendientes**.

````markdown title="pi/docs/sprint5-marco-operativo.md"
# Marco operativo: control de acceso mediante QR

Fecha de consulta: 28/01/2027

## 1. Fiscalidad

Supuesto: AzaharTech es una sociedad limitada que desarrolla y mantiene
software para el centro.

| Aspecto | Aplicación al ejemplo | Comprobación pendiente |
| :--- | :--- | :--- |
| IAE | Alta en la actividad; valorar epígrafe 845 de la sección primera | Asesoría: actividad exacta y exención |
| IVA | Tipo general del 21 % | Tratamiento de cada operación |
| Beneficio | Impuesto sobre Sociedades, no IRPF | Obligaciones y calendario |
| Cliente público | Factura con los datos legales | Canal electrónico y órgano contratante |

Ejemplo de cálculo, no presupuesto: base 1.000 € + IVA 210 € = total 1.210 €.

La factura incluye serie y número, fecha de expedición y de operación si difiere,
nombre o razón social, NIF y domicilio de las partes, descripción, base, tipo y
cuota. Una persona autónoma del epígrafe profesional 763 tendría otro
tratamiento, con IRPF y posible retención.

## 2. Relaciones laborales y convenio

- Desarrolladores contratados por AzaharTech: relación ordinaria.
- Funcionariado o personal estatutario del centro: excluido del Estatuto.
- Personal laboral del centro: no entra en la exclusión anterior.
- Comercial: solo sería relación especial si cumple las condiciones legales.
- Alumnado en clase: actividad formativa, sin relación laboral.

Referencia: XIX Convenio de consultoría y TI. Jornada máxima de 1.800 horas
anuales y nueve horas ordinarias diarias; vacaciones de 23 días laborables como
regla general. Pendiente: confirmar ámbito, grupo profesional y mejoras.

## 3. Prevención de riesgos laborales

| Riesgo | Medida | Comprobación y responsable |
| :--- | :--- | :--- |
| Fatiga visual e iluminación con reflejos | Orientar pantalla, regular brillo y alternar tareas | Prueba en el puesto; Coordinador |
| Postura mantenida | Ajustar silla y pantalla; cambiar de postura | Revisión del puesto; Portavoz |
| Tropiezo con cables | Agruparlos y sacarlos de la zona de paso | Inspección antes de probar; Resp. material o Coordinador |
| Exceso de carga de trabajo | Limitar tareas en curso y comunicar bloqueos | Tablero y revisión de pausas; Secretario |

## 4. Identidad corporativa y datos

- Marca proveedora: «AzaharTech», verde y blanco, tipografía legible y contraste.
- Cliente: texto «Proyecto para el IES El Caminàs», sin reproducir su escudo.
- Pendiente: autorización de uso y manual de identidad institucional.
- No usar logotipos de terceros como si avalaran el producto.
- QR con identificador opaco; consulta solo para personal autorizado.
- Confirmar responsable del tratamiento, contrato de encargado, conservación y
  medidas de seguridad. No usar datos reales en pruebas ni documentos.

## 5. Ayudas públicas

| Fuente | Qué comprobar | Decisión del ejemplo |
| :--- | :--- | :--- |
| BDNS | Beneficiarios, plazo, gastos, cuantía y compatibilidad | No hay concesión |
| IVACE+i | Línea vigente y requisitos de la empresa | Pendiente de comprobar |

Importe de ayudas incorporado al presupuesto: **0 €**.
Si aparece una convocatoria, se anota su enlace, fecha de consulta y requisitos,
pero continúa a 0 € hasta que exista resolución de concesión.

## 6. Autoría y revisión

| Bloque | Autor/a | Issue | Revisor/a | Observación y cambio | Estado |
| :---: | :--- | :---: | :--- | :--- | :---: |
| A | Nerea | #5 | Marc | Se separa ejemplo de cálculo y presupuesto | Revisado |
| B | Marc | #6 | Hugo | Se distingue al personal laboral del centro | Revisado |
| C | Hugo | #7 | Aitana | Se asigna una comprobación a cada riesgo | Revisado |
| D | Aitana | #8 | Nerea | La ayuda permanece sin importe concedido | Revisado |

## Prompt Log

| Fecha | Herramienta | Objetivo de la consulta | Prompt introducido | Revisión crítica y ajuste aplicado |
| :---: | :---: | :--- | :--- | :--- |
| 28/01/2027 | ChatGPT | Preparar preguntas sobre viabilidad | «Propón preguntas para revisar la puesta en marcha de una aplicación QR educativa sin usar datos personales ni asumir subvenciones» | Se contrastaron los temas en fuentes oficiales y se descartaron cifras sin fuente |
````

Con tres miembros, adaptad la tabla de autoría a A (Nerea, revisa Marc), B (Marc, revisa Aitana) y C (Aitana, revisa Nerea). Nerea asume ayudas; Marc, identidad y datos. Para PRL, recuperad las medidas de los anteproyectos individuales, eliminad repeticiones y adaptadlas a los puestos que usa el equipo.

!!! warning "Una fuente no convierte un supuesto en un hecho"
    Las normas cambian y los casos particulares importan. Anotad la fecha de consulta y dejad las decisiones fiscales, laborales o de protección de datos pendientes de confirmación profesional cuando falte información.

##### Paso 3. Confirmar en el repositorio

Actualizad por turnos con `Ctrl+T`. Cada integrante edita su bloque, revisa los cambios con `Ctrl+K` y los publica. Si ya usáis ramas y *pull requests*, integrad el bloque por ese flujo.

```text
docs(pi): completar marco operativo del sprint 5

Refs #5
```

Sustituid la referencia por el *issue* de cada autor.

##### Paso 4. Revisión cruzada cara a cara

La flecha va de la persona autora a quien revisa su parte:

=== "Equipo de 3 miembros"

    `Coordinador → Portavoz → Secretario → Coordinador`

=== "Equipo de 4 miembros"

    `Coordinador → Portavoz → Resp. material → Secretario → Coordinador`

La persona revisora abre al menos una fuente, comprueba que sostiene la afirmación y busca un supuesto presentado como hecho. Comenta en el *issue*; quien es autor corrige, confirma y completa la tabla.

!!! danger "No prometer autorizaciones ni financiación"
    No presentéis como concedido un permiso de marca o una ayuda pendiente. Tampoco incorporéis facturas, NIF o datos personales reales al repositorio.

##### Paso 5. Decisión ante el cliente

Cada Portavoz expone un hecho verificado, un pendiente y una medida preventiva de su proyecto. Otro equipo asume el papel de cliente y pregunta qué ocurriría si el pendiente no se resuelve. El equipo anota una acción, una persona responsable y la condición para darla por cerrada en el *issue* correspondiente.

**Transferencia a la bolsa:** aplicad las cinco secciones al proyecto asignado. Cambiad actividad, cliente, puestos, riesgos, marca, datos y convocatorias. No copiéis el epígrafe, el convenio o las condiciones de ayuda sin justificar que encajan.

#### Cierre y entregables del día

=== "Equipo de 3 miembros"

    | Autor/a | Bloque e *issue* | Revisor/a | Estado |
    | :--- | :--- | :--- | :---: |
    | Coordinador | A: fiscalidad y ayudas, `#5` | Portavoz | Revisado |
    | Portavoz | B: laboral, identidad y datos, `#6` | Secretario | Revisado |
    | Secretario | C: prevención, `#7` | Coordinador | Revisado |

=== "Equipo de 4 miembros"

    | Autor/a | Bloque e *issue* | Revisor/a | Estado |
    | :--- | :--- | :--- | :---: |
    | Coordinador | A: fiscalidad, `#5` | Portavoz | Revisado |
    | Portavoz | B: relaciones laborales y convenio, `#6` | Resp. material | Revisado |
    | Resp. material | C: prevención, `#7` | Secretario | Revisado |
    | Secretario | D: identidad, datos y ayudas, `#8` | Coordinador | Revisado |

Comprobación rápida:

- [ ] Fiscalidad, convenio y clasificación laboral tienen fuente oficial.
- [ ] Hay cuatro riesgos con medida, responsable y comprobación.
- [ ] La marca, los datos y los permisos pendientes están identificados.
- [ ] No se presupuesta ninguna ayuda no concedida.
- [ ] La URL del repositorio compartido del equipo está entregada en el aula virtual.

Comprueba que la URL del repositorio compartido del equipo está entregada en la tarea del sprint en el aula virtual. Recuerda que no se suben archivos a la plataforma: la URL se entrega una sola vez por equipo y la evaluación se realiza sobre los documentos y confirmaciones alojados en vuestro repositorio al cierre del sprint.

---

## Resumen del Sprint 5 completado

| Entregable grupal | Evidencia en el repositorio compartido |
| :--- | :--- |
| `pi/docs/sprint5-constitucion.md` | Roles, normas, decisiones y conformidad |
| `pi/docs/sprint5-backlog.md` | Historias ordenadas, criterios, responsables y revisiones |
| `pi/docs/sprint5-marco-operativo.md` | Fiscalidad, relaciones laborales, PRL, identidad, datos y ayudas |

Sustituid los roles por vuestros nombres y los *issues* por sus números reales.

=== "Equipo de 3 miembros"

    | Autor/a | Bloque de pila | Historia aportada y destino | Revisión realizada | Parte del marco |
    | :--- | :--- | :--- | :--- | :--- |
    | Coordinador | A, `#1` | US-01 → HU-01 | Pila C y marco C, del Secretario | A: fiscalidad y ayudas, `#5` |
    | Portavoz | B, `#2` | US-02 → HU-04 | Pila A y marco A, del Coordinador | B: laboral, identidad y datos, `#6` |
    | Secretario | C, `#3` | US-03 → HU-03 | Pila B y marco B, del Portavoz | C: prevención, `#7` |

=== "Equipo de 4 miembros"

    | Autor/a | Bloque de pila | Historia aportada y destino | Revisión realizada | Parte del marco |
    | :--- | :--- | :--- | :--- | :--- |
    | Coordinador | A, `#1` | US-01 → HU-01 | Pila C y marco D, del Secretario | A: fiscalidad, `#5` |
    | Portavoz | B, `#2` | US-02 → HU-04 | Pila A y marco A, del Coordinador | B: laboral, `#6` |
    | Resp. material | D, `#4` | US-04 → HU-06 | Pila B y marco B, del Portavoz | C: prevención, `#7` |
    | Secretario | C, `#3` | US-03 → HU-03 | Pila D y marco C, del Resp. material | D: identidad, datos y ayudas, `#8` |

Criterios prácticos de autoría y defensa:

- Cada integrante localiza sus confirmaciones y explica qué escribió.
- Defiende su historia, los criterios de su bloque y su parte del marco.
- Muestra la observación que hizo como revisor y el cambio resultante.
- Distingue un hecho verificado de un supuesto o una decisión pendiente.

!!! info "Única entrega en el aula virtual"
    La única entrega en el aula virtual es la URL del repositorio compartido del equipo.
