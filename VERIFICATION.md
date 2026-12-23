# Verificación — 2026-12-23 — Linux 0.8.4-sendoa.1

- `linux-v0.8.4` apunta a `72713669b36fc84e9e123fd8a864b35db349d676`. La fusión de tres vías con el parche de 0.7.0-sendoa.3 requirió resolver nueve archivos. `bash build.sh --prepare-only` verificó los SHA-256 de la fuente y el parche y los 1608 archivos versionados coinciden con el árbol del port.
- La primera suite Node pasó 724 pruebas. Tras el ajuste del fixture, la suite informó 712 con cero fallos y omitió 12 casos de Phone Link. Las 32 pruebas de ese archivo pasaron por separado con la misma imagen Node, incluidas las 12 omitidas. También pasaron 26 pruebas Rust de GitHub, TypeScript, Vite, el validador de Novedades en 14 idiomas, diez pruebas Python del instalador y la comprobación de sintaxis Bash de `build.sh` e `install.sh`.
- La regresión de Memoria → Copias comprueba que en Linux el historial automático empieza apagado, un marcador anterior de apagado se respeta y el interruptor puede guardar ambas elecciones. Falló con el comportamiento upstream y pasó con el parche en un entorno temporal.
- La primera compilación Rust detectó que un fixture nuevo de Yandex Music omitía los campos que el fork añade a `PlayerState` para MPRIS. El fixture conserva sus valores explícitos y toma del estado por defecto los demás campos.
- Pasaron 707 pruebas Rust de la aplicación y 39 del relé con `cargo test --locked --workspace --release`, incluidas la regresión de Copias y la prueba de Yandex Music. La suite general dejó 14 pruebas optativas sin ejecutar.
- Seis de esas pruebas pasaron en un bus D-Bus privado con reproductores simulados. Cubren la prioridad Spotifast/Spotify, los cambios de propietario MPRIS y la selección del lanzador EVA-01.
- `bash build.sh` terminó la compilación Tauri release y exportó Coucou y su relé. Los dos binarios coinciden con `SHA256SUMS` y `ldd` encontró sus dependencias en Ubuntu.
- En KWin virtual con un perfil temporal se comprobó el arranque 0.8.4-sendoa.1, el overlay layer-shell y el socket privado. AT-SPI ejecutó las acciones de Utilidades y Diagnóstico, pero la lectura del contenido de Diagnóstico quedó sin confirmar. La enumeración de controles fue intermitente. La instalación y la validación en la sesión Plasma habitual quedan pendientes de la comprobación local.

---

# Verificación — 2026-12-09 — Linux 0.7.0-sendoa.3

- Fuente Linux 0.7.0 fijada en `dadb071c628a2db068616592d031f5fc3459b52f`. Se verificaron los SHA-256 de la fuente y el parche y se contrastaron 101 rutas con el código de la compilación local.
- Pasaron 711 pruebas Node en la versión final, además de TypeScript, Vite, el validador de Novedades y la compilación Tauri release. En la revisión anterior de la misma base pasaron 693 pruebas Rust de la aplicación, 39 del relé, seis MPRIS en D-Bus privado y diez del instalador.
- WebKitGTK en KWin virtual comprobó con datos de prueba que los nodos y enlaces se animan, conservan su identidad y dejan de animarse al terminar la actividad. Las pruebas automatizadas cubren el seguimiento del detalle del agente y la selección del historial.
- En una sesión KDE Plasma Wayland se comprobó la actualización, el arranque por la unidad habitual, la superficie layer-shell, el socket y la integridad de los binarios. La configuración, los hooks, las preferencias Flow, los accesos, los atajos y el inicio automático se conservaron. Se verificó la restauración de la copia en seco.
- Se comprobó la recepción de un aviso de fin y que el menú de Plasma permite ocultar y recuperar la isla. Para vuelta al chat, tarjeta de cuota, lanzador de proyectos, capturas y diagnóstico, la evidencia se limita a las pruebas automatizadas.

---

# Verificación — 2026-11-25 — Linux 0.6.0

Versión **0.6.0-sendoa.1**, sobre el commit oficial `7a0b736e3a93b8622acd446c36642e61ca859474`. Conserva las personalizaciones de 0.5.9-sendoa.4, incluida la corrección del fotograma congelado de Mochi.

- Fuente y parche fijados por SHA-256. El parche se aplica con Git a una segunda extracción del tarball canónico. Sus **1357 archivos** coinciden con la fuente preparada.
- **654 pruebas Node**, **26 Rust de GitHub**, **685 Rust de la aplicación** y **39 del relé**, con cero fallos. **Seis pruebas de Spotify/Spotifast** se ejecutan aparte en un bus D-Bus privado. Pasan las diez pruebas Python del instalador, sintaxis Bash y el validador de novedades en 14 idiomas.
- La prueba del lanzador comprueba que un borrador se conserva al cambiar de vista y que la retención se libera cuando se oculta el lanzador. La sala de agentes conserva su autocierre.
- TypeScript, Vite y Tauri release pasan. SHA-256 y dependencias dinámicas comprobados antes de instalar. Ocho pruebas marcadas para ejecución optativa quedan fuera de las tandas ejecutadas. Incluyen modelos de voz, portal, Claude API, Android y el monitor de sesiones reales.
- Instalación en KDE Wayland comprobada con el servicio activo, la versión nueva y layer-shell en el registro, hash del proceso activo y ambos relés cotejados, y conexión al socket privado del servicio. Ajustes, configuración de hooks, accesos, preferencias de Flow y atajos KDE son idénticos byte a byte. Copia de reversión de los tres binarios preparada.
- El relé release recibe un evento de inicio de Codex y devuelve una denegación sintética con un socket Unix temporal. La prueba no envía una aprobación real. El arranque nativo se comprobó sin un recorrido visual por las dos pantallas.
- Las consultas de solo lectura del binario instalado devuelven el chat de prueba sin truncar y el árbol de agentes correspondiente con el límite de historial indicado.

