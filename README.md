Double Cast (PS1) — Traducción al español

Traducción no oficial al español de España de Yarudora Series Vol. 1: Double Cast (ダブルキャスト, PlayStation, 1998, Sugar & Rockets / Production I.G), versión japonesa de 2 discos (SCPS-10053 / SCPS-10054).

Versión del parche: v1.0 · Fecha: 2026-12-02

Antes y después

Versión 1.0. Todo el juego está traducido e insertado y se ha probado en emulador. Si encuentras algún error, abre una issue (hay una plantilla en docs/) y se corregirá en una versión posterior.
Qué incluye

Guion completo de los dos discos: las 40 escenas, todas las rutas y los 27 títulos de final (4 buenos, 6 normales y 17 malos). En total son unas 3.900 cadenas de texto.
Menús y sistema: título, opciones, controles, pausa, guardar/cargar/repetir, avisos de la tarjeta de memoria, aviso de cambio de disco, aviso de guardado de cada escena y menú de Extras.
Gráficos con texto redibujados con tildes, eñes y signos ¿ ¡: aviso inicial, botones del título, pantallas de datos, miniaturas de guardado, pantallas de final, «¡Enhorabuena!», controles y avisos.
Créditos finales: cargos y encabezados en español; los nombres del equipo se conservan en japonés.
Fuente del juego ampliada con tildes, eñes, signos de apertura y comillas latinas.
Qué necesitas

Tu propia copia del juego en BIN/CUE (una pista por disco, nombres de Redump). No se incluye.
Comprueba que tu imagen coincide con esta versión:
Disco	Archivo	SHA-1	CRC32
1	Yarudora Series Vol. 1 - Double Cast (Japan) (Disc 1).bin	be64bbb6be6a34b03e6d485bfa32174978dbc00f	10B7D961
2	Yarudora Series Vol. 1 - Double Cast (Japan) (Disc 2).bin	d01fc1b572d0ad208e7100751e6ee000a125516b	6FE9E335
Python 3 para el aplicador (o cualquier programa que aplique parches BPS).
Instalación

Windows

Descarga y descomprime el último archivo de Releases.
Haz doble clic en parche/Aplicar_en_Windows.bat.
Arrastra a la ventana el .cue (o el .bin) original de un disco y pulsa Intro.
Se crearán Double Cast (ES v1.0) (Disco N).bin y su .cue junto a tu original. Repite con el otro disco.
macOS

Descarga y descomprime el último archivo de Releases.
Haz doble clic en parche/Aplicar_en_Mac.command. Si macOS lo bloquea: clic derecho → Abrir → Abrir.
Arrastra a la ventana el .cue (o el .bin) original de un disco y pulsa Intro.
Se crearán Double Cast (ES v1.0) (Disco N).bin y su .cue. Repite con el otro disco.
Si no tienes Python 3, el script te indicará cómo instalarlo.
Terminal (macOS, Linux o Windows)

python3 parche/aplicar_traduccion.py "/ruta/completa/a/Yarudora Series Vol. 1 - Double Cast (Japan) (Disc 1).cue"
El aplicador reconoce el disco y comprueba el original y el parche. Después verifica el resultado y genera un único .bin con su .cue. Nunca modifica tu original ni sobrescribe un resultado anterior.

Parche BPS manual

Aplica DoubleCast_ES_v1.0_Disco1.bps / Disco2.bps al .bin correspondiente con ROM Patcher JS, Flips o Delta Patcher. Después crea un .cue con:

FILE "nombre_del_bin_parcheado.bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
Resultado	SHA-1	CRC32
Disco 1 v1.0	ce828592090ba85eb12f81b8de98bdf26e8185f3	126AB652
Disco 2 v1.0	c42d20607f729eb17f28c41c93931eaef638f457	0EF03C96
Cómo jugar

Probado en RetroArch + PCSX ReARMed con BIOS japonesa.
Carga el .cue traducido. Para cambiar de disco cómodamente, crea un .m3u con los dos .cue:
Double Cast (ES v1.0) (Disco 1).cue
Double Cast (ES v1.0) (Disco 2).cue
Activa la tarjeta de memoria: el disco 2 empieza cargando la partida guardada al final del disco 1.
Decisiones de traducción

Elemento	Decisión	Motivo
Nombres de personajes	Romanización habitual sin macrones: Mitsuki, Shiho, Haruka, Shoko, Goda, Hanazono, Futamura, Sakuma…	Preferencia del proyecto
部長 (Haruka)	«la presi»	Es la presidenta del club de cine
Menús y sistema	Mismos términos que en la traducción de Sampaguita	Coherencia con la serie Yarudora
Logotipo «ダブルキャスト / Double Cast» y logotipo «やるドラ»	Se mantienen	Son logotipos
Nombres del equipo en los créditos	Se mantienen en japonés	Solo se traducen cargos y encabezados
«Kisetsu wo Dakishimete», «Sampaguita», «Yukiwari no Hana»	Se mantienen	Son los otros juegos de la serie (guiño)
Mensajes internos de error del motor	Se mantienen en japonés	Solo para depuración; no salen en una partida normal
Glosario completo: docs/glosario_v1.0.csv · Decisiones: docs/decisiones_de_traduccion.md · Voz de cada personaje: docs/criterios_de_estilo.md

Problemas conocidos

Unos pocos mensajes ocupan 4 o 5 líneas y se desplazan dentro de la ventana, como en el original.
La escena del viaje a la casa de veraneo (disco 1, SCN00E) lleva internamente la cabecera de Sampaguita («Sampaguita - DISCO 1/2»). Es una errata del juego original y se ha respetado; si ves ese nombre en algún momento, es lo esperado.
Los créditos del final verdadero y algunas ramas secundarias solo se han comprobado fuera del juego, no jugando hasta ellas. Si ves algo raro, repórtalo.
Cómo reportar un fallo

Abre una issue (plantilla en docs/plantilla_issue_reportar_fallo.md) e incluye:

Versión del parche y emulador o consola, con versión y núcleo.
Dónde ocurre: disco, escena, pantalla, qué estabas haciendo.
Qué esperabas y qué viste: texto cortado, sin traducir, errata, cuelgue…
Captura y, si puedes, partida guardada o estado de RetroArch justo antes del fallo.
Si es un cuelgue: ¿ocurre también con el juego original?
Las erratas y sugerencias de estilo también son bienvenidas.

Uso de herramientas de IA

Este proyecto se ha realizado con ayuda de herramientas de inteligencia artificial (Claude, de Anthropic). La IA ha intervenido en la traducción del guion y en el análisis técnico del disco. También ha creado las herramientas de inserción y de redibujado de gráficos y las pruebas automáticas en emulador. Todo el trabajo se ha revisado y dirigido a mano, y se ha probado en emulador.

Créditos

Traducción, herramientas y pruebas: FuchikomaRed

Fuentes usadas en los gráficos: DejaVu Sans (licencia libre Bitstream Vera/DejaVu), Liberation Sans (OFL), Noto Sans/Serif CJK (OFL), Comic Relief (OFL).
Juego original © 1998 Sony Computer Entertainment / Sugar & Rockets / Production I.G.
Aviso legal

Proyecto de aficionados sin ánimo de lucro, no afiliado a Sony Interactive Entertainment, Sugar & Rockets ni Production I.G. No se distribuye ningún contenido con derechos de autor: solo diferencias binarias. Necesitas tu propia copia legal del juego.
