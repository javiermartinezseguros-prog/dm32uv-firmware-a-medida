# Nuestra versión de OpenDMR (borrador del 09/12/2026)

Base: OpenDMR de va3bpf, rama `develop`, commit 59c4b6e (actualizada el 10/12/2026 desde 278e6b0, que a su vez venía
de 6d5a1c4 — sin novedades propias en esos commits de upstream, solo se sumó lo de ellos: AGC de recepción con
niveles, batería visible siempre junto al ícono —lo mismo que ya habíamos hecho nosotros, lo resolvieron ellos
igual—, GPS para YSF, filtro de elevación del satélite, arreglo del AFC en FM —antes quedaba prendido también en FM,
ahora solo en los modos digitales—, y "sostener" un grupo P25 con una tecla). Código público; licencia: uso no
comercial, ver `LICENSE`.
Todo lo nuestro está marcado con `OWN` en los comentarios. Para ver exactamente qué cambió: `git status` y `git diff`.

## Qué se agregó (SIN COMPILAR, sin probar en la radio)

### 1. Diagnóstico de canal (`src/app/diag_screen.c`, generalizado el 09/12/2026, pedido por Javier)
Empezó siendo "Diagnóstico P25" (un solo modo); Javier pidió que funcionara en todos los modos del canal, tanto
digitales como analógicos, sobre todo para "escanear" y detectar qué falta configurar bien al buscar una frecuencia.
Quedó así, con la misma profundidad de antes donde hay con qué, y honesto donde no:

- **P25** (sin cambios de fondo): señal en dBm, NAC configurado (¡ojo: si el canal no tiene NAC guardado, usa 293!),
  último NAC oído (sea cual sea, vía `p25_radio_diag()` en `src/services/p25_radio.c/.h`, que anota el dato ANTES
  del filtro de NAC de `unit()`), tipo de unidad (HDU/LDU1/LDU2/TSDU...), unidades decodificadas y de otro NAC,
  unidades de voz y con error, cifrado (algoritmo), si oye canal de control. SK1: bloquea el canal justo en el NAC
  que detectó (no "cualquiera" — mejor si hay más de una red P25 cerca), o activa `P25 trunking` sobre un canal de
  control. **Cifrado: a propósito sin botón** — el firmware no tiene ningún descifrador, haría falta la clave de
  la red (que el aire nunca transmite), y descifrar tráfico ajeno sin permiso es ilegal igual.
- **NXDN** (nuevo, mismo patrón que P25 pero con RAN en vez de NAC): se agregó `nxdn_radio_diag()`/
  `nxdn_radio_diag_clear()` en `src/services/nxdn_radio.c/.h`, que anota el RAN real en el aire ANTES del filtro
  (`on_frame()`, antes de comparar contra `tx_ran`). SK1 bloquea el canal en el RAN detectado, mismo mecanismo
  que el NAC de P25 (`codeplug_set_nxdn_ran()`, 0-63, 0 = cualquiera).
- **FM (y, con menos detalle, AM/USB/LSB)**: compara portadora (`radio_has_carrier()`: abre el squelch por ruido,
  antes del tono) contra audio (`radio_audio_heard()`: squelch Y tono). Portadora sin audio, con señal buena, casi
  siempre es el CTCSS/DCS mal puesto. SK1 prende el Monitor (`radio_monitor()`, ya existía en el firmware, solo
  para modos analógicos) para escuchar igual pese al tono; si la pantalla lo prendió, lo apaga sola al salir. No hay
  manera de "poner cualquier tono": eso lo decide quien transmite, por eso el arreglo es escuchar, no adivinar.
- **DMR**: sincronismo (`dmr_has_sync()`, encuentra el ritmo de las ráfagas SIN filtrar por código de color) contra
  llamada decodificada (`dmr_channel_busy()`+`dmr_call()`, con el código de color Y el destino ya filtrados).
  Sincronismo sin llamada avisa a revisar el código de color o el TG/grupo RX, **sin botón SK1**: a diferencia de
  P25 (NAC) y NXDN (RAN), DMR no tiene ningún "cualquier código de color" al que anclarse, y el código de color real
  en el aire no está anotado en ningún lado todavía — instrumentarlo habría significado tocar `dmr.c`, que es
  código más cercano al vendor y no se revisó a fondo para este cambio.
- **AM/USB/LSB (fuera del tono), M17, YSF, D-STAR**: solo señal (hay o no hay), con el aviso explícito de que
  todavía no hay diagnóstico propio para ese modo — no se quiso inventar nada sin mirar esos receptores a fondo.

Sincronismo/llamada/portadora/audio "vistos" quedan prendidos desde que se abrió la pantalla (o desde la última vez
que se tocó `*`): un flag que solo vale en el instante se perdería entre un redibujo y el siguiente. Tecla `*`:
pone todos los contadores y esos "vistos" en cero. Tecla SK1: aplica el arreglo del renglón de abajo, si hay uno
("SK1 arregla" / "SK1 fix"); es un cambio EN LA RADIO EN USO (`radio_set_channel()` o `radio_monitor()`), no se
guarda en el codeplug — para que quede, hay que entrar a Detalles del canal y guardarlo ahí.

### 2. Espectro (`src/app/spectrum_screen.c`)
Barrido de 110 frecuencias alrededor de la que tenía la radio (paso 6,25 / 12,5 / 25 kHz con ARRIBA/ABAJO),
una barra por frecuencia con la intensidad de señal; IZQ/DER mueve un marcador; abajo, frecuencia y nivel del marcador
y el pico más fuerte. Solo recibe (canal FM de solo recepción). No es un SDR: escucha de a una frecuencia.

### 3. Porcentaje de batería siempre visible (`src/ui/widgets/bars.c`)
El firmware original ya calculaba y dibujaba el número, pero solo cuando la pantalla NO tenía reloj a la vista
(para no amontonar). Javier pidió verlo siempre junto al dibujito. Cambio de una línea: se sacó el `if (!has_time)`
que lo ocultaba. Es seguro: más abajo, lo que podría no entrar (`item2`, el ícono de la pantalla) ya se frena solo
cuando no hay lugar antes de `right`; este cambio solo corre ese límite un poco, nunca dibuja fuera de la pantalla.
Se aplica a TODAS las pantallas (es la barra de arriba de todas), no solo a las dos nuevas.

