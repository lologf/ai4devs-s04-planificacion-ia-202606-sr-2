He creado docs/USER_STORIES.md con las User Stories extraídas del PRD. Resumen de lo entregado:

Estructura: 5 épicas (1:1 con los Requisitos Funcionales)

┌─────────────────────────────────────┬─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┬───────────┐
│                Épica                │                                                               Stories                                                               │  Origen   │
│                                     │                                                                                                                                     │    PRD    │
├─────────────────────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┼───────────┤
│ 1 — Autenticación y gestión de      │ Registro, pantalla de bienvenida, login, logout                                                                                     │ §3.1      │
│ cuenta                              │                                                                                                                                     │           │
├─────────────────────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┼───────────┤
│ 2 — Gestión de tareas (CRUD)        │ Crear, ver listado, editar, borrar, cambiar estado                                                                                  │ §3.2      │
├─────────────────────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┼───────────┤
│ 3 — Organización y filtrado         │ Filtrar por estado, orden "hoy", estado vacío                                                                                       │ §3.3      │
├─────────────────────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┼───────────┤
│ 4 — Exportación                     │ Exportar a CSV                                                                                                                      │ §3.4      │
├─────────────────────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┼───────────┤
│ 5 — Sincronización con Google       │ Conectar OAuth, generar eventos, actualizar al cambiar fecha, eliminar/marcar al completar/borrar, desconectar, resiliencia ante    │ §3.5      │
│ Calendar                            │ fallos de la API                                                                                                                    │           │
└─────────────────────────────────────┴─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┴───────────┘

Decisiones clave

- Formato respetado: cada story usa Como [perfil] quiero [intención] para [finalidad], con ## Story: y ## AC (Given/When/Then) con 3-5 escenarios concretos y verificables, tal como tu
ejemplo.
- Sin features inventadas: todo lo out of scope (equipos, calendarios no-Google, push/email, app nativa, etiquetas/subtareas, sincronización inversa completa) queda excluido explícitamente
en la sección final de trazabilidad.
- [ASUMIDO] marca cada inferencia: destinos de redirección, reglas de validación extendidas a la edición, comportamiento ante rechazo de OAuth, representación de campos vacíos en CSV,
regla de zona horaria, responsive como criterio implícito, etc.
- Requisitos No Funcionales (§4) y Criterios de éxito (§6) los he integrado como criterios de aceptación dentro de las stories donde aplican (rendimiento <1s, aislamiento de datos, tokens
seguros, logs, <5% de fallos no recuperables), en lugar de como stories sueltas.

Un par de cosas que quizá quieras decidir en refinamiento, todas señaladas en el doc:
- El criterio exacto de ordenación "hoy" (el PRD lo deja al equipo).
- Si completar una tarea elimina o solo marca el evento (el PRD deja ambas abiertas).
- La regla de zona horaria fecha-límite → hora del evento (riesgo declarado en §7).

¿Quieres que ajuste el perfil de alguna story (p. ej. usar "desarrollador de FlowSync" para las técnicas como en tu ejemplo), o que desglose la Épica 5 en stories más finas de cara al spike técnico?

--------

# User Stories — FlowSync MVP

> **Fuente**: `docs/PRD.md` (v1.0 · Q3 2026).
> **Alcance**: solo features descritas en el PRD para el MVP. No se incluye nada marcado como *out of scope* (equipos/tareas compartidas, calendarios no-Google, push/email, app nativa, etiquetas/proyectos/subtareas, recordatorios propios).
> **Convención**: todo lo marcado con `[ASUMIDO]` se infiere del documento pero **no está descrito literalmente**; queda sujeto a validación con Producto durante el refinamiento.

---

## Épica 1 — Autenticación y gestión de cuenta (PRD §3.1)

### Story: Como visitante, quiero crear una cuenta con email y contraseña para tener un espacio propio donde gestionar mis tareas de forma privada

## AC (Given/When/Then)

Scenario: Registro de usuario con éxito
"Dado" que el visitante accede a la página de registro
"Cuando" introduce un email válido
y una contraseña de al menos 8 caracteres
y su email no está ya dado de alta en el sistema
y confirma el registro
"Entonces" el sistema crea la cuenta
y redirige al usuario a la pantalla de bienvenida

Scenario: Email ya registrado
"Dado" que el visitante accede a la página de registro
"Cuando" introduce un email que ya existe en el sistema
"Entonces" el sistema indica que el email ya está registrado
y ofrece un enlace para ir al inicio de sesión