---

# Verificación — 2026-11-18 — fotograma congelado al plegar

- Regresión del canvas comprobada antes y después. La superficie conserva su tamaño durante el plegado, se limpia por completo y mantiene el dibujo centrado al cambiar la escala de pantalla.
- 618 pruebas Node, TypeScript, Vite y compilación nativa correctos. Tras instalar la corrección, Sendoa indica que en sus pruebas parece resuelto. La causa en WebKit sigue siendo una hipótesis.

# Verificación — 2026-11-13 — actividad de Codex y Mochi original

Versión **0.5.9-sendoa.4**, sobre la misma fuente oficial Linux 0.5.9. Conserva las personalizaciones publicadas en .3.

- Actividad: 14 pruebas Rust del módulo real mediante harness aislado; 51 archivos de pruebas Node aprobados con `--test-force-exit`. Sin esa opción, WhatsApp deja un temporizador abierto al terminar las pruebas; el Dockerfile del setup utiliza la misma opción para que el runner finalice.
- Regresiones: líneas `---`/`+++` dentro de hunks, selección manual conservada con nuevas acciones y límites/filtrado de actividad. Revisión independiente y comprobación visual del componente real en navegador con datos sintéticos.
- Baile al cerrar: regresión del bucle real reproducida antes y corregida después; se comprueba el regreso a reposo sin animación permanente. Suite Node completa: 52 archivos aprobados.
- Mochi: fallo de color reproducido antes de corregirlo; siete pruebas directas de cerrado y cuatro suites afectadas correctas. TypeScript y Vite correctos tras los cambios finales.
- Binario release final compilado en Docker y arrancado 15 segundos en Xvfb aislado. Instalado localmente; servicio activo, hash del ejecutable cargado coincidente y ajustes, hooks y lanzadores conservados. Apariencia final aceptada por el usuario.
- Diez pruebas Python del instalador, sintaxis Bash y enlaces locales del README correctos. `bash build.sh --prepare-only` descarga la fuente, verifica hashes y aplica el parche; los 1280 archivos preparados coinciden con la fuente final.
- Parche acumulativo reconstruido desde el tarball canónico, cuyo SHA-256 coincide con source-lock.json; **1280 archivos versionados idénticos** a la fuente final comprobada.

La captura de actividad y la comparación de Mochi usan datos de demostración. No equivalen a probar un chat real a través del IPC privado de Codex. La compatibilidad de ese IPC conserva los límites descritos en el README. No se ha realizado una instalación completa de apt en un equipo limpio ni una recompilación sin caché para esta publicación; se reutiliza la compilación final ya verificada. No se publican conversaciones, configuración privada ni binarios.

---

# Verificación — 2026-11-05 — utilidades y selección musical

Versión **0.5.9-sendoa.3**, sobre la fuente Linux 0.5.9 ya fijada. Incluye la entrega local .2 de utilidades y corrige la selección de reproductor.

- Música: regresión reproducida antes del cambio; **24 pruebas correctas**, incluidas las integraciones con D-Bus privado, prioridad Spotifast/Spotify, controles, desconexiones y exclusión de Chrome. **13 pruebas de novedades** correctas. Revisión independiente sin hallazgos accionables.
- Utilidades (.2): 625 pruebas de aplicación y 34 del hook correctas, 14 integraciones omitidas. Frontend: 608 pruebas completas correctas antes de la última regresión; ejecución posterior de 609 detectó solo una entrada de novedades ausente, corregida y comprobada con las 17 pruebas afectadas. Navegación, Escape, errores y distribución verificados en navegador. Revisión y corrección de Escape desde la cabecera comprobadas.
- TypeScript, Vite y compilación Tauri release final correctos. Instalación .3 comprobada mediante servicio activo y hash del ejecutable en memoria; ajustes, hooks y accesos conservados. Copia de reversión preparada.
- Parche acumulativo aplicado a fuente canónica limpia: **1278 archivos versionados idénticos**. SHA-256 del parche fijado en source-lock.json.

No se repitió la suite general Rust/Node después de la corrección musical: se ejecutaron las pruebas afectadas y la compilación final. La selección al cerrar ambos reproductores se comprobó con simuladores, sin modificar la reproducción del usuario. No se inspeccionaron los clics ni el foco de las utilidades en la ventana nativa KDE. Compilación con cachés existentes; reversión preparada, no ejercitada tras la instalación correcta.

---

# Verificación — 2026-11-04 — Linux 0.5.9 custom

Versión **0.5.9-sendoa.1**, portada desde .7 sobre el commit oficial `74363634b037108393e450428e5f207515c2c29b`. Conserva EVA-01, chat Codex IPC, cuotas por grupo y barras, reloj permanente, MPRIS/Spotifast, historial y sala de agentes. Adapta el cierre configurable, cola de permisos y paginación GitHub.

- **605 pruebas Node** pasan en la suite completa con Node 22 del contenedor. TypeScript y Vite correctos; se conserva el aviso de bundle grande. El runner activa transform-types para la sintaxis TypeScript incorporada por upstream.
- **Rust release:** 622 pruebas de la aplicación y 34 del relé pasan; 14 ignoradas en la ejecución general. Las **24 de Spotify/MPRIS**, incluidas las fixtures con bus D-Bus privado, pasan aparte. **26 regresiones Rust de GitHub** también pasan.
- Revisión independiente de permisos/prioridades, reloj/cuotas, geometría y dashboard/IPC sin hallazgos accionables. Regresiones nuevas verifican que una respuesta AskUserQuestion de otra sesión no retire la solicitud activa y que se depuren las respuestas en cola de la misma sesión.
- Fuente canónica y parche fijados por SHA-256. Parche aplicado a una segunda fuente limpia y **1275 archivos** cotejados byte a byte. Diez pruebas Python del instalador y sintaxis Bash correctas.
- Tauri release compilado e instalado en KDE Wayland: versión nueva y layer-shell confirmados en registro, una sola instancia y hash del ejecutable en memoria cotejado. Ajustes, hooks, menú e inicio automático byte idénticos; copia previa y script de restauración preparados. La reversión queda preparada, sin ejercitarse sobre la instalación correcta.