### 4. Menú (`src/app/menus.c`)
Dos entradas nuevas AL FINAL del menú principal (a propósito: las teclas rápidas apuntan por posición),
con sus propias claves de texto (`TEXT_DIAG`, `TEXT_SPECTRUM`), ya no prestadas. `TEXT_DIAG` se llamó
`TEXT_P25_DIAG` mientras la pantalla era solo P25; se renombró al generalizarla (09/12/2026).

### 5. Las dos pantallas nuevas, también en español
Todo lo que se ve en Diagnóstico de canal y en Espectro (títulos, rótulos de renglón, los mensajes de causa
probable, el texto del botón SK1, "Pico ... dBm") pasa por `text(TEXT_x)`, igual que el resto del firmware
— antes eran literales en inglés metidos directo en el código. `tools/text/languages/en.json` tiene 571 claves
en total; `tools/text/gen_text.py` (es Python, no necesita compilador) regenera `src/ui/text/text.h`, `text_en.c`
y `text_keys.c` a partir de ese archivo. Lo que NO se tradujo, a propósito: las siglas de los protocolos (NAC,
RAN, CC, HDU, LDU1, LDU2, TSDU, TG) y las unidades/pasos del espectro (6,25/12,5/25 kHz, "< >"), igual que el
resto del firmware no traduce esas abreviaturas.

Para el español: se creó `tools/text/languages/es.json` (no viene en el repo — solo `en.json` viene; español y
chino son traducciones oficiales que se distribuyen aparte, en el paquete del lanzamiento), con base en el
`es.json` que ya tenía instalado Javier (`OpenDMR-0.12.2-games`, en
`F:\VM-DM32\compartida\OpenDMR-0.12.2-games\languages\es.json`). Ese `es.json` instalado le faltaban 63 claves de
antes (de versiones más nuevas que la que tiene cargada) — un hueco previo, no de este cambio; Javier pidió
completarlo (09/12/2026) y quedó traducido entero. Se validó con `tools/text/check_lang.py` (sin errores) y con
`gen_text.py` (que de paso revisa todos los `.json` de la carpeta): 573 claves, 571 coinciden con `en.json` más
dos huérfanas inofensivas que el firmware ignora.

La maqueta (`../maqueta/Maqueta-pantallas-nuevas.html`) tiene un selector Español/English, y el diagnóstico de
canal ahora deja elegir entre 16 escenarios (P25, NXDN, FM, DMR y el genérico) para ver qué cambia según el modo;
probado con el arnés de Node, sin capturas de pantalla.

### 6. Copiar frecuencia + subtono (`src/app/freq_scan_screen.c`, nuevo, pedido por Javier el 09/12/2026; renombrado
de "Buscador de frecuencia" el 10/12/2026 por la tarde — es la misma función que los Baofeng llaman "Frequency Copy")
Un botón para encontrar en qué frecuencia (VHF o UHF) está transmitiendo otro equipo y con qué subtono, y guardarlo.
No fue necesario inventar el barrido de subtono: la radio YA lo tiene (`vfo_screen.c` `tone_scan_set()`/
`tone_scan_step()`, usado hoy por el menú rápido del VFO, "Tone Scan") — se reusó la misma idea (cada tono de
`tones.c`, 200 ms, hasta que `radio_audio_heard()` abre), igual que el "VFO --> New Chan" de `quick_menu.c`
(`codeplug_write_new_channel()`) para guardar. Lo nuevo es la pantalla: elegís banda (los rangos reales de la radio,
no la banda de aficionados: 137,0-180,0 MHz y 280,0-520,0 MHz, de `codeplug.c` "bands"), un botón busca portadora en
toda la banda, otro busca el subtono, y con SK1/SK2 lo guardás como canal nuevo o lo cargás al VFO en uso. Igual que
Espectro: `channel()` le dice a la tarea de UI qué sintonizar, la pantalla nunca llama a `radio_set_channel()`
directo mientras barre. El canal nuevo NO se agrega a la zona en uso (para no repetir esa lógica): queda en "todos
los canales", y se puede agregar a una zona después con "Add to Zone" como cualquier otro.

**Ampliado el 10/12/2026 por la tarde (pedido de Javier, inspirado en el "copiar frecuencia" del Baofeng V17 Pro):**
barrer las 43 MHz de VHF o, peor, las 240 MHz de UHF (280,0-520,0, mucho más de lo que cualquier radio realmente usa)
de 25 kHz en 25 kHz tarda minutos — demasiado para "apretá el botón mientras el otro equipo transmite". Ahora, en
"Elegir banda", escribir una frecuencia con el teclado (mismo widget `digit_entry_t` que usa el VFO para la suya,
`set_center()`) la fija como punto de partida, y arriba/abajo elige cuánto alrededor barrer (±0,5 / ±2 / ±5 MHz,
`SPAN_10HZ`); sin escribir nada, se comporta exactamente igual que antes (toda la banda). Aplica a los dos barridos,
el de portadora FM y el de canal de control P25 (comparten `sweep_low()`/`sweep_high()`). Compiló limpio; sin probar
en el aire todavía, igual que el resto de esta pantalla.