Scenario: Contraseña demasiado corta
"Dado" que el visitante accede a la página de registro
"Cuando" introduce una contraseña de menos de 8 caracteres
"Entonces" el sistema muestra un mensaje de validación comprensible (no un error técnico)
y no crea la cuenta

Scenario: Email con formato inválido
"Dado" que el visitante accede a la página de registro
"Cuando" introduce un email con formato inválido `[ASUMIDO: el PRD exige "email válido" pero no define las reglas de formato]`
"Entonces" el sistema muestra un mensaje de validación comprensible
y no crea la cuenta

---

### Story: Como usuario recién registrado, quiero llegar a una pantalla de bienvenida que me explique qué hace FlowSync para entender la propuesta de valor y empezar a usarla

## AC (Given/When/Then)

Scenario: Onboarding mínimo tras el registro
"Dado" que un usuario acaba de completar su registro con éxito
"Cuando" el sistema lo redirige
"Entonces" ve una pantalla de bienvenida que explica en una frase qué hace FlowSync
y se le invita a crear su primera tarea

Scenario: Acceso a la creación de la primera tarea
"Dado" que el usuario está en la pantalla de bienvenida
"Cuando" acepta la invitación a crear su primera tarea
"Entonces" el sistema lo lleva al formulario/flujo de creación de tarea `[ASUMIDO: el PRD menciona la invitación pero no el destino exacto del CTA]`

---

### Story: Como usuario registrado, quiero iniciar sesión con mi email y contraseña para acceder a mis tareas

## AC (Given/When/Then)

Scenario: Inicio de sesión con éxito
"Dado" que un usuario registrado accede a la página de inicio de sesión
"Cuando" introduce su email y contraseña correctos
"Entonces" el sistema autentica al usuario mediante un token de acceso
y le da acceso a su listado de tareas `[ASUMIDO: el destino post-login no se especifica; se asume el listado de tareas]`

Scenario: Credenciales incorrectas
"Dado" que un usuario accede a la página de inicio de sesión
"Cuando" introduce un email o contraseña incorrectos
"Entonces" el sistema no inicia la sesión
y muestra un mensaje de error comprensible `[ASUMIDO: el mensaje no revela si el fallo es del email o de la contraseña, por privacidad]`

Scenario: Aislamiento de datos entre usuarios
"Dado" que un usuario ha iniciado sesión
"Cuando" consulta sus datos
"Entonces" solo ve sus propias tareas y nunca las de otro usuario

---

### Story: Como usuario autenticado, quiero cerrar sesión para proteger el acceso a mi cuenta cuando termino de usar la app

## AC (Given/When/Then)

Scenario: Cierre de sesión
"Dado" que un usuario tiene una sesión activa
"Cuando" elige cerrar sesión
"Entonces" el sistema invalida el token de acceso `[ASUMIDO: el PRD habla de tokens; se asume que el logout revoca/invalida el token]`
y el usuario deja de tener acceso a las pantallas autenticadas

Scenario: Acceso bloqueado tras cerrar sesión
"Dado" que un usuario ha cerrado sesión
"Cuando" intenta acceder a una pantalla que requiere autenticación
"Entonces" el sistema le pide iniciar sesión de nuevo `[ASUMIDO]`

---

## Épica 2 — Gestión de tareas / CRUD (PRD §3.2)

### Story: Como usuario autenticado, quiero crear una tarea indicando al menos un título para registrar un pendiente sin fricción

## AC (Given/When/Then)

Scenario: Crear tarea solo con título
"Dado" que un usuario autenticado está en la app
"Cuando" crea una tarea indicando únicamente el título
"Entonces" el sistema guarda la tarea
y la tarea nace en estado `pending`

Scenario: Crear tarea con campos opcionales
"Dado" que un usuario autenticado crea una tarea
"Cuando" indica título, descripción y fecha límite
"Entonces" el sistema guarda la tarea con todos esos campos

Scenario: Título obligatorio
"Dado" que un usuario autenticado intenta crear una tarea
"Cuando" no indica un título
"Entonces" el sistema muestra un mensaje de validación comprensible
y no crea la tarea

---

### Story: Como usuario autenticado, quiero ver el listado de mis tareas para saber qué tengo pendiente

## AC (Given/When/Then)

Scenario: Visualizar el listado de tareas
"Dado" que un usuario autenticado tiene tareas creadas
"Cuando" accede a su listado de tareas
"Entonces" ve sus tareas con, al menos, su título y su estado `[ASUMIDO: el PRD no fija qué campos se muestran en la lista]`

