# Cambios

## 0.8.4-sendoa.1 — 2026-12-23

- Actualiza la base a Coucou Linux 0.8.4 con las mejoras oficiales de Memoria y su gráfico.
- Conserva EVA-01, la actividad y el chat de Codex, Guardian, las cuotas, las utilidades de Plasma y la selección Spotifast/Spotify.
- En Linux, el historial automático de Memoria → Copias se activa desde su interruptor y guarda la elección. La acción manual para guardar una copia sigue disponible.

## 0.7.0-sendoa.3 — 2026-12-09

- Constelación de Codex en directo. Los nodos mantienen sus posiciones y los enlaces confirmados se animan mientras el agente trabaja. Se respeta el movimiento reducido.
- El detalle sigue la última acción comunicada por Codex. Seleccionar una acción anterior pausa ese seguimiento y el botón «Seguir en directo» lo reanuda.

## 0.7.0-sendoa.2 — 2026-12-09

- Bandeja de avisos de Codex, enlace al chat exacto y tarjeta con el reinicio de cada ventana de cuota.
- Proyectos recientes de Codex, capturas de región con Spectacle y diagnóstico de la isla desde Utilidades.
- Modo manual para ocultar la isla mientras compartes pantalla. El menú de la bandeja de Plasma permite recuperarla.

## 0.7.0-sendoa.1 — 2026-12-09

- Actualiza la base a Coucou Linux 0.7.0 y conserva las personalizaciones.
- Mantiene Mochi centrado con el canvas estable al plegar y con escala fraccionaria.
- Conserva la captura del teclado obtenida por atajo al salir de Utilidades hasta plegar la isla.
- Reserva ancho para el reloj y la píldora Claude cuando se muestran juntos.

## 0.6.0-sendoa.1 — 2026-11-25

- Actualiza la base a Coucou Linux 0.6.0 conservando las personalizaciones existentes.

## 0.5.9-sendoa.4 — corrección del 18/11/2026

- Corrige el fotograma congelado que podía quedar encima de Mochi al compactar o cerrar la isla durante el baile.

## 0.5.9-sendoa.4 — 2026-11-13

- Añade el detalle de actividad del agente Codex seleccionado: lecturas, ediciones, comandos, estados, selección de archivos y diffs con numeración cuando está disponible.
- Consulta acotada al chat elegido, solo con la vista visible; conserva la selección y descarta respuestas tardías. No ejecuta comandos desde el panel.
- Reduce el Mochi principal compacto a 18 px y los miniagentes a 11 px.
- Restaura el blanco/gris original del Mochi principal recogido, sin tintes de integración/actualización, actividad ni traje. Mantiene ojos e insignias de estado y el tamaño cerrado original de 18 px.
- Corrige la postura del Mochi al parar música y plegar: termina la transición del baile antes de detener el dibujo.
- Documenta la navegación y añade capturas de demostración sin conversaciones personales.

## 0.5.9-sendoa.3 — 2026-11-05

- Añade Utilidades compactas: Terminal, Carpeta personal y Obsidian, con Atrás/Escape y errores visibles. Los lanzamientos usan identificadores cerrados y no ejecutan una shell.
- Limita música a Spotifast y Spotify. Prioriza Spotifast y deja la tarjeta sin reproductor al cerrar ambos; excluye Chrome y otros servicios MPRIS.
- Incluye la entrega local .2 de utilidades y conserva las personalizaciones de .1.

## 0.5.9-sendoa.1 — 2026-11-04

- Actualiza a Linux 0.5.9 conservando EVA-01, chat Codex compartido, cuotas por grupo, música MPRIS/Spotifast, historial y constelación de agentes.
- Adapta el cierre configurable y mantiene el reloj compacto y la corrección de tamaño lógico en KDE.
- Integra el recuento completo de estrellas GitHub y conserva el dashboard acotado con caché y cancelación.
- Conserva la cola de solicitudes con caducidad; las respuestas de otra sesión no retiran preguntas activas.

## 0.5.3-sendoa.7 — 2026-11-04

- Recupera las barras de disponibilidad en el detalle de Codex al pulsar los anillos de cuota. Mantiene todos los grupos, ventanas y fechas de reinicio reales.
- No representa como disponible una cuota caducada o desconocida. Conserva las mejoras .6 y el hotfix de escalado.

## 0.5.3-sendoa.6 — 2026-11-04

