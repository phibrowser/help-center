---
description: "Encuentra respuestas rápidas sobre los diseños de Phi Browser, los Espacios, los Espacios de incógnito, los marcadores, la Vista dividida, la sincronización, las funciones de IA, la IA privada, Phi Sentinel, Phi Link, los precios, la privacidad y las copias de seguridad de Time Machine."
---

# Preguntas frecuentes

Respuestas rápidas a preguntas habituales sobre Phi Browser, agrupadas por tema. Para ver el panorama completo y el porqué del diseño de Phi, lee la [Guía](/es/what-is-phi-browser/). ¿Acabas de llegar a Phi Browser? Consulta [Primeros pasos](/es/get-started/).

## Diseños y navegación

::: details ¿Cuáles son los tres modos de diseño?
Phi tiene tres modos que intercambian espacio en pantalla por familiaridad. **Rendimiento** da el máximo espacio a la página y usa la barra lateral vertical para pestañas y marcadores. **Equilibrado** conserva la barra lateral, pero añade una barra de direcciones sobre el contenido. **Cómodo** es el más parecido a un navegador tradicional, con las pestañas arriba y una barra de direcciones visible. Eliges uno durante la configuración inicial y puedes cambiarlo en cualquier momento.
:::

::: details ¿Con qué diseño debería empezar?
Si vienes de Chrome o Safari, empieza con **Cómodo** para que la transición sea lo más suave posible. Si quieres un navegador moderno con barra lateral y una barra de direcciones visible, prueba **Equilibrado**. Si quieres el máximo espacio para la página, usa **Rendimiento**. Consulta [Cambiarse a Phi](/es/switching-to-phi/) para la guía de migración completa.
:::

::: details ¿Por qué una barra lateral vertical?
La mayoría de las pantallas modernas son anchas, no altas. El espacio vertical es lo primero que se agota al leer, escribir o investigar, así que una barra lateral vertical aprovecha mejor la forma de las pantallas actuales y deja más sitio para la página en sí.
:::

## Espacios y Perfiles

::: details ¿Cuál es la diferencia entre un Espacio y un Perfil?
Un **Espacio** es un área de trabajo en la barra lateral con su propio nombre, icono, color y marcadores. Un **Perfil** es la capa de aislamiento que hay debajo: cada Perfil tiene sus propias cookies, historial, inicios de sesión y extensiones. Los Espacios organizan el aspecto y la experiencia; los Perfiles deciden qué se mantiene separado. Para el panorama completo, consulta [Espacios y Perfiles](/es/spaces/) en la Guía.
:::

::: details ¿Puede un Perfil tener varios Espacios?
Sí. Cada Espacio pertenece exactamente a un Perfil, pero un mismo Perfil puede estar detrás de varios Espacios. Los Espacios que comparten un Perfil comparten los mismos inicios de sesión. Que compartan pestañas fijadas depende del alcance de pestañas fijadas que elijas. Para mantener dos Espacios totalmente separados, cookies y cuentas con sesión iniciada incluidas, asígnales Perfiles distintos.
:::

::: details ¿Cómo creo un Espacio?
Crea un Espacio desde la franja de Espacios de la barra lateral. Ponle un nombre y elige a qué Perfil pertenece, o crea ahí mismo un **Nuevo perfil** si el Espacio debe estar completamente separado.
:::

::: details ¿Qué ocurre al cambiar de Espacio?
Las pestañas, los marcadores y el tema de la barra lateral cambian para coincidir con el Espacio, y Phi muestra la ventana del Espacio (y abre una si hace falta). Las pestañas fijadas cambian o siguen visibles según el alcance de Espacio, Perfil o Aplicación seleccionado en **Configuración → Espacios**.
:::

::: details ¿Tiene cada Espacio sus propios marcadores y tema?
Sí. Cada Espacio tiene un conjunto de marcadores independiente y puede usar su propio tema de color o **Seguir tema global**. También puedes renombrar un Espacio y cambiar su icono desde su menú.
:::