Scenario: Solo ve sus propias tareas
"Dado" que existen varios usuarios con tareas
"Cuando" un usuario consulta su listado
"Entonces" solo aparecen las tareas de ese usuario

Scenario: Rendimiento del listado
"Dado" que un usuario tiene hasta 200 tareas
"Cuando" abre su listado de tareas
"Entonces" el listado carga en menos de 1 segundo

---

### Story: Como usuario autenticado, quiero editar cualquier campo de una tarea existente para mantenerla actualizada cuando cambian los detalles

## AC (Given/When/Then)

Scenario: Editar campos de una tarea
"Dado" que un usuario autenticado tiene una tarea creada
"Cuando" modifica su título, descripción o fecha límite
"Entonces" el sistema guarda los cambios
y el listado refleja la tarea actualizada

Scenario: Validación al editar
"Dado" que un usuario edita una tarea
"Cuando" deja el título vacío
"Entonces" el sistema muestra un mensaje de validación comprensible
y no guarda el cambio `[ASUMIDO: se extiende la regla de "título obligatorio" de la creación a la edición]`

Scenario: No editar tareas de otro usuario
"Dado" que una tarea pertenece a otro usuario
"Cuando" un usuario intenta editarla
"Entonces" el sistema rechaza la operación `[ASUMIDO: derivado del requisito de aislamiento de datos]`

---

### Story: Como usuario autenticado, quiero borrar una tarea para quitar de mi lista lo que ya no necesito

## AC (Given/When/Then)

Scenario: Borrar una tarea
"Dado" que un usuario autenticado tiene una tarea
"Cuando" la borra
"Entonces" el sistema elimina la tarea
y deja de aparecer en su listado

Scenario: No borrar tareas de otro usuario
"Dado" que una tarea pertenece a otro usuario
"Cuando" un usuario intenta borrarla
"Entonces" el sistema rechaza la operación `[ASUMIDO: derivado del requisito de aislamiento de datos]`

Scenario: Borrado de tarea sincronizada
"Dado" que la tarea borrada tenía un evento en Google Calendar
"Cuando" se borra la tarea
"Entonces" el evento correspondiente en Google Calendar se elimina (ver Épica 5)

---

### Story: Como usuario autenticado, quiero cambiar el estado de una tarea (pending, completed, archived) para reflejar en qué punto está mi trabajo

## AC (Given/When/Then)

Scenario: Marcar una tarea como completada
"Dado" que un usuario tiene una tarea en estado `pending`
"Cuando" la marca como completada
"Entonces" la tarea pasa a estado `completed`

Scenario: Archivar una tarea
"Dado" que un usuario tiene una tarea
"Cuando" la archiva
"Entonces" la tarea pasa a estado `archived`

Scenario: Estados válidos
"Dado" que un usuario cambia el estado de una tarea
"Cuando" el nuevo estado es uno de `pending`, `completed` o `archived`
"Entonces" el sistema acepta el cambio
y rechaza cualquier otro valor de estado `[ASUMIDO: el PRD lista los tres estados pero no prohíbe explícitamente otros]`

Scenario: Efecto de completar sobre la sincronización
"Dado" que la tarea tenía un evento en Google Calendar
"Cuando" el usuario la marca como completada
"Entonces" el evento se elimina o se marca según corresponda (ver Épica 5)

---

## Épica 3 — Organización y filtrado (PRD §3.3)

### Story: Como usuario autenticado, quiero filtrar mis tareas por estado para centrarme solo en lo relevante (p. ej. solo las pendientes)

## AC (Given/When/Then)

Scenario: Filtrar por pendientes
"Dado" que un usuario tiene tareas en varios estados
"Cuando" filtra por estado `pending`
"Entonces" el listado muestra únicamente las tareas pendientes

Scenario: Filtrar por completadas
"Dado" que un usuario tiene tareas en varios estados
"Cuando" filtra por estado `completed`
"Entonces" el listado muestra únicamente las tareas completadas

Scenario: Filtrar por archivadas
"Dado" que un usuario tiene tareas en varios estados
"Cuando" filtra por estado `archived`
"Entonces" el listado muestra únicamente las tareas archivadas

---

### Story: Como usuario autenticado, quiero que mis tareas se muestren ordenadas con las más relevantes para "hoy" primero para ver de un vistazo qué tengo que hacer

## AC (Given/When/Then)

