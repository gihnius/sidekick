# Sidekick

[English](README.md) · [简体中文](README.zh-CN.md) · [Polski](README.pl.md) · Español

**Tu espacio personal de trabajo con IA para macOS y Linux.**

Sidekick reúne el chat con IA, los agentes, las notas, los archivos de tus proyectos y un terminal en un mismo lugar. La aplicación se ejecuta en tu equipo y se abre en el navegador.

**Uso gratuito** · Tú eliges los modelos · No necesitas una cuenta en la nube de Sidekick

[Descargar Sidekick](#descarga) · [Primeros pasos](#primeros-pasos) · [Funciones](#funciones) · [Sandbox y modos de aprobación](#sandbox-y-modos-de-aprobación) · [Preguntas frecuentes](#preguntas-frecuentes) · [Comentarios](#comentarios)

Para empezar, conecta un proveedor de modelos o un servidor de modelos local. Las conversaciones y las notas se guardan en tu equipo de forma predeterminada. Los proveedores externos pueden cobrar por el uso de sus servicios.

## Ejemplos de uso

**Comparar propuestas antes de decidir**

> Compara estas tres propuestas. ¿Qué supuestos tienen en común? ¿Qué cifras no coinciden? Indica la fuente de cada cifra y enumera las preguntas que quedan por hacer.

**Escribir a partir de tus notas**

> Convierte mis notas de campo en un artículo breve. Conserva mi primer párrafo, usa los ejemplos de las notas y señala las afirmaciones que necesiten una fuente.

**Entender un proyecto de software**

> Muéstrame qué ocurre cuando alguien pulsa Guardar. Indica qué archivos intervienen, dónde acaban los datos y qué pruebas cubren el proceso. No modifiques nada.

**Seguir el avance de un proyecto**

> Cada viernes a las 16:00, revisa los cambios de la semana en el proyecto. Resume qué está listo, qué se ha bloqueado y qué decisiones tengo que tomar. Avísame cuando el informe esté listo.

Para el último ejemplo, pide en **Home** que se programe la tarea y confirma en **Triggers** cuándo se ejecutará la próxima vez. Sidekick debe estar en funcionamiento a la hora prevista.

## Funciones

### Empieza en Home y concéntrate en una tarea en Work

Usa **Home** para hacer consultas, ordenar ideas y asignar tareas. Escribe `@` para elegir a un especialista e indícale el objetivo y el espacio de trabajo. La tarea se ejecuta en una sesión de Work independiente. La respuesta final vuelve a Home y puedes abrir la sesión para ver los detalles.

También puedes iniciar una sesión de **Work** directamente con el rol que elijas. Vincula una carpeta local si la tarea lo requiere. En una sesión vinculada, `@` permite seleccionar archivos del proyecto. Puedes revisar cambios, abrir un terminal y seguir la actividad de las herramientas sin salir de la conversación.

### Elige un modelo para cada rol

Conecta servicios como OpenAI, Anthropic, Google Gemini u OpenRouter, usa un modelo local a través de Ollama o configura un servicio con una API compatible.

Cada agente puede tener su propio modelo, instrucciones, habilidades y herramientas. Por ejemplo, un redactor puede preparar un borrador con tus notas y un revisor contrastar las afirmaciones con las fuentes. Si habilitas la delegación, el agente principal de Work puede pedir a otro rol una revisión independiente. En **Usage** puedes comparar el consumo de tokens y el coste estimado por modelo o sesión.

### Conserva el contexto y reutiliza lo que te funciona

Busca conversaciones anteriores, adjunta archivos y organiza tus notas en Markdown con colecciones y etiquetas. Cita la nota que necesites en una conversación nueva sin pegar toda la discusión. Los agentes no pueden consultar colecciones privadas a través de la herramienta de notas.

| Si quieres… | Usa |
| --- | --- |
| Reutilizar una instrucción y editarla antes de enviarla | **Commands**: escribe `/` para elegir un comando |
| Enseñar al agente un procedimiento, como tu lista de comprobación para revisiones | **Skills**: selecciona una habilidad con `$` o actívala para un rol |
| Reaccionar a un evento de un agente o una herramienta | **Hooks**: por ejemplo, recibir un aviso si falla una tarea |
| Dar acceso a un servicio externo a un rol | **MCP**: conecta el servicio y elige qué herramientas puede usar el rol |

### Programa tareas y consulta los resultados

Con **Triggers** puedes ejecutar una tarea una sola vez, repetirla según un horario o iniciarla al recibir una solicitud autenticada de otro servicio. Elige un agente, describe la tarea e indica cuándo quieres recibir un aviso. Abre la sesión correspondiente para leer el informe completo.

Puedes consultar las notificaciones en Sidekick o recibirlas por Telegram, correo electrónico, Discord, Slack o un webhook.

### Dictado, búsqueda en la web y contenido multimedia

Tras descargar un paquete de idioma, puedes dictar tus mensajes con reconocimiento de voz local. Con las herramientas y los modelos adecuados también puedes buscar en la web y generar imágenes o vídeos.

## Sandbox y modos de aprobación

**El sandbox limita los recursos a los que puede acceder una herramienta. El modo de aprobación determina cuándo debe pedirte permiso el agente.** Aprobar un comando no le da acceso a una carpeta fuera del sandbox. Del mismo modo, pedir al agente que no modifique archivos no le quita los permisos de escritura.

### Listas de rutas permitidas

En **Agents → Tools**, elige las herramientas que puede usar cada rol. Por defecto, los comandos del sandbox pueden escribir en el espacio de trabajo y en los directorios temporales del sistema. No tienen permiso para leer todo tu directorio personal.

Si necesitas acceder a otros archivos con frecuencia, añade sus rutas absolutas dentro de tu directorio personal en **Settings → Sandbox → Filesystem access**:

- **Additional readable paths** concede acceso de lectura, por ejemplo, a un documento de referencia.
- **Additional writable paths** concede acceso de lectura y escritura, por ejemplo, a una carpeta para informes. No puedes añadir aquí tu directorio personal completo.

Los permisos de una carpeta se extienden a su contenido. **La escritura tiene prioridad**: añadir un archivo a la lista de solo lectura no impide modificarlo si la carpeta superior ya permite escribir. Esta página también muestra las rutas de `sandbox_readable_paths` y `sandbox_writable_paths` en `config.yaml`. Para cambiarlas, edita el archivo y reinicia Sidekick.

Para una tarea puntual, el agente puede solicitar acceso temporal mediante `request_permissions`. Si solo necesita comparar un archivo del proyecto con un documento de Descargas, autoriza la lectura de ese documento en lugar de añadir toda la carpeta a la lista.

### Red, comandos y variables de entorno

- **Settings → Sandbox → Network access** permite autorizar el acceso a la red de los comandos de shell del sandbox o exigir que se solicite permiso. Los scripts de JavaScript y TypeScript se ejecutan con `code_exec`, que tiene su propio ajuste de red, desactivado por defecto incluso en Full Access.
- **Settings → Tools Settings → shell** tiene reglas independientes para los comandos. Añadir `pwd` a **Always allow commands** evita la confirmación habitual en Restricted. No anula los bloqueos de comandos ni amplía el acceso a los archivos o a la red.
- **Inherited environment variables** limita las variables del sistema que pueden heredar la shell del sandbox y `code_exec`. **Una lista vacía significa que no se aplica este filtro**, no que el entorno esté vacío. Activar **Use login shell** también desactiva este filtro para ambas herramientas.

### Cuándo se solicita tu aprobación

**Home** siempre usa **Trusted**. En **Work**, selecciona el modo junto al cuadro de mensaje. Las nuevas sesiones de Work usan **Supervised** por defecto. Puedes cambiarlo en **Settings → General → New Session Approval Mode**.

| Modo | Operaciones con archivos | Comandos de shell del agente | Scripts de `code_exec` |
| --- | --- | --- | --- |
| **Restricted** | Las lecturas y ediciones habituales requieren aprobación incluso dentro del espacio de trabajo. | Se ejecutan en el sandbox. Normalmente piden permiso, salvo que se aplique una regla **Always allow**. | Siempre piden permiso. |
| **Supervised** | Lectura y escritura automáticas en el espacio de trabajo. Escribir en las carpetas de Skills vinculadas aún requiere aprobación. | Los comandos habituales se ejecutan automáticamente en el sandbox. | Piden permiso por defecto. Puedes cambiarlo en **Settings → Tools Settings**. |
| **Trusted** | Lectura y escritura automáticas dentro de los permisos concedidos. Las rutas adicionales requieren aprobación. | Los comandos habituales se ejecutan automáticamente en el sandbox. | Se ejecutan automáticamente en el sandbox. |
| **Full Access** | Las herramientas pueden acceder a rutas externas al espacio de trabajo, con los límites de cada herramienta y del sistema. | En sesiones interactivas se ejecutan **fuera del sandbox de la shell**, con acceso a la red. | Siguen en el sandbox, sin la confirmación habitual. |

**Trusted mantiene activo el sandbox.** Si el entorno lo permite, puedes autorizar una sola ejecución de un comando fuera del sandbox. Esta excepción no cambia el modo de la sesión ni se aplica a `code_exec`. Las reglas **Always confirm** de la shell y las aprobaciones explícitas de MCP se mantienen en todos los modos.

Estos ajustes se aplican a las herramientas del agente, no a los comandos que escribes en el terminal. Los comandos de shell de un Hook Agent siguen en el sandbox. No des por hecho que los servidores MCP externos o los Hooks que ejecutan comandos directamente heredan el sandbox del agente.

## Descarga

Descarga la última versión desde la tabla. Para ver versiones anteriores, consulta [Releases](https://github.com/gihnius/sidekick/releases). Si no sabes qué archivo elegir, ejecuta `uname -m` en el terminal. Los archivos **Source code** que genera GitHub no contienen la aplicación.

| Sistema | Procesador | Archivo |
| --- | --- | --- |
| macOS | Chip de Apple (`arm64`) | [`sidekick-darwin-arm64.dmg`](https://github.com/gihnius/sidekick/releases/latest/download/sidekick-darwin-arm64.dmg) |
| macOS | Intel (`x86_64`) | [`sidekick-darwin-x64.dmg`](https://github.com/gihnius/sidekick/releases/latest/download/sidekick-darwin-x64.dmg) |
| Linux | Intel/AMD (`x86_64`) | [`sidekick-linux-x64`](https://github.com/gihnius/sidekick/releases/latest/download/sidekick-linux-x64) |
| Linux | ARM64 (`aarch64`) | [`sidekick-linux-arm64`](https://github.com/gihnius/sidekick/releases/latest/download/sidekick-linux-arm64) |

Para verificar la descarga, ejecuta `shasum -a 256 ARCHIVO` en macOS o `sha256sum ARCHIVO` en Linux. Sustituye `ARCHIVO` por el nombre del archivo y compara el resultado con la entrada correspondiente de [`checksums.txt`](https://github.com/gihnius/sidekick/releases/latest/download/checksums.txt) de la misma versión.

## Instalación

**macOS** — Abre el DMG, copia `Sidekick.app` a `~/Applications` (crea la carpeta si hace falta), expulsa la imagen y abre la copia. Sidekick no tiene firma de Apple Developer ID ni está notarizada por Apple. Si macOS la bloquea, verifica primero la descarga. Si confías en la aplicación, sigue las [instrucciones de Apple](https://support.apple.com/es-es/102445) para abrirla desde **Ajustes del Sistema → Privacidad y seguridad**. Es posible que tengas que volver a autorizarla tras una actualización.

Si usabas un ejecutable independiente en Mac, cierra el programa e instala la aplicación desde el DMG una vez. Después podrás actualizarla desde la propia aplicación.

**Escritorio Linux (Debian, Ubuntu)** — Descarga [`install-desktop.sh`](https://github.com/gihnius/sidekick/releases/latest/download/install-desktop.sh) y el ejecutable de Linux correspondiente de la misma versión. Guárdalos en la misma carpeta sin cambiarles el nombre. Desde esa carpeta, ejecuta:

```sh
sh install-desktop.sh
```

El script instala o reemplaza `~/.local/bin/sidekick` y añade el icono de Sidekick al menú de aplicaciones. No uses `sudo`. Para ejecutar la aplicación sin instalarla, escribe `chmod +x sidekick-linux-x64` y luego `./sidekick-linux-x64` (en ARM, sustituye `x64` por `arm64`).

## Primeros pasos

1. Abre Sidekick. Si no se abre una pestaña, visita [localhost:1897](http://localhost:1897) o elige **Open in browser** en el menú de la bandeja del sistema. Crea la cuenta local de administrador y confirma el puerto.
2. En **Settings → LLM Providers**, activa un proveedor e inicia sesión, introduce tu clave de API o configura un servidor local. Busca un modelo de chat y márcalo como favorito.
3. En **Agents**, crea o elige un rol. Asígnale el modelo en **About** y revisa las herramientas en **Tools**. Marcar un modelo como favorito no lo asigna a un agente.
4. Inicia una sesión de **Work** con ese rol. Para conversar no necesitas una carpeta. Para probar las herramientas de archivos, añade una carpeta de prueba en **Workspaces**, selecciónala en la sesión y elige el modo **Restricted** para que más acciones requieran tu aprobación.

Prueba a preguntar: «¿Qué archivos hay aquí? Resume cada uno en una frase sin modificar nada».

## Privacidad y copias de seguridad

Sidekick guarda las conversaciones, las notas y los ajustes en tu equipo, de forma predeterminada en `~/.local/share/sidekick/`. Los modelos y las herramientas externas pueden recibir mensajes, contenido de archivos y otros datos necesarios para la tarea. Antes de trabajar con material sensible, revisa qué servicios has conectado.

Antes de actualizar, espera a que terminen los agentes y exporta tus datos en **Settings → System → Data Management**. El archivo **no está cifrado**. Guárdalo en un lugar seguro y haz una copia aparte de los archivos de tus proyectos y de la carpeta de trabajo predeterminada.

## Actualizaciones

Mientras está en ejecución, Sidekick busca actualizaciones cada 48 horas y muestra una sola notificación en la aplicación por cada versión nueva. Para comprobarlo antes, elige **Check Update** en la bandeja del sistema o **Settings → About → Check for Updates**.

En **Settings → About**, elige **Update Now** para iniciar la descarga. Sidekick verifica la descarga, reemplaza la aplicación si tienes permiso de escritura y se reinicia automáticamente cuando está inactivo. Si la descarga falla, elige **Retry Update**. Tras el reinicio, guarda tu trabajo y elige **Refresh now** para cargar la nueva interfaz.

Si hay una sesión o un terminal en uso, o un Hook en ejecución en segundo plano, Sidekick instala la actualización sin reiniciarse. Espera a que termine el trabajo, elige **Quit** en el menú de la bandeja del sistema y vuelve a abrir Sidekick. Cerrar la pestaña del navegador no detiene la aplicación.

El aviso de reinicio sigue visible al cambiar de página. Puedes ocultarlo con **Later**. Sidekick sigue buscando versiones nuevas, pero debes reiniciarlo antes de instalar otra actualización.

**Linux sin icono en la bandeja:** Si abriste Sidekick desde el menú de aplicaciones, abre el Monitor del sistema, selecciona el proceso `sidekick` de tu usuario y elige **Finalizar proceso** (`SIGTERM`), no **Matar proceso**. Espera a que el proceso termine y vuelve a abrir Sidekick desde el menú de aplicaciones. Si lo iniciaste en un terminal, pulsa `Ctrl+C` en ese terminal y vuelve a ejecutar el mismo comando.

## Preguntas frecuentes

**¿Sidekick es gratis?**

Sí. Actualmente puedes descargar y usar Sidekick gratis, sin suscripción. La aplicación no incluye créditos de API y los proveedores externos pueden cobrar por el uso de sus servicios.

**Si no tengo que registrarme en la nube, ¿para qué necesito una cuenta?**

La cuenta que creas durante la configuración protege tu instalación local. Es independiente de las cuentas que uses para acceder a los proveedores de modelos.

**¿Necesito una clave de API? ¿Puedo trabajar sin conexión?**

Depende del modelo. Algunos proveedores permiten iniciar sesión en lugar de introducir una clave de API. Con un servidor local como Ollama y un modelo ya descargado, puedes conversar sin usar una API en la nube. Las búsquedas web y los servicios remotos siguen necesitando conexión. Sidekick también busca actualizaciones en GitHub y puede descargar Bun para ejecutar scripts.

**¿Sidekick es de código abierto?**

No. Distribuimos la aplicación compilada. Este repositorio contiene las guías públicas, las descargas y el registro de incidencias.

## Comentarios

Al [informar de un problema](https://github.com/gihnius/sidekick/issues), incluye la versión de Sidekick, el sistema operativo, el procesador y los pasos para reproducirlo. No publiques claves, conversaciones ni archivos privados.

Las licencias de terceros se incluyen en [`THIRD-PARTY-NOTICES.txt`](https://github.com/gihnius/sidekick/releases/latest/download/THIRD-PARTY-NOTICES.txt) en cada versión.