::: details ¿Qué son las Reglas de URL?
Las Reglas de URL abren los sitios que coinciden en un Espacio normal, en Incógnito o en Kiosk, da igual dónde hagas clic en el enlace o dónde lo escribas. Adminístralas en **Configuración → Navegación**. Puedes hacer coincidir por sufijo de dominio, dominio exacto, "el dominio contiene" o un host más un prefijo de ruta. Configura una regla como **Preguntar cada vez** para recibir un selector **¿En qué Espacio abrirlo?** en lugar de un redireccionamiento silencioso. Cuando varias reglas coinciden, gana la más específica.
:::

::: details ¿Qué pasa si elimino un Espacio?
Eliminar un Espacio también borra los marcadores y las Reglas de URL que le pertenecen. Esto no se puede deshacer. Las pestañas fijadas con alcance de Espacio que pertenecían a ese Espacio también se eliminan; las de alcance de Perfil y de Aplicación se conservan. El Perfil, con sus cookies, historial e inicios de sesión, no se elimina al quitar un Espacio. El último Espacio que quede no se puede eliminar; consulta la siguiente pregunta.
:::

::: details ¿Hay un Espacio predeterminado que no se pueda eliminar?
No. Cualquier Espacio se puede eliminar, incluido el que Phi creó la primera vez que lo abriste. La única regla es que Phi conserva siempre al menos un Espacio normal, así que **Eliminar** no se ofrece mientras quede un solo Espacio. Crea otro Espacio primero y luego elimina el que ya no quieras. Los Espacios de incógnito no cuentan para ese mínimo; se cierran, no se eliminan.
:::

::: details ¿En qué se diferencia de Arc y Dia?
Phi mantiene los **Espacios** como la capa visible de áreas de trabajo y los **Perfiles** como la capa de aislamiento por debajo. Es un modelo cercano al de dos capas de Arc, mientras que Dia usa los perfiles de forma más directa como áreas de trabajo en ventanas separadas. Para la comparación completa, consulta [Cambiarse a Phi](/es/switching-to-phi/).
:::

## Espacios de incógnito

::: details ¿Qué es un Espacio de incógnito?
Un Espacio privado en la barra lateral. Aparece en la franja de Espacios como cualquier otro Espacio, pero lo respalda una sesión en memoria y nada de él se escribe en disco. Abre uno con **Archivo → Nuevo Espacio de incógnito**; si solo hay uno, se llama **Incógnito**, y varios abiertos a la vez se numeran **Incógnito 1**, **Incógnito 2**, etc. Para el panorama completo, consulta [Espacios de incógnito](/es/incognito/) en la Guía.
:::

::: details ¿Comparten sesión entre sí los Espacios de incógnito?
Sí. Todos los Espacios de incógnito abiertos comparten una única sesión privada: inicia sesión en un sitio en uno y tendrás la sesión iniciada también en los demás. Esa sesión está separada de tus Perfiles normales y también de la clásica **Nueva ventana de incógnito**, cuya sesión nunca se mezcla con ella.
:::

::: details ¿Qué no está disponible en un Espacio de incógnito?
Los marcadores y las pestañas fijadas no se muestran ni se pueden crear, el chat del asistente y el botón de Memoria no están disponibles, la importación de datos de navegador está bloqueada y solo están activas las extensiones que hayas permitido ejecutar en incógnito. El tema queda fijado en el aspecto oscuro de Incógnito de Phi; el icono se puede cambiar, pero la elección desaparece con el Espacio.
:::

::: details ¿Qué ocurre cuando cierro un Espacio de incógnito?
Phi pregunta **"Esto también cerrará este Espacio de incógnito, ¿estás seguro?"** (marca **No volver a preguntar** para omitir el aviso en adelante), cierra las ventanas del Espacio y lo quita de la franja. Cuando se cierra la última ventana de Espacio de incógnito, o cuando sales de Phi, la sesión privada compartida se destruye. Los archivos que hayas descargado se quedan en tu Mac.
:::

::: details ¿Pueden las Reglas de URL enviar un sitio a un Espacio de incógnito?
Sí. El editor de Reglas de URL ofrece un destino genérico **Incógnito** junto a tus Espacios normales y Kiosk. Una regla nunca apunta a un Espacio de incógnito concreto, porque estos solo existen mientras están abiertos. Cuando una de estas reglas coincide, Phi usa un Espacio de incógnito activo o abre uno nuevo bajo demanda. El enrutamiento es de un solo sentido: las reglas nunca sacan una navegación de una sesión privada para devolverla a un Espacio normal.
:::