Scenario: Orden por defecto orientado a "hoy"
"Dado" que un usuario tiene varias tareas con distintas fechas límite
"Cuando" abre su listado sin aplicar ordenación manual
"Entonces" las tareas más relevantes para "hoy" aparecen primero `[ASUMIDO: el criterio exacto de ordenación queda, según el PRD, a decisión del equipo en refinamiento]`

Scenario: Ordenación estable
"Dado" un mismo conjunto de tareas
"Cuando" el usuario recarga el listado sin cambios
"Entonces" el orden mostrado es el mismo `[ASUMIDO]`

---

### Story: Como usuario sin tareas, quiero ver un estado vacío con una invitación a crear la primera para no quedarme bloqueado ante una pantalla vacía

## AC (Given/When/Then)

Scenario: Cuenta nueva sin tareas
"Dado" que un usuario no tiene ninguna tarea
"Cuando" accede a su listado
"Entonces" ve un estado vacío con una invitación a crear su primera tarea

Scenario: Todas las tareas archivadas
"Dado" que todas las tareas del usuario están archivadas
"Cuando" el listado activo no muestra ninguna tarea `[ASUMIDO: el PRD cita "todas archivadas" como caso de estado vacío]`
"Entonces" se muestra el estado vacío con la invitación a crear una tarea

---

## Épica 4 — Exportación (PRD §3.4)

### Story: Como usuario autenticado, quiero exportar mis tareas a un archivo CSV para poder llevarme mis datos

## AC (Given/When/Then)

Scenario: Exportar tareas a CSV
"Dado" que un usuario tiene tareas
"Cuando" solicita la exportación
"Entonces" el sistema genera un archivo CSV
y el archivo incluye, como mínimo, título, descripción, estado y fecha límite de cada tarea

Scenario: Exportación con datos opcionales vacíos
"Dado" que algunas tareas no tienen descripción ni fecha límite
"Cuando" el usuario exporta a CSV
"Entonces" esas columnas aparecen vacías para esas tareas `[ASUMIDO: el PRD no detalla la representación de campos opcionales sin valor]`

Scenario: La exportación solo incluye tareas propias
"Dado" que existen varios usuarios
"Cuando" un usuario exporta sus tareas
"Entonces" el CSV contiene únicamente las tareas de ese usuario

---

## Épica 5 — Sincronización con Google Calendar (PRD §3.5)

> Riesgo técnico declarado en el PRD (§7). El PRD recomienda un **spike técnico** antes de comprometer la decomposición fina de esta épica, especialmente por rate limits, zonas horarias y casos límite (eventos recurrentes/de todo el día). La dirección de sincronización del MVP es primariamente **FlowSync → Google Calendar**.

### Story: Como usuario autenticado, quiero conectar mi cuenta de Google a FlowSync mediante OAuth para que mis tareas puedan reflejarse en mi calendario

## AC (Given/When/Then)

Scenario: Conexión OAuth con éxito
"Dado" que un usuario autenticado no tiene Google conectado
"Cuando" inicia la conexión y autoriza a FlowSync en el flujo OAuth de Google
"Entonces" FlowSync queda autorizado a leer y escribir en su Google Calendar
y el token de Google se almacena de forma segura

Scenario: El usuario rechaza la autorización
"Dado" que un usuario inicia el flujo OAuth
"Cuando" no concede los permisos en Google
"Entonces" FlowSync no queda conectado
y se muestra un mensaje comprensible `[ASUMIDO: el PRD no describe el caso de rechazo de permisos]`

Scenario: Privacidad de los tokens
"Dado" que un usuario ha conectado su cuenta de Google
"Cuando" se almacenan sus tokens
"Entonces" estos nunca son accesibles por otros usuarios

---

### Story: Como usuario con Google conectado, quiero que mis tareas con fecha límite aparezcan como eventos en Google Calendar para no tener que copiarlas a mano

## AC (Given/When/Then)

Scenario: Tarea con fecha límite genera evento
"Dado" que un usuario tiene Google conectado
"Cuando" crea una tarea con fecha límite
"Entonces" aparece un evento correspondiente en su Google Calendar

Scenario: Tarea sin fecha límite no genera evento
"Dado" que un usuario tiene Google conectado
"Cuando" crea una tarea sin fecha límite
"Entonces" no se crea ningún evento en el calendario `[ASUMIDO: derivado de "las tareas con fecha límite aparecen como eventos"]`

Scenario: Coherencia de zona horaria
"Dado" que una tarea tiene una fecha límite
"Cuando" se crea el evento en Google Calendar
"Entonces" el evento se sitúa a la hora correcta según la relación fecha-límite/hora definida `[ASUMIDO: el PRD señala las zonas horarias como riesgo pero no fija la regla concreta]`