### 7. Posición por DTMF (`src/services/dtmf_position.c`, nuevo, pedido por Javier el 09/12/2026)
Para compartir la posición GPS con colegas que tienen el mismo DM-32UV pero no licencia de aficionado (por eso no
puede ser APRS). 16 dígitos DTMF: marcador + 2 dígitos de "quién sos" (00-99, no hay señal distintiva sin licencia)
+ latitud/longitud redondeadas a 1/1000° (~100 m, para entrar en los 16 dígitos) + 1 dígito de verificación. El
envío reusa `tx_screen_send_dtmf()` que ya existía (se agregó "Enviar posición" al menú rápido de canal/VFO, en FM).
Lo nuevo de fondo es el DECODIFICADOR (lo único que pidió Javier): un detector de tonos Goertzel sobre el audio de
FM, con el mismo framework que usan APRS/NXDN (`afrx.h`), pero sin necesitar la memoria compartida que ellos usan
(`OVERLAY_NONE`: el estado del detector es un puñado de acumuladores, no un demodulador entero). Corre en la tarea
de radio; solo guarda lo decodificado en una lista chica — el cartel ("Posición: colega 07, 12 km NE", como el de
APRS) y el bip se muestran después, desde la tarea de entrada (`input.c`, al lado de `aprs_heard_tick()`), nunca
desde la tarea de radio directo. Interruptor nuevo en Opciones de radio ("Posición DTMF") para activar la escucha;
si APRS ya está usando el receptor compartido en ese canal, este cede (no se probó qué pasa si un canal quisiera
los dos a la vez — no es el caso de Javier).
**Sin probar con tonos reales**: los coeficientes de Goertzel y los umbrales (cuánto debe ganarle un tono al
segundo candidato, qué tan fuerte tiene que ser para no ser ruido) se calcularon a mano, no se midieron contra una
señal real — es lo primero para ajustar cuando se pueda probar entre dos radios.

## Lo que falta / dudas (para la primera compilación y prueba)
- **Compiló, por primera vez, el 10/12/2026 de madrugada** (compilador `csky-gnu-win64` 13.3.0 + `make` 4.4.1
  portable, en `D:\SEGUROS\00-CLAUDE\OpenDMR-propio\toolchain`). Se compiló primero el original SIN cambios (`fuente-original`, mismo
  commit 278e6b0) para comparar, y después el árbol con las 4 funciones nuevas:
  - Original: `opendmr_BFUV32.bin` = 926.980 bytes, 0 errores/0 warnings, RAM libre = 12.596 bytes.
  - Con las 4 funciones nuevas: `opendmr_BFUV32.bin` = 938.660 bytes, 0 errores/0 warnings, RAM libre = 11.620 bytes.
  - Costo real de las 4 funciones nuevas juntas: +11.680 bytes de binario, −976 bytes de RAM libre (coincide
    exacto con lo que crece el `.bss`). Nada preocupante.
  - `make check-cpu` (que el binario sea para el CPU real de la radio, CK803S, no CK810) OK en los dos.
  - `make check-configs` (11 combinaciones de depuración: `RX_CAPTURE`, `DELAY_LOG`, `DEBUG=mic/p25/modem/vocoder/dmr`
    y combinadas) OK en las 11, ninguna se queda sin RAM.
  - Se corrigieron 2 errores de compilación simples, mecánicos, de las funciones nuevas (nada de diseño):
    faltaba `#include "p25_phy.h"` en `dtmf_position.c` (ahí vive `AFREC_BW_FLAT`, pese al nombre del archivo,
    no es nada específico de P25); y en `diag_screen.c` una variable local se llamaba igual que la función
    `dmr_call()` de `dmr.h` y la tapaba — se renombró la variable a `call`.
  - **Cargado y probado en la radio real el 10/12/2026**: flasheó bien desde la VM (menú opción 5), aparecen
    las 3 pantallas nuevas en el menú ("Channel diagnosis"/"Spectrum"/"Frequency finder", y después en español
    al cargar el `es.json` actualizado desde el CPS, página Idiomas). Paquete de prueba usado:
    `F:\VM-DM32\compartida\OpenDMR-propio-10dic2026` — **ojo**: para que ande "Abrir el CPS" (opción 1) y la
    carga de idioma hace falta que esa carpeta tenga, además de `opendmr.bin` y `tools/`, un `opendmr-cps.html`
    propio (se puede copiar el de cualquier paquete instalado, el CPS no depende de la versión de firmware) y
    una carpeta `languages/es.json` — si no, la opción 1 del menú de la VM falla (`ERR_FILE_NOT_FOUND`) en cuanto
    `firmware.sh` actualiza `version.txt` a la carpeta nueva. También hace falta `tools/fonts/` (la fuente que usa
    `fw_update.py` para dibujar la barra de progreso) además de `tools/debug/` y `tools/backup/`.
  - **Probado con P25 real (10/12/2026, canal "Pol Brown 1")**: el diagnóstico acertó — identificó bien un canal
    de control (solo datos, TSDU, sin voz) y dos canales con cifrado real (algoritmo 0xAA, de la propia red, no
    un error nuestro: a propósito no hay botón para eso, el firmware no descifra nada).
  - **Bug confirmado y ARREGLADO el 10/12/2026: SK1 "activar P25 trunking" en Diagnóstico de canal no quedaba
    prendido.** Al apretarlo mostraba el cartel de confirmación ~2s y después volvía a ofrecer SK1, como si no
    hubiera pasado nada. Probado en la radio: por **Detalles del canal → Red troncal P25 → On → guardar** (el
    camino original, no tocado por nosotros) SÍ quedaba prendido y estable ("Red troncal: oído (CC)", deja de
    ofrecer el arreglo) — confirmó que el mecanismo de fondo (`radio.c`, `p25_radio.c`) funciona bien; el problema
    era específico de cómo `fix_screen()` en `diag_screen.c` aplicaba el cambio "solo en vivo"
    (`edit.flag3 |= CODEPLUG_FLAG3_P25_TRUNK; radio_set_channel(&edit);`, sin guardar en el codeplug). Repasé a
    fondo `radio_set_channel()`/`radio_get_channel()`/`rs.requested` en `radio.c` y el seguimiento de llamada en
    `p25_radio.c` (`radio_p25_follow_frequency()`) sin encontrar qué lo pisaba — se descartó Doble Escucha. En vez
    de seguir cazando el punto exacto, se cambió el diseño: ahora `FIX_ENABLE_TRUNKING` usa el mismo camino que
    Detalles del canal (`channel_details_current_ref()` + `codeplug_write_channel()` / `vfo_screen_save()`), que
    ya está confirmado que funciona. Compiló limpio; **todavía no se volvió a probar en el aire** con esta versión.
  - **Nuevo hoy: contador de "Asignaciones" en Diagnóstico de canal (P25).** Mientras se investigaba por qué no se
    escuchaba nada en "Pol Brown 1" (control channel sano, mucha señalización, cero llamadas en más de 45 min), se
    vio que no había forma de saber si hubo intentos de llamada que se descartaron (por filtro, cifrado, etc.) o
    si simplemente no pasó nada. Se agregaron 3 contadores en `p25_radio_stats_t` (`grants_seen`, `grants_followed`,
    `grants_encrypted`, incrementados en `tsdu()`/`follow_grant()` de `p25_radio.c`) y un renglón nuevo en el
    diagnóstico: "Asignaciones: N (seguidas X, cifradas Y)". Sin probar en el aire todavía.
  - **Nuevo hoy: el Buscador de frecuencia ahora también busca canales de control P25**, no solo portadora FM.
    SK2 en "Elegir banda" arranca un barrido en modo P25 (NAC "cualquiera", pasos de 12,5 kHz en vez de los 25 kHz
    de FM) y se detiene apenas decodifica una trama TSDU (`freq_scan_screen.c`, `p25_scan_step()`); al encontrarlo
    bloquea el NAC oído y prende el troncal P25 automáticamente, y guarda el canal con "Solo RX" puesto a
    propósito (para no poder transmitir sin querer en una red troncal ajena). Pensado para no tener que buscar a
    mano, canal por canal, ni en foros de internet, como se hizo hoy con lo de Lanús. DRAFT sin compilar-probar en
    el aire: el tiempo de espera por paso (`P25_SETTLE_MS` = 300 ms) es un supuesto, igual que `SETTLE_MS` del
    barrido FM.
  - **Nuevo hoy: el "N° de colega" del decodificador DTMF ya no está fijo en 0.** Se guarda en el bloque
    `extra_options.h` (reutilizando el byte `spare`, que ya estaba libre para esto — no cambia el tamaño del
    bloque) y se puede cambiar directamente desde la radio: **Opciones de radio → N° de colega (DTMF)**, 0 a 99,
    sin necesidad de CPS. `quick_menu.c`'s "Enviar posición" ahora manda ese número en vez de 0 siempre. (No se
    tocó el CPS en sí — sería un proyecto aparte, ver más abajo.)
  - **Todavía sin validar con señales reales**: el diagnóstico de NXDN/DMR (P25 y FM ya validados), el
    decodificador DTMF en sí (punto 7), y las 3 cosas nuevas de este bloque (SK1 arreglado, contador de
    asignaciones, barrido P25, N° de colega).
