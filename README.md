# Coucou con Codex, GitHub y Spotify

Apariencia EVA-01 aplicada a isla, Hub, ajustes, módulos y Mochi: fondos oscuros, morado y verde vivo. Conserva los colores personalizados de los módulos. Al recoger la isla, el Mochi principal conserva el blanco/gris original.

Setup de **Coucou 0.7.0-sendoa.3** para Ubuntu/Debian amd64. Descarga el código oficial de Linux 0.7.0, verifica su SHA-256, aplica el parche de este repositorio y compila la versión personalizada en Docker. No necesita las imágenes ni los binarios de otro equipo.


## Así se ve

**Actividad de Codex** — vista de prueba con datos de demostración. Acciones a la izquierda y cambios de código a la derecha, con líneas añadidas y eliminadas.

![Detalle de actividad de Codex con una edición y su diff](docs/images/codex-actividad.png)

**Mochi recogido** — comparación con el motor real y datos de demostración. El cuerpo recupera el blanco/gris original incluso cuando una integración o actualización solicita otro color. Cerrado mide 18 px; en compacto, principal de 18 px y miniagentes de 11 px.

![Comparación del Mochi: tinte azul anterior y blanco original restaurado](docs/images/mochi-original.png)

**Música compacta** — vista de prueba de la interfaz con datos de demostración. Muestra carátula, título, artista y onda animada; al pulsar abre los controles.

![Vista de prueba de la música compacta con carátula y datos de la canción](docs/images/musica-compacta.png)

Capturas de la personalización EVA-01. Coucou y el personaje Mochi son de Louis Raillé; uso de capturas según [las condiciones del autor](LICENSE-ASSETS.md).

## Funciones

Incluye:

- En **Agentes**, los nodos y enlaces confirmados se animan mientras Codex registra actividad. El mapa se actualiza aproximadamente cada segundo mientras está abierto. Al abrir un agente, **Seguir en directo** muestra la última acción disponible. Puedes seleccionar una anterior y volver al directo.

- Detalle de actividad de Codex: lecturas, ediciones, comandos y estados; selección de archivos, diffs y salida acotada cuando Codex los comunica. Funciona para el agente principal y sus subagentes disponibles.
- Mochi principal blanco/gris original con la isla recogida, sin tinte de actividad ni traje; ojos e insignias conservan el estado. Mochis compactos más pequeños.
- Al parar la música y recoger la isla, el Mochi termina la transición del baile y recupera su postura de reposo.
- Al compactar o cerrar la isla mientras Mochi baila, se evita que quede un fotograma congelado encima del personaje.

- Utilidades compactas con accesos a Terminal, Carpeta personal y Obsidian; vuelta con Atrás o Escape.
- **Avisos** reúne las aprobaciones, preguntas, tareas terminadas y errores que Coucou observa en Codex. Los avisos y la vista de actividad permiten abrir el chat correspondiente en la app de escritorio. Los avisos recientes se conservan durante la ejecución de Coucou.
- El detalle de cuota muestra cuándo se reinicia cada ventana. En **Utilidades**, **Proyectos** permite volver al último chat local de cada proyecto y **Diagnóstico** muestra el backend de la isla, las pantallas y las herramientas disponibles.
- En **Utilidades → Capturas**, puedes seleccionar una región con Spectacle y volver a abrir las imágenes guardadas en `Imágenes/Coucou`. **Ocultar isla al compartir** se activa manualmente. Para recuperar la isla, usa **Volver a mostrar la isla** en el menú de Coucou de la bandeja de Plasma.
- Música limitada a Spotifast y Spotify, con prioridad para Spotifast. Al cerrar ambos, la tarjeta queda sin reproductor y no selecciona Chrome ni otros servicios MPRIS.

- Anillos de cuota disponible y barras restauradas en el detalle de Codex, con ventanas y reinicios reales; avisos compactos priorizados; historial de hasta 20 eventos por sesión y constelación de agentes reales con navegación.
- Reloj orbital compatible con música; controles MPRIS según capacidades reales y línea temporal solo cuando hay posición conocida. Borde vivo para actividad y solicitudes; movimiento reducido respetado.
- Conserva el hotfix .5 de tamaño y zoom entre pantallas de distinta escala.