::: details ¿Funcionan las extensiones en un Espacio de incógnito?
No, a menos que las permitas una por una, como en cualquier navegador basado en Chromium. La sesión privada se construye siempre sobre tu Perfil predeterminado, así que solo las extensiones de ese Perfil pueden ejecutarse ahí. En una ventana del Perfil predeterminado, elige **Administrar extensiones** en el menú de Extensiones (o escribe `phi://extensions`), abre los **Detalles** de la extensión y activa **Permitir en incógnito**. Las extensiones instaladas en otros Perfiles nunca aparecen en un Espacio de incógnito, y no se pueden instalar extensiones nuevas desde dentro de una sesión privada.
:::

::: details ¿Se incluyen los Espacios de incógnito en las copias de seguridad de Time Machine?
No. Las instantáneas los excluyen por completo, porque sus sesiones están pensadas para desaparecer con sus ventanas, así que restaurar una copia de seguridad nunca devuelve un Espacio de incógnito.
:::

## Marcadores y pestañas

::: details ¿Por qué los marcadores se sienten diferentes en Phi?
Phi trata los marcadores como parte de tu área de trabajo de navegación activa, no como un archivo oculto que abres dos veces al año. Las páginas guardadas permanecen visibles y accesibles en la barra lateral, en lugar de enterradas en un menú.
:::

::: details ¿Cómo funcionan los marcadores en el modo Cómodo?
El modo Cómodo se comporta de forma muy parecida a Chrome. Muestra la barra de marcadores con **Ver → Mostrar siempre la barra de marcadores**. También hay un menú **Marcadores** en la barra de menús, disponible en todos los modos de diseño.
:::

::: details ¿Cómo funcionan los marcadores en los modos Equilibrado y Rendimiento?
En estos modos no hay barra de marcadores tradicional. En su lugar, arrastra una pestaña a la barra lateral para convertirla en marcador. La barra lateral pasa a ser el lugar principal donde organizas tus páginas.
:::

::: details ¿Por qué las pestañas y los marcadores están en la misma barra lateral?
Son dos extremos de lo mismo: las páginas que te importan. Las pestañas son lo que estás usando ahora; los marcadores, lo que has guardado. Tenerlos juntos refleja cómo pasas constantemente de un estado al otro.
:::

::: details ¿Cuál es la diferencia entre pestañas fijadas y marcadores?
Las pestañas fijadas se sitúan en la parte superior de la barra lateral, para las páginas en las que vives, como tus herramientas favoritas o paneles de control. Los marcadores van debajo y guardan páginas que quieres conservar para más tarde sin mantenerlas activas.
:::

::: details ¿Qué ocurre cuando hago clic en un marcador?
Se abre en su sitio: la entrada del marcador en la barra lateral se convierte en su pestaña activa, en lugar de generar una pestaña desechable. Si el marcador ya está abierto, hacer clic en él activa esa pestaña en vez de crear una segunda copia. Cierra la página y el marcador seguirá en la barra lateral, listo para reabrirse.
:::