- Espectro: tiempo de espera por frecuencia (`SETTLE_MS` = 60 ms, supuesto), si el parlante hace ruido mientras barre, escala de `radio_signal_raw()` (supuesta igual a `radio_signal()`), límites de banda.
- Diagnóstico de canal: las reglas de cada modo son simples, hay que ajustarlas con señales reales — sobre todo
  NXDN y DMR, que nunca se probaron ni en la maqueta real ni en la radio (P25 ya validado hoy, ver arriba; FM
  comparte casi toda la lógica con lo que ya se pensó antes). Los umbrales de señal (`WEAK_DBM`/`SIGNAL_DBM`) son
  un supuesto, no una medición. El bug de SK1 de "activar P25 trunking" se arregló el 10/12/2026 (ver arriba),
  falta volver a probarlo en el aire para confirmar que el arreglo también quedó estable.
- Ícono propio.
- Escáner de NAC/RAN uno por uno: no se hizo a propósito (con NAC/RAN "cualquiera" el receptor ya acepta todos; el diagnóstico muestra el que oyó).
- Buscador de frecuencia: igual que Espectro, `SETTLE_MS`/`TONE_SCAN_MS` son supuestos; falta ver con la radio real
  si el barrido de toda la banda UHF (280-520 MHz, mucho más ancha que la de aficionados) tarda razonable.
- Posición por DTMF: falta ajustar los umbrales del decodificador contra tonos reales (ver el punto 7 de arriba);
  no hay forma de elegir el número de colega (0-99) todavía, queda fijo en 0 — si hace falta, se puede agregar un
  número de configuración, pero no se tocó `settings_t` (su formato es fijo, lo usa también la CPS).
- Maqueta: no se actualizó esta vez para las dos cosas nuevas (el cambio ya era grande); se puede hacer aparte.
- Cargar en la radio solo por la máquina virtual (opción 5 del menú, con respaldo). Nunca desde Windows.

## Brújula (12/12/2026)

`src/app/compass_screen.c`, escrita de cero (la idea se vio en WaveX; no se copió código). Rumbo del GPS, marcar un punto y volver (marca en RAM). Sin probar en la radio. Sin Python/sh desde la reinstalación de Windows: compilar con `D:\SEGUROS\00-CLAUDE\OpenDMR-propio\herramientas\compilar.ps1` y regenerar textos con `gen_text.js` (node de Playwright). Copia previa: `_backups-20261212\antes-brujula`.

## Equipo (13/12/2026)

`src/app/team_screen.c`: hasta 8 estaciones con posición (DTMF, APRS, DMR) alrededor nuestro. Las posiciones DTMF ahora entran en last_heard como `#NN` y viajan en 1/10000 de grado, base 16, marcador 'B' (incompatible con el formato anterior). Sin probar en el aire. Copia previa: `_backups-20261212\antes-equipo`.

## Mapas (13/12/2026)

`D:\SEGUROS\00-CLAUDE\OpenDMR-propio\mapas`: `mapas.js` (sección Mapas del CPS, formato descripto ahí), `armar.js` (la une al CPS original), `probar.js` (prueba headless con la muestra de Bariloche). Firmware: `app/map_view.c` (dibuja desde flash 0x800000-0xC00000), `team_screen.c` (mapa de fondo y zoom), `cable_link.c` (permite grabar esa área). Sin probar en la radio. Copia previa: `_backups-20261212\antes-mapas`.