- Base Linux 0.6.0: conserva el cierre configurable y las mejoras anteriores, incluidos GitLab/Gitea, WhatsApp experimental y la pantalla de novedades. Añade música compacta con carátula, título, artista y onda animada; al pausar vuelve al compacto tras un segundo. Con el reloj activado, la isla cerrada permanece visible. El reloj optativo muestra hora y fecha en dos líneas, con Mochi y miniagentes 2×2. Las solicitudes y alertas conservan la prioridad.
- Base Linux 0.7.0 con el foco por atajo en Wayland y el canvas de tamaño estable de WebKitGTK. La captura del teclado se conserva al volver de Utilidades y se libera al plegar. El reloj reserva ancho para la píldora Claude cuando se muestra junto a él.
- Avisos optativos de nuevas versiones del fork `XFunBox/coucou-setup`; el enlace abre su release para actualizar conservando las personalizaciones.

- Sala EVA-01 ampliada (880 × 480): el agente principal y sus subagentes reales de Codex, con rol, modelo, esfuerzo, última herramienta y relación padre/hijo. La isla abre su vista habitual; la oficina se abre desde la pestaña «Sala de agentes». Pulsar un nodo muestra su ficha; el excedente se abre con el botón +N. Al salir el cursor se recoge al notch en 0,6 s; mantiene las solicitudes pendientes. En compacto muestra cuántos subagentes siguen activos.

- Autocierre corregido tras avisos consecutivos, manteniendo los avisos al terminar. Panel a 10 segundos, sonido desactivado y pantalla del cursor.
- GitHub: repositorios propios, últimos commits y pipelines de Actions en ejecución; enlaces a cada elemento y textos en español.
- Codex como agente principal, plan y límites, diez hooks y solicitudes de aprobación desde la isla, con respuesta explícita del usuario. Las herramientas MCP muestran sus parámetros cuando hace falta.
- Enlace opcional con Coucou para Android desde Settings → Android phone: desactivado por defecto, sin servidor escuchando hasta activarlo. Emparejamiento QR con certificado fijado, controles separados para detalles, preguntas, chat, diffs, uso y servicios; «Pair again» desconecta los móviles anteriores. El APK se obtiene o compila por separado y no se instala con este setup.
- Spotify o Spotifast/EVA-01 mediante MPRIS: se prefiere Spotifast si ambos están abiertos, los controles siguen al propietario activo y se reconoce el lanzador `eva-01-audio`. Muñeco de escritorio desactivado.
- Inicio automático y acceso del menú apuntando al **binario personalizado**, con copias previas y restauración.

## Ver qué está haciendo Codex

1. Abre la isla y entra en **Sala de agentes**.
2. Pulsa la tarjeta del agente Codex que quieras consultar.
3. Selecciona una acción a la izquierda. A la derecha verás el archivo y su diff, o el comando y la salida que haya comunicado Codex. Si hay varios archivos, elige su pestaña.
4. Pulsa **‹ Agentes** para volver o **Abrir en Codex** para ir al chat completo.

El detalle se actualiza cada 2,5 segundos mientras está visible y conserva la selección manual al llegar acciones nuevas. Si falta un diff o falla la conexión, lo indica. Muestra las últimas 40 acciones, con límites de 256 KiB de actividad total, 16 KiB de salida y 64 KiB de diff por acción. Este panel es de consulta; las aprobaciones mantienen sus controles habituales.

## Clonar e instalar

Requiere una sesión gráfica de Ubuntu/Debian **x86_64/amd64**, Python 3, acceso a Internet y espacio para la compilación Docker. KDE Plasma con Wayland y layer-shell es el entorno comprobado. La primera compilación puede tardar varios minutos. No modifica la barra de tareas ni las pantallas.

```bash
git clone https://github.com/XFunBox/coucou-setup.git
cd coucou-setup
bash install.sh
```

El repositorio es público y se puede clonar por HTTPS sin iniciar sesión. Si tienes SSH configurado, también puedes usar `git@github.com:XFunBox/coucou-setup.git`.

El instalador solicita `sudo` para las dependencias de ejecución y compilación. Si falta Docker, instala `docker.io`; si tu usuario no puede acceder al daemon, solicita `sudo` para ejecutar Docker. Node y Rust se usan dentro del contenedor. Codex existente se reutiliza; la app de escritorio se detecta en `/usr/lib/chatgpt/resources/codex`. Si falta Codex, se descarga el CLI oficial 0.159.2 con SHA-256 fijado.

