# Notas técnicas del Banco SMB

Mapa del código de la app de entrenadores (`fuente/app/`, que hasta el 25 nov era un solo archivo, `fuente/plantilla.html`; ver «Estructura de la app» al final) y `fuente/web/cloud.js`: qué hace cada parte y con qué funciones. Los nombres de prueba antiguos entre paréntesis (`t5/...`, `lg/test_web.py`, etc.) corresponden ahora a `fuente/pruebas/` (ver la tabla del README de `fuente/`).

- **Web publicada:** el repositorio `hockeysmb/hockeysmb.github.io`.
  - Se conecta con add_repo; la app de Claude está instalada en la organización, así que se puede hacer push.
  - `firebase-config.js` y `firestore.rules` del repositorio llevan los valores reales. `fuente/construir_web.py` no los sobrescribe si existen.
- **Código de usuario de la DT:** `NoNYMRFvk4UoVEr4z9qscsxXXFI3`.
- **Cambio de reglas:** si cambian, hay que publicarlas en la consola de Firebase (Firestore → Reglas). Subirlas al repositorio no basta. Se escriben en una sola línea (el editor autocierra llaves).
- **Plantilla compartida:** genera el artifact (`fuente/construir_artifact.py`) y la web (`fuente/construir_web.py`); `web/cloud.js` hace de `window.claude` con Firebase. Antes de publicar el artifact, leer siempre su `data/banco.json` vivo y comparar.
- **Vestuario en la web:** `cloud.js` (assemble) añade a `bank.coaches` a todo miembro con perfil y nombre. Los amistosos van en el perfil de quien reta (`profiles/{uid}.j.amis`, últimos 10) y se juntan en `bank.amistosos`. `saveBank` no guarda `amistosos`, `sesClub`, `ejClub` ni `planClub` en `club/state`.
- **Compartido:** colección `shared/{uid}_{id}` {uid, k: 'ses'|'ej'|'plan', autor, ts, j}. `pushShared()` en `cloud.js` la sincroniza con las sesiones (con algún ejercicio), los ejercicios (con nombre y sin `borrador`) y la planificación de cada entrenador, en lote aparte. Llega como `bank.sesClub`, `bank.ejClub` y `bank.planClub`. Al meter un ejercicio en el banco se guarda con `orig` = id original; `inBank` también compara autor + título. Solo en la web.
- **Agenda:** `HORARIO_2627` en la plantilla es el horario de partida; si la DT lo edita, se guarda en `bank.horario` {desde, hasta, sin:[{d, h?, n}], g:[{id, dia, ini, fin, eq[], ent[]}]} (va en `club/state`). Funciones: `entrenos(desde, hasta)`, `sesDe(it)` (sesión propia o compartida con la misma fecha y equipo; `eqMatch` compara por partes separadas con «+»), `isMe(nombreHorario, nombreApp)` («Nico» = Nicolás Martí por prefijo). Prueba: `t5/agenda.py`.
- **Planificación:** `plan` en localStorage `smb-banco-plan` = {clave de entreno (fecha|id de franja): {foco, fases[], cont[], ts}}. Va en `users/{uid}/meta/state` (plan) y en `shared/{uid}_plan`. `planDe(it)` usa el propio o el de un compañero del mismo grupo. Vista: `planHTML()` (Sesiones → «Planificar»). Prueba: `t5/plan.py`.
- **Juego:** `LEVELS` (10), `BANCO_SEMANA` = 2 (tope por la fecha `alta`, que `saveBank` pone a los ejercicios nuevos en el banco), `duelLvl(k)` = k/2 redondeado hacia abajo (lo que suma el nivel en los duelos), `PODERES` (11, con `lv`), `playDuel` devuelve también `ev` [{i, k: 'azul'|'falta'|'penalti', s, r, bonus, need, gol}]; `evText` lo narra. `levelPerks(i)` lista lo que desbloquea cada nivel. Prueba: `t5/niveles.py`.
- **Partidos en directo:** colección `partidas/{id}` {a, b (uids), an, bn, pA, pB, estado, a0..a7 / b0..b7 = "jugada|charla|estrella", ts}. Campos planos porque `merge` es superficial. `SMB_CLOUD.match` = {me, create, update, listen}.
- **Motor v3:** `ATAQUES`, `DEFENSAS`, `JUG3`, `DIE3`, `POS_N` = 8, `posAtk(p)` (pares ataca a). `playDuel(A, B, seed)` devuelve {v: 3, a, b, ga, gb, P: [{p, at, oa, od, ra, rd, ta, td, res: gol|parada|fuera|perdida|robo|contraX, contra, ev, pw: [{s, t}], ga, gb}], pen, pens, win}. Plan = {at, de, desesp, o[8], charla, estrella, rand?}. Dados por posesión con `rng(seed|pa{p})` y `seed|pd{p}`: elegir después no cambia lo anterior. `planAzar` varía por posesión (`randPick`). `pzNorm` convierte pizarras antiguas. Directo: `openMatch` (v3); `openMatchV2` solo para repeticiones antiguas; `openLive` elige. Jornada: `openDuel3`. Simulación: `simeng.js` en el scratchpad.
- **Cofres y colección:** `ESTILOS` (45, con `r` de rareza), `RAREZAS`, `game.cofres` {n, keys}, `cofreGrant(key)`, `cofresSync()` (en `render`), `openCofre()`, `rollPremio()`, `game.col`, `game.estilo` {cel, efx, bal, pis, tit}; viaja en el perfil (`pj.estilo`) y llega en `bank.coaches[].estilo`; `estiloDe(nombre)`, `estStyle`, `estDark`. Prueba: `g3/flow.py`, `g3/jor.py`, `t5/mister.py`, `tests/live_test.py`. Fichas: `fichaSVG(item, i, x, y, team, gk)`, `rinkSVG(ficA, ficB)`, `TWEMOJI` (dibujos), `PLANETS`. Broma: `CAT.broma`, `bromaSVG(av)`. Info: `INFO` y `infoBtn(clave)`.
- **Lavado y efectos (10 oct):** capa CSS «Lavado B + C» al final del `<style>` (tokens `--fill`, `--shadow`, `--r-card`, `--font-game`; los bloques de juego se marcan por `#v-liga`, `#v-vestuario`, `.cofre`, `.misiones`, `.live`), luego `fx.css`. `goalFx(rink, lado, marcador, jugador, [x%, y%])` (también `SMB.goalFx`) hace sacudida, confeti, salto y vibración. Penalti: `openCofre` con `cfKeeperHead(entrenador)`, `CF_T`/`CF_R` (destino y rechace del balón), `CF_PIQUES`. Ojo: `.cf-goal > svg` (con `.cf-goal svg` el avatar anidado se estira). Capturas: `lav/audit2.py`, `fx/pen.py`, `fx/goal.py`.
- **Objetos y penalti (10 oct, tarde):** `FLU` (objetos Color en WebP 192 px), `FLU3D` (fichas e iconos 3D en WebP 112 px) y `fimg(clave, x, y, ancho, transform)`, que usa el filtro de sombra `#avds`; `propsSVG(av)` dibuja `av.mascota` y `av.mano` (CAT `mascota` y `mano`, grupo de VCATS `extras`). Penalti: `PEN_FREE_H` = 12, `PEN_PRICE` = 50, `game.penAt` (último gratis), `penFreeIn()`, `penNoticeHTML()`, `penBtnLabel()` y un temporizador que actualiza `[data-pencd]`. Assets de origen en `gen/assets` (`colw/`, `w96/`, `map.json`). Pruebas: `avq/gal.py`, `fx/pen2.py`.
- **Liga diaria:** sin servidor. Cada cliente deja en su perfil `pj.lgJoin` y `pj.lgs` {'temporada|jornada': {plan, poder, lvl, sq, est, ts}} (vía `SMB.ligaPublic` → `lgTouch`; solo se escribe la foto de la próxima jornada, así que las ya empezadas no cambian). Todos calculan los mismos resultados con `playDuel` y la semilla `lg|s|k|a|b`. La DT, al abrir la web, congela equipos y resultados en `bank.lg` {seasons, res} (club/state); de las temporadas viejas solo guarda marcadores. Funciones: `lgSeasons`, `lgFixtures` (método del círculo con semilla), `lgSnap`, `lgDuel`, `lgTable`, `lgNow`, `lgSync` (premios, cansancio y congelar), `renderLiga` con `ligaTab`. Constantes: `LG_START`, `LG_HOUR` = 22. Prueba: `lg/test_web.py` (con reloj falso de Playwright).
- **Plantilla:** `game.club` {squad, xi, tr {day, n, extra}, mk {day, list, bought}, venta, of, dia, log}; `clubOf()`, `clXI`, `clSummary` (atk, def, xi), `sqBonus` dentro de `playDuel` (`side.sq`), `sqOf(nombre)`, `clTrain`, `clPistaBonus` (en `finishPista`), `clFatigue` (al guardar un amistoso), `clMarket` (cada día, con semilla), `clubSync` (en `render`), `openClub(pestaña)`. En la web: `pj.club` en el perfil (resumen y venta, vía `SMB.clubPublic`), `bank.coaches[].club`, ofertas en `shared` con k `of` (comprador) y k `ac` (vendedor), `SMB_CLOUD.mk` {me, put, del}. `pushShared` no borra los de k `of` ni `ac`. No hace falta tocar las reglas de Firebase. Pruebas: `club/test_art.py` y `club/test_web.py`; `SMB.duel` para simular.
- **Nombres:** `renameCoach(uid, de, a)` (plantilla; DT) reescribe cada texto igual al nombre viejo en todo el banco (`renameDeep`) y marca `coaches[].nameSet`. En `cloud.js`: `shownName`, `adoptName` (el entrenador adopta el nombre si `nameSet` es mayor que su `smb-banco-nombre-dt`), `propagateNames` (la DT lleva al club el cambio propio si `profiles.nameTs` es mayor que `nameSet`), `renameLocal`. `setAuthor` marca `smb-banco-nombre-ts` cuando el cambio es del propio entrenador. Prueba: `rn/test.py`. Las pruebas web fijan el reloj en el 16 de octubre (si no, quien entra después del 19 no juega la temporada 1).
- **Alineación:** `game.club.lineup` {form, s[5]} (s[0] = portero; ids de jugador). `CL_ROLES` {G, C (wa .5, wd 1.4), A (1, 1), P (1.4, .5)}, `CL_FORMS` {rombo, cuadrado, ofensiva, defensiva: {roles, pos [x%, y%], ma, md}}. `clRoleRating(p, rol)`, `clBestRole`, `clLineup(c)`, `clXI(c)` → {gk, f, slots, roles, form} (rellena huecos con el mejor por puesto). `clSummary` pondera por puesto y suma el modificador de la formación. Vista: `alineacionHTML()` (pista SVG 100×125 con `.al-slot` en posición absoluta, portero en [50, 92]; `alSel` abre la lista); clics `[data-al]`, `[data-alform]`, `[data-alp]`. El manejador `data-clxi` sigue en el código, sin botón. Prueba: `al/test.py`.
- **Guardado automático de sesiones:** `sesAutoSave(now)` (con espera de 1,2 s; usa `commitSes`), `sesHasContent(s)`, `sesEd.fresh`; se llama al final de `renderSesStep`, en el input de los campos y en `visibilitychange` y `pagehide`. Prueba: `tec2/auto_test.py`. `t5/test.py` falla en el paso `data-dt-finde`, ya antes de este cambio (prueba antigua).
- **Técnica por categoría:** `CATS`, `TEC` {fundamento: {pre, ben, ale, inf: [...]}}, `tecList(f, cats)`, `catOf(nombre de equipo)`, `worksOf(t)` = contenidos + técnica (en filtros, búsqueda, selector de ejercicios y PDF). Campos nuevos: `t.tec`, `t.cats` y `plan[k].tec`. Validación: tipo y (fase o técnica). Prueba: `tec2/test.py`.
- **Pizarra a pantalla completa:** clase `.editor.board`; `setBoard(on)`, `drawBoard()` (barra `#bd-bar` y menú `#bd-sheet`, grupos `BD_GROUPS`), `bdState()`; `bdPortrait()` gira la pista (viewBox `-2 -2 54 104` y grupo `#cv-rot`, translate(50 0) rotate(90)); `svgPoint` usa la CTM de `#cv-rot`, así que las coordenadas guardadas no cambian. El antiguo `setBig` sigue en el código, pero ya no lo llama ningún botón. Prueba: `bd/test.py` (móvil); `t5/editor2.py` solo en escritorio.
- **Pizarra en el ordenador (20 oct, a petición de un entrenador al que el PC le resultaba lioso):** ya no hay barra de 18 herramientas en la ficha; en todos los aparatos se dibuja en la pizarra grande (pulsar la pista pequeña o «Dibujar el gráfico en la pizarra grande»). Con pantalla ancha y ratón (`bdWide()`, `min-width: 900px` y `pointer: fine`) sale el panel `#bd-panel` a la izquierda con todas las herramientas a la vista y con nombre, y no se pide pantalla completa al navegador. `#bd-empty` explica qué hacer con la pista vacía. Esc deja de poner cosas y, si ya estás en Mover, vuelve a la ficha. Los avisos del juego (cofres, liga) no salen mientras se edita una sesión o un ejercicio. Prueba: `art_pizarra_pc`.
- **Flechas por arrastre (20 oct):** pase, tiro, conducción y movimiento se hacen pulsando, arrastrando y soltando (`ed.drawing.live` con `path`; `arrowFromPath`: pase y tiro rectos, conducción y movimiento siguen el trazo simplificado). Un clic sin arrastrar pasa a modo dos clics (`ed.drawing.click`). `snapArrow` pega los extremos al borde del jugador o la bola más cercanos (a menos de 2,8). Una flecha recta elegida tiene un asa en el medio (`data-i="m"`) que la curva. Las asas se pueden arrastrar con cualquier herramienta. Ya no hay botón «Terminar flecha». `window.SMB.edDiagram()` devuelve el gráfico abierto (para las pruebas). Prueba: `art_flechas`.
- **Material del editor:** `MATERIALS`, `COLORED`, `ROTATABLE`, `matSVG`, `CONE_COL` en la plantilla; escala 2,5 unidades = 1 m.
- **Service worker:** las navegaciones se piden por URL (con la Request de navegación `fetch` falla y servía la copia guardada) y la instalación guarda con `cache: 'reload'`.
- **Nombre propio:** el editor solo fija el nombre del usuario si no tenía; al editar fichas del banco nunca (bug del 7 oct: validar una ficha de Lucas cambiaba el nombre de la DT).
- **Pruebas:** `tests/web_test.py` y `tests/prereg_test.py`, con `tests/fakefb.js`, servidos en local; `tests/live_test.py` (dos navegadores, directo de punta a punta, puerto 8767); en el artifact `t5/agenda.py` (también el horario de la DT), `t5/mister.py` (órdenes, cartas, pizarra, retos, misiones), `t5/amis.py`, `t5/editor2.py` (material, texto, rehacer, a medias), `t5/conos.py`, `t5/agenda.py`, `t5/plan.py` y `t5/niveles.py`.

- **Que todo quepa (20 oct):** la pizarra elige diseño por tamaño. Con 900 px de ancho y 560 de alto o más (`bdWide()`), panel a la izquierda; en tablets también, aunque sean táctiles. En un móvil en horizontal (`bdRail()`), las herramientas van en una columna a la derecha. En el resto, barra abajo. En ventanas de poca altura, el panel se compacta y se puede desplazar. Hay márgenes para el notch del iPhone en horizontal (`html` y las capas a pantalla completa con `env(safe-area-inset-left/right)`). Las rejillas usan `minmax(min(Npx, 100%), 1fr)` para no salirse en pantallas de 320 px. Entre 761 y 1060 px, la cabecera oculta el texto de la marca. En el móvil, las pestañas de la Liga bajan de línea. El penalti cabe en un móvil en horizontal. En el manifiesto, `orientation: any` (antes estaba fijado en vertical). Las pruebas del artifact se sirven con doctype y meta viewport, como en claude.ai (antes el móvil se emulaba a 980 px). Revisión de tamaños: `fuente/pruebas/revisar_pantallas.py`.

- **Revisión de ejercicios (21 oct):**
  - **Semáforo:** `checkTask(t)` devuelve {lvl: ok|warn|bad, items}. Comprueba que el ejercicio esté completo, que encaje con el tipo de tarea (toma de decisión entre 3c3 y 4c4 con oposición; técnico-táctico con oposición o una norma de elección; juego global con al menos 3c3), que la técnica sea de la categoría marcada, las preguntas (al menos dos, abiertas o de elección, con `RV_ABIERTA`), qué lee, la versión fácil y la difícil, normas cortas (≤6 y ≤30 palabras) y repetidos (`rvDup`: mismo título o misma posición de los jugadores).
  - **Mesa de la DT:** pestaña «Revisar» (`dtRevisarHTML`, `rvQueue`, `rvAction`). Juntan las propuestas del cuerpo técnico (`ejNuevos`) y las fichas del banco sin validar o sin clasificar. Acciones: validar, meter y validar, meter sin validar, devolver con nota, descartar y saltar. Teclado: ←/→, V, E, N.
  - **En el club (`club/state`):** `bank.notas` [{id, tid, autor, titulo, txt, ts}] y `bank.rvNo` {tid: ts}. Una propuesta devuelta sale de la cola hasta que su autor la guarda de nuevo (`ts` mayor que el de la nota) y vuelve como «corregida». Al meterla en el banco se borran sus notas.
  - **Lado del entrenador:** `#ed-rv` (semáforo en vivo, `edDraftTask` + `edRv`), `#ed-nota` (`edNota`) y el aviso en Inicio (`notasHomeHTML`, `[data-nota]`). Las notas están en `club/state`, que pueden leer todos los entrenadores, aunque la app solo se la enseña al autor.
  - **Pruebas:** `art_revisar` y `web_revisar`. Los límites por categoría (jugadores y superioridades por edad) están pendientes de que la DT valide la tabla.