- Entrega conjunta: borde vivo, cuotas disponibles, música según capacidades, reloj orbital, avisos compactos, historial de sesión y constelación de agentes reales.
- Conserva la corrección .5 de escalado entre monitores y las preferencias existentes durante la actualización local de binarios.
- No incorpora cambios de Mochi ni temporizador de enfoque.

## 0.5.3-sendoa.5 — 2026-11-04

- Hotfix de escala y posición de la isla y la sala en Wayland al cambiar entre monitores con distinta escala. Conserva el tamaño lógico y consulta la escala actual de GTK.
- Basado en la revisión pública .3. Las mejoras visuales en preparación se reservan para la siguiente entrega (.6).


## 0.5.3-sendoa.3 — 2026-10-29

- Corrige el mini reloj: los estados de agentes terminados, avisos y texto de subagentes ya no sustituyen la hora en la isla cerrada. Los miniagentes mantienen sus indicadores.

## 0.5.3-sendoa.2 — 2026-10-29

- Música en compacto con carátula cacheada, título, artista y onda animada. Ancho adaptable y apertura de controles mediante la animación existente.
- Pausar o detener restaura la vista compacta tras un segundo. La música evita la ocultación automática mientras se muestra.
- Con el reloj activado, la isla cerrada permanece visible sin ocultarse tras 60 segundos. Las tarjetas abiertas conservan su autocierre.
- Reloj opcional en dos líneas con Mochi y miniagentes 2×2. Permisos y avisos importantes conservan la prioridad.
- MPRIS genérico como alternativa cuando no están Spotifast ni Spotify; conserva los controles dirigidos a su propietario D-Bus. Las portadas mantienen la lista de orígenes permitidos.

## 0.5.3-sendoa.1 — 2026-10-28

- Actualiza la base oficial a Linux 0.5.3, conservando EVA-01, Codex IPC, monitor y sala de agentes, filtro Guardian, permisos, GitHub y Spotifast/MPRIS.
- Combina el panel GitHub de repositorios, commits y pipelines con las nuevas tarjetas GitLab/Gitea de upstream; cada proveedor conserva su navegación.
- Conserva las novedades de upstream, incluido WhatsApp experimental. La pantalla de novedades reconoce la versión Sendoa y enlaza su release del fork.
- Fuente y parche fijados mediante SHA-256. Compilación release y suites Node/Rust/MPRIS verificadas.

## 0.5.1-sendoa.5 — 2026-10-23

- Corrige los botones de permisos de la isla: el chat oculto retira su vista interna activa para dejar pasar los clics a la tarjeta de aprobación. Conserva el estado del chat al volver a abrirlo.

## 0.5.1-sendoa.4 — 2026-10-23

- Excluye del selector de chat las revisiones internas «Guardian review» que Codex también guarda en su índice. Conserva los chats normales, sin borrar ni modificar sesiones. Regresión del selector añadida.

## 0.5.1-sendoa.3 — 2026-10-23

- Chat compartido con Codex escritorio: selección explícita, historial reciente, envío de texto y parada del turno mostrado.
- Conserva el chat propio de Coucou y sus proveedores; las decisiones pendientes del chat compartido se responden en Codex.
- IPC local experimental con validación de propietario, límites de lectura y sin reintentos automáticos de envío.
- El chat permanece abierto mientras escribes; la consulta se suspende al ocultar la vista.

## 0.5.1-sendoa.2 — 2026-10-21

- Apariencia EVA-01 compartida entre isla, sala, ajustes, Hub y módulos.
- Verde EVA seleccionable y Mochi coordinado; colores personalizados conservados.


## 0.5.1-sendoa.1 — 2026-10-21

- Actualizada la base oficial a Linux 0.5.1, conservando Codex, aprobaciones, GitHub, Spotifast, sala EVA-01 y apertura habitual.
- Incorporadas la corrección de CPU en KDE, preguntas Antigravity, alemán/turco y reloj compacto opcional; el estado de subagentes tiene prioridad visual sobre el reloj.
- Avisos optativos dirigidos a las releases de este fork, con comparación de versión y revisión Sendoa.

## 0.5.0-sendoa.5 — 2026-10-21

- Restaurada la vista habitual al abrir la isla, también desde el teclado y después de un aviso. La oficina sigue disponible en su pestaña; las preguntas y permisos pendientes conservan su prioridad.

## 0.5.0-sendoa.4 — 2026-10-21