El perfil del setup para instalaciones nuevas fija autocierre a 10 segundos, chat OpenAI y pantalla del cursor. Tanto la instalación completa como `--configure-only` aplican ese perfil: las claves que contiene sustituyen sus valores actuales; las demás claves y los hooks ajenos se conservan. Si actualizas una instalación personalizada y quieres conservar todos sus ajustes, guarda la configuración y sustituye únicamente los binarios verificados; este setup no ofrece un modo de actualización solo de binarios.

La aplicación oficial, si existe, se conserva. La versión compilada se instala para tu usuario en `~/.local/share/coucou-local/bin/`. El setup no se ha probado mediante una instalación completa de apt en un equipo limpio.

```bash
# Ver el plan sin descargar, instalar ni modificar nada:
bash install.sh --dry-run

# Compilar y comprobar, sin tocar la configuración ni cerrar Coucou:
bash install.sh --build-only

# Aplicar la compilación y el perfil base que ya existan en .build/release:
bash install.sh --configure-only
```

`--configure-only` verifica versión, fuente, parche y hashes antes de cerrar Coucou o cambiar archivos. No acepta una compilación antigua ni usa `/usr/bin/coucou` como sustituto.

## Autenticación y aprobaciones

Las preferencias se preparan automáticamente; las cuentas se autentican en cada equipo:

1. Entra en Codex con tu cuenta ChatGPT (`codex login`, o abre su app).
2. Revisa y autoriza los hooks de Coucou desde `/hooks`. No se copia la confianza de otro equipo. Abre un chat nuevo para comprobar los eventos.
3. Selecciona **Pedir aprobación / Ask for approval** en Codex para recibir las solicitudes que requieran tu decisión. En Coucou puedes pulsar **Permitir** o rechazar. La tarjeta no aprueba automáticamente ni todas las herramientas requieren aprobación. La prueba realizada fue controlada: el clic humano devolvió `allow` y el comando mostrado no se ejecutó.
4. En Coucou → Settings → Integrations → GitHub, introduce un token granular con acceso a tus repositorios y permisos **de lectura**: Contents, Actions, Commit statuses, Pull requests y Metadata. Estos permisos no se conceden desde el instalador. El token se guarda en el llavero del equipo.
5. Abre Spotifast/EVA-01 Audio o Spotify para que la tarjeta detecte el reproductor. La tarjeta conserva el título de la canción y la etiqueta de anuncio; en reposo identifica el reproductor.

GitHub lista hasta 500 repositorios propios, hasta veinte commits recientes de los diez repositorios con actividad más reciente y Actions `in_progress` de los repositorios listados no archivados. Los errores de acceso se indican como datos parciales. Se renueva cada cinco minutos sin ejecuciones activas y cada minuto con ejecuciones, adaptándose a cuentas grandes; abrir la sección y refrescar también permite actualizar.

El monitor lee metadatos de los registros locales de Codex (`CODEX_HOME/sessions` o `~/.codex/sessions`), cada 2,5 s, sin iniciar otra sesión. Usa el chat identificado por el hook activo o el chat con registro modificado más recientemente; muestra su identificador abreviado. Solo incluye subagentes `thread_spawn`, excluye guardianes y su vista general no muestra mensajes ni argumentos de herramientas. El detalle abierto expresamente puede mostrar comandos, salida y diffs comunicados por Codex; omite argumentos y resultados genéricos, razonamiento y patrones reconocibles de credenciales. Ese filtrado no garantiza detectar todos los secretos: revisa el contenido antes de compartir una captura. El formato de estos registros puede cambiar: una lectura parcial o desconocida se indica, y la actividad antigua no confirma que un proceso siga vivo. La consola `coucou --agent-monitor-json [UUID]` permite consultar los mismos metadatos desde otras herramientas. Si no hay árbol disponible, conserva la vista de agentes de hooks. Las preguntas usan el canal existente de cada integración: no se añade un canal nuevo de respuestas para Codex.