## Nombres y Buscar señal (13/12/2026)

Equipo usa el nombre del contacto privado cuyo número es el N° de colega (`dtmf_position_contact_name`). `app/seek_screen.c`: búsqueda por intensidad con pitidos, historial y punto GPS del máximo. Sin probar. Copia previa: `_backups-20261213\antes-nombres`.

## Recorrido y arreglo DTMF (13/12/2026)

`services/track.c`: puntos en flash 0xBF0000-0xC00000; `app/track_screen.c`; se dibuja también en Equipo. ARREGLO: `dtmf_position_tick()` no se llamaba desde `input.c` (desde el 09/12). Copia previa: `_backups-20261213\antes-recorrido`.

## Diseño de las 4 pantallas propias (13/12/2026)

Brújula, Equipo, Buscar señal y Recorrido rediseñadas con tarjetas y chips (mismas funciones y teclas). Textos nuevos con `herramientas\textos_estetica.js` (recargar es.json en la radio). Maqueta: `herramientas\maqueta_estetica.js`. Compila sin errores (953580 bytes). Paquete `OpenDMR-propio-estetica-13dic2026`. Sin probar en la radio. Copia previa: `_backups-20261213\pre-estetica`.

## Diseño del resto de las pantallas propias e íconos (13/12/2026)

Copiar frecuencia, Diagnóstico de canal y Espectro rediseñadas; 7 íconos propios en el menú. Arreglados: mensajes largos cortados y los carteles que se contaban en `draw()` (ahora por tiempo). Textos: `herramientas\textos_estetica2.js`. Compila sin errores (956172 bytes). Paquete `OpenDMR-propio-completo-13dic2026`. Sin probar en la radio. Copia previa: `_backups-20261213\pre-estetica2`.

## Base 0.12.8 y funciones de Peperina (14/12/2026)

Rama local `propio` (git). Base: va3bpf v0.12.8. De Pablog5395/OpenDMR (peperina-0.12.7-20261214, uso no comercial): letra grande en menus, recepcion ampliada solo RX (ademas aca no transmite mientras se escucha en banda ampliada) y el motor de Copiar frecuencia (contador y CTCSS/DCS del chip) dentro de nuestra pantalla; sin juegos. quick_menu.c desaparecio: 'Enviar posicion' esta en channel_actions.c. El N de colega paso a los bits 24..30 de extra_options; TRACK al bit 20. Binario 930768 bytes, 10020 bytes de RAM libre. Paquete `OpenDMR-propio-0128-14dic2026`. Sin probar en la radio. Copia previa: `_backups-20261214\fuente-antes-0.12.7`.

## Cambios del 18/12/2026 (rama sin-m17-dstar, SIN PROBAR EN RADIO)

- Quitados M17 y D-STAR para hacer lugar.
- De Peperina: mensajes APRS, rutas, APRS por satelite, indicativo/SSID/ruta en Opciones APRS.
- Propio: cascada en Espectro; el acuse automatico solo con APRS encendido (SK1+1), en el mismo canal y
  dentro de 20 s; el acuse recibido vale solo si viene de la estacion a la que se escribio.

## Tier III, solo escucha (motor de RadioFoundry, MIT, src/t3)

- Una zona llamada "T3 ..." es un sistema. Canales DMR; los que empiezan con "CC" son de control (ninguno: el primero).
- El numero al final del nombre del canal es su numero logico (LCN); sin numero, su lugar en la zona.
- Grupos seguidos: contacto y lista RX del canal elegido; sin ninguno, todos.
- Nunca transmite ni se registra (el PTT da "solo recepcion"). Solo en la pantalla de canal, no en VFO ni escaneo.
- SIN PROBAR EN RADIO: probado solo con tramas simuladas en la PC.

## Datos, P25 fase 2 y Capacity Plus (18/12/2026) — SIN PROBAR EN RADIO

- **Recibir datos** (menú, debajo del espectro): ACARS (canal en AM), VDL2 y POCSAG (en FM), sobre la frecuencia en la
  que está la radio; izquierda/derecha cambia, arriba/abajo recorre los últimos 4 mensajes. No transmite; el parlante
  queda callado. `services/data_rx.h` (de DM32-nxdn-p25, MIT), `data_radio.c`, `app/data_screen.c`.
  VDL2 graba a 32 kHz cambiando el reloj de muestreo de FM mientras está abierto: es lo más incierto.
  ACARS probado en la PC con una grabación real; POCSAG y VDL2 solo con las señales simuladas del origen.
- **P25 fase 2** (solo recepción, desde un control fase 1 con canal P25 troncalizado): `make clean && make PRIVADO=1`.
  Demodulador probado en la PC con señal simulada. Sin control TDMA, sin transmitir, sin registrarse.
  La pantalla puede perder el "CC" mientras sigue una llamada.
- **Capacity Plus** de un sitio, solo escuchar, también `PRIVADO=1`: zona llamada "CAP ...", un canal DMR por
  repetidora con el número de canal lógico al final del nombre; grupos como en Tier III.
- **`PRIVADO=1` es solo para la radio propia**: lleva código GPL-3.0 (`src/privado`), que no se puede repartir junto
  con la licencia no comercial de OpenDMR. No publicar ese .bin ni ponerlo en kits.
- No se agregó transmisión en ningún sistema troncalizado.

## Canal nuevo más simple desde el VFO (19/12/2026) — SIN PROBAR EN RADIO

- **Nombre al crear**: "VFO → Canal nuevo" ya no escribe directo "Canal nuevo N"; abre una pantalla para escribirle
  un nombre (como la del indicativo APRS), con ese nombre de más abajo como valor inicial para editar o borrar y
  escribir otro. ATRÁS con el campo vacío cancela: no se crea el canal. `app/channel_name_entry.c` (nuevo).