La compilación local reutiliza dependencias e imágenes/cachés previas; no equivale a reconstruir desde imágenes base limpias. No se reparó el registro dañado del catálogo de imágenes Docker. No se hizo un recorrido visual nativo entre monitores con escalas distintas, ni se enviaron mensajes al chat o controles a un reproductor real. Las pruebas de micrófono, servicios externos y móviles que necesitan dispositivos/credenciales quedan fuera de esta validación. El validador Python upstream de novedades sigue sin admitir las versiones históricas Sendoa; las pruebas Node de novedades y traducciones pasan.

---

# Verificación — 2026-11-04 — barras de cuota

Versión **0.5.3-sendoa.7**. Corrección de interfaz: .6 había sustituido las barras del detalle de Codex por texto al añadir varios grupos de cuota. Recupera una barra por ventana válida; el porcentaje representa disponibilidad y el color avisa al agotarse. Mantiene las lecturas caducadas como pendientes.

- Regresión de barras reproducida antes de corregir. Tres archivos Node dirigidos (cuotas, plan y novedades), TypeScript y Vite correctos. Los cambios Rust son únicamente metadatos de versión; se conserva la validación de .6.
- Tauri release compilado e instalado en KDE Wayland/layer-shell; proceso único y hash del ejecutable comprobados. Ajustes, hooks y accesos conservados byte a byte; copia anterior y restauración preparadas. No se realizó una inspección visual nativa completa.
- Parche aplicado a upstream limpio y 1190 archivos cotejados; diez pruebas Python del instalador y sintaxis Bash correctas.
- Navegador con el componente real y datos ficticios en tarjetas de 322 × 160: barras de 75 % y 0 %, sin desbordamiento horizontal; las ventanas caducadas no dibujan barras. No equivale a inspección nativa en KDE.

# Verificación — 2026-11-04 — mejoras visuales integradas

Versión **0.5.3-sendoa.6**. Integra borde vivo, anillos de cuota disponible, música según capacidades, reloj orbital, avisos compactos, historial de sesión y constelación de agentes reales. Conserva exactamente la corrección de escalado d4ead41 publicada en .5. Sin cambios de Mochi ni temporizador de enfoque.

- Frontend: 40 archivos Node aprobados, cero fallos; comprobación de novedades repetida tras conservar la entrada .5. TypeScript y Vite correctos; aviso heredado de bundle grande.
- Rust release: 21 pruebas con filtro island (incluidas las regresiones de pantallas), cuatro codex_plan y 24 spotify, incluidas las fixtures de bus privado, aprobadas. No equivale a ejecutar la suite Rust completa ni a probar un reproductor real del usuario.
- Revisión integrada: corregidas la ocultación de agentes externos al existir CodexFlow y las etiquetas ausentes del catálogo i18n. Pruebas de regresión correctas.
- Navegador: cuotas sin datos y vencidas; música/pausa y reloj; avisos de 288 px, historial de 322 × 160 y constelación de 880 × 480 con +N, selección y Escape. Datos de prueba ficticios, sin errores de consola. No equivale a una captura de KDE.
- Tauri release compilado e instalado en KDE Wayland/layer-shell. Versión .6, proceso activo y SHA-256 del ejecutable en memoria cotejados; ajustes, hooks, menú e inicio automático byte idénticos. Copia del hotfix anterior y restauración de binarios preparadas, no ejercitadas. Hooks reales recibidos después del arranque. No se inspeccionó visualmente la nueva instancia ni un recorrido entre monitores. El registro contiene avisos del portal de atajos y de tamaño inicial antes de la configuración de la superficie.
- Fuente oficial fijada y tarball SHA-256 verificado. Parche aplicado desde base limpia y 1190 archivos cotejados; 80 archivos modificados. Hash del parche en source-lock.json. Diez pruebas Python del instalador y sintaxis Bash correctas.

# Verificación — 2026-11-04 — hotfix de escalado

Versión pública **0.5.3-sendoa.5**, basada en la .3 publicada. Corrige el tamaño lógico de la isla/sala en Linux y obtiene la escala actual de GTK para el zoom. Las mejoras visuales pendientes no están incluidas; próxima entrega prevista .6.

- Dos regresiones Rust reprodujeron ambos sentidos del fallo antes del cambio. Después: ocho pruebas de island correctas.
- El backend modificado es byte idéntico al compilado en release y probado nativamente en KDE Wayland sobre la instalación local .4. DELL al 100 % y portátil al 140 %; captura de isla completa y centrada, y confirmación del usuario «Así perfecto». No se automatizó un recorrido entre pantallas.
- Fuente upstream fijada y SHA verificado. Parche aplicado en una segunda fuente limpia; 69 archivos modificados cotejados byte a byte. Hash fijado en source-lock.json.
- Suite Node: 35 archivos de pruebas aprobados, cero fallos. TypeScript y Vite correctos; aviso heredado de bundle grande. Diez pruebas Python del instalador y sintaxis Bash correctas.
- Release de código y setup reproducible, sin binarios adjuntos. No se ha recompilado un binario con la etiqueta .5: la instalación local conserva .4 con este hotfix y su borde vivo existente. Copia del ejecutable previo conservada.
- El código de las mejoras pendientes incorpora también el hotfix para conservarlo en la siguiente entrega.