---

### Story: Como usuario con Google conectado, quiero que al cambiar la fecha de una tarea se actualice su evento en el calendario para que ambos sigan alineados

## AC (Given/When/Then)

Scenario: Cambio de fecha actualiza el evento
"Dado" que una tarea con fecha límite ya tiene un evento en Google Calendar
"Cuando" el usuario cambia la fecha de la tarea en FlowSync
"Entonces" el evento correspondiente se actualiza con la nueva fecha

Scenario: Añadir fecha a una tarea sin evento
"Dado" que una tarea no tenía fecha límite y por tanto no tenía evento
"Cuando" el usuario le añade una fecha límite
"Entonces" se crea el evento correspondiente en el calendario `[ASUMIDO: combinación de §3.2 edición y §3.5 sincronización]`

---

### Story: Como usuario con Google conectado, quiero que al completar o borrar una tarea su evento en el calendario se elimine o marque para que el calendario no muestre pendientes que ya no existen

## AC (Given/When/Then)

Scenario: Borrar tarea elimina el evento
"Dado" que una tarea tiene un evento en Google Calendar
"Cuando" el usuario borra la tarea en FlowSync
"Entonces" el evento correspondiente se elimina del calendario

Scenario: Completar tarea actualiza el evento
"Dado" que una tarea tiene un evento en Google Calendar
"Cuando" el usuario marca la tarea como completada
"Entonces" el evento se elimina o se marca según corresponda `[ASUMIDO: el PRD dice "se elimina o se marca según corresponda" sin fijar cuál]`

---

### Story: Como usuario con Google conectado, quiero poder desconectar mi cuenta de Google en cualquier momento para dejar de sincronizar sin perder mis tareas

## AC (Given/When/Then)

Scenario: Desconexión de Google
"Dado" que un usuario tiene Google conectado
"Cuando" desconecta su cuenta de Google
"Entonces" FlowSync deja de sincronizar con Google Calendar
y las tareas ya creadas en FlowSync se conservan

Scenario: Creación de tareas tras desconectar
"Dado" que el usuario ha desconectado Google
"Cuando" crea una tarea con fecha límite
"Entonces" la tarea se guarda en FlowSync
y no se crea ningún evento en Google Calendar `[ASUMIDO: consecuencia directa de "deja de sincronizar"]`

---

### Story: Como usuario, quiero que mis tareas se guarden aunque la sincronización con Google falle y se reintente más tarde para no perder trabajo cuando la API de Google no esté disponible

## AC (Given/When/Then)

Scenario: La API de Google no está disponible al crear una tarea
"Dado" que un usuario con Google conectado crea una tarea con fecha límite
"Cuando" la API de Google no está disponible o devuelve un error
"Entonces" la tarea se guarda igualmente en FlowSync
y la sincronización se reintenta más tarde

Scenario: Registro (logs) de las operaciones de sincronización
"Dado" que se ejecuta una operación de sincronización con Google
"Cuando" la operación tiene éxito o falla
"Entonces" queda registrada en logs para poder diagnosticar fallos

Scenario: Fiabilidad objetivo
"Dado" un conjunto de operaciones de sincronización
"Cuando" se evalúa su resultado
"Entonces" menos del 5% fallan de forma no recuperable `[criterio de éxito del MVP, §6; verificable en agregado, no por operación individual]`

---

## Notas de trazabilidad y supuestos transversales

- **Requisitos no funcionales (§4)** incorporados como criterios donde aplican: aislamiento de datos por usuario (Épicas 1, 2, 4, 5), rendimiento del listado <1s con ≤200 tareas (Épica 2), mensajes de validación comprensibles (Épicas 1, 2), almacenamiento seguro de tokens y logs de sincronización (Épica 5). El requisito **responsive** (web usable en escritorio y móvil) es transversal a toda la UI y `[ASUMIDO]` como criterio implícito de aceptación de cualquier pantalla.
- **Fuera de alcance (no se han generado stories)**: equipos/tareas compartidas, calendarios no-Google, notificaciones push/email, app móvil nativa, etiquetas/proyectos/subtareas, recordatorios propios, "recordar contraseña" y verificación de email por enlace, y la **sincronización inversa completa** (Google → FlowSync), que el PRD deja pendiente de un spike y no compromete para el MVP.
- Todos los identificadores de estado usados (`pending`, `completed`, `archived`) son literales del PRD (§2/§3.2/§8).