- **Atajo directo**: nueva acción de tecla "Canal nuevo directo" (`KEYMAP_VFO_TO_NEW_CHANNEL`, Opciones → Teclado,
  sin tecla asignada de fábrica). Asignada a una tecla, salta directo a "¿Canal nuevo?" sin pasar por la grilla del
  menú rápido de VFO; después sigue igual, pidiendo el nombre.
  `channel_grid.c`: su `enter(arg)` ahora, si `arg` no es nulo, lo toma como la acción a confirmar ya mismo (antes
  solo lo usaban para resetear la fila; ningún llamado existente le pasaba algo distinto de NULL).
- Compila limpio (común y `PRIVADO=1`), pytest sin cambios respecto a antes (43 pasan, 1 falla igual que ya fallaba
  en el código original, 1 salteada por falta de numpy). Sin probar en la radio: ni el atajo de tecla ni la
  pantalla de nombre.

## Módulos opcionales por bandera (19-20/12/2026) — SIN PROBAR EN RADIO

Pedido de Javier: poder armar un firmware a medida, módulo por módulo, para ahorrar memoria. Antes, M17 y D-STAR
estaban afuera a la fuerza (`SIN_MODOS` sin condición) y el resto (datos ACARS/VDL2/POCSAG, Tier III, Mapas) siempre
adentro. Ahora cada uno tiene su bandera de `make` (`src/Makefile`), de fábrica igual que antes:

| Bandera | Prende | Archivos que entran/salen | Valor de fábrica |
|---|---|---|---|
| `M17=1` | M17 (voz y SMS) | `services/m17_core.c m17_demod.c m17_radio.c c2enc.c c2dec.c` | `0` (afuera) |
| `DSTAR=1` | D-STAR | `services/dstar_core.c dstar_demod.c dstar_radio.c` | `0` (afuera) |
| `DATOS=0` | — (apaga) | `services/data_radio.c` (ACARS, VDL2, POCSAG) | `1` (adentro) |
| `TIER3=0` | — (apaga) | `services/t3_listen.c`, `app/t3_zone.c`, y las carpetas `t3/dmr/trunk` y `t3/fec` | `1` (adentro) |
| `MAPAS=0` | — (apaga) | `app/map_view.c` | `1` (adentro) |

Con cualquiera apagado, el resto del firmware sigue llamando sus funciones igual (el canal se puede poner en modo
M17, por ejemplo): `services/stub_modulos.c` (antes `modos_quitados.c`) les da una versión que no hace nada, por
`#ifdef OPENDMR_SIN_<MODULO>` (lo define el Makefile). Prender el módulo saca sus funciones de ese archivo (el
`#ifdef` deja de entrar) y mete el archivo real en la compilación.

**Capacity Plus (`PRIVADO=1`) depende de Tier III**: una zona "CAP ..." es un caso de las "T3 ...", las dos usan la
misma maquinaria de `t3_zone.c`/`t3_listen.c`. Por eso el Makefile fuerza `TIER3=1` cuando se pide `PRIVADO=1`,
pase lo que pase con la bandera `TIER3` que se haya puesto.

**Ya no hace falta una rama aparte para "todos los modos digitales, sin ACARS"** (lo que se iba a hacer hoy): es
`make M17=1 DSTAR=1 DATOS=0` sobre esta misma rama (sumale `PRIVADO=1` si además querés P25 fase 2 y Capacity Plus,
solo para tu radio).

Probado (`make clean && make <banderas> -j8`, sin tocar la radio):
- Por defecto (sin banderas): compila igual que antes (929648 bytes de texto, contra 929628 de ayer: la diferencia
  es la pantalla de nombre de canal de hoy, no esto).
- `M17=1 DSTAR=1 DATOS=0`: compila limpio (957948 bytes de texto); mismas advertencias de siempre en
  `aprs_msg.c` y `data_screen.c`, ninguna nueva.
- `make check-configs` (agrega `M17=1 DSTAR=1 DATOS=0 TIER3=0 MAPAS=0 PRIVADO=1` a la lista de siempre): corriendo,
  falta confirmar que entran en la RAM.

**Lo que falta**: correr `make check-configs` hasta el final (RAM libre de cada combinación) y probar en la radio.
Capacity Plus y P25 fase 2 siguen como un solo interruptor (`PRIVADO=1`): separarlos en dos banderas propias queda
pendiente, igual que el resto de "lo no básico" (APRS, satélites, mensajes), que no se tocó hoy por ser una parte
mucho más entreverada con el resto del firmware.

**19/12/2026 — "Firmware a medida" desde MiHandy, y el compilador instalándose solo**: la pantalla nueva de MiHandy
(`cps-propio`, 0.19.0) tilda estas 5 banderas (nunca las de `PRIVADO=1`/P25 fase 2/Capacity Plus, esas siguen siendo
"solo para tu radio" a mano) y arma el comando `make` para copiar. Para quien no tiene el compilador instalado,
agregué `tools/toolchain/instalar.sh` (Linux/WSL) y `tools/toolchain/instalar.ps1` (Windows): bajan
`csky-gnu-*` de la misma Release que ya usaba el README (`va3bpf/OpenDMR` tag `toolchain-gcc-13.3.0`) si todavía no
está, y si se les pasan banderas (`M17=1 DSTAR=0 ...`) hacen `make clean && make` con ellas. Probado de verdad:
`instalar.sh M17=1 DSTAR=0 DATOS=1 TIER3=1 MAPAS=1` sobre el compilador que ya tenía instalado (no bajó nada,
como corresponde) y compiló limpio. No pude probar la descarga del compilador en limpio (no quise bajar 300 MB
de nuevo ni tocar `~/csky-gnu`), ni el script de Windows (no tengo esa PC a mano). Pendiente que alguien sin el
compilador lo pruebe alguna vez.

