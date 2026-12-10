---
description: "Aprende cuándo usar una ventana de Kiosk, cómo cambiar de Perfil, mover una página a un Espacio, elegir qué enlaces se abren en Kiosk y restaurar una página archivada automáticamente."
---

# Kiosk

Un Kiosk es una ventana ligera para una sola página. Te permite abrir un enlace lejos de tus pestañas y de la barra lateral, revisarlo con calma y decidir si debe estar en uno de tus Espacios.

Usa un Kiosk para los enlaces que pueden ser útiles pero todavía no se han ganado un lugar permanente. Un artículo desde Mail, un documento desde Mensajes o un enlace que quieres revisar sin interrumpir tu trabajo actual pueden quedarse en su propia ventana. Cierra el Kiosk cuando termines, o mueve la página a un Espacio si quieres conservarla.

Un Kiosk es temporal y no vuelve cuando Phi se reinicia.

## Abrir una página en Kiosk

Hay tres formas habituales de abrir uno:

| Dónde está el enlace                        | Qué hacer                                                                     |
| ------------------------------------------- | ----------------------------------------------------------------------------- |
| En una página de Phi                        | Haz clic derecho en el enlace y elige **Abrir en Kiosk**.                     |
| En una página de Phi, con el atajo activado | Mantén presionadas Comando y Opción y haz clic en el enlace.                  |
| En otra aplicación                          | Activa **Abrir enlaces externos en Kiosk** en **Configuración → Navegación**. |

Un Kiosk abierto desde una página de Phi usa el Perfil de esa página. Un enlace abierto desde otra aplicación usa el último Perfil que usaste.

## Abrir Kiosk desde cualquier aplicación {#open-kiosk-from-any-app}

Presiona **⌘⌥N** para abrir una nueva ventana de Kiosk. Para usar este atajo mientras otra aplicación está activa, abre **Configuración → Navegación → Kiosk** y activa **Abrir Kiosk al presionar ⌘⌥N en cualquier aplicación**.

Para cambiar la combinación de teclas, abre **Configuración → Atajos**, busca **Nueva ventana de Kiosk** en **Archivo** y configura el atajo que prefieras. El interruptor de Navegación muestra el atajo que elijas.

## Abrir enlaces que coinciden con Reglas de URL

Usa una Regla de URL cuando los enlaces a un sitio deban abrirse siempre en Kiosk.

1. Abre **Configuración → Navegación**.
2. En **Reglas de URL**, haz clic en **Administrar reglas de URL…**.
3. Añade una regla para el dominio o la URL que quieras hacer coincidir.
4. Elige **Kiosk** como destino.

Los enlaces que coinciden con la regla se abren ahora en una ventana de Kiosk. Funciona bien para los sitios que quieres mantener fuera de tus Espacios, a menos que decidas mover la página más adelante.

## Cambiar de Perfil

El Perfil actual aparece en el lado izquierdo de la barra de direcciones.

1. Haz clic en el nombre del Perfil.
2. Elige otro Perfil en el menú.

Phi vuelve a abrir la página actual con el Perfil que elegiste. La cuenta que ves en el sitio puede cambiar, porque cada Perfil tiene sus propias cookies y sesiones iniciadas. Lo que no hayas enviado en la página, como el texto de un formulario, puede perderse cuando la página se recarga.

## Abrir la página en un Espacio

El control **Abrir en [Espacio]** está en el lado derecho de la barra de herramientas del Kiosk.

- Haz clic en la parte principal del control, o presiona **⌘O**, para mover la página al Espacio que aparece en la barra de herramientas.
- Haz clic en la flecha, o presiona **⌘⇧O**, para abrir el menú y elegir otro Espacio.

Estos son los atajos predeterminados. Para cambiarlos, abre **Configuración → Atajos → Kiosk y Peek** y busca **Abrir Kiosk o Peek en el Espacio actual** y **Mostrar el menú “Abrir en” de Kiosk**.

La página se convierte en una pestaña normal en el Espacio seleccionado. Moverla a otro Espacio puede recargar la página, así que envía o guarda tu trabajo antes.

## Elegir cuándo se abre Kiosk

Abre **Configuración → Navegación** y busca la sección **Kiosk**.

- **Abrir enlaces externos en Kiosk** envía los enlaces de aplicaciones como Mail y Mensajes a sus propias ventanas de Kiosk. Desactívalo para abrir esos enlaces en una ventana normal de Phi.
- **Abrir Kiosk al hacer clic en enlaces con ⌘⌥ presionadas** te permite mantener presionadas Comando y Opción mientras haces clic en un enlace en Phi. Desactívalo si no quieres que ese gesto abra un Kiosk.

Estos interruptores no quitan el elemento **Abrir en Kiosk** del menú del clic derecho de un enlace.

## Archivar automáticamente las ventanas de Kiosk inactivas {#automatically-archive-inactive-kiosk-windows}

Abre **Configuración → Navegación → Kiosk** y, en **Archivar ventanas de Kiosk inactivas después de**, elige **1 hora**, **6 horas** o **12 horas**. El valor predeterminado es **Desactivado**. Este ajuste se aplica a todos los Perfiles y es independiente del [archivado de pestañas](/es/tab-management/#automatically-archive-inactive-tabs).

El tiempo de inactividad empieza a contar cuando cambias a otra ventana. Si la ventana de Kiosk reproduce audio, usa el micrófono o la cámara, o comparte la pantalla, permanece abierta mientras dure esa actividad. Cuando transcurre el tiempo de inactividad elegido, Phi cierra la ventana y guarda la página en el Historial de ese Perfil.

Para recuperar la página, abre el Historial en el mismo Perfil, selecciona **Archivadas** y elige **Kiosk** en el menú de filtros. Haz clic derecho en la entrada y elige **Restaurar**. La página vuelve a abrirse como una pestaña normal en un Espacio.

## Próximos pasos

- [Espacios y Perfiles](/es/spaces/), cómo encajan las áreas de trabajo y los datos de navegación.
- [Vista Peek](/es/peek/), cómo ver una vista previa de un enlace sin salir de la página que estás leyendo.
- [Espacios de incógnito](/es/incognito/), cómo navegar sin conservar historial, cookies ni datos de sitios.
