Soy un Product Owner senior que ha estado elaborando un documento de requisítos de producto para un proyecto llamado "FlowSync". FlowSync es una app web para gestionar         tareas personales sincronizando las tareas del usuario con su Google Calendar. Este documento comienza con un "Resumen Ejecutivo" donde define la app, que entraría en el
MVP y que queda fuera del scope. Luego sigue con una descripción del "Usuario Objetivo" con un ejemplo de lo que quiere el usuario. Luego tiene otra sección de "Requisitos     Funcionales", otra con los "Requisitos No Funcionales", el "Stack técnico" a usar, los "Criterios de éxito", los "Riesgos Conocidos" y un breve "Glosario". Todas estas secciones son importantes.

El documento es docs/PRD.md. Quiero que analices el documento con el fin de extraer las User Stories necesarias para cumplir con el objetivo del MVP. El formato de estas       User Stories deberían ser: "Como [perfil] quiero [intención] para [finalidad/beneficio/problema a resolver]". No quiero que introduzcas features que no están definidas enel documento, ni nada que suponga ir más allá de lo definido en el documento.

Un ejemplo de User Story podría ser:

"## Story: Como desarrollador de Flowsync, quiero un endpoint /signup para que el usuario de la aplicación pueda crearse una cuenta con email y contraseña"

Debería tener también una sección de criterios de aceptación en formato Gherkin (Given/When/Then) con 3-5 criterios de aceptación verificables y concretos.

"## AC (Given/When/Then)
Scenario: Registro de usuario con éxito
"Dado" que el usuario accede a la página de registro
"Cuando" introduce un email
y contraseña válidos
y hace click en "Regístrate"
y su email no está ya dado de alta en el sistema
entonces el sistema debe registrar el usuario
y redirigirlo a la pantalla de bienvenida"

Estas user stories deben estar agrupadas por casos de uso, épicas o lo que tenga más sentido para FlowSync.

Además, marca con un [ASUMIDO] todo aquello que infieras del contenido del documento pero no esté literalmente descrito.