**19/12/2026 — P25 (fase 1), NXDN y YSF, también con su bandera**: eran los tres únicos "siempre incluidos" que de
verdad se podían separar sin tocar nada compartido. Investigué antes de tocar nada: `p25_demod.c`/`p25_phy.c` (y
`p25_tsbk.c`/`imbe_*` de `../p25/c`) siguen siempre adentro, porque son del modem en general — los usa también
M17, NXDN, YSF y DMR, y Capacity Plus (PRIVADO=1) usa `p25_tsbk.c` aparte; `p25_ev_log` (el registro de retardo de
voz) también es de todos los modos. Lo que de verdad es "P25 fase 1 nomás" es `services/p25_radio.c` +
`services/p25_lockouts.c`, que ahora se sacan con `P25=0`. NXDN (`nxdn_core.c nxdn_radio.c nxdn_id.c`) y YSF
(`ysf_core.c ysf_radio.c ysf_gps.c`) ya estaban aislados igual que M17/D-STAR — mismo patrón de stub en
`services/stub_modulos.c`. De fábrica (`?= 1`) siguen incluidos los tres, igual que el firmware de siempre.

Probado (`make clean && make <banderas> -j8`, sin tocar la radio): `P25=0` (868716 B de texto, -61 KB),
`NXDN=0` (914964 B, -15 KB), `YSF=0` (918116 B, -11,5 KB), los tres juntos (839124 B, -90 KB de texto y -79 KB de
bss) y combinado con `M17=1 DSTAR=1 DATOS=0 TIER3=0 MAPAS=0` (el mínimo posible) y con `PRIVADO=1 P25=0` (fase 2
sin fase 1: linkea bien, como esperaba, porque `p2_radio.c` solo usa `p25_phy.h`). Agregué `P25=0 NXDN=0 YSF=0` a
`make check-configs`: las 20 configuraciones de siempre (más estas 3) linkean, con RAM libre en todas (el peor
caso sigue siendo `DEBUG=mic,modem`, con 1156 bytes libres — no cambió).

**19/12/2026 — GPS y Satélites, también con bandera propia**: la nota anterior decía que `gps.c`/`satellite.c`
estaban repartidos en 12+ archivos y que separarlos pedía revisar cada uno — cierto para GPS, exagerado para
Satélites. Revisé cada punto de llamada antes de tocar nada:

- `satellite.c` resultó estar **totalmente aislado**, igual que M17/D-STAR: solo lo usa
  `app/satellite_screen.c`, y esa pantalla ya maneja `satellite_count() == 0` en todos lados (la tenía prevista
  para cuando no hay satélites cargados en el chip de datos). Stub de un tiro, sin sorpresas.
- `gps.c` sí está repartido (`main.c`, `general_options.c`, `compass_screen.c`, `track_screen.c`, `gps_screen.c`,
  `team_screen.c`, `seek_screen.c`, `track.c`, `aprs.c`, `ui/widgets/bars.c`, `display.c`, `datetime.c`), pero
  revisando cada uno, **todos ya manejan bien "sin señal GPS"** (`gps.fix`/`.has_position` en falso): es lo mismo
  que pasa con el handy en un sótano. Varios "gps_" que aparecían en el grep (`gps_on`, `gps_ok`, `gps_valid`,
  `gps_pvt`, `gps_task`...) eran variables o funciones propias de otros archivos, sin relación con `gps.c` — hay
  que mirar cada resultado del grep, no solo contarlos.

Banderas `GPS` y `SATELITES` (`?= 1` de fábrica, como los demás modos). Stub en `services/stub_modulos.c`:
`gps_read()` devuelve todo en cero (`memset`), `satellite_count()` devuelve 0 en todos lados. Probado
(`make clean && make <bandera>=0`): `GPS=0` (927192 B de texto), `SATELITES=0` (923232 B), y el mínimo combinado
`P25=0 NXDN=0 YSF=0 GPS=0 SATELITES=0 DATOS=0 TIER3=0 MAPAS=0` (806200 B). Sumadas a `make check-configs`: las
22 configuraciones linkean con RAM libre en todas.