- Monitor del flujo real de Codex: principal y subagentes explícitos, jerarquía, rol, modelo, esfuerzo, estado registrado y última herramienta. Lectura local incremental con límites; excluye guardianes y otros chats del árbol.
- Sala ampliada a 880 × 480, ajustable al espacio disponible, con ficha del puesto seleccionado. Se recoge al notch al salir el cursor en 0,6 s, conservando la prioridad de solicitudes pendientes.
- Recuento de subagentes en compacto y consulta JSON desde consola para facilitar seguimiento por herramientas. Lecturas incompletas se muestran como estado desconocido; no se exportan mensajes, prompts, argumentos ni resultados de herramientas.

## 0.5.0-sendoa.3 — 2026-10-21

- Sala de agentes EVA-01 integrada en el notch: puestos, personajes animados y estados reales de hooks; selección para abrir detalle o solicitud pendiente.
- Estado del agente enfocado y hasta cuatro compañeros en compacto; prioridad conservada para preguntas y aprobaciones.
- Traducciones, navegación por teclado y nombres accesibles; movimiento decorativo reducido según la preferencia del sistema.
- Se liberan los personajes de la sala al plegar u ocultar la isla. Regresiones de filtrado, estados, navegación y ciclo de vida.

## 0.5.0-sendoa.2 — 2026-10-16

- Integración Spotifast/EVA-01 separada de la actualización principal: detección y preferencia MPRIS, reconexión y filtrado de señales por propietario, controles y lanzadores compatibles con Spotify.
- Reconocimiento de URI Spotify en los metadatos de Spotifast y textos de reposo en los nueve idiomas.
- Se conservan los títulos de canciones y la identificación de anuncios cuando el backend proporciona el nombre del reproductor.
- Regresiones de interfaz y pruebas D-Bus en una sesión privada del contenedor.

## 0.5.0-sendoa.1 — 2026-10-16

- Actualización a Linux 0.5.0, commit oficial `841a81ce1d75b65882b30139e6b716d0837dce30`, con fuente y parche fijados por SHA-256.
- Se conservan autocierre, panel GitHub y aprobaciones Codex/MCP.
- Se incorporan los cambios oficiales de Flow, notas de voz y activación por voz; no se activan automáticamente.
- Compilación con las nuevas dependencias de audio y suite Node completa.
- En Linux, el relé junto al binario tiene prioridad sobre el de un paquete oficial antiguo.

## 0.4.0-sendoa.1 — 2026-10-14

- Actualización al commit oficial Linux 0.4.0 `e1b2cfdfd684a312fc0d7db26be97d6269615a31`, con fuente y parche verificados por SHA-256.
- Se conservan autocierre, repositorios/commits/pipelines GitHub y aprobaciones Codex/MCP.
- Se fusionan las traducciones personalizadas con todas las traducciones nuevas de upstream.
- Nuevo enlace opcional a Coucou para Android, desactivado por defecto. QR y certificado fijado, controles separados de datos y reinicio del emparejamiento; el setup no compila ni instala el APK.
- Aviso upstream sobre la necesidad del CLI Claude Code para su medidor de límites, y actualización de workflows oficiales.
- Se incluyen la atribución y licencia MIT del enlace al móvil. Node 22.23.3 y Rust 1.99 se mantienen para la compilación.

## 0.3.0-sendoa.2 — 2026-10-09

- El setup compila la versión personalizada desde el commit oficial fijado y un parche verificable. Incluye el Dockerfile completo, sin depender de imágenes locales previas.
- El inicio automático y el acceso del menú ejecutan `~/.local/share/coucou-local/bin/coucou`.
- El autocierre se vuelve a programar cuando llegan avisos consecutivos con el cursor fuera.
- GitHub muestra repositorios personales, últimos commits y Actions en ejecución, con enlaces y mensajes de acceso parcial.
- Las solicitudes de Codex muestran parámetros de herramientas MCP cuando no hay un comando sencillo y mantienen la decisión mediante clic explícito.
- Se conservan los ajustes del perfil actual, incluidos GitHub, Spotify y OpenAI como proveedor del chat independiente de Coucou.
- Copias de binarios, relé, ajustes, hooks y accesos; restauración automática ante fallos al aplicar y script de restauración manual.
- Antes de aplicar se comprueban versión, origen, parche y hashes. No se distribuyen credenciales ni confianza de hooks.