En la pestaña de chat hay dos modos. **Chat Coucou** conserva su conversación independiente y requiere su propia clave de API. **Codex escritorio** permite seleccionar un chat local y abierto de la aplicación Codex, leer sus mensajes, enviar texto y detener el turno mostrado. Comparte el chat y la ejecución de la aplicación, usando su cuenta, modelo y permisos; no necesita una clave de API adicional. La isla permanece abierta mientras está el chat, y puedes cerrarla con Escape.

El enlace con Codex es **experimental**: usa su IPC privado local, comprobado con la aplicación 26.928.31416 / backend 0.159.2. Una actualización de Codex puede romper la compatibilidad. El selector usa títulos recientes del índice local; un chat debe tener un propietario disponible en la aplicación para conectar. El historial se consulta solo con la vista visible y se muestra acotado. No se copian conversaciones a GitHub ni se escriben las bases de datos o archivos de sesiones. Si un envío falla, se conserva el borrador: comprueba el chat completo antes de reenviarlo, porque el mensaje podría haberse aceptado.

Las decisiones pendientes se muestran con **Abrir en Codex** para responder en la aplicación. Este modo no añade aprobaciones automáticas, envío de archivos, ejecución remota ni modificación del modelo. Las aprobaciones de los hooks existentes conservan su canal habitual. No se incluyen credenciales, sesiones, historial ni confianza de hooks. La consulta de diagnóstico `coucou --codex-chat-json UUID` imprime mensajes del chat elegido: úsala solo en una terminal privada.

La base 0.5.0 incorpora el hub, dictado Flow y notas de voz. El setup no activa la escucha ni descarga modelos de voz automáticamente. Al arrancar, upstream migra el acceso de inicio de sesión para añadir `--autostart` y mantener oculto el hub al entrar.

## Copias y deshacer

Antes de escribir, el setup guarda ajustes, hooks, accesos y los binarios anteriores en:

```text
~/.local/share/coucou-setup/backups/FECHA/
```

`manifest.json` distingue archivos previos de los creados. Si la aplicación de archivos falla, se intenta restaurar esa copia. Para deshacer después, cierra Coucou desde su icono, elige la copia adecuada y revisa primero:

```bash
python3 restore.py ~/.local/share/coucou-setup/backups/FECHA --dry-run
python3 restore.py ~/.local/share/coucou-setup/backups/FECHA
```

La restauración recupera los archivos anteriores y elimina los que esa instalación creó. Ten en cuenta los cambios locales hechos después de la copia. Abre Coucou desde el acceso restaurado o al iniciar sesión.

## Fuente y compilación

`source-lock.json` fija el commit oficial, la suma del archivo fuente, la suma del parche y las versiones de las imágenes de Node/Rust. El Dockerfile instala las dependencias, ejecuta las regresiones y compila aplicación y relé. Las pruebas de integración MPRIS usan `dbus-run-session` dentro del contenedor, sin acceder al bus ni a los reproductores de tu sesión. Los paquetes npm y la aplicación Rust usan los lockfiles del código fuente.

```bash
# Solo preparar la fuente verificada y aplicar el parche:
bash build.sh --prepare-only

# Compilar directamente, con Docker y las herramientas ya disponibles:
bash build.sh

# Comprobar el instalador sin tocar tu configuración:
python3 -m unittest -v test_install.py
bash -n install.sh build.sh
```

Los resultados están en `.build/release/`, que Git ignora. No se suben binarios, archivos fuente descargados, credenciales ni imágenes Docker. El parche incluye el código de las mejoras, sus regresiones y las versiones de los lockfiles. `LICENSE` conserva la licencia MIT del código de Coucou y `LICENSE-ANDROID` la del enlace al móvil, de Rhytam Biswas; `LICENSE-ASSETS.md` recoge las condiciones del autor para nombre y recursos. El instalador descarga los recursos originales para la compilación personal.

Procedencia:

Resultados y límites de las pruebas: [VERIFICATION.md](VERIFICATION.md).

- [Código base oficial de Coucou](https://github.com/Louis-CFM/coucou/tree/dadb071c628a2db068616592d031f5fc3459b52f).
- [Codex CLI 0.159.2](https://github.com/openai/codex/releases/tag/rust-v0.159.2).
- [Hooks de Codex](https://learn.chatgpt.com/docs/hooks).