- **Equipos y entrenadores (22 oct):**
  - DT → Cuerpo técnico, primera sección (`dtEquiposHTML`, `equiposMap`, `eqModal`). Los equipos salen del horario (`hzTeams` separa «+» y «,»).
  - El entrenador de un equipo es `bank.equipos[equipo]` si la DT lo ha fijado. Si no, el que más se repite en sus entrenos propios. Avisa de los entrenos propios que no coinciden con él.
  - Al cambiarlo se reescribe `ent` en los entrenos marcados. En los entrenos conjuntos se propone la unión de los entrenadores de cada equipo, y se puede editar.
- **Cuentas repetidas (22 oct):** en Acceso, una cuenta que espera acceso con el mismo nombre que una que ya lo tiene muestra un aviso (`.cl-twin`). «Descartar» la guarda en `bank.ocultos` (no sale ni cuenta como pendiente) y «Recuperar» la devuelve.
- **Quién prepara un entreno conjunto (22 oct):**
  - En los entrenos con varios entrenadores, `g.prep` guarda el entrenador que prepara la sesión o `'*turno'` (se turnan cada semana, en el orden de `ent`, según `semIdx`). Se elige en el modal del horario («Quién prepara la sesión») o desde «¿quién la prepara?» en Equipos.
  - `prepOf(it)` y `meToca(it, quien)`: al que no le toca no le cuenta como pendiente (agenda de Inicio, calendario, seguimiento). En su agenda sale «La prepara X», con un botón «Prepararla yo».

## App de jugadoras · Firebase (23 oct)

- Proyecto `smb-femenino` (Spark), Firestore en europe-southwest1, entrada con Google y con correo. `hockeysmb.github.io` está en los dominios autorizados.
- Administración: el código de usuario de la DT está en `femenino/firebase-config.js` (`SMBF_ADMIN`) y en `femenino/firestore.rules` (`isAdmin`). Para añadir otra persona, hay que ponerla en los dos sitios y volver a publicar las reglas.
- Las reglas se publican a mano en la consola (Firestore → Reglas).
- Cada cambio en `femenino/` sube la versión en `index.html` (`?v=`) y en `sw.js` (`VERSION`) para que los móviles se actualicen.

## App de jugadoras · diseño nuevo (23 oct)

Elegido por la DT en el lienzo «SMB Femenino · Opciones de diseño»: 1B, 2B, 3C (en su versión rediseñada), 4C y 5C.
- **Antes del entreno (1B):** `antesFlowView()`, `view = 'antes'`, una pregunta por pantalla (`WELL[].q` y `WELL[].o`, respuestas de 1 a 5), pasa sola al tocar (`data-fw`) y guarda al acabar (`saveAntes`). Los datos no cambian: `antes {sueno, fatiga, dolor, estres, animo}`.
- **Después (2B):** cinco niveles `NIV_RPE` (Paseo 1–2 … Al límite 9–10). Al tocar uno se guarda el valor bajo, que coincide con las anclas de la escala CR-10 (Muy duro = 7); «Afina» deja elegir el otro. Minutos con botones (`MINS`) u «Otro» con ±5. La carga sigue siendo esfuerzo × minutos.
- **Mi jugadora (4C):** personaje Avataaars con `femenino/lib/avatar.js`, que es una **copia** de `fuente/lib/avatar.bundle.js` (esta app no tiene paso de construcción). `puntos()` se calcula de lo respondido: +10 antes, +10 después, +20 semana, +15 si contesta la pregunta. **Nunca dependen de lo que contesta.** `NIVELES` (10), `ITEMS` (ropa, gafas, gorro, fondo y marco se desbloquean por nivel; piel, pelo y cara son libres). El personaje se guarda en `jugadoras/{uid}.av`, así que no hacen falta reglas nuevas. La evolución (gráficos y metas) está en esta misma pantalla.
- **Panel de la DT (5C):** `resumenView()` es la pantalla de inicio (pestaña «Equipo»). Muestra cuántas han respondido el día de entreno (o el último), cómo llega el equipo frente a lo normal (el equipo se trata como una jugadora: `teamDias`), el esfuerzo de la semana frente al mes (suma de cargas) y los avisos de `estado()`.
- **Diario de la semana (3C, opción 1 de la DT: sustituye a los objetivos):** `diarioView()`. `registros/{uid}/semanas/{lunes}` = {tiempo (1 tormenta … 5 sol), mejor, cambiar, compromiso, area, cumplida (del compromiso de la semana anterior: si / medias / no), ts}. Las semanas antiguas usaban `meta`, `obj` y `resp`: `compOf()` lee `compromiso` o `meta`. Se quitan la pantalla «Objetivos» de la DT, la colección `equipos` (ya no se lee) y la valoración de la DT (`valoraciones` ya no se escribe; se sigue borrando al borrar datos). En la ficha de cada jugadora la DT ve su diario; en el resumen, cuántas lo han escrito, el tiempo de cada una y cómo fueron los compromisos.
- **Escaleras del 1 al 10 (23 oct, tarde):** todas las escalas van del 1 al 10 con la misma escalera (`escalera()`): bienestar (10 = lo mejor) y esfuerzo (10 = al límite; sustituye a los cinco niveles). Lo de antes se guarda con `antes.esc = 10`; lo que no lleva `esc` es de 1 a 5 y `diez()` lo pasa a 1–10 (×2,25 −1,25) para medias, avisos, gráficos, tabla y CSV. Avisos en 1–10: llega mal ≤ 4,5; por debajo de lo normal en ella, 1,8 menos que su media; molestias ≤ 3.
- **Algo que contar antes del entreno:** último paso del flujo (`f-nota`), opcional, guardado en `antes.nota`. Lo lee la DT en la ficha («Hoy» y la tabla de 14 días), en el CSV y en el resumen («Lo que te han contado»). No cambia el semáforo.

## App de jugadoras · un solo grupo y mejoras sin coste (23 oct, tarde)