---

# Verificación — 2026-10-29 — reloj al terminar los agentes

Versión **0.5.3-sendoa.3**. El estado `finished` activaba el texto compacto de subagentes y ocultaba el reloj; volver a `working` lo mostraba otra vez. Con showClock activado, hora y fecha conservan el centro del compacto también en estados terminado, error y aprobación. Los miniagentes mantienen sus indicadores; música y tarjetas expandidas conservan su comportamiento.

- Regresión reproducida antes del cambio y correcta después; seis pruebas compactas y suite completa de **498 pruebas Node** correctas. TypeScript y Vite correctos; diez pruebas Python del instalador y sintaxis Bash correctas.
- Parche de 69 archivos aplicado a upstream limpio; 1182 archivos indexados más el certificado fixture heredado cotejados. SHA-256: `527321f32692fad2d61297689066d75644d80bef89cc102f4b1aef31bde99b7a`.
- El backend no cambia; SHA-256 cotejado con la versión .2. No se repiten las suites Rust/MPRIS documentadas abajo. El validador Python upstream de novedades rechaza las versiones Sendoa heredadas por su formato; las pruebas Node de novedades y doce idiomas pasan.

- Instalación .3: Tauri release compilado; servicio activo, PID 136216, versión y layer-shell confirmados. SHA-256 y ldd correctos. showClock=true; resto de ajustes, hooks y menú conservados. Copia y reversión preparadas. La regresión de estados se verifica en pruebas; la instalación nativa confirma arranque e integridad.

---

# Verificación — 2026-10-29 — música y reloj compactos

Versión local **0.5.3-sendoa.2** sobre Linux 0.5.3. Música compacta con carátula cacheada, metadatos y onda animada; pausa con un segundo de gracia y click para abrir controles. Con el reloj activado, la isla cerrada permanece visible; las tarjetas expandidas conservan el autocierre y la pausa explícita sigue ocultando.  Reloj en dos líneas y miniagentes 2×2. Alertas y solicitudes conservan prioridad. MPRIS amplía la selección a reproductores genéricos registrados manteniendo preferencia Spotifast/Spotify.

- 498 pruebas Node, TypeScript y Vite correctos. Tres regresiones del reloj permanente, con dos fallos reproducidos antes de corregir; 43 pruebas FSM correctas. El backend Rust conserva exactamente el código previamente verificado (SHA-256 cotejado). Rust: 566 aplicación y 34 relé correctas; 12 ignoradas en la suite general. Seis pruebas MPRIS adicionales correctas en bus privado, incluidos cambio de reproductor al pausar, propietario y señales ajenas. Tauri release compilado.
- Diez pruebas Python del instalador, sintaxis Bash y revisión independiente correctas. Corregido el hallazgo de selección MPRIS y revisada la corrección.
- Parche completo de 69 archivos aplicado a upstream limpio; 1182 archivos indexados y el certificado fixture heredado cotejados byte a byte. Hash del parche en source-lock.json.
- QA navegador con componentes reales y datos simulados: reloj 288 px, música 400 px, pausa, click y tarjeta; cero errores de consola. No equivale a captura nativa KDE.
- Instalación local real con copia y reversión preparadas: servicio active/running, versión y layer-shell confirmados, hashes de binarios idénticos al release y ldd sin bibliotecas ausentes. Activado showClock; otros ajustes, hooks y acceso del menú conservados. Integración musical activada; ningún reproductor MPRIS publicado en la consulta final de solo lectura.
- Controles musicales probados con reproductores simulados, sin enviar controles a la música del usuario. La reversión real no se ejercitó. Las portadas mantienen los orígenes permitidos previos. No se probaron aquí voz/modelos, Android ni instalación limpia.
- Compilación reutiliza dependencias y cachés de la imagen local anterior. Receta pública completa conservada. Publicación de código y setup mediante la release v0.5.3-sendoa.2; sin binarios adjuntos.

---

# Verificación — 2026-10-28 — port Linux 0.5.3

Versión **0.5.3-sendoa.1**, preparada desde el setup limpio `4f36aa41048764ecadc12515669990a80429607f`. El tag oficial `linux-v0.5.3` apunta directamente al commit `47d1c2da12bf1dce8fb28b825757d497c1e1d88d`; el tarball canónico fijado tiene SHA-256 `d0514ed726279085492f7361aa1e4d7e554984d982182b8ccdda78b8ebe38781`.

- Reaplicadas las 62 personalizaciones de la base 0.5.1 mediante fusión de tres vías con el upstream limpio. Nueve archivos requirieron resolución: cinco versiones, imports/sondeos de integraciones Rust, imports de vistas, panel GitHub y traducciones. Las traducciones se fusionaron por clave, sin valores cambiados en conflicto.
- GitHub conserva su dashboard personalizado y comparte las nuevas opciones de forja de upstream con GitLab/Gitea; sus selecciones siguen independientes. Se conservan los nuevos sondeos de GitLab/Gitea y el bucle adaptativo personalizado de GitHub sin añadir un segundo sondeo periódico de GitHub.
- Conservados EVA-01, sala/monitor, Codex IPC, filtro Guardian, permisos, Spotifast/MPRIS, reloj compacto y actualizaciones del fork. La pantalla de novedades añade la versión Sendoa y el enlace de release propio; la regresión falló antes del ajuste y sus 13 pruebas pasan después.
- Suite Node local (`npm test`, Node 24.18.0): **34 archivos correctos, cero fallos/cancelados/omitidos**, incluidos los nuevos tests upstream; duración 66,5 s. El test de WhatsApp mantiene un temporizador de aproximadamente 60 s. DOM y puentes Tauri simulados; no controla servicios reales.
- TypeScript (`tsc --noEmit`) y Vite build pasan con dependencias locales reutilizadas; Vite avisa del tamaño de chunks. Esta comprobación no compila Rust ni verifica ventanas nativas.
- Parche regenerado: **65 archivos**, incluyendo los 62 originales. Aplicación limpia mediante `git apply --check` y `git apply`, seguida de comparación: **1181 archivos de fuente idénticos**, excluyendo metadatos Git, node_modules y salida dist. SHA-256 del parche: `03a1b46ec09649844b7c77f4b3cc72f9a1bf27ac509ee128fa068dc5959eb0c8`.
- Instalador: **10 pruebas Python correctas**; sintaxis Bash de build.sh e install.sh y `git diff --check` correctos. Son pruebas aisladas del instalador con directorios temporales; no equivalen a una instalación real.
- La receta Docker copia `docs` para que la nueva prueba upstream de novedades encuentre `docs/index.html`.