::: details ¿Los marcadores y las pestañas fijadas son por Espacio?
Los marcadores son siempre por Espacio, y cada Espacio mantiene su propio conjunto. Las pestañas fijadas pueden limitarse a un Espacio, compartirse entre los Espacios que usan el mismo Perfil o compartirse en toda la aplicación. Elige el alcance en **Configuración → Espacios**. El valor predeterminado es **Perfil**. Consulta [Marcadores y pestañas fijadas](/es/bookmarks/#choose-a-pinned-tab-scope).
:::

::: details ¿Cómo fijo o desfijo una pestaña?
Haz clic derecho en una pestaña y elige **Fijar**, o arrástrala a la cuadrícula de pestañas fijadas en la parte superior de la barra lateral. **No fijar** la devuelve a la lista de pestañas. Puedes reordenar las pestañas fijadas arrastrándolas y usar **Fijar vista dividida** para conservar una Vista dividida como un solo elemento fijado.
:::

::: details ¿Cómo devuelvo una pestaña fijada o un marcador a su página original?
Haz doble clic en la pestaña fijada, o haz clic en el favicon de un marcador que esté abierto como pestaña. Para conservar la página actual, mantén presionada la tecla **Comando (⌘)** mientras haces doble clic en la pestaña fijada o haces clic en el favicon del marcador. La página actual pasa a la lista de pestañas como una pestaña aparte, y la pestaña fijada o el marcador vuelve a su URL original.
:::

::: details ¿Puedo evitar que los enlaces de las pestañas fijadas y los marcadores se abran en un Peek?
Sí. Desactiva **Abrir automáticamente los enlaces de pestañas fijadas y marcadores en vista Peek** en **Configuración → Navegación**. Los enlaces a otros sitios se abren entonces como pestañas nuevas, y el clic con Mayúsculas sigue abriendo un Peek cuando quieras uno. Desactiva **Activar vista Peek** para apagar la función por completo. Consulta [Vista Peek](/es/peek/).
:::

::: details ¿Se parece a Arc o a Dia?
Sí. Phi usa la misma idea general de barra lateral viva, donde las páginas guardadas siguen visibles y las fijadas se sitúan arriba, aunque con su propio árbol de marcadores y su propio comportamiento. Consulta [Cambiarse a Phi](/es/switching-to-phi/) para la comparación de migración y [Marcadores y pestañas fijadas](/es/bookmarks/) para los detalles de la función.
:::

## Vista dividida y Grupos de pestañas

::: details ¿Cómo debería pensar en las pestañas, la Vista dividida y los Grupos de pestañas?
Las pestañas son tus páginas actuales. La Vista dividida muestra hasta cuatro páginas en una ventana. Los Grupos de pestañas reúnen páginas relacionadas por proyecto o por tema.
:::

::: details ¿Qué es la Vista dividida?
La Vista dividida muestra de dos a cuatro páginas, una al lado de otra o una encima de otra. Así puedes tener a la vista un borrador, tus fuentes y una página de consulta mientras escribes.
:::

::: details ¿Cómo creo una Vista dividida?
Selecciona de dos a cuatro pestañas, haz clic derecho en la selección y elige **Abrir en vista dividida**. Si quieres empezar con un enlace compatible, haz clic en él mientras mantienes presionada la tecla Opción (⌥) para abrirlo junto a la página actual. Consulta [Vista dividida](/es/layouts/#vista-dividida) para ver cómo agregar paneles o cambiar su tamaño.
:::

::: details ¿Qué son los Grupos de pestañas?
Los Grupos de pestañas te permiten reunir pestañas relacionadas en un grupo con nombre, práctico para un proyecto, un viaje, un tema de investigación o una sesión de compras.
:::

::: details ¿Cómo funcionan juntos la Vista dividida y los Grupos de pestañas?
Están diseñados para complementarse: puedes usar la Vista dividida dentro de un grupo y mover pestañas divididas dentro o fuera de un grupo, de modo que el trabajo relacionado se mantiene organizado en lugar de flotar como pestañas sueltas.
:::

::: details ¿Puede el asistente entender una Vista dividida o un Grupo de pestañas completo?
Sí. Cuando chateas desde una Vista dividida, puedes hacer preguntas sobre las páginas que contiene. También puedes adjuntar un Grupo de pestañas completo para consultar varias páginas relacionadas a la vez.
:::

::: details ¿Son los Grupos de pestañas lo mismo que los marcadores?
No. Los Grupos de pestañas organizan páginas con las que estás trabajando activamente; los marcadores guardan páginas para usarlas más adelante.
:::

## Sincronización

::: details ¿Phi se sincroniza entre Mac?
Sí. Inicia sesión con la misma cuenta de Phi en cada Mac y configúrala en **Configuración → Sincronización**. Se sincronizan los Espacios, los Perfiles, los marcadores, las pestañas fijadas, las Reglas de URL, los ajustes compatibles y el historial de navegación de cada Perfil, cifrados en tu Mac antes de subirse. Las contraseñas, las cookies, el autocompletar, las pestañas abiertas, los atajos de teclado, la Memoria y las conversaciones de Phi Chat, no; consulta [por qué le faltan a un segundo Mac](/es/sync/#missing-shortcuts-and-open-tabs). Si eliges **Usar los datos de tu cuenta** al agregar un Mac, Phi elimina primero los datos de Phi propios de ese Mac y los reemplaza por los de tu cuenta. Consulta [Sincronización](/es/sync/) en la Guía.
:::

::: details ¿Por qué un Mac sigue indicando que la sincronización no finalizó?
Normalmente porque retiene pestañas fijadas que no puede colocar: su fila **Pestañas fijadas** en **Detalles** muestra **retenidos** con un número, mientras que el otro Mac dice **Actualizado**. La causa habitual son dos Perfiles predeterminados que no se emparejaron entre sí durante la configuración. Se soluciona eliminando ese Mac de la sincronización y volviendo a configurarlo. Consulta [Un Mac indica que la sincronización no finalizó](/es/sync/#held-pinned-tabs).
:::

::: details ¿Qué pasa si pierdo mi código de recuperación?
Si todavía tienes un Mac configurado para la sincronización, puedes agregar Mac nuevos aprobándolos desde él. El código en sí se muestra una sola vez, nunca se nos envía y no se puede volver a enviar, reemplazar ni restablecer. Si el Mac que tienes es el único configurado para la sincronización, **Restablecer la sincronización** en ese Mac borra los datos de sincronización de tu cuenta para que puedas volver a configurar la sincronización con un código nuevo; tus datos de navegación locales se quedan. Si pierdes el código y todos los Mac configurados, nada puede desbloquear la copia cifrada de tu cuenta. Consulta [¿Olvidaste tu código de recuperación?](/es/sync/#forgot-your-recovery-code) en la Guía.
:::

::: details ¿Puedo eliminar un Mac que ya no tengo?
Todavía no. Cada Mac se elimina a sí mismo, desde **Configuración → Sincronización**, en **Eliminación**. Un Mac que has perdido sigue en la cuenta y sigue recibiendo cambios mientras tenga la sesión iniciada. Además, eliminar un Mac no cambia las claves de cifrado de la cuenta, así que lo que ese Mac ya había sincronizado se queda en él. El último Mac que todavía tienes también puede eliminarse a sí mismo: cuando es el único Mac configurado para la sincronización, la fila es **Restablecer la sincronización**, que además borra los datos de sincronización de la cuenta. Consulta [Restablecer la sincronización](/es/sync/#reset-sync).
:::

## Funciones de IA {#ai-features}

::: details ¿La IA está activada de forma predeterminada?
Sí. Phi viene con las funciones de IA activadas de forma predeterminada, porque son una parte central del producto. Puedes desactivarlas si prefieres un navegador convencional.
:::

::: details ¿Puedo desactivar todas las funciones de IA?
Sí, en **Configuración → Phi e IA**. Desactivar la IA cierra tus conversaciones de IA y desconecta cualquier Conector de datos externos. Tu Memoria permanece en tu dispositivo; para borrarla también, usa la opción de borrado de la página de Memoria, y esa eliminación es permanente.
:::

::: details ¿Cuáles son los componentes principales de IA?
Cuatro partes, cada una con su propia función: la **Memoria**, el **Asistente**, las capacidades **agénticas** y las **Habilidades del navegador**.
:::

::: details ¿Qué es la Memoria de Phi?
La Memoria de Phi es el sistema que construye contexto a partir de tu comportamiento de navegación a lo largo del tiempo, de forma automática y sin configuración manual.
:::

::: details ¿Tengo que guardar recuerdos manualmente?
No. La Memoria es automática. Phi observa el comportamiento de navegación relevante y construye el contexto por ti en segundo plano.
:::

::: details ¿Dónde se almacena la Memoria de Phi?
Localmente, en tu dispositivo. Guardar primero en local es un principio central del diseño.
:::

::: details ¿Puedo ver o administrar lo que Phi recuerda?
Sí. Puedes ver, administrar y eliminar tus datos de memoria directamente dentro de Phi.
:::

::: details ¿Envía Phi mi memoria a sus servidores?
No. Los datos de la Memoria se quedan en local. Los modelos de lenguaje pueden procesar tareas, pero tu memoria personal no se envía fuera para almacenarla ni para usarla en entrenamiento.
:::

::: details ¿Usa Phi mis datos para entrenar modelos de IA?
No. Phi no usa tus datos de memoria, tu contexto de navegación ni tus interacciones de IA para entrenar modelos.
:::

::: details ¿Qué es el asistente?
El compañero con el que interactúas directamente dentro del navegador. Le pones nombre durante la configuración inicial, genera un avatar propio a juego y desde entonces lo llamas por su nombre, de modo que tiene identidad propia en lugar de sentirse como un chatbot genérico.
:::

::: details ¿Cómo hablo con el asistente?
Haz clic en el botón **Chat**, que está en la parte inferior de la barra lateral en el modo Rendimiento y en la parte superior derecha del encabezado de la página en Equilibrado y Cómodo. O selecciona texto en una página, haz clic derecho y elige **Preguntar a [tu asistente] sobre…** para preguntarle con ese contexto. También puedes hablar con él en [Phi Chat](/es/phi-chat/), su propia ventana.
:::

::: details ¿Qué es Phi Chat?
Tu asistente en una ventana propia, con su propio icono en el Dock. Tiene las mismas conversaciones que la barra lateral, y es el único lugar que muestra las conversaciones de todos los Perfiles, con búsqueda, categorías y las conversaciones en las que informan tus tareas. Ábrelo desde el icono de Phi Sentinel en la barra de menús, con **Abrir en Phi Chat** en la barra lateral, o presionando Mayúsculas (⇧) tres veces una vez que lo actives en **Configuración → Phi e IA**. Consulta [Phi Chat](/es/phi-chat/).
:::

::: details ¿Por qué no veo una conversación en la barra lateral?
La barra lateral solo muestra las conversaciones del Perfil en el que estás, más las que no pertenecen a ningún Perfil. Las conversaciones de tus otros Perfiles están en [Phi Chat](/es/phi-chat/#conversations-from-every-profile), que las muestra todas.
:::

::: details ¿Adónde van los resultados de las tareas?
A la conversación en la que pediste la tarea, como respuesta del asistente. La conversación se marca como no leída, y la vista **Tareas** de Phi Chat las reúne. Consulta [Automatización y Phi Link](/es/automation/#tasks-report-back-to-their-conversation).
:::

::: details ¿Qué pasa cuando alcanzo el límite de uso?
Un aviso encima del cuadro de mensaje te lo indica y, cuando hay una hora fijada, te dice cuándo puedes continuar. Hasta entonces puedes seguir escribiendo, pero no enviar. Consulta [Límites de uso](/es/ai/#usage-limits).
:::

::: details ¿Qué puede hacer el asistente?
Puede responder preguntas, resumir contenido, explicar páginas y ayudarte con tareas, apoyándose en el contexto de la pestaña actual, tu Memoria de Phi y tus datos externos conectados.
:::

::: details ¿Qué significa "agéntico"?
Significa que la IA puede hacer más que responder preguntas. Puede actuar dentro del navegador y realizar tareas por ti, desde acciones puntuales hasta automatizaciones recurrentes.
:::

::: details ¿Qué son las acciones bajo demanda?
Tareas que el asistente realiza cuando se lo pides, como navegar por páginas o interactuar con sitios web en tu nombre.
:::

::: details ¿Qué son las tareas programadas?
Automatizaciones recurrentes que se ejecutan según la programación que definas, por ejemplo, vigilar el precio de un producto u observar si una página cambia.
:::

## IA privada

::: details ¿Qué es Phi Cloud? ¿Es un agente?
No. El agente es el asistente: es quien decide qué hacer. Phi Cloud es el servicio de IA integrado en Phi que proporciona, de forma predeterminada, el modelo con el que piensa el asistente. Usa tu inicio de sesión de Phi, no necesita clave de API y cuenta para tu límite de uso. Consulta [El asistente, Phi Cloud y los proveedores de IA](/es/private-ai/#assistant-phi-cloud-and-providers).
:::

::: details ¿Qué relación hay entre Phi Cloud y proveedores de IA como Ollama u OpenAI?
Son alternativas para el mismo trabajo. Cada tarea de IA, como Chat o Tareas web, obtiene su modelo de una sola fuente: Phi Cloud, un modelo local en tu Mac o un proveedor que conectas tú mismo. Phi Cloud es la opción integrada predeterminada, y las demás las configuras tú. Consulta [Cómo se comparan las fuentes](/es/private-ai/#comparing-sources).
:::

::: details ¿Usará Phi el proveedor de IA que he añadido?
Solo para las tareas que le asignes, y solo mientras la IA privada esté activada. Añadir un proveedor no cambia nada por sí solo, y todas las tareas que no hayas cambiado siguen en Phi Cloud. Consulta [Cuándo usa Phi tu proveedor](/es/private-ai/#when-phi-uses-your-provider).
:::

::: details ¿La IA privada lo mantiene todo en mi Mac?
Solo las tareas que usan un modelo en tu Mac o en tu propia red. Una tarea que asignas a un proveedor en la nube, como OpenAI, va a ese proveedor. De forma predeterminada, una tarea cuya fuente local deja de responder recurre a Phi Cloud de forma temporal; para evitarlo, elige **Pausar las funciones de IA afectadas (nunca enviar datos a la nube)**. Consulta [Cuando una fuente local no está disponible](/es/private-ai/#when-a-local-source-is-unavailable).
:::

::: details ¿Qué necesito para ejecutar modelos en mi Mac?
Un Mac con Apple Silicon, al menos 16 GB de memoria y 10 GB de espacio libre en disco. Chat y Tareas web necesitan un modelo más grande, lo que en la práctica significa 32 GB de memoria o más. Consulta [Requisitos](/es/private-ai/#requirements) y [Modelos recomendados](/es/private-ai/#recommended-models).
:::

## Phi Sentinel {#phi-sentinel}

::: details ¿Qué es Phi Sentinel?
Phi Sentinel gestiona los servicios en segundo plano de Phi en tu Mac: los servicios que ejecutan tus tareas, construyen tu Memoria, indexan tus datos conectados y dirigen las peticiones de IA. Su Runner los inicia, los vigila y los actualiza. Consulta [Phi Sentinel](/es/sentinel/).
:::

::: details ¿Por qué Phi Sentinel está separado del navegador?
Para que las tareas programadas y los demás servicios en segundo plano sigan ejecutándose incluso con la ventana del navegador cerrada, mientras el propio navegador se mantiene ligero.
:::

::: details ¿Dónde está la configuración de la IA privada?
En Phi Chat, en el botón de configuración (el engranaje), elige **IA privada**. Desde el navegador, ve a **Configuración → Phi e IA → Phi Sentinel → IA privada**. Consulta [IA privada](/es/private-ai/#turning-on-private-ai).
:::

## Phi Link

::: details ¿Qué es Phi Link?
Phi Link conecta Phi Browser con Telegram para que uses tu asistente desde el teléfono y recibas novedades de tus tareas cuando estás lejos de tu Mac.
:::

::: details ¿Cómo configuro Phi Link?
El bot oficial de Phi Link ya no está disponible. Crea tu propio bot con **@BotFather** en Telegram y luego pega, verifica y guarda su **Bot Token** en **Configuración → Phi e IA → Phi Link → Bot de Telegram personalizado**. Abre tu bot en Telegram y envía un mensaje de prueba. Consulta [la guía de configuración](/es/automation/#phi-link).
:::

::: details ¿Qué puede hacer Phi Link?
Chatear con tu asistente, recibir los resultados de las ejecuciones de tareas completadas y continuar flujos de trabajo lejos del navegador.
:::

::: details ¿Usa Phi Link la misma identidad del asistente?
Sí. Usas tu asistente Phi a través de tu propio bot de Telegram, cuyo nombre y avatar puedes personalizar.
:::

## Precios y disponibilidad

::: details ¿Es gratis Phi?
Sí, por ahora. Phi Browser es gratuito actualmente, y el uso de IA está incluido, con ciertos límites.
:::

::: details ¿Seguirá Phi siendo gratis para siempre?
Probablemente no exactamente en esta misma forma. En el futuro pueden introducirse precios para funciones avanzadas.
:::

## Privacidad y datos

::: details ¿Cuál es el modelo de privacidad de Phi?
Phi Browser está construido sobre una arquitectura que prioriza lo local: lo que Phi recuerda se queda en tu dispositivo y no se usa para entrenamiento.
:::

::: details ¿Qué es lo que Phi seguro que no recopila?
Phi nunca recopila tus datos de memoria, tus interacciones de IA ni tu contexto de navegación, y no los usa para entrenamiento.

Phi sí envía un pequeño recuento anónimo siempre activo (cuántas instalaciones establecen Phi como navegador predeterminado, usan Espacios, usan Perfiles y que se produjo un fallo) y, mientras el interruptor **Ayudar a mejorar las funciones y el rendimiento de Phi** está activado, estadísticas de uso detalladas e informes de fallos. Consulta [qué envía Phi](/es/privacy/#what-phi-does-send).
:::

::: details ¿Se guardan mis recuerdos localmente?
Sí. Tus datos de memoria viven en tu dispositivo, y puedes verlos, administrarlos y eliminarlos.
:::

::: details ¿Phi vende mi historial de navegación o entrena con él?
No. Phi no usa la memoria derivada de tu navegación ni tus interacciones de IA para entrenar modelos, y no vende los datos derivados de tu navegación.
:::

::: details ¿Recopila Phi estadísticas de uso?
Sí. Mientras el interruptor **Ayudar a mejorar las funciones y el rendimiento de Phi** está activado, Phi envía estadísticas de uso detalladas e informes de fallos a Phinomenon. En la mayoría de las regiones está activado salvo que desmarques la casilla durante la configuración; en Europa empieza desactivado. Las estadísticas hablan del propio navegador: qué funciones se usan y cómo rinde la aplicación. Nunca incluyen las páginas que visitas, tu Memoria ni tus conversaciones de IA. Mientras tienes la sesión iniciada, las estadísticas y los informes de fallos llevan tu identificador de cuenta. Un pequeño recuento anónimo continúa tanto si el interruptor está activado como si no. Consulta [Privacidad y tus datos](/es/privacy/#usage-statistics).
:::

::: details ¿Cómo desactivo las estadísticas de uso?
Abre `phi://settings` y desactiva **Ayudar a mejorar las funciones y el rendimiento de Phi** en la sección **Tú y Phi**; luego haz clic en el botón **Reiniciar** que aparece para que el cambio surta efecto. A partir de ahí dejan de enviarse las estadísticas de uso detalladas y los informes de fallos; solo continúa el pequeño recuento anónimo.
:::

## Copias de seguridad de Time Machine

::: details ¿Qué es el Time Machine de Phi?
Es una red de seguridad de **reversión de versiones**. Antes de ciertas actualizaciones importantes, Phi guarda automáticamente una instantánea de la versión actual y de tus datos, para que puedas volver a ella si una versión nueva no te funciona bien. Para el panorama completo, consulta [Copias de seguridad de Time Machine](/es/time-machine/) en la Guía.
:::

::: details ¿Es el Time Machine de Apple?
No. No hace copia de seguridad de tu Mac y no tiene relación con la función de macOS del mismo nombre. Solo devuelve Phi a una versión anterior.
:::

::: details ¿Hace copia de seguridad de mi navegación todo el tiempo?
No. No es una copia de seguridad continua ni programada. La instantánea se crea automáticamente y solo de vez en cuando, justo antes de una actualización que implica más riesgo de lo habitual, y solo una vez por cada actualización de ese tipo. Si quieres una copia de seguridad que controles tú, usa **Exportar datos de usuario** en su lugar.
:::

::: details ¿Qué incluye una instantánea?
Los datos de Phi que pertenecen a la versión anterior, es decir, marcadores, Espacios, pestañas fijadas, configuración, Memoria y estado de navegación, además de un registro de qué versión de la aplicación restaurar. La aplicación en sí se descarga durante la restauración, de modo que la reversión devuelve una configuración coherente.
:::

::: details ¿Dónde se guardan las instantáneas?
Localmente, en tu Mac. No se suben a la nube, no están vinculadas a tu cuenta y no se pueden trasladar a otro Mac.
:::

::: details ¿Cómo vuelvo a una versión anterior?
Abre el menú **Ayuda**, elige **Copias de seguridad de Time Machine** y selecciona una instantánea (aparecen por versión, compilación y fecha, como _Phi 1.6 (590) el 2026.6.11_). Confirma **Restaurar**; Phi descarga la versión anterior, sustituye la aplicación actual y los datos correspondientes, y se vuelve a abrir. Necesitas conexión a internet durante la restauración. Si no hay instantáneas, el menú muestra **No hay copias de seguridad disponibles**.
:::

::: details ¿En qué se diferencia de exportar mis datos?
Time Machine se encarga de las reversiones de actualización automáticamente. Para crear y conservar tu propia copia de seguridad, para mudarte a un Mac nuevo o guardar una copia personal, usa **Administrar datos de usuario** en el menú **Ayuda** (**Exportar datos de usuario…** e **Importar datos de usuario…**).
:::