Con esto, **los 10 módulos que no son DMR/FM/APRS tienen bandera propia**, todos elegibles desde la pantalla
"Firmware a medida" de MiHandy: M17, D-STAR, P25, NXDN, YSF, ACARS/VDL2/POCSAG, DMR Tier III, Mapas, GPS y
Satélites. Lo único que queda sin separar es Capacity Plus / P25 fase 2 (ambos bajo `PRIVADO=1`, "solo para mi
radio", no pensado para repartir).

**19/12/2026 — Juegos: Snake de cero, con bandera propia, pedido por Javier para sumar Pac-Man, Tetris y Doom
después, cada uno opcional**: Javier había dicho que tenía acceso a un fork de terceros (LU8HPA,
`OpenDMR-0.12.2-games`) con Snake, Pac-Man y Tetris ya armados. Revisé esa carpeta: es solo el firmware compilado
(`.elf`/`.bin`) y un `LEEME.txt` describiendo los juegos — **no hay código fuente en ningún lado**, ni encontré un
repositorio público de ese fork. Le avisé y eligió "Programalos de cero": mismo diseño y controles que describe
el `LEEME.txt`, código propio nuevo.

Arranqué por Snake, el más simple, para probar la arquitectura antes de los otros dos (que tienen más estados:
fantasmas, piezas, líneas). Quedó en `app/snake_screen.c`/`.h`: tablero 14×14 (celda de 16 px), usa
`ui_timer_start()` para el paso del juego (150 ms), espera la primera flecha antes de arrancar, cualquier flecha
reinicia después de "Fin del juego" y arranca en la misma tecla, roja vuelve al menú. Sin asignación dinámica
(nada de `malloc`): todo en arreglos fijos, como pide el firmware (no hay `heap`). El azar de la comida es un
xorshift32 propio (no había ninguna función de azar en el firmware: nunca hacía falta hasta ahora), con semilla
de `xTaskGetTickCount()`.

Framework nuevo para sumar juegos: bandera maestra `JUEGOS` (`?= 0`, apagada de fábrica — a diferencia del resto,
que arrancan igual que el firmware de siempre, esto es nuevo y experimental) y una bandera por juego (`SNAKE` por
ahora, con `PACMAN`/`TETRIS`/`DOOM` sumándose igual el día que estén). Con `JUEGOS=1`, aparece "Juegos" al final
del menú principal (agregado ahí a propósito: `quick_menus[]` apunta a `main_menu_items[]` por posición, así que
cualquier entrada nueva tiene que ir al final, nunca insertarse antes, o se corre la numeración de los accesos
rápidos de todos los que vienen después) — es un submenú (`app/games_menu.c`/`.h`) con un ítem por juego
habilitado. Con `JUEGOS=0` no se compila ni el submenú ni ningún juego: no hace falta ningún stub, porque nada
fuera de los archivos de juegos llama a sus funciones (a diferencia de los módulos de radio, que si uno los
saca hay que simular lo que devuelven para el resto del firmware).

Para el ícono (gamepad), un diseño propio de 20x18 en `graphics/icons.c` (la misma técnica "dibujo con texto" que
los demás íconos OWN). Dos cadenas nuevas de texto (`TEXT_GAMES`, `TEXT_SNAKE`, y las de puntaje/game over) en
`tools/text/languages/en.json`/`es.json`, regeneradas con `gen_text.py`.

Probado (`make clean && make <banderas>`, sin tocar la radio): `JUEGOS=1 SNAKE=1` (931152 B de texto, +1508 B
sobre el firmware de siempre — nada), `JUEGOS=1 SNAKE=0` (menú de juegos vacío, caso límite: 930008 B, compila
bien) y el build de siempre sin tocar nada (929964 B — el único cambio es el ícono nuevo, que se compila siempre
en `icons.c`, +320 B). Sumadas a `make check-configs`: las 24 configuraciones linkean, con RAM libre en todas
(con el juego activado quedan 3252 bytes libres contra 3668 sin él — el peor caso general sigue siendo
`DEBUG=mic,modem` con 1140 bytes, prácticamente sin cambios).

**19/12/2026 — Pac-Man y Tetris, también de cero, cada uno con su bandera**: siguiendo el mismo patrón de Snake.

*Pac-Man* (`app/pacman_screen.c`/`.h`, bandera `PACMAN`): laberinto **propio**, no el de la Pac-Man original —
un peine de columnas ("dientes") con tres carriles de paso libre (arriba, abajo y una franja del medio), así
siempre hay más de una vuelta para escapar de un fantasma. 22x24 celdas de 9 px, con túnel a los costados en la
fila de arriba. 3 fantasmas: adentro de la casa van derecho a la puerta; afuera, en modo persecución eligen a
cada paso el vecino que menos distancia (al cuadrado) les deja hasta Pac-Man, sin dar vuelta atrás salvo que sea
la única salida; con la píldora grande comido se asustan (35 pasos, ~6 s), se mueven al azar y Pac-Man los puede
comer (+200, vuelven de una a la casa, sin animación de "ojos volviendo"). 3 vidas, niveles (al comer todo se
rearma el tablero y baja un poco el tiempo de paso), mejor puntaje. Mismo "esperá la primera flecha" que Snake,
reutilizado como pausa de "Ready!" después de perder una vida o subir de nivel.

*Tetris* (`app/tetris_screen.c`/`.h`, bandera `TETRIS`): tablero 10x20 de 11 px, las 7 piezas clásicas (I O T S
Z J L) como máscara de 4x4 por cada una de sus 4 rotaciones — tablas genéricas y conocidas, no copiadas de
ningún lado. Sin "wall kick": una rotación que no entra, se ignora y ya. Pieza siguiente con su recuadro, pieza
fantasma (dónde caería) dibujada en gris. Izquierda/derecha mueven, abajo o 2 baja una fila (+1 punto), arriba
u 8 o verde rotan, 5 cae de golpe y traba en el momento (no espera el siguiente paso de reloj), verde reinicia
después de "Fin del juego", roja siempre vuelve. Puntaje clásico 40/100/300/1200 por 1/2/3/4 líneas × nivel,
nivel = 1 + líneas/10, más rápido con cada nivel hasta un piso.

Ícono del menú: el mismo gamepad genérico de Snake (`ICONS_GAMES`), no hice uno por juego — alcanza para
diferenciarlos del resto del menú principal, y cada uno ya se distingue por su nombre en la lista.

Probado (`make clean && make <banderas>`, sin tocar la radio): los tres juntos (`JUEGOS=1 SNAKE=1 PACMAN=1
TETRIS=1`) compilan y linkean limpio (935736 B de texto), con 1876 bytes de RAM libre — bajó de los 3252 bytes
de Snake solo, principalmente por los arreglos fijos del laberinto de Pac-Man (22x24 de paredes + 22x24 de
pastillas, ~1 KB). Probados también cada uno solo (`PACMAN=1` sin los otros: 2548 bytes libres; `TETRIS=1` solo:
3412 bytes libres) y el caso límite con `JUEGOS=1 SNAKE=0 PACMAN=0 TETRIS=0` (menú de juegos vacío). **Hallazgo
importante**: combinar los tres juegos con cualquier `DEBUG=` del firmware (son para diagnóstico, no para un
firmware de uso normal) desborda la RAM — probado con `DEBUG=mic,modem JUEGOS=1 SNAKE=1 PACMAN=1 TETRIS=1`,
que falla al linkear ("RAM overflow"). Documentado en el propio `Makefile` y en MiHandy (0.22.0), para que no
sorprenda a nadie que arme un build de diagnóstico con los tres juegos puestos. Sumado a `make check-configs`:
`JUEGOS=1 SNAKE=1 PACMAN=1 TETRIS=1` (sin ningún DEBUG) a la lista de siempre.

**Lo que falta**: ninguno de los tres juegos se probó en la radio de verdad — todo esto es a nivel de compilación
y link únicamente. Doom en teoría es posible (pantalla 240x320 RGB565, CPU de 168 MHz, sin heap pero el
allocator propio de Doom no lo necesita, y el WAD cabría en el chip de datos externo de 16 MB, no en el flash de
programa que ya está casi lleno) pero es semanas de trabajo real con un motor entero, no una bandera más —
pendiente de hablar el alcance real antes de arrancarlo. Capacity Plus y P25 fase 2 siguen sin separar (ver
arriba).