Compilación Docker terminada: 489 pruebas Node, 26 Rust de GitHub, 565 Rust de la aplicación y 34 del relé correctas; once ignoradas en la suite general. Las cinco MPRIS se ejecutaron aparte en bus privado y pasan. TypeScript, Vite y Tauri release correctos. Se reutilizan las imágenes/cachés locales; no se ha repetido una compilación sin cachés.

Una revisión independiente del port no detectó pérdidas de integración. Encontró un caso de recuperación incompleta en el script local de actualización si faltaba un archivo de ajustes; corregido con una prueba del bloque real primero fallida y después correcta, y comprobado por el revisor.

Instalación real terminada: servicio activo/running, versión 0.5.3-sendoa.1 y overlay layer-shell confirmados. Hashes de los tres binarios comprobados tras arrancar; ldd sin bibliotecas ausentes. Ajustes, hooks y menú idénticos byte a byte; autostart conservado. Backup previo con restore.py preparado. No se ha ejecutado una reversión real ni publicado esta actualización. Las verificaciones históricas siguientes corresponden a versiones anteriores.

## Comprobación real de lectura

El ejecutable instalado consulta por IPC este chat: identificador correcto, 20 mensajes, turno activo, sin decisión pendiente y sin truncación. El informe guarda solo recuentos/estados, sin títulos ni mensajes. El monitor encuentra raíz y tres agentes; indica historial acotado/truncado (un aviso), por lo que no se presenta como inventario completo. Spotifast no estaba abierto en el bus MPRIS de la sesión y no se abrió ni se enviaron controles; su selección y controles se verifican mediante las cinco pruebas aisladas. Se observaron eventos de hooks posteriores al arranque, sin probar una nueva decisión humana.


# Verificación — 2026-10-23 — botones de permisos

Versión **0.5.1-sendoa.5**. La vista interna del proveedor de chat conservaba la clase `on` al ocultar el panel padre. Su `pointer-events: auto` interceptaba clics destinados a la tarjeta de permisos. La visibilidad del chat ahora desactiva esa vista interna y la reactiva al abrirlo; las notificaciones repetidas de visibilidad no vuelven a renderizarla.

- Regresión de ciclo visible → aprobación → visible: falla antes del cambio y pasa después. Pasan los archivos de pruebas de chat, chat Codex, hooks y FSM, más la comprobación TypeScript.
- QA de navegador con componentes reales y puente simulado: tanto Permitir como Denegar llegan al receptor de prueba. La simulación no autoriza herramientas reales.
- Revisión independiente sin hallazgos accionables; comprobados ocultación, reapertura, cambios de modo y sincronizaciones repetidas. Parche final aplicado a upstream limpio: **62 archivos idénticos** y SHA-256 fijado.
- TypeScript/Vite y Tauri release compilados con la interfaz final; nueve pruebas Rust del adaptador correctas. Exportación y SHA-256 verificados.
- Instalación nativa .5: servicio activo/running y overlay layer-shell confirmados; hashes comparados tras el arranque. Ajustes, hooks y menú byte idénticos, autostart conservado. Copia previa con reversión preparada. Además de la simulación, comprobación nativa real a las 13:18:59: `ui decide allow` → decisión `allow` → hook respondido; el permiso de publicación se completó desde la isla.
- Mantiene el filtro Guardian de .4. Sin cambios en el protocolo de permisos, confianza de hooks ni preferencias de seguridad.

# Verificación — 2026-10-23 — selector sin revisiones internas

Versión **0.5.1-sendoa.4**. El índice nativo incluye «Guardian review» junto a los chats del usuario. Su origen `subagent.other=guardian` se comprobó mediante metadatos SQLite en modo solo lectura. El índice JSONL carece de ese campo: el selector excluye el nombre interno reservado, sin distinguir mayúsculas ni espacios exteriores, después de deduplicar y antes del límite de 100 chats. No se excluyen otros títulos por contener la palabra guardian.

- Regresión del código Rust real: falla sin el filtro y pasa con él. Las **nueve pruebas del adaptador** pasan. Selector contra el índice nativo: **76 chats y cero Guardian review**, sin mostrar ni guardar títulos o mensajes.
- Parche aplicado a upstream limpio: **61 archivos idénticos** y SHA-256 fijado. Sintaxis Bash y revisión de espacios correctas. No se modifican el protocolo, envío/parada, interfaz ni dependencias; las verificaciones de .3 siguen documentadas abajo.
- Pruebas afectadas dentro de la aplicación Rust release: **nueve correctas**. TypeScript/Vite y Tauri release compilados; aplicación y relé .4 exportados y SHA-256 verificado. Se reutilizan las dependencias locales y la interfaz sin cambios.
- Instalación nativa: servicio activo/running, versión .4 y overlay layer-shell confirmados en registro. Binarios comparados después del arranque; ajustes, hooks y menú byte idénticos, autostart conservado. Copia previa con reversión preparada. No se han enviado mensajes ni modificado sesiones para esta corrección.