- **Un solo grupo «Femenino»** (`EQ = 'femenino'`): ya no se elige equipo en el alta ni se cambia en «Altas»; `activar` pone `acceso.equipo = 'femenino'` (las reglas siguen igual: la jugadora lee `equipos/femenino` si su `acceso.equipo` coincide).
- **Días de entreno** en `equipos/femenino` = {dias: días de la semana (0 domingo … 6 sábado), sin: fechas sin entreno}. Por defecto lunes, martes y jueves. La DT los cambia en «Altas». `entrena(cal, fecha)` decide si ese día se pregunta.
- **Respuestas de la DT** en `acceso/{uid}.resp` = {«d:fecha»: {t, ts}, «s:lunes»: {t, ts}}. La DT escribe `acceso` y la jugadora lo lee, así que no hacen falta reglas nuevas. La DT contesta desde la ficha («Lo que te ha contado» y «Su diario»); la jugadora lo ve en «Hoy» («Carlos te ha contestado», 14 días) y en su diario.
- **Avisos sin servidor:** los avisos automáticos necesitarían Cloud Functions, que solo existe en el plan de pago. En su lugar, la jugadora pone en su calendario avisos semanales, en los días de entreno, a la hora que elige: un archivo `.ics` (iPhone y otros) o enlaces de Google Calendar (uno por aviso), hasta el 30 de junio de 2027. Las horas se guardan en `localStorage` (`smbf-avisos`).
- **Bienvenida:** sale una vez por móvil y jugadora (`smbf-bienvenida-{uid}`) y también desde «Mis datos». Tiene tres pasos: instalarla, poner los avisos y cómo funciona.
- **Resumen de temporada** (DT, desde la ficha): `temporadaView()`, con cifras, mes a mes, gráficos, compromisos y «lo mejor». Se imprime o se guarda en PDF con `window.print()` (hay CSS de impresión).
- **Partidos (25 oct):**
  - Calendario: `femenino/partidos.json`, sacado a mano de la web de la Federación Madrileña (https://www.hockeypatines.fmp.es, ligas 4853 Sub-15 fem, 4836 Sub-17 fem y 4864 1ª Autonómica fem). Es público, sin datos personales. Se actualiza solo cada mañana (ver «Partidos de la federación, automático»).
  - La DT puede añadir otros partidos (amistosos, torneos), que se guardan en `equipos/femenino.extra`.
  - El día de partido, la jugadora ve la tarjeta del partido («Contar el partido» / «No juego»). Lo que cuenta va en `registros/{uid}/dias/{fecha}.partidos[id]` = {juega si/conv, min, rpe, visto, mejor, cambiar, cat, rival, ts}. Si ha jugado, además va una sesión `{tipo: 'partido', pid}` en `ses`, para la carga. «No juego» solo se recuerda en ese móvil (`localStorage`).
  - DT: pestaña «Partidos» (próximos, jugados y ficha de cada partido, con respuestas). Sus respuestas usan la clave `p:fecha:id` en `acceso/{uid}.resp`.
  - En la ficha de cada jugadora: «Sus partidos». En el resumen de temporada: partidos, minutos y cómo se ha visto. En el CSV: columnas de partido.
- **Estilo nuevo (25 oct, lo decide Claude por encargo de la DT):**
  - Look: fondo marfil cálido, granate del club con tonos suaves (`--blush`, `--peach`, `--sage`, `--lilac`), tarjetas sin borde con sombra suave (`--shadow`, radio 20) y títulos en Fraunces (Inter para el texto, Caveat para lo escrito a mano).
  - Menú de abajo flotante, con iconos (`ICON`, `ico()`).
  - «Hoy» empieza con un saludo (`.hero`) que dice qué toca hoy; «Después del entreno» sale recogido hasta pulsar «Ya he entrenado».
  - Todo el estilo nuevo está en la capa final del `<style>` de `femenino/index.html`.
- **Comparar jugadoras (DT):**
  - En «Equipo», el cuadrante (`cuadranteHTML`): en horizontal, cómo llega frente a lo normal en ella; en vertical, su carga semana/mes, con la línea en ×1,3. Cada punto lleva a su ficha.
  - En «Jugadoras», tarjetas (`pcardHTML`) con su personaje, su estado, la línea de sus últimas 8 respuestas sobre su franja normal, llega, carga y cuántos entrenos de 14 días ha respondido. Filtros: todas, para mirar y sin responder. La tabla sigue en «Ver tabla».

## App de jugadoras · antes y después del partido (25 oct)

- Cada partido tiene dos cuestionarios, una pregunta por pantalla (`mfSteps`, `mfView`, `draft.mf`, vista `mflow`).
- **Antes** (unos 40 s): las cinco de bienestar si ese día no se han contestado (se guardan en `antes` como siempre), ganas, nervios y confianza (1–10), cómo creen que irá (`ESPERA`), qué les importa más (`IMPORTA`, una) y en qué se van a fijar (texto). Se guarda en `partidos[id].pre = {ganas, nervios, confianza, espera, importa, objetivo, ts}`.
- **Después:** ha jugado o convocada, minutos (`PMINS`), esfuerzo, cómo se ha visto, disfrute (1–10), si ha conseguido lo que se propuso (`cumplido`: si / medias / no; solo si escribió objetivo y ha jugado), cómo se siente (`emociones`, hasta tres de `EMOC`) y tres textos (`mejor`, `cambiar`, `llevo`). Si ha jugado, la carga va a `ses` con `pid`.
- El «después» se puede contar al día siguiente: la tarjeta de ayer sale si tiene el antes hecho y falta el después. Se guarda en el día del partido (`x.fecha`).
- Día de partido sin el antes del día contestado: la tarjeta «Antes del entreno» no sale; lo cubre el antes del partido.
- Puntos: `PTS.partido` = 10 por el antes y 10 por el después. «Después» del entreno ya no cuenta las sesiones de partido.
- DT: la ficha del partido enseña medias (ganas, confianza, nervios, disfrute, cómo se han visto), repartos (qué les importa, cómo creían que iría, cómo se sienten, si lo consiguieron) y lo de cada una. En el estado de la jugadora salen como información las emociones negativas (`EMOC_MAL`) de los dos últimos días y llegar al partido con confianza 3 o menos.
- CSV: columnas nuevas del antes y del después.
- Sin reglas nuevas: todo va en `registros/{uid}/dias/{fecha}`.

## App de jugadoras · partidos en tarjetas (25 oct)

- Fuera listados en los partidos: `ticketHTML` (entrada con la fecha en un talón del color de la categoría) para los próximos, en fila que se desliza; `marcadorHTML` (resultado grande, ganado/empate/perdido y cuántas lo cuentan) para los jugados, en rejilla; `cromoHTML` para cada partido tal y como lo vivió una jugadora («Mis partidos» y «Sus partidos» en la ficha de la DT).
- Colores por categoría: tokens `--c15`, `--c17`, `--caf` (+ `-ink`), clases `.c15 .c17 .caf .cot` (`catCls`).
- La DT filtra los partidos tocando el balance de cada categoría (`A.pcat`, `data-pcat`).
- «Tus compromisos» en «Mi jugadora»: notas de colores con su sello (`.notes`).

## App de jugadoras · panel de la DT más visual (25 oct)

- «Equipo»: medidor de cómo llegan (con la marca de lo normal), anillos de respuestas y diarios, la carga de la semana; «Cada una» con el personaje de cada jugadora y un aro del color de su estado (insignia con el motivo principal); «Para mirar» con fichas cortas (`chipsHTML`); «Las cinco» de hoy frente a lo normal del equipo; burbujas con lo que han escrito; el partido de hoy o el próximo; 4 semanas, cuadrante y diario (tiempo y barra de compromisos).
- `estado()` guarda además un texto corto (`c`) y un icono (`ic`) por motivo. La carga baja ya no pone a nadie en «Atención»: sale como información.
- Ficha: cabecera con su personaje, motivos en fichas, cuatro cifras (`.kpis`), sus respuestas de hoy, «Últimas respuestas» como mapa de colores (`heatHTML`, últimas 8 respuestas) en vez de tabla, y el diario con su compromiso en nota.
- Prueba nueva `fem_dt`: un equipo inventado de doce jugadoras para ver el panel con datos (capturas en `_capturas/fem_dt/`).

## App de jugadoras · diario: cómo lo voy a hacer (25 oct)

- Debajo de «Lo que cambiaría», «Cómo lo voy a hacer» (`semanas/{lunes}.como`). La DT lo ve en la ficha como «Cómo lo hará».

## App de jugadoras · pestaña Partidos (25 oct)

- Pestaña nueva en el menú de la jugadora: calendario del mes (`partidosJView`) con los días de partido marcados por categoría, filtro de categoría (se recuerda en el móvil, `smbf-pcat`) y las entradas de ese mes o de un día. Arriba, «Te falta contar»: partidos pasados con el antes hecho y sin el después.
- Página de cada partido (`partidoJView`, `draft.part`): el antes solo se contesta el mismo día; el después, ese día o cualquier día posterior. Se guarda siempre en el día del partido. Al acabar, vuelve a la página del partido (`draft.mf.back`).
- Las entradas de «Próximos partidos» y los cromos de «Mis partidos» llevan a esa página (`data-pp`).

## App de jugadoras · lo importante y fichas seguidas (26 oct)

- «Equipo» tiene dos pestañas (`A.etab`): **Hoy** (cómo llegan, cuántas responden, cuántas cosas tienes por contestar; «Lo importante»; partido de hoy; «Cada una»; «Las cinco») y **Semana** (carga, diarios, compromisos cumplidos, 4 semanas, cuadrante y diario).
- «Lo importante» (`impHTML`): una tarjeta por jugadora que necesita algo, en orden de prioridad (`ordenadas`): revisar, atención, algo que contar (nota, emociones tras el partido, poca confianza) o algo por contestar (notas y partidos de los últimos 7 días sin tu respuesta, `porContestar`). La carga baja y el diario sin contestar no hacen a nadie «importante» (el diario sí suma en «Por contestar»).
- Ficha: arriba a la derecha «‹ 3/12 ›» y abajo «Siguiente: nombre». Deslizar a los lados en el móvil o las flechas del teclado pasan a la anterior o la siguiente, siempre en el orden de prioridad (`fichaVecina`). «← Equipo» o «← Jugadoras» según de dónde vengas (`A.from`).
- «Jugadoras» usa el mismo orden.

## App de jugadoras · cambiar partidos a mano (26 oct)

- En la ficha de un partido, la DT puede cambiar fecha, hora y resultado («Cambiar fecha, hora o resultado»). Se guarda en `equipos/femenino.cambios` = [{id, fecha, hora, res, ts}] (una lista: así se puede quitar un cambio con `merge`) y manda sobre `partidos.json` hasta que se quita («Volver a lo de la federación»). Los partidos añadidos por la DT (`extra`) se cambian directamente.
- `allPart` aplica los cambios (`conCambio`, deja `orig` con la fecha de la federación). Lo que contó cada jugadora se busca con `pdAt` (día del partido, la fecha original o cualquier día), así que mover un partido no pierde respuestas.
- Sin reglas nuevas: `equipos/*` ya lo escribe solo la DT y lo leen las jugadoras activas.

## Partidos de la federación, automático (26 oct)

- `.github/workflows/partidos-fmp.yml` ejecuta `fuente/partidos_fmp.py` cada mañana (y al cambiar el script). Si hay cambios, hace commit de `femenino/partidos.json` como «partidos-fmp». Por eso, antes de subir cambios, `git pull --rebase`.
- El portal de la federación lo pinta sidgad con JavaScript. El calendario de cada liga sale de un POST a `https://www.server2.sidgad.es/fmp/fmp_cal_idc_{idc}_1.php` con `idc`, y hay que mandar `Referer` y `Origin` del portal o devuelve vacío. Temporada 2026/27 = `temp` 41 (no hace falta para el calendario).
- Cada partido es un `<tr gamedate=…>`: el primer equipo juega en casa; el SMB es el club 428. Se guardan con id `s15-n`, `s17-n`, `af-n` (n = jornada), así lo que contaron las jugadoras no se pierde. El nombre del rival se deja como estaba si es el mismo equipo. Las jornadas de descanso no se guardan.
- Si una liga no se puede leer o salen menos de la mitad de partidos, se dejan los de antes. Prueba local con páginas guardadas: `python3 fuente/partidos_fmp.py --local CARPETA --seco`.
- Para la temporada 2027/28 habrá que cambiar los `idc` de `LIGAS` en el script (se ven en `fmp/fmp_ls_1.php`).
- La app vuelve a leer `partidos.json` al abrirse y al volver a primer plano. La DT puede cambiar un partido a mano y manda lo suyo (ver «cambiar partidos a mano»).

## Partidos más cómodos (26 oct)

- DT: pestañas «Próximos», «Jugados» y «Calendario» (`A.ptabs`; el calendario es el mismo `mesHTML` que el de las jugadoras, con `A.mes` y `A.cday`), balance por categoría como filtro, entradas en columna con quién ha contestado (`whoDots`: verde antes y después, ámbar solo antes, gris nada) en los de hoy y los de los últimos 10 días; los más antiguos, en marcador. «Añadir un partido» plegado.
- Ficha del partido (DT): «Quién ha contestado» con los personajes (tocar una que ha contestado lleva a lo que cuenta; una que no, a su ficha) y pestañas «Resumen» / «Lo que cuenta cada una» (`A.ptab`).
- Jugadoras: «Lista» o «Calendario» (se recuerda en el móvil, `smbf-pmodo`). Lista: te falta contar, hoy, 3 próximos y 4 jugados (con «ver todos»). Calendario: el mes compacto y debajo los partidos del día elegido (por defecto, el siguiente partido del mes).

## App de jugadoras · El reto (26 oct)

- Pestaña «Reto» (jugadoras y DT). Minijuego **«Patina y marca»** (`femenino/juego.js`, `SMBJuego.start`): tres carriles, se toca a izquierda o derecha (o flechas), rivales y conos quitan vida (3), bolas = +10 puntos y +1 moneda, portería cada 12 filas = gol (+100) si no vas por el carril de la portera; 10 puntos por segundo; cada vez más rápido. Todo sale de una semilla (`seed`): en un duelo las dos juegan la misma pista. Se pinta en una capa aparte (`.jg-ov`), fuera de `#app`, así que los `render()` no la rompen.
- Datos (Firestore, colecciones nuevas, **reglas nuevas**): `juego/{uid}` = {n, av, lv, adm, oculta, bolas, gastado, compras ['cat|valor'], estela, dias {fecha: mejor partida}, rec, partidas}; `duelos/{id}` = {a, b, seed, pa, pb, ts}. Las ven todas las activas y la DT; nada de bienestar. Cada una escribe su ficha (se crea al entrar, `jSync`). La puntuación la calcula el móvil: es un juego entre compañeras, no hay protección contra trampas.
- Monedas = la mitad de los puntos por responder la app + bolas recogidas − gastado (la DT, solo bolas). Tienda (`TIENDA`): estelas para el juego y ropa, gafas, gorros, fondos (`playa`, `neon`) y marco (`arcoiris`) para el personaje; lo comprado sale también en «Cambiar mi jugadora» (`itemOk` acepta siempre lo de la tienda).
- Liga de la semana: suma la mejor partida de cada día (lunes a domingo). Duelos: caducan a los 7 días; el aviso «X te ha retado» sale en «Hoy». La DT es «el jefe final».
- «Mis datos» → «No salir en la liga ni en los duelos» (`oculta`). Borrar los datos (jugadora o DT) borra también `juego/{uid}` y sus duelos.
- «Mis datos» ya no está en el menú: se entra desde «Mi jugadora».
- Prueba: `fem_reto` (equipo inventado de `fem_dt`, puerto 8771: el 8770 es el del artifact).

## El reto, más divertido (26 oct, tarde)

- Juego: regate (deslizar hacia arriba, flecha arriba o espacio: salta a la rival, +25), la portera se mueve y hay que leerla, potenciadores (imán, escudo, puntos dobles), combo (cada 6 bolas seguidas sube el multiplicador hasta ×5; se pierde al chocar o si para la portera), rivales que cambian de carril desde el nivel 2 (con flecha), nivel nuevo cada 25 s con otra pista (cole, pabellón de noche, atardecer, la gran final), sonidos con botón para quitarlos (`smbf-sonido`), temblor, confeti y puntos flotantes. `window.__jgDios` solo para capturas.
- Misiones del día (`MISIONES`, 3 al día iguales para todas, salen de la fecha) y premio por la primera partida del día según los días seguidos (`premioDia`). Se suman en `juego.premios`; las cumplidas, en `juego.mis` = {f, h}.
- Tienda: celebraciones de gol (`cele`), el texto que sale al marcar.
- La DT tiene su personaje del reto (botón «Cambiar» sobre el personaje, vista `avdt`): se guarda en `juego/{uid}.av`, con todo desbloqueado. Las jugadoras, desde ahí, van a «Cambiar mi jugadora» y vuelven al reto.
- Si las reglas del reto no están publicadas, Firestore niega `juego` y `duelos`: la pantalla del reto lo avisa (`J.sinReglas`) y los errores al guardar lo dicen claro. La versión de la app (`APP_V`, la `?v=` de `app.js`) sale en «Mis datos» y en «Altas». El Firebase falso imita la falta de reglas con `window.__sinReglasReto`.

## El reto: mascotas, corona y barba (26 oct, tarde)

- `femenino/mascotas.js` (`SMBMascotas`): 22 mascotas dibujadas en SVG, en cuatro rarezas (común, rara, épica, legendaria) con precio. Se compran como lo demás (`compras` 'mascota|id') y se lleva una (`juego.mascota`). Salen junto al personaje en el reto, la liga, los duelos, «Retar a…», «Mi jugadora» y patinando al lado en la partida (`mascotaSrc`). Ojo: la clase CSS es `msc chico`, no `mini` (ya existe `.mini` para otros botones).
- Tienda por secciones (`draft.ttab`): Mascotas, Personaje, Estelas, Celebraciones. Más ropa, gafas, gorro, fondos (`bosque`, `nieve`, `espacio`) y marco (`estrellas`).
- Corona: quien ganó la liga la semana pasada la lleva toda la semana (`campeona()`).
- Barba y bigote (`av.barba`, opción `facialHair` de los personajes): solo en el editor de la DT.

## El reto: cofres de mascotas (26 oct, noche)

- Las mascotas ya no se compran sueltas: salen de cofres (`COFRES`: madera 250, plata 600, oro 1.400 monedas) con las probabilidades a la vista. Las repetidas devuelven monedas (`REPE`). Garantías: tras 20 cofres sin épica, el siguiente trae épica (80 %) o legendaria; a los 60 sin legendaria, legendaria segura (`juego.sinEp`, `juego.sinLeg`, `juego.cofres`).
- La colección muestra las que faltan como silueta con «?». Al sacar una épica o legendaria nueva se guarda `juego.ultima` y sale en «Lo último que ha salido» (liga, 4 días).
- Cuentas: un jugadora muy activa gana unas 900 monedas a la semana; completar las 22 lleva meses, que es lo buscado.

## Buzón, después del entreno y un juego distinto cada día (26 oct, noche)

**DT**
- Pestañas: Equipo, Buzón, Jugadoras, Partidos, Reto. «Altas» está dentro de Jugadoras (botón arriba; si hay cuentas esperando, también sale un aviso en Equipo y un número en la pestaña Jugadoras).
- **Buzón** (`buzonView`, `itemsDe`, `buzonItems`): todo lo que escriben en los últimos 14 días (`BUZ_DIAS`): notas del antes y del después, partido (se fija en, mejor decisión, cambiaría, se lleva) y diario. Por contestar / Todo. Cada cosa: «Contestar» (abre preguntas rápidas `PREG` y la caja) o «Leído». «Marcar las N como leídas» aparece con más de 5 pendientes.
- «Leído» guarda `acceso/{uid}.resp[clave] = {visto: true, ts}` sin texto. La jugadora ve «Carlos lo ha leído» junto a lo que escribió (`vistoTag`). Las claves son las de siempre (`d:fecha`, `p:fecha:id`, `s:lunes`). No hacen falta reglas nuevas.
- `porContestar` sale ahora del buzón (14 días, también lo que «se fija en» antes del partido).
- Equipo · Hoy: tarjeta «Después del entreno» (cuántas lo han contado, esfuerzo medio frente a lo que suelen en el último mes, minutos, carga, el esfuerzo de cada una con su personaje, quién contó el antes y no el después y sus notas).
- «Carlos te ha contestado» enseña ahora también lo que escribió ella (`miTexto`).

**El reto**
- `femenino/juegos2.js` añade dos juegos: «Tanda de penaltis» (`SMBJuego.penaltis`: dos toques, dónde y a qué altura; la portera acierta cada vez más; 3 fallos) y «La portera» (`SMBJuego.portera`: paras tú, tres zonas, amagos desde el tiro 7; 3 goles). `SMBJuego.jugar({modo})` elige. Usan la semilla, como «Patina y marca».
- Juego del día: `SMBJuego.delDia(fecha)` rota patina → penaltis → portera desde el 26 oct. Es el mismo para todas. Las misiones del día salen de las de ese juego (`MISIONES[].m`; `'*'` vale para todos).
- La liga solo suma el juego del día. Récord por juego en `juego.recs` (`rec` sigue siendo el de patina).
- Duelos: guardan `modo` (el juego del día en que se retó); quien contesta juega ese.
- Límite: 3 partidas al día (`PARTIDAS_DIA`) contadas en `juego.jd = {f, n}`. Retar cuenta; contestar un duelo que te han mandado, no. La DT no tiene límite. Es un límite de la app (no de las reglas).
- Para jugar hay que haber contestado lo de hoy (`tocaHoy`): el antes del entreno (o el antes del partido si hay partido), el después a partir de la hora de su aviso (21:00 por defecto) y, en domingo, el diario. Si falta algo, el botón Jugar se apaga y salen botones para ir a contestarlo.

## Partidas compradas, después de ayer y más rigor en los avisos (26 oct, noche)

- Partidas: 3 gratis al día y hasta 2 más a 60 monedas (`EXTRA_MAX`, `EXTRA_PRECIO`, acción `comprarpartida`). Se guarda en `juego.jd = {f, n (jugadas), x (compradas)}`. Se paga al comprar.
- El después del entreno de ayer se puede contar hoy (`ayerHTML`, `draft.sesFecha`): el esfuerzo contado hasta 24 h después es igual de fiable (Phibbs y otros, 2017, adolescentes).
- `antes.seg`: segundos que tardó en contestar el antes. Si son menos de 6 y las cinco respuestas son iguales, la ficha lo marca como «Muy rápido» (solo información). Sirve para detectar respuestas sin pensar ahora que contestar abre el juego.
- Carga «Semana / mes»: ya no es aviso fuerte por sí sola. Por encima de 1,5 es «Atención» y pasa a «Revisar» solo si además llega peor de lo normal en ella (0,5 por debajo de su media). Entre 1,3 y 1,5 es información, salvo que también llegue peor. La investigación no ha demostrado que este cociente prediga lesiones ni que exista una «zona segura» de 0,8 a 1,3.

## Diario de cada día y juego sin límite (27 oct)

- **Diario diario.** Se guarda en `registros/{uid}/dias/{fecha}.diario = {tiempo (1 tormenta … 5 sol), mejor, cambiar, como, ts}`. Obligatorios: el tiempo y lo mejor. Da 5 puntos (`PTS.diario`).
- El **compromiso** sigue siendo semanal en `semanas/{lunes}`, pero ahora solo guarda `{compromiso, area, cumplida, ts}`. Los campos de semanas anteriores (tiempo, mejor…) se conservan y se siguen viendo.
- Pestaña «Diario» (antes «Semana», vista `semana`, `diarioView`): tira de la semana con el tiempo de cada día (`data-verdia` para ver otro día), formulario de hoy, compromiso de la semana y días anteriores. La respuesta de Carlos va con la clave `d:fecha`, la misma que las notas de ese día.
- DT: el diario sale en el buzón y en «Te ha contado» de la ficha. En Equipo · Semana, «Diarios» es el % de días escritos. El tiempo de la semana suma todos los días. El CSV lleva cuatro columnas de diario.
- **Juego:** sin límite de partidas. Para jugar hay que tener todo lo de hoy: el antes (o el del partido), el después a partir de la hora del aviso y el diario. Solo las 5 primeras partidas del día dan monedas por las bolas (`PARTIDAS_MONEDAS`); las demás cuentan para la liga, el récord y las misiones. `juego.jd = {f, n}`. Lo de comprar partidas se ha quitado.

## El después del partido, solo al acabar (27 oct)

- `postAbre(x)`: el día del partido, el después se abre a la hora del partido + 75 min (`POST_MIN`). Si no hay hora, se abre todo el día. Los partidos pasados están siempre abiertos y los futuros, cerrados.
- Mientras está cerrado no salen los botones «Contar el partido» ni «Ya ha terminado: contarlo»: sale «El después se abre al acabar el partido, a las HH:MM». `actions.postpart` también lo comprueba. Cambiar un después ya contado se puede siempre.
- El después del entreno no tiene hora (en «Altas» solo hay días), así que sigue abierto todo el día.

## Revisión del juego y diario de hockey (27 oct, mañana)

- **Fallo arreglado:** los partidos del día bloqueaban el juego a todas, porque la app enseña los partidos de todas las categorías y no sabe quién juega. Ahora `tocaHoy` no pide el antes del partido. En día de entreno pide el antes del entreno, aunque haya partido. Ese día la tarjeta del antes sale siempre en «Hoy», y el antes del partido también cuenta como antes. Luego pide el después a partir de la hora del aviso y el diario.
- Todas las partidas dan monedas. Se quitan `PARTIDAS_MONEDAS` y `juego.jd`; el campo puede quedar en documentos antiguos, pero no se usa.
- «La portera» es más fácil al principio:
  - el aviso pasa de 0,9 s a 1,1 s, el vuelo de 1,15 s a 1,3 s y el primer intervalo de 1,6 s a 2 s;
  - los amagos salen desde el tiro 9;
  - se ve la zona en la que estás y un círculo en la portería que marca a dónde va cada tiro.
- El diario es de hockey: «¿Qué tal hoy en el hockey?», con una línea que lo explica y ejemplos de juego.
- Prueba nueva `fem_juegos`: juega los tres juegos en un móvil hasta que se acaban solos y comprueba que se guardan.

## «Mi rincón» en el diario (27 oct)

- Campo opcional `diario.rincon` (máximo 500 caracteres), entre «Lo mejor» y «Lo que cambiaría»: lo que no ha ido bien o le ronda la cabeza. Solo lo lee la DT.
- La DT lo ve en el buzón, en «Te ha contado» de la ficha («Su rincón»), en el CSV y como aviso informativo «Su rincón» en «Lo importante» si es de hoy o de ayer (`estado`).

## Más mascotas y cofre de Halloween (27 oct)

- 11 animales nuevos en `mascotas.js`:
  - comunes: mosca, abejita, mariquita y ovejita;
  - raras: caracol, erizo y pulpo;
  - épicas: ballena, león y perezoso;
  - legendaria: medusa de neón.

  En total hay 33 normales.
- Mascotas de evento: llevan un quinto campo en `LISTA` (`'hw'`) y `EVENTOS = {hw: 'Halloween'}`. Las de Halloween son 8:
  - comunes: calabacita, murciélago y arañita;
  - raras: fantasmita y gato brujo;
  - épicas: momia y vampirito;
  - legendaria: rey calabaza.

  No salen en los cofres normales.
- `COFRES` admite `ev` y `hasta`. El «Cofre de Halloween» cuesta 500 y sale con probabilidades 50/30/15/5 hasta el 3 de noviembre de 2026; después desaparece de la tienda y quien tenga mascotas de Halloween se las queda. No cuenta para las garantías de los cofres normales. En la colección sale primero una sección «Halloween».
- Para otro evento (Navidad, por ejemplo): se añaden las mascotas con su código, el evento en `EVENTOS` y un cofre con `ev` y `hasta`.

## Orden nuevo de la app (27 oct, tarde)

- **Jugadoras.** Pestañas: Hoy, Diario, Partidos, Juegos y Mi mundo.
  - «Hoy» (`hoyView`) es una lista «Lo de hoy» (`.tarea`) con cada cosa y su botón: antes, partido, después, el entreno de ayer y el diario. Tiene un anillo de progreso y, si está todo, «Todo listo. ¡A jugar!». Debajo van las respuestas de Carlos, los retos y el próximo partido. El formulario del después sale debajo de la lista al abrirlo.
  - «Mi mundo» (`mundoView`, vista `yo`; la DT, vista `mundo`) tiene sus propias pestañas (`draft.ytab`): Mascota (`tamaHTML`), Personaje (`personajeHTML`), Tienda (`tiendaHTML`, que antes estaba en el reto) y Evolución (`evolHTML`, solo ellas). «Mis datos» se abre con el botón de arriba.
  - «Juegos» (`retoView`) se queda con el juego del día, las misiones, la liga y los duelos.
- **DT.** En Equipo · Hoy, «Lo importante» enseña 5 y un botón «Ver las N». «Cada una» se quita de ahí (ya está en Jugadoras). En Reto hay un acceso a «Mi mundo».
- **Dibujos 3D** en `femenino/img/`: Fluent Emoji de Microsoft (licencia MIT, `img/LICENCIA.txt`), con nombre en español. Se usan con `fx('nombre')`. El service worker sirve `img/` y `lib/` primero desde lo guardado.

## Tamagotchi de la mascota (27 oct, tarde)

- Se cuida la mascota que llevas puesta, en «Mi mundo · Mascota» (`tamaHTML`). Se guarda en `juego/{uid}.tama[id] = {h llenura, a ánimo, l limpieza (0-100), xp cariño, ts, jg {f, n}, mi {f, n}, pr}`. Las reglas de Firebase ya lo permiten (`juego` lo escribe cada una).
- `tamaDe(id)` calcula el estado al momento a partir de `ts`:
  - por hora baja la llenura 1,4, la limpieza 1,1 y el ánimo 0,9, más 0,8 por cada necesidad por debajo de 30;
  - de noche (22:00–7:30) baja a la mitad;
  - si la media está por debajo de 25 pierde 0,25 de cariño por hora; por encima de 70 gana 0,1.

  No muere ni enferma.
- Acciones:
  - comer: `COMIDA`, cuesta monedas;
  - jugar: `JUGUETES`, gratis, 5 al día, no de noche;
  - bañar;
  - mimos: tocándola, 10 al día suben ánimo;
  - premio diario por tener todo lo de hoy contestado: +20 ánimo y +10 cariño, se recoge con un botón.
- Cariño → etapas (`ETAPAS`): Recién llegada, Confiada, Amiga, Inseparable y Leyenda (con corona y brillo). La mascota crece un poco en cada etapa.
- Expresiones: `SMBMascotas.svg(id, cls, mood)` con `mood` 'feliz', 'triste' o 'dormido' (ojos, cejas, lágrima, boca, zzz).
- Quien no tiene ninguna mascota elige una gratis (perrito, gatito, conejito o hámster: `PRIMERAS`).
- Punto rojo en la pestaña «Mi mundo» si alguna barra baja de 30 (`tamaAvisa`).

## Juegos con Phaser (27 oct, tarde)

- Los tres juegos están ahora en `femenino/juegos.js` y usan el motor Phaser (desde el 28 oct, la 4.2.1; `femenino/lib/phaser.min.js`, licencia MIT en `lib/LICENCIA-phaser.md`). Se han borrado `juego.js` y `juegos2.js`.
- Phaser se carga la primera vez que se juega (`cargarPhaser`). Mientras tanto la capa del juego enseña «Cargando…». Está en el `SHELL` del service worker, así que funciona sin conexión.
- La lógica es la misma de antes, con la misma semilla, para que los duelos sigan siendo justos. Lo que cambia es el dibujo:
  - texturas propias: personaje en círculo, rival, portera, bola con brillo, portería con red, grada con público y bandas «SANTA MARÍA»;
  - dibujos 3D de `img/`: cono, imán, escudo, bolsa ×2, guantes y estrellas;
  - partículas (estela, chispas, confeti), animaciones, sacudida y destello.
- El marcador, las vidas, el sonido y «Salir» siguen en HTML (`.jg-ov`), y el campo es el lienzo de Phaser dentro de `.jg-cv`. Los toques y las teclas se escuchan en el contenedor y en `window`, como antes.
- La API no cambia: `SMBJuego.jugar({modo, avatarSrc, mascotaSrc, seed, estela, cele, titulo, onEnd})`, más `delDia`, `JUEGOS` y `ESTELAS`.

## Cambios del 28 oct (lo que pidió Carlos tras usarla)

- **Equipo · Hoy en tres bloques.** Dos botones, «Antes» (cómo llegan, media y lo normal) y «Después» (esfuerzo medio). Al tocar uno se abre debajo su detalle (`A.hb`): «Las cinco» con «Antes» y el después del entreno con «Después». Luego viene «A quién mirar», con tres como mucho; «Ver las N» despliega las demás (`A.impTodas`). «Las cinco» también está en la pestaña «Semana».
- **Buzón por jugadora.** La lista es una fila por jugadora (`.bzf`, con sus pendientes); al tocarla se abre su conversación (`A.bzU`) con «Contestar», «Leído» y «Marcar las N como leídas». El número del menú y el de «Por contestar» cuentan jugadoras, no mensajes.
- **Tarjetas de Jugadoras** (`pcardHTML`): cómo llega hoy frente a lo normal en ella, su compromiso de la semana con el sello, y su último partido. Ya no salen la carga ni lo que responde.
- **Monedas:**
  - Cada punto por contestar vale una moneda (antes, media).
  - Comida básica gratis, tres al día (manzana y zanahoria, `GRATIS_DIA`, contador `tama[id].gr`). Los caprichos cuestan y dan cariño extra.
- **Regalos de la DT.** Desde Jugadoras («Premiar», a una o a varias) o desde la ficha («Mandarle monedas»). Se elige cantidad (25, 50, 100 o 200) y se escribe un motivo obligatorio.
  - Se guarda en `acceso/{uid}.regalos = [{m, t, ts}]` (las 30 últimas) y suma en `monedas()`.
  - La jugadora ve una tarjeta en Hoy con el mensaje hasta que pulsa «¡Gracias!» (se recuerda en el móvil con `smbf-regalo-{uid}`).
  - Solo lo ven ella y la DT. No hacen falta reglas nuevas: `acceso` ya lo escribe la DT y lo lee la jugadora.
- **Habitación de la mascota** (`juego/{uid}.casa = {tema, m: {pared1, pared2, suelo1, suelo2, juguete}}`). Hay seis temas (`TEMAS`): Mi cuarto gratis; playa, bosque, nieve, espacio y vestuario SMB de pago. Los muebles van por hueco (`MUEBLES`, `HUECOS`) y uno de cada hueco es gratis. Lo comprado va en `compras` como `tema|id` y `mueble|hueco:id`. Se cambia con «Decorar».
- **Interacción con la habitación.** Al tocar la cama (o el sitio para dormir comprado), la mascota va andando y se echa la siesta: +4 de ánimo, tres al día (`tama[id].si`). El juguete hace que juegue, y los demás muebles se menean. Además, la mascota pasea sola por la habitación.
- **Juegos en Phaser 4.2.1:**
  - Por qué este motor: es la versión nueva del mismo motor, con el renderizado reescrito (más rápido en móvil) y la misma API.
  - Las jugadoras tienen cuerpo visto desde arriba (`sc.patinadora`: patines con zancada, camiseta, stick y cabeza), se inclinan al cambiar de carril y las rivales patinan.
  - Con el lanzamiento se mueve el stick; la portera se estira hacia el lado al que va y los guantes golpean en la parada.
  - Hay viñeta suave de cámara (solo WebGL) y objetivo de 60 fps.

## Navegación: atrás del móvil y «Mi perfil» de la DT (28 oct, mediodía)

- **Atrás y adelante** (`navSync`, `popstate` en `app.js`):
  - Cada pantalla es una entrada del historial del navegador, así que el gesto o botón «atrás» del móvil vuelve a la anterior en vez de cerrar la app.
  - La clave de pantalla es `navKey()`: la vista, más la conversación del buzón o el partido abierto. Lo necesario para volver a pintarla se guarda en `history.state.s` (`navSnap`).
  - Pasar de una ficha a otra con las flechas o deslizando no crea entradas: «atrás» vuelve a la lista.
  - Si un botón de la app lleva a la pantalla justo anterior, se retrocede en el historial en vez de apilar otra.
  - Con un juego abierto, «atrás» lo cierra y te deja en la misma pantalla.
  - `render()` ahora es `pintar()` + `navSync()`.
- **Cabecera** (`shell`):
  - El primer botón `← …` de una pantalla sube a la cabecera como `.hback`, grande (44 px) y siempre visible al bajar. Si hay historial retrocede de verdad; si no, va a donde dice.
  - A la derecha, para la DT, su personaje (`.hme`), con el número de cuentas que esperan el alta.
- **Mi perfil de la DT** (`view = 'perfil'`, `perfilView`): mandar monedas, altas y cuentas, días de entreno (`diasView`), su mascota y personaje, cambiar su personaje, datos de la temporada (`datosDtView`: CSV y borrar) y cerrar sesión.
  - «Salir» ya no está en las cabeceras.
  - Premiar y Altas ya no están en Jugadoras (en la ficha sigue «Mandarle monedas»).
  - Los días de entreno y los datos de la temporada salen de Altas y tienen su propia pantalla.
- **Jugadora:** «Mis datos» tiene su «‹ Mi mundo» y el partido su «‹ Partidos», en la cabecera.
- **Botones más cómodos para el dedo:** `.btn.small` y los selectores (`.seg`) pasan a 42 px de alto, y las flechas de la ficha a 44 px.
- **Pruebas:** `out(pg)` en `conf.py` cierra sesión esté donde esté (DT: Mi perfil; jugadora: Mis datos). `fem_dt` comprueba el atrás del móvil desde la ficha y Mi perfil.
- **Dibujos nuevos:** `img/llave.webp` e `img/archivo.webp` (Fluent Emoji, MIT).

## Entrenos de la semana y monedas de la DT (29 oct)

- **Equipo → Semana empieza con «Entrenos»** (`entrenosHTML`). Hay una tarjeta por cada día de entreno de la semana, con quién ha contestado (`entEst`):
  - verde: antes y después;
  - ámbar: solo uno de los dos;
  - gris: nada.
  
  Encima, el total de la semana; debajo, quién no ha contestado ningún entreno, con enlace a su ficha. Las flechas cambian de semana (`A.esem`, 0 = esta, negativo = anteriores). Los festivos salen aparte.
- **La DT se puede dar monedas** desde Mi perfil («Darme monedas»: +100, +500, +1.000, +5.000). Se guardan en `juego/{uid}.extra` y solo cuentan para ella (`monedas()`). No necesita reglas nuevas: `juego/{uid}` lo escribe su dueña.

## La DT, en cuatro pestañas (30 oct)

- **Menú de la DT** (`navA`): Equipo, Jugadoras (con el número del buzón), Calendario y Reto.
- **Equipo** (`resumenView`) es solo del equipo, en una página:
  - el último entreno, antes y después (tocarlo abre ese día del Calendario);
  - carga, diarios y compromisos;
  - las cinco, cómo llegan en 4 semanas y la carga media por jugadora y semana (`teamLoad` con `loadChart`);
  - el cuadrante y el diario de la semana.
  
  Ya no tiene pestañas Hoy/Semana ni «A quién mirar».
- **Lo de un entreno** está en `datosEntreno(ref)` (antes, las cinco y el después de ese día). Lo usan Equipo y el día del Calendario.
- **Jugadoras y Buzón** comparten pestaña. Arriba hay un selector Jugadoras / Buzón (`jbTabs`). «A quién mirar» (`miraHTML`) está arriba de Jugadoras.
- **Calendario** (`view = 'cal'`, `calView`; `'partidos'` sigue llevando aquí):
  - **Semana** (por defecto): cada entreno (`entTk`) y cada partido (`partTk`) en tarjetas, con quién ha contestado, el total de la semana, quién no ha contestado ningún entreno y los festivos. Las flechas cambian de semana (`A.esem`, también futuras) y hay un «Volver a esta semana».
  - **Mes** (`A.calt = 'mes'`): la cuadrícula del mes con entrenos (granate) y partidos (color de su categoría). Al tocar un día se ve lo de ese día.
  - Debajo, «Añadir un partido».
- **El día de un entreno** (`view = 'dia'`, `A.dia`, `diaView`):
  - antes y después del equipo;
  - quién ha contestado, con la cara de cada una (tocar abre su ficha);
  - las cinco;
  - lo que contaron antes;
  - el después con el esfuerzo de cada una y sus notas.
  
  Un partido abre su detalle de siempre, que ahora vuelve al Calendario.
- **Monedas en el Reto** (DT):
  - Tarjeta «Tus monedas» con un campo para darse las que quiera (`#darme-m`, hasta un millón de golpe).
  - «Mandar monedas a las jugadoras»: la cantidad se escribe en `#pr-m`, hasta 100.000, con atajos de 25 a 1.000.
  - Mi perfil se queda con altas, días de entreno, mascota y personaje, datos de la temporada y salir.

## Cuándo se puede jugar (30 oct, mediodía)

- **`tocaHoy()`** decide lo que falta para jugar:
  - **Días de entreno:** el antes, y desde la hora del después (`avPrefs().despues`, 21:00 por defecto) el después.
  - **Entreno de ayer** sin después: bloquea hasta contarlo.
  - **Partidos de hoy:** cada una contesta el antes o pulsa «No juego». Al acabar (hora + 75 min), quien no haya dicho «No juego» cuenta el después.
  - **Partido de ayer** con el antes hecho y sin el después: bloquea.
  - **El diario ya no bloquea.** Los días sin entreno ni partido se juega libre.
- **«No juego»** se guarda en `registros/{uid}/dias/{fecha}.nojuego = {idPartido: true}` (antes solo en el móvil) y se lee con `noJuega(x)`. La página del partido tiene «No juego este partido» y, después, «No jugué».
- **«No he ido» / «No fui»** al entreno: `registros/{uid}/dias/{fecha}.noent = true`. Cuenta como contestado el después (`despHecho`). La DT lo ve como «No entrenó» en el día del Calendario. No es un dato de salud: no dice por qué.
- No hacen falta reglas nuevas: `registros` lo escribe cada jugadora.

## Diario: hockey o una línea (30 oct, tarde)

- **`diaHockey(k)`** dice si es un día de hockey: hay entreno y no ha marcado «No he ido», ha contado una sesión, o ha contestado un partido. Si lo es, sale el diario de hockey de siempre.
- **Los demás días** sale «¿Qué tal el día?»: el tiempo más una línea opcional (cole, descanso, cómo está; hasta 200 caracteres).
  - Se guarda en `diario = {tiempo, linea, libre: true, ts}`. Da los mismos puntos.
  - Si ese día ha hecho hockey por su cuenta, «He hecho hockey hoy» cambia al de hockey (`draft.diaHk`).
- **La DT** lo ve como «Su día» en el buzón y en la ficha.
- **Por qué no es un diario de la vida diaria:** el consentimiento es para un diario de hockey, son menores, y la protección de la infancia pide que la comunicación entre entrenador y jugadora sea profesional. Decidido con la DT el 30 oct.
- **Prueba nueva:** `fem_diario` (viernes sin entreno y jueves con entreno; la DT lo ve en el buzón).

## Precios ×10 (30 oct, tarde)

- Por petición de la DT («las he mimado demasiado»), todo lo de la tienda cuesta diez veces más:
  - mascotas (`LISTA` en `mascotas.js`): las legendarias, 10.000–15.000;
  - cofres (`COFRES`): madera 2.500, plata 6.000, oro 14.000 y Halloween 5.000;
  - ropa, estelas, celebraciones, fondos y marcos (`TIENDA`);
  - temas y muebles de la habitación (`TEMAS`, `MUEBLES`).
- Las monedas por repetida (`REPE`) también suben ×10 para que el cofre siga compensando igual.
- **La comida no cambia:** la básica sigue gratis y los caprichos cuestan lo mismo, para que cuidar a la mascota no se haga cuesta arriba.
- Lo ya comprado se queda.

## Premiar con monedas o puntos (2 nov)

- **«Premiar»** (antes «Mandar monedas») elige qué se da (`A.prK`):
  - **Monedas** (`k: 'm'`, o sin `k` en los regalos antiguos).
  - **Puntos de nivel** (`k: 'n'`): suben su personaje y no dan monedas. Se suman en `ptsRegalo(acc)`, y la jugadora usa `ptsMias()` para su nivel. La DT los ve en el personaje de sus tarjetas y en su ficha.
  - **Puntos de liga** (`k: 'l'`): suman en la liga semanal del Reto.
- **Todos** se guardan en `acceso/{uid}.regalos` (las 50 últimas) con el mensaje, que solo ve ella.
- **Los puntos de liga** tienen que verlos todas, y la DT no puede escribir en `juego/{uid}` de otra. Por eso van en la ficha de juego de la propia DT: `juego/{uidDT}.bl = {uid: {lunes: puntos}}`. `semPts(d, lunes, u)` los suma con `bonusLiga`. Solo es el número de puntos; el mensaje no se ve. No hacen falta reglas nuevas.
- **Las cantidades** (premiar y «Darme») se escriben en un campo de texto que acepta el punto de los miles: 1.000 = 1000.
- **La jugadora** ve en Hoy «Carlos te ha mandado 50 puntos de nivel y 100 monedas» con el mensaje.

## Banco: meter una tanda de ejercicios de una vez (4 nov)

- **Para qué:** pasar al banco ejercicios de un manual de fuera (el primero, el Manual del Entrenador de Patinkid) sin meterlos de uno en uno.
- **Cómo lo hace la DT:** Dirección Técnica → «Pegar un código» → «O un archivo de ejercicios». Elige el .json, ve cuántos son nuevos y los fichas («Verlos antes») y pulsa «Meter los N en el banco». También vale pegar el JSON o un código `SMB5:` (el JSON en base64).
- **Formato:** `{v: 5, nombre, autor, tasks: [...]}`. Cada ejercicio es como los del banco y lleva `orig` (p. ej. `ptk-015-1` = Patinkid, pág. 15, primer ejercicio). `reviewLote(raw, out)` salta los que ya tienen ese `orig` en el banco: el mismo archivo dos veces no duplica.
- **Cómo entran:** `source: 'club'`, `author` = el `autor` del archivo (p. ej. «Patinkid»), `smb.validado: false` y `alta` de hoy (la pone `saveBank`). Salen en «Revisar» como «Banco · sin validar». El autor no es un entrenador, así que no da puntos a nadie.
- **Los archivos no van al repositorio:** son material de fuera del club y el repositorio es público. Se preparan aparte y se le pasan a la DT. La prueba `web_lote` usa una tanda inventada sacada del banco de prueba.
- **Manual Patinkid:** van por tandas. Tanda 1, Pase y control (50 ejercicios, bloque «Pases»). Faltan Conducción (bloque «Control stick-bola»), Disparo y regate («Tiros y remates»), los juegos de patinaje sin gráfico y las fichas de C.P. Alcobendas. Las preguntas, «qué lee» y fácil / difícil las propone Claude y las valida la DT.

## Liga: nombres con o sin tilde (10 nov)

- **Qué pasó:** la temporada 3 se congeló el 9 de noviembre con «Jorge Cosín». Esa noche Jorge entró desde un móvil nuevo (su `lgJoin` es del 9 a las 21:10) y su perfil quedó como «Jorge Cosin». `normName` comparaba letra a letra, así que en su móvil salía «Esta temporada empezó sin ti», no cobraba sus partidos y su equipo jugaba con la foto por defecto (`lgSnap` no le encontraba).
- **Arreglo:** `normName` (plantilla) y `norm` (`cloud.js`) quitan tildes, pasan a minúsculas y juntan espacios: «Jorge Cosín» = «Jorge Cosin» = «JORGE  COSIN». `renameCoach` deja cambiar solo una tilde (compara el texto exacto) y `renameDeep` cambia también las variantes.
- **Prueba:** al final de `web_nombres`, la temporada se reescribe con el nombre en otra forma y el entrenador tiene que seguir jugando.
- `web_cuentas` usa ahora el puerto 8776: con el 8766 fallaba a veces al pasar todas seguidas.

## Recreativa: cinco juegos arcade de hockey (10 nov)

- **`femenino/arcade.js`** (Canvas 2D, sin librerías, sin construcción): `SMBArcade.jugar({modo, avatarSrc, seed, titulo, cele, sonido, onEnd})`, `SMBArcade.JUEGOS`, `SMBArcade.MODOS`. Pone su propia capa (`.ar-ov`, estilos inyectados), pausa al cambiar de app, teclado, toques, deslizamientos y botones (`.ar-pad`). Todo sale de la semilla (`rng`).
  - `muro` «Rompe la defensa» (Breakout): vallas de un toque y defensoras de dos; detrás, la portería (gol = 100 × nivel); premios stick largo y vida. Resultado {puntos, bolas, goles, nivel, combo}.
  - `cruza` «Cruza la pista» (Frogger): 13 filas, medio campo para descansar, tres porterías que llenar; tiempo por vida. {puntos, bolas, goles, nivel}.
  - `conduce` «Conduce y recoge» (Snake): cada bola suelta suma una compañera a la fila; cada 5, un cono; bola de oro. {puntos, bolas, nivel, combo = largo de la fila}.
  - `invasion` «Invasión rival» (Space Invaders): tiras sola, un tiro cada vez; muros de conos; árbitro que cruza (premio). {puntos, bolas, eliminadas, nivel = oleada}.
  - `tetris` «Tetris de hockey»: bolsa de 7 con semilla, sombra de caída, giro con empujón, puntos 40/100/300/800 × nivel. {puntos, bolas, lineas, nivel}.
- **Jugadoras:** `index.html` carga `arcade.js` antes que `juegos.js`; `SMBJuego.jugar` manda estos modos a `SMBArcade` (con el sonido de la app). `SMBJuego.JUEGOS` tiene ahora ocho. `delDia`: hasta el 10 de noviembre, la rotación de tres de siempre; desde el 11, `patina, muro, penaltis, cruza, portera, conduce, tetris, invasion` empezando por `muro` (el 10 tocó `patina`). Misiones nuevas por juego en `MISIONES` (app.js). Las monedas siguen saliendo de `r.bolas`. `sw.js` (versión `smbf-20261110a`) guarda `arcade.js`.
- **Entrenadores:** Liga → «Recreativa» (solo en la web; carga `femenino/arcade.js` la primera vez). No da puntos ni monedas. El récord se guarda en `game.arc` {modo: puntos}, sube en el perfil como `pj.arc` y `cloud.js` lo copia a `bank.coaches[].arc`; cada ficha enseña tu récord y el top 3 (`arcTop`).
- **Pruebas:** `fem_arcade` (los cinco en un móvil hasta el final, con capturas en `_capturas/arcade/`) y `web_arcade` (la pestaña, una partida, récord en el perfil y top 3).

## Mi club y Ciudad deportiva: el incremental de las dos apps (12 nov)

Lo pidió Carlos: un juego incremental que les tenga metidos. Diseño: produce solo pero con tope (con entrar una vez al día basta), y lo que más lo hace crecer es lo que queremos que hagan. Sin avisos, sin ofertas que caducan, sin dinero real.

- **Jugadoras · «Mi club»** (pestaña nueva del reto, entre Liga y Duelos; `clubHTML` en `femenino/app.js`):
  - `juego/{uid}.club` = {n: [prefijo, nombre] (índices de `CB_PRE` y `CB_NOM`: el nombre se elige de una lista, sin texto libre), af (afición), tot (ganada en esta categoría), ts (último cobro), asc (ascensos), i: {pista, gradas, cantera, cantina, bus}}. Se crea la primera vez que abre la pestaña. No hacen falta reglas nuevas de Firebase.
  - Producción por hora `cbRate` = (40·pista + 90·gradas + 200·cantera) × (1 + 0,1·bus) × (1 + 0,25·ascensos). La taquilla (`cbTaq`) se llena en 8 h (+1 h por nivel de cantina, hasta 12).
  - Al cobrar (`actions.cbcobrar`) lo de la taquilla se multiplica por lo de HOY (`cbHoy`): día con hockey, ×1 más uno por el antes, el después y el diario (hasta ×4); día sin hockey, ×2, y ×4 si escribe la línea del día; la DT, siempre ×4.
  - La primera partida del día al juego de hoy adelanta la taquilla 2 horas (`terminar`).
  - Mejoras (`cbCoste`, `CB_INST`): cantera se abre con el club en nivel 5 y el bus en nivel 10. Al mejorar se cobra antes la taquilla sin multiplicar, para no perder nada.
  - Ascenso (`CB_META` = 150.000, 1,2 M, 8 M, 40 M de afición ganada en la categoría): Escuela → Regional → Nacional → OK Liga → Europa. Reinicia el club con +25 % para siempre. Simulado: quien contesta todo llega arriba hacia el día 130; quien contesta poco se queda en Nacional.
  - «Los clubes del equipo»: nombre del club, nombre de pila, categoría y nivel. Nada de bienestar. La afición no se mezcla con las monedas.
- **Entrenadores · «Ciudad deportiva»** (pestaña nueva en la plantilla, `openClub('ciudad')`, y tarjeta en Liga → Hoy; `ciudadHTML`, `cdClick` en la plantilla):
  - `game.club.cd` = {p (presupuesto), ts, i: {grada, tienda, gim, fisio, cantera, ojeo}, juv (lunes del último juvenil), conc (día de la última concentración)}. Va con el juego de cada uno; no sube al perfil.
  - Producción `cdRate` = 50·grada + 80·tienda por hora; taquilla de 8 h. Al cobrar se multiplica por el trabajo de la semana (`cdSemana`, de lunes a domingo): ejercicio nuevo (`ex:` en `game.log` o ejercicio suyo con `alta` de esta semana en el banco), sesión completa (`ses:`) y entreno en modo pista (`pista:`). De ×1 a ×4.
  - Ventajas, con tope: gimnasio (máx. 2) da un entreno más al día por nivel (`clTrainDay`); fisioterapia (máx. 3), +20 % de recuperación de forma por nivel (`clDays`); cantera (máx. 5), un juvenil cada lunes si hay sitio (`cdJuvenil`, desde `clubSync`; el primero, el lunes siguiente a construirla); ojeadores (máx. 2), un jugador más en el mercado por nivel (`clMarket`, desde el día siguiente). Concentración: 1.500 de presupuesto, toda la plantilla al 100 % de forma, una vez al día.
- **Pruebas:** `fem_club` y `web_ciudad` (con reloj falso: taquilla, tope, multiplicador, mejoras, ascenso, juvenil del lunes).

## El pabellón: la Liga por salas y «Mi club» dibujado (12 nov, mediodía)

Carlos pidió menos texto y más imagen: un pabellón por el que te mueves.

- **Entrenadores:** la Liga ya no tiene fila de pestañas. `ligaTab` empieza siempre en `'pabellon'` (`pabellonHTML`): un pabellón con salas, cada una un botón con su dibujo (`PB_ART`, SVG propios) y un aviso de estado (`pbEstado`).
  - Salas (`PB_ROOMS`): Pista → `hoy` (con Hoy, Calendario y Clasificación dentro), Vestuario → `equipo` (alineación y tarjeta de la plantilla), Sala de pizarra → `pizarra` (pizarra, poder y cofres; antes iba dentro de `equipo`), Gimnasio → `openClub('entrenar')`, Despacho → `openClub('mercado')`, Taquilla → `openClub('ciudad')`, Amistosos y Recreativa (solo web). La Sala de trofeos se quitó al eliminar la votación (12 nov).
  - Dentro de una sala, `pbCabecera` pone «← Pabellón», el nombre y una tira de miniaturas (`.pb-mini`) para saltar a otra sala. Los botones siguen llevando `data-lgtab` y `data-club`, así que el manejador de clics es el de siempre.
  - Ojo con CSS: `font: … var(--x, inherit)` no vale dentro de la abreviatura `font`; hay que poner peso, tamaño y familia por separado.
- **Jugadoras:** «Mi club» abre con el pabellón dibujado (`cbEscena`), que crece con las mejoras: tres tamaños según la pista, afición según las gradas, quiosco con la cantina, canteranas con la cantera, bus aparcado y una bandera por categoría; la puerta lleva la barra de la taquilla. Las instalaciones son fichas con dibujo en vez de filas.
- **Pruebas:** las que entraban a la Liga por pestañas pasan ahora por la sala (`web_liga`, `web_nombres`, `web_plantilla`, `art_plantilla`, `web_general`, `web_penalti`, `web_arcade`).

## Ilustraciones del pabellón (12 nov, tarde)

- Las nueve salas llevan una ilustración encima del dibujo a código: `fuente/web/pabellon/{pista,vestuario,pizarra,gimnasio,despacho,taquilla,amistosos,recreativa,trofeos}.webp` (960 × 640, unos 330 KB entre todas). Las generó Carlos con ChatGPT siguiendo el encargo que está en el proyecto (`claude/Encargo_libreria_imagenes_apps.md`); son suyas y no llevan texto ni personas reconocibles.
- `pbImg(art)` pone el `<img>` solo en la web (en el artifact se queda el SVG de `PB_ART`); si la imagen no carga, se quita sola y se ve el dibujo. `construir_web.py` copia la carpeta y `sw.js` las guarda para usarlas sin conexión.
- Vestuario, taquilla y despacho salieron con un granate más rojo: al optimizarlas se oscureció solo el rojo (×0,8) para igualarlas al resto.
- Para cambiar una sala: sustituir su .webp (mismo nombre) y volver a construir.
- **Fachada (12 nov):** en la web, la cabecera del pabellón es `pabellon/fachada.webp` (la parte de arriba de la fachada generada por Carlos) y el rótulo «Pabellón …» va dentro de su cartel. Si no carga, se ve la cabecera granate. El personaje salía descolocado porque `.pb-roof svg` también cogía el SVG del personaje: ahora es `.pb-roof > svg`.

## Fuera la votación de la semana (12 nov)

Carlos la quita: ya no se vota el ejercicio ni la sesión de la semana.

- **Qué desaparece:** la pantalla de votación (`semanaHTML`, `candEjHTML`, `candSesHTML`, `winnersHTML`, `voteBtn`), el módulo de votos de la plataforma (`votesApi`, `initVotes`, `castVote`, `voteFallback`, colección `votes`), proponer candidatos (`toggleCandEj`, `addCandSes`, `pickCandModal`, `newSemana`, `semWith`, `sem()`), el cierre de la votación (`closeVote`, «Votos del grupo»), la Sala de trofeos del pabellón, el aviso de votación en «Te toca» y en el teaser de Inicio, el punto rojo de la Liga por votos pendientes y la ayuda `infoBtn('votacion')`.
- **Qué se queda:** `bank.historial` **no se toca**. Es el histórico real de elegidos y de ahí salen los +25 puntos de club (`PTS_SEM.semana` en `clubLog`), así que los puntos ya ganados siguen contando. Como no se añaden entradas nuevas, no se pueden ganar más. `bank.semana` deja de leerse y escribirse; lo que haya guardado en Firestore se queda ahí sin usarse.
- **Palmarés:** `palmaresHTML` ahora sale dentro de Pista → Clasificación y lista todas las semanas (antes se saltaba la última, que la enseñaba `winnersHTML`). Si la sesión elegida está guardada, un botón abre su ficha (`data-wk="see-pal"`).
- **Panel de la DT:** la pestaña «Liga y votación» pasa a ser **«Liga»** (`dtTab === 'liga'`, `dtLigaHTML`) y solo tiene la jornada. `dtWeek` se queda con `finde`.
- **Sesiones:** «Proponer para la votación» pasa a ser «Mandar a la DT» sin más (`proposeSession`); el código `SMB4:` y `reviewSession` siguen igual, sin el botón de candidata.
- Si hubiera que recuperarla, es volver atrás el commit: no se ha borrado ningún dato.

## El vestíbulo: una sola ilustración (12 nov, noche)

Carlos no quería un edificio por plantas sino un vestíbulo en el que entras y decides a dónde vas. Pidió la ilustración a ChatGPT con el encargo del proyecto y salió a la primera.

- **La imagen:** `fuente/web/pabellon/vestibulo.webp` (768 × 1043, 47 KB). El original es 1024 × 1536; aquí va recortado por arriba y por abajo (40 px y 106 px de suelo vacío), de ahí la proporción `1024 / 1390` de `.vb-esc`. **Si se cambia la imagen hay que volver a medir `VB_Z`.**
- **Las zonas** (`VB_Z`): `[destino, nombre, estado, izquierda %, arriba %, ancho %, alto %, enElSuelo]`, medidas sobre esa imagen. Siete: las cuatro puertas (Vestuario, Pizarra, Gimnasio, Despacho), el arco (Pista), el mostrador (Taquilla) y la máquina recreativa. La vitrina de trofeos es decorado.
- **Accesible a propósito:** ninguna zona baja de 56 px de lado en un móvil de 390; todas en la mitad de abajo, donde llega el pulgar; son `<button>` de verdad con `aria-label` que incluye el aviso; el rótulo va en una pastilla opaca encima de la ilustración (no dibujado en ella) y **debajo hay una rejilla de pastillas (`.vb-chips`) con el nombre entero y el aviso**, que es la vuelta atrás si la imagen no carga (`onerror` pone `.vb.sin`, que esconde la escena) y la salida para quien tenga la letra grande. El tamaño del rótulo va en `clamp(... vw ...)`: escala con la escena, no con la letra del sistema; el texto de las pastillas sí escala.
- **Amistosos ya no es sala:** está dentro de Pista, como cuarta pestaña (`PB_DE.amistosos = 'hoy'`). Si hay amistosos nuevos, el aviso sale en Pista.
- En el artifact (sin `SMB_CLOUD`) sigue la rejilla de salas de siempre (`PB_ROOMS`, `PB_ART`).
- **Pruebas:** cada zona sale dos veces (escena y pastilla), así que los clics por `[data-lgtab=...]` y `[data-club=...]` van con `.first`. Para Amistosos hay que entrar antes por Pista.

## Las 41 mascotas, ilustradas (12 nov, noche)

- `femenino/img/mascotas/<id>.webp` (256 × 256, unos 9 KB cada una, 364 KB en total): las 41 mascotas de `LISTA`, generadas por Carlos con ChatGPT, recortadas al contenido, a la misma escala y apoyadas abajo (script `mascotas.py` del cuaderno de trabajo: limpia el borde semitransparente, recorta, escala a 92 % de alto y centra).
- **Cómo se usan:** `SMBMascotas.svg()` sigue devolviendo el mismo `<svg>` con las mismas clases, pero ahora lleva dentro `<image class="msc-foto" href="img/mascotas/<id>.webp">` encima del dibujo de siempre, que va en un `<g class="msc-dib">`. Cuando la foto carga, su `onload` quita el dibujo; si falta o falla, el dibujo se queda. **No cambia ni el tamaño ni la maquetación.**
- **Estados:** solo hay `normal`. Los demás se hacen con CSS sobre la foto (`.msc.m-triste`, `.m-sucio`, `.m-dormido`); las «z» de dormir se siguen dibujando en el SVG, fuera del grupo que se quita. Cuando lleguen `feliz`, `triste`, `dormida` y `sucia`, basta con cambiar el `href` a `<id>_<estado>.webp`.
- El service worker las guarda al verlas (`/img/` es primero lo guardado), así que no hace falta meterlas en `SHELL`; sí hay que subir `VERSION` a mano al tocar la app de jugadoras.

## Accesibilidad y contraste (13 nov)

Primer bloque de la revisión de diseño (`claude/Critica_diseno_apps_nov2026.md` y `claude/Soluciones_diseno_apps_nov2026.md`, en el proyecto).

- **Objetivos táctiles:** `.btn` a `min-height: 44px`, `.btn.small` y `.chip` a 40, y `.info-b` se ve de 24 px con una zona táctil de 44 por un `::after` invisible. Las listas de la DT crecen unos 60 px; es lo que cuesta.
- **Contraste:** `--muted` pasa de `#776d70` a `#635a5d` (5,9:1 sobre el fondo gris; antes 4,4:1, por debajo del mínimo). **Ojo:** los colores se declaran dos veces, en la línea ~11 y en el bloque del «lavado» de octubre (~1014). **Manda el segundo.** Hay que tocar ese.
- **Modo oscuro:** el acento (`--accent`) sigue siendo rosa para el texto, que es lo correcto (el granate puro sobre negro da 1,6:1), pero los botones rellenos usan ahora `--fill-accent`, que en claro es el granate de siempre y en oscuro `#a12c3e` con un filo claro para que se vea la forma. Así el botón principal vuelve a ser del club.
- **Pendiente de decidir:** los diagramas de los ejercicios siguen en blanco en modo oscuro porque `--g-paper` no se redefine. Cambiarlo obliga a forzar el modo claro al generar el PDF.
- `tcard` ya no pinta la etiqueta «Pendiente»: solo tenía sentido para la DT y salía en las 27 tarjetas del banco. Sigue en Revisar.
- **Cuadrante de carga del femenino** (`cuadranteHTML`): los rótulos de las cuatro zonas se han sacado del SVG a una leyenda (`.quad-leyenda`) y los puntos que caen a menos de 28 px se separan con un relajamiento de hasta 80 pasadas. Es un empujón a propósito: el cuadrante dice en qué zona está cada una, no su valor exacto.

## Revisión de diseño: segundo bloque (13 nov)

De `claude/Soluciones_diseno_apps_nov2026.md`. Tres cosas de la crítica se retiraron al mirar el código: el autorrelleno de la sesión ya existía (`prefill`), las mayúsculas de los botones del juego son una regla a propósito (`#v-liga .btn.primary`) y el fondo blanco de los diagramas también («colores del libro, iguales en los dos temas»).

- **Inicio** (`renderHome`): orden nuevo — saludo, **un solo aviso**, próximo entreno, la semana, las tres acciones, primeros pasos y por último el juego. Los avisos se juntan en un array por urgencia (DT, notas, borradores, cofre) y los que no salen van detrás de un `<details class="avisos-mas">`. Los tres contadores de juego (`.hchips`) se van del saludo: ya están en el cartel del pabellón y en el perfil.
- **Editor de sesión:** los seis campos de cada bloque van dentro de un `<details class="ses-det">` (`detallesHTML`), con el resumen diciendo cuántos están puestos y la primera línea. `sesEd.det` recuerda cuáles has abierto mientras editas. Encima del carrusel de pasos, «Paso N de M» (`.paso-de`).
- **Panel de la DT:** «Cuerpo técnico» se parte en cuatro subpestañas (`dtSub`: equipos, seg, acceso, vest). **Cuidado:** lo que antes estaba todo en la misma página ahora hay que ir a su subpestaña; `goDT(tab, sel, open, sub)` acepta la subpestaña, y los botones `data-dtgo` la llevan detrás de dos puntos («equipo:acceso»). Las pruebas que daban acceso pulsan `[data-dtsub="acceso"]` antes.
- **«Qué puedes hacer»** desaparece: eran doce pastillas iguales que repetían las pestañas. Quedan tres atajos en «Te toca» y una fila «Lo de siempre».
- **Ejercicios:** la fila de tipos de tarea (`#f-tipo`) se desliza en horizontal en vez de envolver en tres filas; la tarjeta pierde la etiqueta de categoría (en «Del club» la categoría ya la filtras arriba) y junta material y fases en una línea. `diagramSVG(dg, label, {mini:true})` pone la clase `.dg-mini`, que engorda los trazos por valor de `stroke-width`: **si cambia un grosor en `ringSVG`, `arrowSVG` o `itemSVG`, hay que cambiarlo también en ese bloque de CSS.** Pantalla de 4.359 a 3.631 px.
- **Vestuario:** `clubTeaserHTML()` solo sale si no hay alineación (sin nombre puesto). Antes salían las dos y repetían ataque, defensa, Entrenar y Mercado.
- **Tira de salas** (`.pb-mini`): cada miniatura lleva su nombre debajo (`.pm-fig` + `.pm-n`).
- **Queda sin hacer:** la ficha del ejercicio a pantalla completa, la pista de la alineación con las esquinas de los diagramas y el párrafo de instrucciones de la alineación.

## Sistema de diseño (16 nov)

Las dos apps comparten paleta, tipografía y forma. El archivo es **`fuente/sistema.css`** y es el único sitio donde se tocan los colores.

- **App de entrenadores:** `construir_web.py` y `construir_artifact.py` pegan el archivo dentro de la página (`fuente/app/estilos/base/01-base.css`), donde pone la marca `@sistema` (un comentario de CSS al principio del `<style>`).
- **App de jugadoras:** el build lo copia a `femenino/sistema.css`, que `index.html` carga con un `<link>`. La app sigue sin paso de construcción: el archivo está publicado en el repositorio, y si alguien lo cambia a mano funciona igual.
- **Cada app conserva sus nombres de variables** (`--bg`, `--accent`, `--good`…) y los apunta a los del sistema (`--smb-granate`, `--smb-bien`…). Así hay una sola paleta sin reescribir cientos de reglas.
- **Cuidado con los comentarios:** los de CSS no se anidan. Escribir `/* @sistema */` dentro del comentario de cabecera de `sistema.css` cortaba el comentario en seco y rompía todo el bloque de tokens. La marca se nombra sin los delimitadores.
- **El granate del club es `#681825`.** La app de entrenadores había derivado a `#7a1f2e` en el «lavado» de octubre; ahora las dos usan el del escudo, el de las ilustraciones y el de la app de jugadoras.
- Los mínimos para el dedo (`--smb-tocar` 44 px, `--smb-tocar-fila` 40 px) y los colores del dibujo de Oller también salen de ahí.

## Ficha del ejercicio, pista de la alineación y mayúsculas: nada que hacer (16 nov)

Al ir a tocarlos resultó que estaban bien, y queda apuntado para no volver a intentarlo:

- **La ficha del ejercicio ya es una capa a pantalla completa:** `.detail` es `position: fixed; inset: 0` con `role="dialog" aria-modal="true"` y bloqueo del scroll del cuerpo. En una captura de página entera parece que la lista sigue debajo, pero no es lo que se ve en el móvil.
- **La pista de la alineación es azul fuerte (`#3f86c8`) a propósito:** las fichas de los jugadores son blancas y necesitan ese contraste. Es la pista del juego, no el diagrama de un ejercicio.
- **Las mayúsculas de los botones principales de la Liga** las pone `#v-liga .btn.primary`, junto con el relieve y el color vivo. Es la frontera entre el trabajo y el juego.

## Formularios (16 nov)

Pasada sobre los campos de las dos apps, encima del sistema de diseño.

- **Las etiquetas dejan de gritar.** `.ses-f` iba en mayúsculas, con letra espaciada, peso 700 y en granate: pesaba más que el propio campo. Ahora va en minúscula, peso 600, en `--muted`.
- **Ningún campo por debajo de 40 px.** Los `input` y `textarea` del editor pasan de 40 a 44; los `select`, que se quedaban en 39, al mínimo de fila. Sale de `--smb-tocar-fila`.
- **El foco se ve.** Antes el foco quitaba el `outline` y dejaba un borde de 1 px. Ahora hay un aro de 3 px en `:focus-visible` (solo para quien va con teclado) además del borde.
- **El teclado del móvil:** `autocapitalize`, `autocomplete` y `enterkeyhint` en los campos del editor de sesión. En la app de jugadoras lo pone `tecladoMovil()` al final de `render()`, sobre los `textarea` e `input[type=text]` que no lo traigan: son muchos y campo a campo se habría quedado a medias.
- Los cinco objetivos de la sesión dicen que son opcionales, en vez de dejar cinco cajas vacías con pinta de obligatorias.

## El espacio de cada entrenador (16 nov)

`openCoach(nombre)` abre una capa (`#espacio`, igual que `#detail`) con lo de esa persona junto: sus equipos (del horario), cómo va en la liga, sus sesiones compartidas y sus ejercicios del banco.

- **No comparte nada nuevo:** `bank.sesClub` y los ejercicios del banco ya los veía todo el cuerpo técnico. Aquí solo se juntan por persona.
- Se entra desde cualquier sitio donde salga un nombre con `data-coach="Nombre"`: la zona **Equipos**, la lista de Cuerpo técnico de la DT y la clasificación de la liga.
- `espName` guarda de quién es el espacio abierto; `closeCoach()` solo suelta el scroll del cuerpo si no hay otra capa abierta.
- **Lo que NO entra aquí:** los entrenos sin preparar. Que la DT vea quién va retrasado es seguimiento; que lo vean los compañeros entre ellos es otra cosa, y no se ha decidido.

## Zona «Equipos» (16 nov)

Carlos dijo que el espacio del entrenador estaba demasiado escondido, así que es una zona de la barra de abajo, la cuarta: `ZONES` pasa a seis y `renderEquipos()` la pinta.

- Dos pestañas (`eqTab`): **Equipos** (los del horario, sin los de porteros) y **Entrenadores** (quien sale en alguna franja).
- `openEquipo(t)` reutiliza la capa `#espacio`: cuándo entrena, quién lo lleva y las sesiones compartidas de ese equipo. `espName` se pone a `null` para que `drawCoach()` no lo repinte encima.
- `eqSigla(t)` saca las iniciales para el escudete: «Prebenjamín A» → PA, «Senior Fem» → SF. Antes cogía las dos primeras letras y todos los prebenjamines salían «PR».
- **La barra tiene seis botones.** En pantallas de 320 px los rótulos se cortaban: por debajo de 370 px la letra baja a 10 px y el relleno lateral a 4. Si algún día entra un séptimo, no cabe: habría que agrupar.

## Plantillas y partidos dentro del equipo (16 nov)

`openEquipo(t)` pasa a tener tres pestañas (`eqSub`): **Plantilla**, **Partidos** y **Entrenos** (lo que había antes: horario, entrenadores y sesiones compartidas).

**Plantilla.** Quién está en cada equipo, en `bank.plant` = `{ "Benjamín A": [{n, a, p, nt}, …] }`: `n` nombre, `a` año, `p` 1 si es portero, `nt` una nota corta del listado. Va dentro de `club/state` como cualquier otro campo del banco, así que lo escribe solo la DT y lo lee cualquier miembro; no hizo falta tocar las reglas de Firestore.

- **Los nombres nunca van al repositorio.** Son menores y el repositorio es público: viven solo en Firestore. Se importan desde el panel de la DT (Equipos → Plantillas), pegando el `.json` o eligiendo el archivo. El archivo con los nombres de verdad se le pasa a Carlos por el chat, no por aquí; las pruebas usan nombres inventados.
- `plantImportar()` limpia lo que entra (acepta `n`/`nombre`, `a`/`año`, `puesto: "portero"`), avisa de los equipos que no están en el horario y pide confirmación antes de sustituir.
- `tambienEn(nombre, salvo)` cruza las plantillas por nombre: así la ficha de una jugadora de Infantil A dice que también está en Sub15.
- **Sub13 y Sub15 no tienen franja propia** en el horario (salen de Alevín e Infantil), así que `renderEquipos()` y `openEquipo()` admiten equipos que solo existen en la plantilla, con el rótulo «Sin franja propia: sale de otros equipos».
- `eqSigla('Sub15')` → «15», no «SU».
- Las clases son `jg-row`/`jg-list`/`jg-ini`/`jg-txt`: `pl-row` y `pl-list` ya eran de la planificación y se pisaban.
- La ficha del jugador (`jugadorModal`) enseña de momento el año, el puesto y en qué otros equipos está. **Las anotaciones (deportivo, asistencia y actitud) no están hechas**; necesitan una colección aparte y reglas nuevas de Firestore, porque en `club/state` solo escribe la DT.

**Partidos.** La app de entrenadores lee `femenino/partidos.json`, el mismo que llena `fuente/partidos_fmp.py` para la app de jugadoras. `PART_EQ` traduce la categoría de la federación al equipo del horario: Sub-15 → Sub15, Sub-17 → Sub17, 1ª Autonómica → Senior Fem.

- De los otros quince equipos **no tenemos el calendario**: falta el enlace de su competición en la federación. La pestaña lo dice en vez de salir vacía.
- `construir_web.py` copia los dos `partidos.json` a la carpeta de salida cuando no es la raíz, para que las pruebas los encuentren.

## El robot de los partidos, después del cambio de portal (16 nov)

La federación cambió el portal el **28 de octubre** y el robot llevaba desde entonces sin traer nada: salía en verde cada día porque el script, si no puede leer, deja los partidos de antes. El archivo se quedó con fecha del 28 y nadie se enteró. **Un workflow en verde no quiere decir que haya hecho su trabajo**; si vuelve a pasar algo así, lo que hay que mirar es `actualizado` dentro del json.

Lo que había cambiado: el portal es ahora una aplicación de JavaScript (`new_portal`) que pide los datos a `api.sidgad.com` con un token suyo. Pedirle algo a esa API sin el token contesta `INVALID TOKEN`. **No usamos ese token: es una credencial del portal, no nuestra, y acabaría publicada en un repositorio público.**

Pero el endpoint de siempre (`fmp/fmp_cal_idc_{idc}_1.php`) **sigue vivo**: lo único que le faltaba era la cookie de sesión. Así que el script hace dos cosas, por este orden:

1. **Camino corto:** abre la portada para coger la cookie y pide el calendario a ese endpoint. Es lo que funciona hoy y tarda segundos.
2. **Reserva:** si el corto no contesta, abre con Chromium la misma página pública que ve cualquiera (`?liga=NNNN&vista=calendar`) y lee la tabla `tr.sidgad-calendario-partido`. Ojo: hay que esperar a que las filas **existan**, no a que sean visibles — `wait_for_selector` las quiere visibles y en frío van dentro de un contenedor oculto; por ahí se perdió un intento entero.

Las dos vías devuelven lo mismo y `nuestros()` reparte por equipo.

**Los identificadores de las 17 competiciones de 2026/27** están en `LIGAS` (los saqué del portal uno a uno). De ellas, 14 tienen equipo nuestro; Micro XS, Juvenil y 2ª Autonómica masculina no.

**El reparto por equipos.** En la federación somos «STA Mª LA BLANCA A», «B», «C»… y la letra depende de la competición: la A de Benjamín 1ª es nuestro Benjamín A, pero la C de Benjamín 2ª es el Benjamín C. Esa tabla está a mano dentro de `LIGAS` y **es lo más probable que esté mal**; el script avisa en el log de cualquier equipo del SMB que no sepa colocar («no sé de qué equipo nuestro es»).

**Dos ficheros de una sola lectura:**

- `femenino/partidos.json`: solo Sub-15, Sub-17 y 1ª Autonómica, con **los mismos campos y los mismos identificadores de siempre** (`s15-3`, `af-2`…). Las jugadoras tienen guardado lo que contaron de cada partido con esa clave: si cambia el identificador, se quedan huérfanos. No tocar.
- `partidos.json` (raíz): todos los equipos, con `eq` y `pista`, para la app de entrenadores.

**Lo que no sabemos distinguir.** La federación pone `0-0` en el calendario tanto en un empate a cero de verdad como en un partido que no se ha jugado (el Infantil A del 14 de noviembre, aplazado, sale 0-0). Ese endpoint **no trae el estado** del partido (lo comprobé: el robot imprime «Estados que trae la federación» y sale «(sin estado)»), así que no hay forma de separarlos desde ahí. En el portal nuevo sí se ve (FINAL / PREVIA), pero habría que abrir el navegador para cada competición y no compensa por un partido de 216. Si algún día molesta, la pista probable es el enlace `fichapartido_NNN`, que seguramente solo está en los jugados.

**Comprobación que merece la pena repetir.** Para validar el reparto por equipos, abre la portada de la federación un lunes y contrasta los partidos del finde con `partidos.json`: el 16 de noviembre cuadraron los 16, con local/visitante y el orden de los goles correcto.

## Altas, bajas y cambios de plantilla (16 nov)

Desde la pestaña **Plantilla** de cada equipo, sin salir de ahí:

- **Añadir jugador** (botón al pie de la lista) y **Cambiar** (dentro de la ficha) abren el mismo formulario, `jugadorEditar(equipo, i)`, con `i = -1` para un alta.
- Campos: nombre, año (vale «2016» o «Senior»), **equipo** (un desplegable con todos), portero y una nota corta.
- **Cambiar de equipo es mover**, no copiar: si eliges otro equipo en el desplegable, sale del de origen y entra en el nuevo. Para que esté en dos equipos a la vez (el caso de las Sub13/15/17) hay que añadirlo en cada uno.
- **Dar de baja** quita al jugador de ese equipo y avisa en el texto de si sigue en algún otro.
- No deja dos veces el mismo nombre en un equipo (compara con `normName`, así que no se cuela por una tilde).
- Un equipo que se queda sin nadie desaparece del mapa: `plantGuardar` quita las listas vacías.

**Solo la DT.** La plantilla vive en `club/state`, donde las reglas de Firestore dejan escribir únicamente a la DT, así que todo esto va detrás de `canWriteBank`. Un entrenador ve la plantilla de cualquier equipo pero no la toca. **Si algún día se quiere que cada entrenador dé de alta en su equipo, hacen falta reglas nuevas** y una colección aparte: no basta con enseñar el botón.

**Cuidado al repintar.** La capa `#espacio` está fuera de `render()` y no se refresca sola al guardar, por eso `plantGuardar` llama a `openEquipo(espEquipo)` cuando termina.

**Un tropiezo de CSS que vale recordar:** `.modal-card input { width: 100% }` está más abajo en la hoja y tiene el mismo peso que `.pj-check input`, así que ganaba y el «Es portero» salía como una casilla enorme. Se arregló subiendo el peso a `.pj-check input[type="checkbox"]`.

## La ficha de partido (16 nov)

Se entra desde la pestaña **Partidos** de un equipo o desde **Tu semana** en Inicio. Tiene cuatro partes: convocatoria, antes, descanso y después.

**La estructura no me la inventé: está en los modelos de juego.** «Antes: dos ideas, una ofensiva y una defensiva, ni una más. Descanso: dos correcciones, se dicen, no se explican. Después: tres preguntas, no un discurso.» Por eso la pantalla enseña **exactamente** esos huecos y no un campo de texto libre: la regla se cumple sola porque no cabe una tercera idea.

Los modelos distinguen competición (2/2/3) y formación (1/1/2), y lo monté así al principio. **Carlos lo quitó:** hoy solo uno o dos equipos se pueden considerar de competición y el resto no admite esa distinción todavía. Queda una sola estructura, la de competición, en `FICHA`. Si algún día vuelve la distinción, es cambiar esa constante por equipo.

**Lo que importa es que apetezca rellenarla**, que fue el encargo:

- **No hay botón de guardar.** `fichaGuardar()` se dispara al escribir, con 900 ms de espera, y escribe «Guardado» abajo. Un botón de guardar es lo que hace que no se rellene.
- **«Convocar a todos»** y quitar al que falte, en vez de marcar doce nombres.
- **Sugerencias que se tocan:** las cinco reglas del banquillo para ideas y correcciones, y las preguntas del modelo para el después. `fichaSugerir()` las mete en el primer hueco libre del grupo. Van en `.fh-sug`, una fila que se desliza: con `vb-chips` (que envuelve) la pantalla se hacía larguísima.
- Lo del **marcador a 10** va plegado.
- En Inicio, **un partido nunca se esconde** detrás del «ver más» aunque caiga el domingo (`ver` en `myWeekHTML`).

**Dónde se guardan: colección `fichas`, no `club/state`.** Las escribe el entrenador del equipo, y en `club/state` solo escribe la DT. **Hacen falta reglas nuevas en la consola de Firebase** (están en `firestore.rules`): leer y corregir, cualquiera del cuerpo técnico; borrar, quien la hizo o la DT. Mientras no estén publicadas, `cloud.js` pone `bank.fichasNo = true`, la app sigue funcionando y la ficha avisa de que no se guarda — el mismo patrón que `shared`.

**Prueba:** `web_ficha` (abrir desde el equipo, las cuatro secciones, 2/2/3 huecos, convocar a todos, sugerencias en huecos distintos, guardado solo, que vuelva tras recargar y que el partido salga en la semana de Inicio). `fakefb.js` conoce la colección con las mismas reglas.

**Ojo con las pruebas:** `[data-fpart]` sale también en Inicio (oculto), así que en las pruebas hay que buscar dentro de `#espacio`. Y la suite entera, con carga, tumba a veces `web_general`, `web_nombres` y `web_revisar` por tiempo de espera en el login; sueltas pasan.

**Control de convocatorias (16 nov, idea de Carlos).** `convHist(equipo, salvoPid)` cruza las fichas ya guardadas de ese equipo y saca, por jugador, cuántas de las **últimas 5** convocatorias jugó y cuántas lleva seguidas sin ir. Se enseña en dos sitios:

- **Dentro de la convocatoria**, debajo de cada nombre, mientras se decide. Dos o más seguidas sin ir se marcan en `--smb-ojo`.
- En la pestaña **Plantilla**, un plegable ordenado de menos a más convocado, abierto de entrada si hay alguien con dos o más fuera.

Dos decisiones que conviene no deshacer sin pensarlo:

1. **Sale solo de lo que guarden los entrenadores.** La federación no publica convocatorias; si nadie marca la convocatoria en la ficha, no hay dato. Por eso el texto dice «de los últimos N partidos **con convocatoria hecha**» y no «de los últimos N partidos».
2. **No hay automatismo de «a este le toca».** El documento de Funcionamiento (7.6) dice que el reparto lo decide el entrenador y que un reparto exactamente igualitario no siempre es el más justo ni el más formativo. La app enseña el dato y no propone a nadie; convertir esto en una sugerencia automática iría contra ese criterio.

## Módulo Equipos · fase 1: estructura (17 nov)

El plan entero, con las cuatro fases y lo que choca con lo ya decidido, está en el proyecto de claude.ai: `claude/Plan_modulo_Equipos_nov2026.md`.

**Una ficha por jugador.** Colección `jugadores/{id}` con campos normales (no JSON): `n`, `a`, `p` (booleano), `nt`, `eq` (equipo principal), `otros` (los demás: Sub13, Sub15…), `temp`, y `por`/`ts` que pone la nube. `limpiaJug()` es la forma exacta que se guarda; **hay que guardarla siempre igual**, porque la regla del entrenador de un equipo secundario compara campo a campo y cualquier diferencia (un `p: 1` en vez de `true`) le deniega.

Mientras no se migra, todo sigue leyendo `club/state.plant` (`migrado()` lo decide). `plantillaDe(t)` devuelve lo mismo en los dos mundos.

**Quién lleva cada equipo, para las reglas.** Las reglas no pueden leer dentro del JSON de `club/state`, pero ese documento ya tenía campos normales (`memberUids`, `memberEmails`, `dtUids`). Se añaden dos más: `eqUids` (equipo → cuentas) y `uidEqs` (cuenta → equipos). Los calcula `calcEq()` a partir del horario, de «Equipos y entrenadores» y de las cuentas enlazadas, **cada vez que la DT guarda** (`saveBank`). Si un entrenador entra por primera vez, sus permisos no existen hasta el siguiente guardado de la DT; por eso en DT → Equipos → Plantillas hay «Quién puede cambiar cada plantilla» con un botón **Actualizar**.

**Permisos (firestore.rules y su copia en fakefb.js):**
- La DT, todo.
- Quien lleva el equipo principal: crea, cambia, mueve y borra.
- Quien lleva uno de los `otros`: solo mete o saca a esa persona de su equipo (la regla comprueba que solo cambian `otros`, `por` y `ts`).

**La migración** (DT → Equipos → Plantillas → «Revisar y pasar»): junta sola lo claro (mismo nombre, mismo año, un solo equipo de su categoría, que queda de principal); lo demás sale como duda que decide la DT: dos equipos de su categoría, solo selecciones, años distintos, o un nombre corto que puede ser el mismo que uno largo con el mismo año («Amelia» y «Amelia Passalenti»). Con los datos reales: 156 personas, 12 que se juntan solas y 9 dudas. **La plantilla vieja no se borra.** Primero guarda el banco (para que existan `eqUids`) y después escribe los jugadores en lote.

**Tarjetas y Resumen.** Las tarjetas van agrupadas por categoría (`catDe`, orden de `CAT_EQ`), con próximo partido, último resultado y «fichas hechas de los últimos 4» (`estadoEq`). La primera pestaña de un equipo es **Resumen**. El tipo competición/formación lo pone la DT ahí mismo (`bank.eqTipo`); es solo informativo, la ficha de partido es igual para todos (decisión de Carlos del 16 nov).

**Un fallo de ayer arreglado de paso:** al guardar el banco, `bank.fichas` (que viene de su colección) se colaba dentro del JSON de `club/state`. Ahora `fichas`, `jugadores`, `eqUids` y `uidEqs` están en la lista de lo que no se guarda ahí. La prueba `web_fase1` lo vigila.

**Repintar.** La capa `#espacio` no la repinta `render()`. `repintarEquipo()` la redibuja cuando llegan datos de la nube, sin mover el scroll, y **nunca si hay una ficha de partido abierta**, porque borraría lo que se está escribiendo.

**Prueba:** `web_fase1` (DT y un entrenador de verdad que entra con su cuenta; migración con las tres clases de duda; reglas comprobadas escribiendo directamente contra el Firebase falso, no solo mirando si sale el botón).

## Equipos compacto: menos scroll (17 nov)

Carlos pidió que no hubiera «pantallas eternas» y mandó como referencia un panel de escritorio (barra lateral, cifras arriba, lista de equipos y ficha del equipo en tarjetas). Se ha cogido lo que acorta de verdad, adaptado a que la app se usa sobre todo en el móvil:

- **Lista de equipos:** filas de una línea (sigla, nombre, tipo, próximo partido y último resultado con color) dentro de **grupos por categoría plegables**. En el móvil salen abiertos solo los grupos con equipos tuyos; lo que abras o cierres a mano se respeta mientras estés en la app (`eqAbiertas`). Arriba, cifras que se deslizan y filtros: Todos · Mis equipos · Competición · Formación.
- **Cifras: solo las que existen.** Equipos, jugadores, partidos esta semana y, cuando haya partidos jugados desde que existen las fichas (`FICHAS_DESDE`), el porcentaje con ficha. Las evaluaciones de la imagen no salen hasta la fase 3: **no se inventan datos para rellenar el panel.**
- **Resultados de color:** `res-chip` verde si gana, ámbar si empata, rojo si pierde (`resCls`). Ojo: los partidos aplazados salen 0-0 desde la federación y se pintan como empate (ver «Lo que no sabemos distinguir»).
- **Resumen del equipo en tarjetas** (`eq-grid`, `eq-box`): próximo partido, últimos tres, estado (barras de fichas hechas y de convocatorias al día), avisos de convocatoria y el tipo. Una columna en el móvil, dos o tres en pantalla ancha. Cabecera en una sola banda granate (`eq-cab`) y pestañas fijas arriba.
- **Ficha de partido por pasos:** Convocar · Plan · Cómo fue · Uno a uno (`FH_PASOS`, `fichaPaso`). Un paso a la vez, con Anterior/Siguiente; si el partido ya se jugó, abre en «Cómo fue». Todo sigue en el DOM aunque esté oculto, así que el guardado no cambia.
- **Pantalla ancha (≥ 1000 px) desde la zona Equipos:** la lista a la izquierda y el equipo a la derecha, sin taparse (`eqDock`, clase `eq-dock` en el body). La capa `#espacio` es la misma; solo cambia dónde se pinta. Si te vas a otra zona, se cierra.
- **Sin fotos de jugadores.** La imagen de referencia tenía fotos; aquí van iniciales. Son menores y no recogemos imágenes suyas.

**Para las pruebas:** las categorías pueden estar plegadas, así que antes de tocar un equipo hay que desplegar los grupos (`.eq-grupo` → `open`); la ficha va por pasos (`[data-fpaso]`), y el Resumen es `.eq-grid`, no `.ses-sec`.

## No guardar el banco con la copia vieja del dispositivo (17 nov)

- Qué pasó: Firestore guarda en cada navegador una copia de los datos para funcionar sin conexión (`enablePersistence`). Al abrir la app, `club/state` llega primero de esa copia y después del servidor. El 17 nov a las 12:09 una sesión de DT abrió con una copia del 16 por la mañana; `lgSync` cerró la jornada 8 de la liga y publicó el banco entero (`artifactApi.publish`) con esa copia: se perdió la plantilla importada el 16 y cualquier otro cambio de `club/state` de esas horas. La liga, los perfiles y las fichas de partido no estaban en `club/state` y no se perdieron.
- Arreglo (`cloud.js`): el listener de `club/state` usa `includeMetadataChanges` y guarda `C.stateCache` (`metadata.fromCache`). `saveBank` se niega (`code: 'offline'`) mientras `C.stateCache` sea cierto; la app dice «Sin conexión: no se ha guardado…». Vale para todo guardado del banco entero: el de la liga, `saveBankExtra`, importar copias.
- Efecto en el uso: sin red, la DT ya no puede guardar cambios del banco (antes se encolaban y se escribían al volver la red, que es justo lo que pisaba datos). Las fichas de partido y de jugadores no cambian: se escriben documento a documento.
- Prueba: `web_cache` (el Firebase falso tiene `window.__fakeStale` / `__fakeOnline()` para simular la copia del dispositivo). Sin el arreglo, la prueba borra la plantilla.

## Perfil de cada jugador (17 nov)

- Desde la plantilla de un equipo, tocar un jugador abre su perfil en `#espacio` (`jugadorPerfil(id, equipo)`), en vez del modal de antes (que sigue para la plantilla sin migrar).
- **Resumen** (lo ve todo el cuerpo técnico): convocado n de m, uno a uno (bien / a mejorar) y últimos partidos, todo sacado de `fichas` de todos sus equipos (`jugStats`); su ficha y «Cambiar» si puede.
- **Evaluación y Apuntes** (solo sus entrenadores, de cualquiera de sus equipos, y la DT): en `jugadores/{id}/seg/{entrada}`, con `tipo` `ev` | `obj` | `nota`, `uid`, `autor`, `ts`. Evaluación con los instrumentos del Plan de acción, línea 5: situaciones del foco de su categoría (`SEG_SIT`; Sub13 = Alevín, Sub15 = Infantil, Sub17 / Senior Fem / Junior / Autonómica = juego completo) con decide / ejecuta 1–3, rúbrica técnica 1–3 (`SEG_RUB`) y la matriz de qué entrenar (`SEG_MATRIZ`; «bien» = media por encima de 2). Tres tomas: inicio, enero y junio. Objetivos: dos activos como mucho, con fecha de revisión; se cierran como logrado o aparcado. Apuntes: texto libre; cada uno borra los suyos, la DT cualquiera.
- **Detrás de `bank.segOn`.** No se ve hasta que la DT pulsa «Activar» en el perfil de cualquier jugador, que pide confirmar antes que el colegio cubre estos datos de menores y cuánto se guardan. Necesita las reglas nuevas (`match /seg/{e}` dentro de `jugadores`).
- `repintarEquipo` repinta el perfil (sin perder lo que se está escribiendo) si está abierto; `perfilSoltar()` deja de escuchar al salir.
- Pruebas: `web_perfil` (y los casos de `seg` en `reglas.test.mjs`, que corren en GitHub Actions).

- **Rediseño (17 nov, tarde), siguiendo la imagen de referencia de Carlos:** perfil con cabecera corta (iniciales, nunca fotos), chips de puesto y equipos y botón «Evaluar»; pestañas Resumen · Evolución · Objetivos · Historial. Resumen en tarjetas: última evaluación en barras de 1 a 3 con la frase de la matriz, objetivos activos, temporada (convocado, uno a uno, últimos partidos), último apunte y ficha. Evolución: gráfica de decide / ejecuta / técnica por tomas y tabla con flechas. Historial: apuntes, evaluaciones, objetivos y partidos en una línea de tiempo (los apuntes se escriben ahí).
- **Resumen del equipo** (si la evaluación está activa y llevas el equipo, o eres la DT): tabla de jugadores (convocado, uno a uno, decide, ejecuta, técnica, al día / pendiente en la toma actual), «Técnica del equipo» (radar de la rúbrica, media de la última evaluación de cada uno) y «Qué reforzar» (lo más bajo, ≤ 2). Se carga con `SMB_CLOUD.seg.get` por jugador al abrir el equipo (`segEqCargar`). La tabla, sin evaluación, sale igual con convocado y uno a uno.
- Lo que la imagen tiene y aquí no: minutos, goles y asistencias (fase 2, ficha de partido); escala de 5 y las seis dimensiones (el club usa 1–3 y los instrumentos del Plan de acción); fotos de jugadores (menores: no).

## Partidos del equipo y clasificación (17 nov)

- Pestaña **Partidos** de cada equipo, en tarjetas: próximo partido, temporada (ganados, empatados, perdidos, goles y puesto), **clasificación**, «Lo que viene» y «Jugados». De cada lista se ven tres (lo que viene por fecha y hora; lo jugado del más reciente al más antiguo) y el resto va plegado y contado.
- **La clasificación la calcula el robot** (separando grupos: cada grupo es el conjunto de equipos que se enfrentan entre sí, contando los partidos por jugar) (`clasificacion()` en `fuente/partidos_fmp.py`) con todos los partidos de la competición que ya trae el calendario: 3 puntos la victoria, 1 el empate; a igualdad, diferencia de goles y goles a favor. Se guarda en `partidos.json` → `clasif[pre] = {cat, liga, tabla: [{n, pj, g, e, p, gf, gc, pts, smb}]}` (`smb` = nuestro equipo en esa fila). Si una liga no se lee, se queda la tabla anterior. La app la saca con `clasifDe(equipo)`.
- **La oficial manda** (`oficiales()` + `tabla_oficial()`): el robot abre la portada de la federación con Chromium y, dentro de la página, cambia a `?liga=N&vista=clasificaciones` (entrando directo por la URL no carga la liga) y lee `section.sidgad-clasif-bloque` (un bloque por grupo, con su título). Guarda `pos` de la federación y `oficial: true`. La calculada solo se usa si un día no se puede leer la oficial de una liga, y la app lo dice.
- **Prebenjamín XS:** su reglamento (Hockey XS 25/26) da un punto por tiempo ganado, así que no se puede calcular con el resultado final: solo sale la tabla oficial. Los nombres de grupo se acortan con `limpio()` («1ª fase · Grupo A»), y si un equipo está en varias tablas (grupo y liguilla) salen todas (`clasifsDe`).
- Prueba: `web_partidos` (datos inventados).

## Accesibilidad y acabado del módulo Equipos (18 nov)

- Medido con `fuente/pruebas/auditoria_equipos.py [ancho] [carpeta] [axe.min.js]`: 14 pantallas del módulo en claro y oscuro, con botones por debajo de 40 px, letra por debajo de 12 px, contraste (calculado sobre el fondo real) y axe-core (WCAG 2 A/AA) si se le pasa la ruta (`npm install axe-core` en una carpeta aparte). No es una prueba: deja capturas e `informe_{ancho}.json`.
- Antes (390 px): 156 elementos pequeños, 42 textos por debajo de 12 px, 14 fallos de contraste (todos en oscuro) y 34 avisos de axe. Después: 2 (el botón «i», que se ve de 26 px a propósito y tiene 44 de zona táctil). Igual a 1280 px.
- Lo que cambió: pestañas de equipo, jugador y ficha a 44 px y `.seg` a 40 en toda la app; los grupos de botones con `aria-pressed` pasan de `role="tablist"` a `role="group"` (tablist exige pestañas de verdad); tablas con scroll navegables con teclado (`tabindex`, `role="region"`); colores de estado en oscuro (`--smb-bien/ojo/mal` y sus suaves, texto claro sobre fondo oscuro) en los dos bloques de tema; `.fh-eop.si` y `.btn.danger` con relleno legible en oscuro; los no convocados ya no se apagan con opacidad; campos de texto de 44 px con etiqueta; resúmenes plegables con su flecha; foco visible en todo `#espacio`.
- Acabado: la evaluación en el móvil, decide y ejecuta en la misma fila y la técnica con la escala al lado (1.601 → 1.434 px); la tabla de jugadores solo enseña columnas de evaluación si hay alguna; nombres de rival en dos líneas en vez de cortados; «Descanso» fuera de la clasificación (app y robot); la fecha de la evaluación y el grupo de la clasificación, en una línea propia bajo el título; una sola flecha (›) en las listas.
- Fallo arreglado: en pantalla ancha, desde la ficha de un partido no había «Volver» (como pasaba con el perfil del jugador). Ahora `.esp-top.pf-top` se ve también en ese caso.

## Contenidos a mano y filtro por fundamento del día (18 nov)

Petición de la DT: poder añadir a mano contenidos o fundamentos al preparar la sesión, y una forma nueva de filtrar ejercicios. Decisión: cada entrenador añade los suyos y la DT los oficializa; filtro por fundamento del día, en la sesión y en Ejercicios.
- **En la sesión (paso 1):** casilla «¿No está? Escríbelo aquí» + «Añadir» (o Enter): entra como un fundamento más (`s.fundamentos`, chip). Si coincide con uno de la lista del club (sin mirar mayúsculas ni tildes, `contKey`), se usa el de la lista. El campo antiguo `s.fundamento` solo se muestra si la sesión ya lo tenía.
- **«Tuyos»:** primer grupo del desplegable de fundamentos. Sale de las sesiones propias: lo que no está en la lista del club (`misCont()` → `contSueltos`). No se guarda aparte: si se borran todas las sesiones que lo usan, desaparece.
- **Lista del club:** `bank.contClub` [{c, g: fase | 'tec:' + fundamento, ts}] y `bank.contNo` {contKey: texto} (ocultados), en `club/state` (solo la DT escribe; no hacen falta reglas nuevas). `contClubApply()` (al principio de `render`) los suma a `FASES` y `TEC` (los técnicos, en todas las categorías) a partir de `FASES_BASE` y `TEC_BASE`, y rehace `TEC_ALL`. Así salen en la sesión, la planificación, la clasificación de ejercicios, el filtro «Qué se trabaja» y el semáforo. Quitar uno no lo borra de los ejercicios que ya lo tenían marcado.
- **Mesa de la DT:** DT → Revisar, sección «Contenidos nuevos» (`dtContHTML`, `ccPend`, `ccAction`, clics `[data-cc]`): los escritos a mano en las sesiones propias y en las compartidas (`bank.sesClub`), con quién y en cuántas sesiones; «Pasar a la lista» (pide fase o fundamento técnico), «Ocultar», «Añadir uno tú», y desplegables con los añadidos (Quitar) y los ocultados (Recuperar). Cuentan en el número de la pestaña Revisar. Ojo: al club solo llegan las sesiones con algún ejercicio (`pushShared`), así que un contenido de una sesión sin ejercicios no lo ve la DT hasta que se elige uno.
- **Filtro al elegir ejercicio:** fila «Que trabaje: Cualquiera / fundamentos del día» (`pick.fund`, `[data-pk-fund]`), con recuento. Un fundamento escrito a mano no está marcado en ningún ejercicio: el vacío lo explica.
- **Ejercicios:** fila `#f-dia` con los fundamentos (de la lista del club) de tu próxima sesión con fecha, o de la última que tocaste (`fundProx()`). Un toque pone ese contenido en el filtro «Qué se trabaja»; otro lo quita.
- **Prueba:** `art_contenidos`.

## Estética «Retransmisión» (18 nov)

Dirección 1 del lienzo «Rediseño app SMB», elegida por la DT («no me disgusta… no cambiemos nada más que el diseño»). Es solo estética: una capa de CSS al final del `<style>` de la plantilla, entre `/* @retransmision-inicio */` y `/* @retransmision-fin */`. No toca HTML ni JS, así que quitarla deja la app como estaba.
- **Letras:** títulos con Big Shoulders Display (`--font-title`; añadida al enlace de Google Fonts), etiquetas y botones con Barlow Condensed (`--font-display`), texto con Barlow (`--font-body`). Inter queda solo de reserva.
- **Color:** fondo blanco (`--bg` = `--surface`), tinta `#141518`, granate para enlaces y acentos, dorado para lo principal. Tokens propios `--rt-*` (tinta, dorado, marcador, selección, «hoy», borde de campo), redefinidos en los dos bloques de oscuro.
- **Forma:** sin tarjetas ni sombras: las secciones (`.ses-sec`, `.panel`, `.fbar`…) llevan una raya de tinta de 2 px arriba; esquinas de 4 px (2 px en casillas e iniciales). Botón principal dorado con texto de tinta; secundario con borde de tinta de 2 px; `ghost` subrayado. Chips rectos; el elegido, negro con filo dorado abajo. Pestañas (`.seg`) subrayadas en dorado, sin cápsula. Pasos de la sesión como barra de segmentos. Barra de abajo con filo dorado arriba en la sección activa; cabecera con raya dorada (`.appbar::after`; un `box-shadow` no se ve porque el `::before` de la cabecera lo tapa). Avisos flotantes (`.toast`) como rótulo negro con filo dorado.
- **Zona de juego** (`#v-liga`, `#v-vestuario`, cofres, directo): sin cambios, con su relieve. Sus reglas van por id y ganan a esta capa.
- **Revisar capturas:** en este contenedor no se llega a Google Fonts; para ver las letras de verdad hay que servirlas en local (paquetes `@fontsource/*` y una ruta de Playwright que responda a `fonts.googleapis.com`).

## Estructura de la app (25 nov): `fuente/plantilla.html` partido por zonas

El archivo único de 9.200 líneas se ha partido en `fuente/app/` sin cambiar nada de lo que se publica: lo que sale de juntar las partes es idéntico, byte a byte, a la antigua `plantilla.html`, y la web y el artifact construidos son iguales (salvo el sello de versión de cada build). Lo junta **`fuente/plantilla.py`** (función `plantilla()`), que usan `construir_web.py` y `construir_artifact.py`.

- **Orden:** los archivos se juntan por su número `NN`, sin mirar la carpeta de zona. En el CSS manda lo último y en el JS una `const` tiene que estar definida antes de usarse al cargar, así que el número es el orden de verdad. No se pueden repetir números (`plantilla.py` lo comprueba y se para). Para meter una parte nueva entre dos, renumera las siguientes.
- **Lo que pone `plantilla.py`, no las partes:** `<style>…</style>`, las dos etiquetas de `__AVATAR_LIB__` y `__BANK__`, y la función que envuelve todo el JS (`(() => { 'use strict'; … })();`). Cada `.js` es un trozo de esa función: no se puede cargar suelto, y lo que es `const` en uno se ve en todos los demás.
- **Buscar:** `grep -rn nombreDeFuncion fuente/app`. **Ver la página entera:** `python3 fuente/plantilla.py /tmp/plantilla.html`.
- Las zonas son orientativas: hay código de la DT en `trabajo/07-entrenadores-dt.js` (el panel) y en `trabajo/05-dt-revisar.js` (resumen, banco y revisar), porque el original estaba así ordenado y mover funciones cambia el orden de carga.

| Parte | Qué hay |
|---|---|
| `cabecera.html` | Título y fuentes de Google |
| `cuerpo.html` | Armazón: barra, navegación, vistas vacías, capas (ficha, editor, sesión, elegir ejercicio, modal) |
| `estilos/base/01-base.css` | Marca `@sistema`, tokens de la app y componentes básicos |
| `estilos/pizarra/02-editor.css` | Editor de ejercicio |
| `estilos/trabajo/03-equipos.css` | Equipos, plantilla, perfil del jugador, ficha de partido |
| `estilos/base/04-armazon-inicio.css` | Barra, navegación, vistas e Inicio |
| `estilos/trabajo/05-ejercicios-sesiones-dt.css` | Ejercicios, ficha, sesiones paso a paso, Dirección Técnica |
| `estilos/juego/06-partido-cofres.css` | Juego v3: jugadas, poderes, rarezas y cofres |
| `estilos/trabajo/07-modo-pista.css` | Modo pista |
| `estilos/juego/08-vestuario.css` | Vestuario y personaje |
| `estilos/base/09-perfil-avisos-bandeja.css` | Perfil en el avatar, avisos, bandeja |
| `estilos/juego/10-amistosos.css` | Amistosos y directo |
| `estilos/base/11-lavado.css` | Capa «Lavado B + C» (oct) |
| `estilos/juego/12-juego-efectos.css` | Piel de juego (C), efectos de gol y penalti, pabellón, recreativa |
| `estilos/pizarra/13-pizarra-revision.css` | Pizarra a pantalla completa, panel del ordenador, revisión de ejercicios |
| `estilos/juego/14-plantilla-liga.css` | Plantilla, liga diaria, alineación |
| `estilos/base/15-retransmision.css` | Capa «Retransmisión» (18 nov): la estética de la parte de trabajo |
| `js/datos/01-estado.js` | Constantes (tipos, fases, técnica), estado, contenidos del club, semáforo de ejercicios |
| `js/pizarra/02-dibujo.js` | Dibujo de la pista con la simbología del libro (`diagramSVG`) y leyenda |
| `js/trabajo/03-ejercicios.js` | Listado, filtros y ficha de un ejercicio |
| `js/base/04-navegacion-inicio.js` | `navigate`, `render`, Inicio, copias de seguridad, añadir a una sesión |
| `js/trabajo/05-dt-revisar.js` | DT: resumen, banco, revisar, contenidos nuevos |
| `js/trabajo/06-equipos.js` | Equipos, plantillas, jugadores, perfil y seguimiento, partidos y ficha de partido |
| `js/trabajo/07-entrenadores-dt.js` | Espacio de cada entrenador, seguimiento, `renderDT`, validar en serie |
| `js/base/08-modales-banco.js` | Ver en grande, modales, códigos, envíos, `saveBank` |
| `js/pizarra/09-editor-pizarra.js` | Editor de ejercicio y pizarra |
| `js/trabajo/10-sesiones.js` | Sesiones, editor paso a paso, elegir ejercicio, PDF, modo pista |
| `js/juego/11-vestuario-personaje.js` | Vestuario: personaje, puntos, tienda |
| `js/juego/12-jornada-motor.js` | Votación de la semana y motor del partido (`playDuel`) |
| `js/juego/13-liga-pabellon.js` | Liga, pabellón, recreativa |
| `js/juego/14-amistosos.js` | Amistosos |
| `js/datos/15-dibujos-fluent.js` | `FLU3D` y `FLU`: dibujos Fluent incrustados (unos 570 KB) |
| `js/juego/16-fichas-directo.js` | Fichas de la pista, planetas, directo |
| `js/juego/17-info-cofres.js` | Botón «i» (`INFO`) y cofres |
| `js/juego/18-plantilla-ciudad.js` | Plantilla del juego, fichajes, ciudad deportiva |
| `js/juego/19-liga-diaria.js` | Liga diaria |
| `js/trabajo/20-agenda-horario.js` | Agenda, horario, partidos de la semana |
| `js/trabajo/21-planificacion-misiones.js` | Planificación, pizarra del plan, misiones, renombrar |
| `js/base/22-arranque.js` | Ganchos para la web (`window.SMB`) y arranque |

## Pulido · bloque 1 (25 nov): limpieza sin funciones nuevas

Sale de `claude/Auditoria_pulido_nov2026.md` (en el Proyecto). Prueba: `art_pulido`.
- **Roto, arreglado:** «Tu plantilla» (`#club-ov`) medía 423 px en 390: `.club-in` con `grid-template-columns: minmax(0, 1fr)` y pestañas que se encogen. El editor se titula «Nuevo ejercicio» al crear (modo `mine-new` sin `basedOn`); «Mi versión» queda para «Hacer mi versión». Liga → Clasificación antes de empezar enseña un mensaje. El vacío de una rejilla (`.grid > .empty`) ocupa todo el ancho. En la app de jugadoras, fuera el punto suelto del Calendario.
- **El juego fuera del trabajo:**
  - Inicio ya no tiene el cofre ni las misiones. Las misiones salen en el pabellón (`renderLiga`) y se cuentan siempre en `render` (`misionesSync`).
  - Los avisos del juego (`award`, `cofreGrant`, `lgSync`) pasan por `avisoJuego`: en la Liga, en Mi personaje o en «Tu plantilla» salen al momento; fuera se guardan (`avisosJuego`, ocho como mucho) y salen juntos al entrar en la Liga (`avisosJuegoSoltar`, al final de `render`).
  - El resumen de la DT ya no tiene «Jugar la jornada»; se juega en DT → Liga.
- **Mi cuenta y Mi personaje:** la misma vista (`#v-vestuario`) en dos modos, según `vest.tab`.
  - `CUENTA_TABS` (datos, envíos) es «Mi cuenta», lo que abre el personaje de arriba (`navigate('perfil')` pone `datos` si venías del juego).
  - `PERFIL_TABS` (personaje, colección, poderes, puntos) es «Mi personaje», con «‹ Pabellón». Se entra desde el pabellón («Mi personaje») o desde los enlaces `data-liga` de la Liga, y la Liga sale marcada abajo.
  - `esCuenta()` decide.
- **Fases:** en pantalla, «Transición ofensiva» y «Transición defensiva» (decisión de la DT) con `faseTxt(f)` / `FASE_TXT` (en `01-estado.js`). **Los datos no cambian:** `FASES`, `t.fases` y la planificación siguen guardando «Recuperación» y «Pérdida»; solo cambia lo que se pinta (filtros, editor, ficha, tarjetas, revisar, elegir ejercicio, contenidos del club).
- **Textos:** regla de una frase corta en pantalla y el resto en la «i» (`INFO`: `legal`, `contenidos`, `recreativa`, `evaluacion`, `apuntes`, `preguntas`, `permisos`, `coleccion`). El pie de Ejercicios es una línea con «Más información».
- **App de jugadoras, panel de la DT:**
  - En Altas, cada jugadora solo tiene «Su ficha» (y «Activar otra vez» si está desactivada).
  - «Desactivar», «Activar otra vez» y «Borrar sus datos» están en su ficha, en «Su cuenta» (`.cuenta-j`).
  - Fuera «Darme» monedas (`actions.darme`) y los accesos a su mascota y personaje en Mi perfil; el personaje se sigue cambiando tocándolo en el Reto.
  - Versión `20261125a`.
- **Código quitado (sin llamadas):**
  - Entrenadores: `jornadaHTML`, `nextJornadaTxt`, `penNoticeHTML`, `dtSinPrepararHTML`, `jugLegendHTML`, `tecFund`, `resTxt`, `ICO_COFRE` y el manejador `data-clxi`.
  - Jugadoras: `antesHTML`, `ayerHTML`, `semanaMini`, `partidosHoyHTML`, `proximoHTML`, `gaugeSVG`, `ringSVG`, `impHTML`, `partTxt`, `top1` y los manejadores `data-etab` y `data-hb`.
  - `setBig` se queda: lo usa `closeEditor`.

## Pulido · bloque 2 (30 nov): un solo estilo, un protagonista, menos pestañas

Sin funciones nuevas ni datos nuevos. Nada cambia en Firestore ni en las reglas.

- **Estilo.** `estilos/base/16-pulido-trabajo.css` lleva a «Retransmisión» lo que quedaba con el aspecto anterior: espacio del equipo, ficha del jugador y ficha de partido (`#espacio`), modo pista, pizarra grande, botón «Dibujar el gráfico en la pizarra grande», «En SMB» (`.smb`), chips de equipo (`.team-chip`) y escalas (`.fh-esc`). Solo CSS; la zona de juego no se toca.
- **Inicio.** En «Tu semana» (`myWeekHTML`), solo la primera fila con «Prepararla/Prepararlo» lleva el botón dorado y la clase `ag-next`; el resto pasa a `btn small ag-go` (enlace).
- **Sesiones.** Un nivel de pestañas: Calendario y Lista son botones con `data-scope="mias"` y `data-sview`; Planificar y Cuerpo técnico, como antes. En «Cuerpo técnico», calendario/lista es un enlace. En el día del calendario, un botón «+ Sesión este día» y el enlace «o tecnificación».
- **Paso 1 de la sesión.** Los cinco objetivos van en `<details class="ses-objs">`, abierto si alguno tiene texto.
- **Elegir ejercicio.** «+ Crear uno nuevo» deja de ser el botón principal.
- **Ficha de sesión (`openSheet`).** Solo muestra campos con texto; sin «—».
- **Editor.** «Técnica y táctica individual» va en `<details class="tec-grp">`, abierto si hay categoría o técnica marcada (o si el usuario lo abrió: `ed.tecDet`).
- **Dirección Técnica.** Un nivel: Resumen, Revisar, Banco, Equipos, Entrenadores, Liga y Horario. Equipos y Entrenadores siguen siendo `dtTab='equipo'` con `dtSub` `equipos` / `acceso` (los botones llevan los dos atributos). Entrenadores = acceso + seguimiento. El vestuario va al final de Liga. `dtSub='seg'` se trata como `acceso` y `'vest'` lleva a Liga.
- **Pruebas tocadas:** `art_tecnica` y `art_contenidos` abren `.tec-grp > summary`; `web_general` usa el enlace de calendario/lista del cuerpo técnico.

## Sin buscadores y sin Google Fonts (2 dic)

- Las dos apps llevan `<meta name="robots" content="noindex, nofollow">`: son privadas y no deben salir en Google. No hay `robots.txt` a propósito: si bloqueara el rastreo, Google no vería el «noindex».
- Las letras van en la propia web: `fuente/web/fuentes/` (lo copia `construir_web.py`, que además cambia el enlace de Google Fonts de `cabecera.html` por `fuentes/fuentes.css`) y `femenino/fuentes/`. El artifact de claude.ai sigue usando Google Fonts (`cabecera.html` no cambia). Licencia SIL OFL; archivos de los paquetes `@fontsource` (subconjunto latino).
- Así, al abrir la web no se pide nada a terceros salvo Firebase (que es donde viven los datos) y, solo al exportar a PDF, jsPDF.