# Verificación — 2026-10-23 — chat compartido con Codex

Versión **0.5.1-sendoa.3**, sobre Linux 0.5.1 y las personalizaciones EVA-01 existentes.

- Integración experimental con el IPC privado local del escritorio Codex 26.928.31416 / backend 0.159.2: selección explícita, historial canónico con actividad reciente, envío único y parada con el identificador del turno mostrado. En el chat de prueba autorizado se verificaron lectura, respuesta y parada mediante IPC y el adaptador Rust antes de la interrupción del equipo; no se repiten envíos durante la recuperación.
- Pruebas de recuperación: **444 pruebas Node** pasan en el contenedor final (31 archivos pasan también con el Node local). Rust release: **516 pruebas de la aplicación y 34 del relé**, sin fallos; 11 ignoradas en la ejecución general. **Cinco MPRIS** ejecutadas aparte con bus privado, correctas. También pasan las **10 Python** del instalador, sintaxis Bash y revisión de espacios.
- Una revisión independiente detectó que un rechazo de parada suspendía las actualizaciones. Se corrigió y se comprobó primero la regresión fallida y después su éxito: se reanuda la lectura, sin repetir acciones. Si un envío queda sin confirmar, conserva el borrador y el aviso después de actualizar el estado.
- Parche aplicado a la fuente canónica limpia: **61 archivos idénticos** a la fuente final. SHA-256 fijado en `source-lock.json`.
- QA visual previa al apagado con componentes reales y datos simulados en Chrome; captura conservada. Las regresiones de apertura/autocierre y del chat se comprueban con DOM simulado. No se presenta como una inspección visual completa de la ventana nativa KDE.

- TypeScript/Vite y Tauri release compilados con la interfaz final. Instalación real Ubuntu/KDE: servicio activo y ejecutándose, versión .3 y overlay layer-shell confirmados en registro, hashes de binarios verificados y `ldd` sin dependencias ausentes. Ajustes, hooks y entrada del menú byte idénticos; inicio automático conserva su comando. Copia previa y reversión preparadas.
- El binario instalado lee por IPC el chat de prueba correcto: **34 mensajes**, turno activo, sin decisiones pendientes y sin truncación en esa comprobación. La consulta fue de solo lectura y el informe conserva únicamente recuentos y estados.

La compilación local reutiliza dependencias y cachés de Docker; la receta pública conserva su construcción desde imágenes base. No se repitió una construcción sin cachés. Se mantiene el chat propio de Coucou y su configuración. El IPC es privado y puede cambiar con Codex; las aprobaciones se responden en la app. Las pruebas que requieren modelos/portal, micrófono, Android y controles sobre un reproductor real quedan fuera de esta validación.

# Verificación — 2026-10-21 — EVA-01

Versión **0.5.1-sendoa.2**, sobre la misma base Linux 0.5.1. Tema compartido en isla, Hub, ajustes y módulos, Mochi normal verde EVA y estados coordinados. Conserva colores personalizados e integraciones.

- **440 pruebas Node** correctas; TypeScript, Vite y Tauri release compilados. Contraste mínimo sobre superficies base: texto secundario 6,31:1 y error 4,79:1.
- Parche completo aplicado a upstream limpio: **57 archivos idénticos** a la fuente compilada; SHA-256 fijado en source-lock.json.
- QA con componentes reales y datos simulados en Chrome: sala expandida, detalle y plegado, reloj oculto con estado de agentes, Hub, ajustes y selector de módulos. Capturas revisadas y cero errores JavaScript.
- Instalación local verificada: servicio active/running, versión .2 y overlay layer-shell confirmados en registro. SHA-256 y bibliotecas comprobados antes de instalar; hashes comprobados tras arrancar. Ajustes, hooks y menú byte idénticos; copia previa con reversión preparada.

Compilación con dependencias y cachés previas. Las suites Rust/MPRIS documentadas en .1 se conservan sin repetición para este cambio visual. La QA visual corresponde a Chrome; el arranque nativo KDE se verificó mediante servicio y registro. Sin cambios en paneles ni pantallas. Binarios, copias y registros locales excluidos de Git.

# Verificación — 2026-10-21 — Linux 0.5.1

Versión **0.5.1-sendoa.1**, base oficial `9fe1773296cb857f223acedfd41b2842afc7dcac` (linux-v0.5.1). Conserva las personalizaciones de 0.5.0-sendoa.5.

- Fuente oficial y parche fijados por SHA-256. Parche aplicado sobre el archivo canónico limpio: 44 archivos modificados idénticos byte a byte a la fuente compilada. Versiones npm, Cargo y Tauri coordinadas.
- Se conservan Codex/límites/hooks/aprobaciones/MCP, monitor y sala EVA-01 opcional, plegado de 0,6 s, apertura habitual, GitHub, Spotifast/MPRIS y autocierre. Módulos propios del monitor/sala sin cambios frente a .5.
- Updater optativo exclusivo del fork `XFunBox/coucou-setup`, tags `vX.Y.Z-sendoa.N`, revisión numérica y URL exacta del fork. Linux abre la release; no instala automáticamente. Dos casos mínimos con funciones extraídas del código real fallan en upstream y pasan con el arreglo; suite unitaria Rust valida también selección de release.
- Reloj compacto optativo con prioridad para el estado de agentes. Traducciones propias fusionadas con el catálogo nuevo sin pérdida de claves upstream; alemán/turco completados.
- Dockerfile actualizado con los archivos Apple que requieren las nuevas pruebas de registro de idiomas. La prueba de zona de retorno usa los límites del lienzo nativo personalizado de 960 × 540. `npm test` habilita la transformación TypeScript que necesita la prueba del reloj.

Pruebas: **440 Node, 26 Rust GitHub, 508 unitarias Rust de la aplicación, 34 del hook y 5 MPRIS con bus privado correctas**. Las 11 ignoradas de la ejecución general incluyen esas 5 MPRIS ejecutadas aparte. También pasan 10 Python del instalador, sintaxis Bash y revisión de espacios. TypeScript/Vite y Tauri release compilados correctamente. No se han ejecutado doc-tests Rust. `npm audit` informa un paquete afectado: Vite 6.4.3, dependencia de desarrollo; conserva el lock upstream, sin actualización automática. El servidor de QA se limita a loopback y se elimina tras la comprobación.

QA con componentes reales en Chrome y datos simulados: sala 880 × 480, ficha de subagente, plegado a 288 × 32, cero puestos ocultos y cero errores JavaScript. Reloj opcional oculto cuando hay estado de agentes (opacidad 0). Capturas y métricas guardadas en el scratch del chat.

Instalación real: servicio active/running, versión **0.5.1-sendoa.1** y overlay layer-shell confirmados en el registro. SHA-256 de los dos ejecutables y `ldd` comprobados antes de instalar; hashes comprobados tras el arranque. Valores de ajustes existentes conservados; archivo de ajustes byte idéntico: True. Hooks y menú byte idénticos; inicio automático conserva el ejecutable. Copia previa con reversión preparada: `/home/sendoa/.local/share/coucou-local/backups/upgrade-0.5.1-sendoa.1-20261021-133023`. Sin cambios en paneles ni pantallas.

Lectura real del monitor con el binario instalado: 3 agentes, con aviso `bounded_history` por el límite de historial; no se presenta como árbol completo. Un reproductor MPRIS disponible en el bus de usuario, sin accionar controles.

La compilación local reutiliza la imagen y cachés de dependencias previas; se ejecutan las suites con la fuente nueva. La receta pública Docker conserva su construcción desde imágenes base. No se ha repetido una construcción sin cachés. Las pruebas ignoradas que necesitan modelos/portal no se presentan como verificadas; tampoco se han probado micrófono/dictado, Android, controles sobre un reproductor real ni una nueva aprobación humana. La QA visual descrita corresponde a Chrome, no a una inspección completa de la ventana nativa en KDE.

No se publica esta versión en el remoto como parte de esta actualización local. Los binarios y copias de seguridad quedan fuera de Git.


# Verificación — 2026-10-21 · apertura habitual

Versión **0.5.0-sendoa.5**. Cambio acotado: al abrir la isla se muestra la vista habitual, mientras la oficina sigue accesible desde «Sala de agentes».

- Regresiones de apertura, teclado y retirada de avisos adaptadas al comportamiento solicitado. **415 pruebas Node**, TypeScript/Vite y Tauri release correctos. Preguntas y aprobaciones conservan su prioridad.
- Parche aplicado a fuente limpia y 39 archivos cotejados byte a byte. SHA-256 y ldd comprobados. Servicio real active/running, versión .5 y overlay layer-shell confirmados en log; ajustes byte idénticos, hooks/menú conservados y copia previa preparada.
- El parser y el diseño de la sala no cambian: se conserva la verificación .4 de abajo, sin repetir sus pruebas Rust o QA visual. No se ha inspeccionado visualmente la ventana nativa.

# Verificación — 2026-10-21 · monitor de subagentes

Versión **0.5.0-sendoa.4**, sobre la misma base oficial Linux 0.5.0.

- **415 pruebas Node**, **10 pruebas Rust del monitor** y **10 Python del instalador** correctas; una prueba Rust de lectura de sesiones reales permanece ignorada en la suite aislada. TypeScript, Vite, Tauri release, sintaxis Bash y revisión de espacios correctos. La compilación local reutiliza dependencias y cachés de .3; se conserva la receta Docker completa del setup.
- Parche aplicado a fuente limpia, **40 archivos** comparados byte a byte y SHA-256 fijado. SHA-256 de binarios y `ldd` comprobados antes de instalar, hashes comprobados después del arranque.
- Parser incremental acotado, aislamiento de chats, jerarquía, guardianes excluidos, líneas parciales, truncación, privacidad y cadenas de padres incompletas/cíclicas cubiertos. Consulta JSON del binario final contra registros reales: árbol de este chat con **3 agentes**; comprobados principal y dos subagentes conocidos. No se devuelve contenido de mensajes ni argumentos/resultados de herramientas.
- Revisión independiente: prioridad visual de preguntas/permisos y clics tras cambiar entre hooks y monitor corregidos, con regresiones verificadas. Los metadatos se mantienen separados del chat/enlace al móvil.
- QA con componentes reales en Chrome y datos simulados: sala **880 × 480**, ficha de subagente, plegado a **288 × 32** al sacar el cursor, cero puestos ocultos y cero errores JavaScript. Pin explícito y retardo de 0,6 s cubiertos por pruebas. No se ha inspeccionado visualmente la ventana nativa.
- Instalación real: servicio `active/running`, versión .4 y overlay layer-shell confirmados en log. Valores de ajustes existentes conservados; hooks y menú idénticos. Copia previa y reversión preparadas. No se modifican paneles ni pantallas.
- Los estados proceden de registros locales de Codex, cuyo formato puede cambiar. Una lectura incompleta se indica como desconocida y se señala la actividad antigua; no se afirma un heartbeat de procesos ni un nuevo canal de respuestas a preguntas Codex. El árbol usa el ID del hook (resolviendo hijos validados hacia la raíz) o la raíz modificada más recientemente.

# Verificación — 2026-10-21

Versión **0.5.0-sendoa.3**, sobre la misma base oficial Linux 0.5.0. El cambio de esta versión está en la interfaz; no modifica la lógica Rust de servicios o hooks.

- **409 pruebas Node** correctas en la fuente final, incluidas las regresiones de filtrado, traducciones, navegación y liberación de personajes al plegar. **10 pruebas Python** del instalador, sintaxis Bash y revisión de espacios correctas.
- El parche se aplica a la fuente original limpia; sus 29 archivos resultantes coinciden byte a byte con la fuente de trabajo. SHA-256 fijado en `source-lock.json`.
- Vista previa con los componentes reales de la isla en Chrome: cuatro puestos, uno, sala vacía, navegación a detalle y vuelta a sala; sin errores JavaScript. Los datos de esa vista son simulados. Revisión independiente y corrección del ciclo de vida de los personajes ocultos.
- Compilación Tauri release, TypeScript y Vite correctos. SHA-256 de aplicación y relés verificados antes y después del arranque; `ldd` sin bibliotecas ausentes. Servicio real `active/running`, versión .3 y overlay layer-shell confirmados en el registro. Ajustes existentes conservados y hooks/acceso del menú idénticos. Copia previa y reversión preparadas. No se ha comprobado visualmente la ventana nativa: la QA visual corresponde a Chrome.
- Compacto verificado con estado visible y cero puestos ocultos; sin errores JavaScript.
- La sala representa agentes registrados; no inventa subagentes internos de Codex. Las preguntas y aprobaciones conservan sus canales previos. No se afirma un nuevo canal bidireccional de preguntas de esta app Codex.
- Se conserva la receta Docker completa del setup; la compilación local reutiliza dependencias de la imagen .2. Las suites Rust/MPRIS de .2 que se describen abajo no se repiten para este cambio de interfaz.

# Verificación — 2026-10-16

Versión final **0.5.0-sendoa.2**, base oficial Linux 0.5.0 `841a81ce1d75b65882b30139e6b716d0837dce30`. Dos cambios separados: primero la actualización principal a 0.5.0-sendoa.1, después Spotifast/EVA-01.

## Fuente y compilación

- Fuente, parche y versión fijados en `source-lock.json`; aplicación y reversión textual del parche comprobadas. Los paquetes externos de Cargo.lock conservan las versiones upstream.
- Compilación principal Docker completa con Node 22.23.3, Rust 1.99 y ALSA. Aplicación y relé release, TypeScript y Vite correctos.
- Principal: **403 Node, 26 GitHub Rust, 481 aplicación Rust y 34 relé**, sin fallos; seis pruebas upstream ignoradas por necesitar modelos o bus privado. Instalador: **10 Python**; sintaxis Bash y `git diff --check` correctos.
- Spotifast: **406 Node, 482 aplicación Rust y 34 relé**, sin fallos; 10 ignoradas en la pasada general. **Cinco pruebas MPRIS adicionales ejecutadas con éxito en un bus D-Bus privado**, incluidas las ignoradas que corresponden a Spotify/Spotifast. La prueba de reconexión se repitió además diez veces sin fallos. Se corrigió su sincronización para esperar los eventos asíncronos con un plazo máximo. Los modelos de voz y el portal de escritorio no se prueban aquí.
- La segunda compilación reutiliza la imagen principal y sus cachés de dependencias; vuelve a ejecutar Node, Rust, MPRIS privado y Tauri con el código .2. El Dockerfile del repositorio conserva la receta completa desde las imágenes públicas. No se repitió una segunda compilación desde cero.
- SHA-256 de aplicación/relé comprobados antes de cada instalación y después de cada arranque. `ldd` sin bibliotecas ausentes en este Ubuntu. Revisión independiente, hallazgos corregidos y regresiones ejecutadas.

## Funciones conservadas e integración

- Se mantienen autocierre, repositorios/commits/pipelines GitHub y aprobaciones Codex/MCP. Traducciones propias fusionadas dentro de `strings`, sin perder las nuevas entradas upstream.
- En Linux el relé hermano del ejecutable personalizado tiene prioridad sobre el de un paquete oficial antiguo; en Windows se conserva el orden previo.
- Spotifast tiene preferencia MPRIS si ambos clientes están abiertos; señales y controles siguen al propietario seleccionado. Pruebas de desaparición, reconexión, señales ajenas, lectura obsoleta y lanzadores EVA-01/Spotify realizadas en el contenedor.
- Regresión de interfaz: el nombre Spotifast/EVA-01 identifica el reposo y el acceso al reproductor; las canciones y los anuncios conservan su título.

## Instalación real y conservación

- Instaladas y arrancadas ambas fases, sustituyendo solo la aplicación y las dos copias del relé. Copias previas y reversión preparadas. Servicio final `active/running`, versión nueva y overlay layer-shell en el registro.
- Ajustes existentes conservados y hooks Codex/acceso del menú idénticos byte a byte en ambas fases. La migración upstream del autostart mantiene el ejecutable y añade `--autostart`. No se aplica el perfil base del instalador.
- Sesión real: reproductor seleccionado `org.mpris.MediaPlayer2.spotifast`, confirmado en log `True`; metadatos disponibles `True`. Solo se consultan nombres y propiedades, sin guardar canciones ni enviar controles de reproducción.
- Eventos de hooks posteriores al arranque observados: `True`.
- No se cambian credenciales, confianza de hooks, Spotifast, pantallas ni barra de tareas. El paquete oficial permanece instalado.

## Límites

No se verificaron visualmente la ventana nativa, una nueva aprobación humana ni clics de control sobre el reproductor real. Los controles se prueban con servidores MPRIS simulados en bus privado. No se descargaron modelos ni se probaron micrófono/dictado/notas de llamadas, emparejamiento Android o instalación apt en un equipo limpio. Voz y enlace Android conservan sus ajustes existentes; el setup no los activa automáticamente.

Resultados y rutas de reversión del equipo registrados en las notas de contexto Coucou. Los binarios y copias locales están excluidos de Git.
