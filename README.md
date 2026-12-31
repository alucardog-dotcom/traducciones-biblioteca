# Traducciones de la Biblioteca de traducciones

Parches de traducción al español hechos por la [Biblioteca de traducciones](https://bibliotecadetraducciones.com/). Aquí solo hay parches: nunca juegos.

## Athena: Awakening from the Ordinary Life (PlayStation, 1999)

Traducción completa al español de la aventura de SNK y Yumekobo, en sus tres discos: diálogos, menús de texto, mensajes del sistema y subtítulos de los vídeos, con tildes, eñes y signos de apertura.

**Traducción al español:** Biblioteca de traducciones, hecha con ayuda de inteligencia artificial. Incluye las tildes, eñes y signos de apertura añadidos a la fuente del juego y los subtítulos de los vídeos.

**Agradecimientos.** Esta traducción parte de la traducción inglesa 1.0.0 de Plissken y se publica con su permiso. Muchas gracias a:
- [Plissken](https://boosty.to/plissken), por el romhacking
- Deep_wolf y playerrr, por la traducción al inglés

Sin su trabajo, este juego no se podría leer en ningún idioma occidental. Si te gusta, pásate por la página de Plissken.

### Descarga
En [Releases](../../releases), el fichero `Athena_ES_v0.9.1.zip`.

**Versión 0.9.1 (29-11-2026):** en los vídeos ya no sale una franja de colores a los lados de los subtítulos en consola o MiSTer FPGA (en los emuladores no se veía). Gracias a retiras por avisar. El parche se aplica siempre al disco original, no sobre la 0.9.0.

### Cómo se aplica
Hacen falta los tres discos japoneses (SLPM-86185, 86186 y 86187). El zip trae tres juegos de parches; usa el de tus imágenes:
- `por_pistas`: para volcados con las pistas separadas (Redump), lo más habitual. Se parchea la pista 1 de cada disco; la pista 2 de los discos 2 y 3 no cambia y el `.cue` sirve tal cual.
- `pistas_unidas`: para la imagen japonesa con todas las pistas unidas en un solo `.bin`, como pide el parche inglés.
- `desde_ingles`: para la imagen ya parcheada con el inglés 1.0.0 de Plissken.

Se puede aplicar con Delta Patcher o con xdelta3: `xdelta3 -d -s original.bin parche.xdelta traducido.bin`. El `LEEME.txt` trae las sumas MD5 de cada imagen.

### Qué queda en inglés
Lo que son imágenes: el menú del título, el menú de pausa (MAP, ITEMS, ESP), los menús de ESP y de objetos, los mapas, las pantallas de guardar y cargar y el aviso de cambio de disco.

### Problemas conocidos
- En DuckStation, el juego se cuelga con «PGXP Geometry Correction» activado. Le pasa también al original y lo avisa Plissken.
- Cada frase en español va en el hueco exacto de la inglesa, así que algunas son más escuetas de lo ideal.
- Es la versión 0.9.1: se ha probado el principio de cada disco, pero no se ha jugado de principio a fin. Si encuentras una frase rara o un fallo, abre un *issue* o escribe a contacto@bibliotecadetraducciones.com.

## Boundary Gate: Daughter of Kingdom (PlayStation, 1997)

Traducción completa al español del RPG de Pack-In-Video y Victor Interactive Software: diálogos y eventos, menús, objetos, hechizos, monstruos, combate, tiendas, guardado, el prólogo, el final y los créditos, con tildes, eñes y signos de apertura.

**Traducción al español:** Biblioteca de traducciones, hecha con ayuda de inteligencia artificial. Incluye las tildes, eñes y signos de apertura añadidos a la fuente del juego.

**Agradecimientos.** Esta traducción parte de la traducción inglesa de [minhnhattonthat](https://github.com/minhnhattonthat/boundary-gate-daughter-of-kingdom-en), que publica su trabajo y sus herramientas con licencia MIT. Sin su trabajo, este juego no se podría leer en ningún idioma occidental. Si te gusta, pásate por su repositorio.

### Descarga
En [Releases](../../releases), el fichero `Boundary_Gate_Daughter_of_Kingdom_ES_v0.9.0.zip`.

### Cómo se aplica
Hace falta el disco japonés en formato Redump (90 pistas: la 1 de datos y el resto de audio). El parche solo cambia la pista 1; las demás y el `.cue` sirven tal cual. Se puede aplicar con Delta Patcher o con xdelta3: `xdelta3 -d -s "Boundary Gate - Daughter of Kingdom (Japan) (Track 01).bin" parche.xdelta Pista01_ES.bin`, y luego se pone la pista parcheada en lugar de la original, con el mismo nombre. El `LEEME.txt` trae las sumas de comprobación.

### Qué queda en inglés
Los gráficos que el juego japonés ya traía en inglés: el logotipo, «Daughter of Kingdom», «PUSH START BUTTON», «Game Over» y el «END» de los créditos. Las voces siguen en japonés.

### Problemas conocidos
- El español es más largo que el japonés: algunas frases ocupan una página más que en el original.
- En la pantalla de tarjetas de memoria de la BIOS, los nombres de lugar con tilde salen con signos raros (la BIOS solo lee japonés). Dentro del juego se ven bien.
- Es la versión 0.9.0: se ha probado en emulador (todos los eventos, menús, tiendas, posada, guardado, combates y el final), pero no se ha jugado de principio a fin. Si encuentras una frase rara o un fallo, abre un *issue* o escribe a contacto@bibliotecadetraducciones.com.

### Licencia
La traducción inglesa y las herramientas de minhnhattonthat son MIT; su aviso va en el `LICENCIA.txt` del zip. La traducción al español se publica con la misma licencia.

## Castlevania: Rondo of Blood (PC Engine CD, 1993)

Traducción al español del Castlevania de PC Engine (*Akumajō Dracula X: Chi no Rondo*). La historia va en escenas habladas que en el original japonés no tienen texto: esta traducción les añade **subtítulos en español** sincronizados con las voces, y también a las frases que dice la Muerte mientras se juega: las dos de la pelea de la carreta del nivel 0 y la que suelta al aparecer en el barco del nivel 5, con Richter y con Maria. Traduce además el prólogo, los rótulos de entrada de los niveles, los nombres de nivel del mapa y del SOUND TEST, los mensajes de guardado, el barquero y el mercader, y el reparto de los créditos, con una fuente nueva con tildes y eñes.

**Traducción al español:** Biblioteca de traducciones, hecha con ayuda de inteligencia artificial. Las voces se transcribieron con reconocimiento de voz y se revisaron; los nombres siguen la traducción oficial inglesa de Konami (Richter Belmont, Maria Renard, Annette, Tera, Iris, Shaft, conde Drácula).

### Descarga
En [Releases](../../releases), el fichero `Rondo_of_Blood_ES_v0.9.1.zip`.

**Versión 0.9.1 (18-11-2026):** subtitula la frase de la Muerte del nivel 5, que faltaba, y el parche ya no le quita tiempo al juego: sin subtítulo en pantalla, el juego corre con su código original, y con una frase a la vista el subtitulado gasta lo mismo que le ahorra al juego (en la 0.9.0, en los jefes, podía perder algún fotograma más que el original). El parche se aplica siempre al fichero original, no sobre la 0.9.0.

### Cómo se aplica
Hace falta el disco japonés y la System Card 3.0 (Super CD-ROM²). El zip trae el parche para los volcados que circulan: guardan el mismo juego con distinto relleno, y por eso su CRC32 no coincide. Usa la carpeta de tu fichero:

| Carpeta | Tu fichero | CRC32 |
|---|---|---|
| `por_pistas_redump` | Redump con pistas sueltas: la pista 2 (`Track 02.bin`) | C681F9DA |
| `por_pistas_tosec` | TOSEC o TruRip con pistas sueltas: la pista 2 | 42A597B1 |
| `imagen_unica_redump` | Redump en un solo `.bin` (lo que saca `chdman extractcd` de un `.chd`) | E00AC0E2 |
| `imagen_unica_tosec` | TOSEC o TruRip en un solo `.img` o `.bin` | A62E216F |
| `iso_wav` | «ISO + WAV»: la pista de datos `.iso` | E91084DA |

Se puede aplicar con Delta Patcher o con xdelta3: `xdelta3 -d -s "tu fichero" carpeta/Rondo_of_Blood_ES.xdelta "fichero en español"`, y luego se pone el fichero parcheado en lugar del original. Las pistas de audio no cambian. El `LEEME.txt` trae las sumas de comprobación.

### Qué queda sin traducir
- Las voces, que siguen en japonés (con subtítulos).
- Los menús que el juego ya traía en inglés (PLAYER, NAME ENTRY, GAME START, TECHNIC, STAGE…).

### Problemas conocidos
- Cuando abajo hay figuras de la escena, el subtítulo va arriba o a un lado; si no cabe en dos líneas, sale en dos partes seguidas.
- Los subtítulos de las frases de los niveles son sprites, y la consola solo admite 64 a la vez: en algún fotograma suelto en que el juego los usa casi todos puede faltar uno de los suyos (unas gotas de lluvia en el nivel 0).
- Es la versión 0.9.1: probada en emulador (las diez escenas comparadas fotograma a fotograma con el juego original, y las peleas con la Muerte de los niveles 0 y 5 jugadas a la vez con el disco original, con Richter y con Maria), pero no jugada de principio a fin. Si encuentras un fallo, abre un *issue* o escribe a contacto@bibliotecadetraducciones.com.

## Legend of Kartia (PlayStation, 1998)

Traducción completa al español del juego de rol táctico de Atlus: las escenas de las dos historias (Toxa y Lacryma), los combates, la Arena, las narraciones de los capítulos, los resúmenes, el prólogo, los menús, los objetos, las armas, las magias, los Fantasmas, las kartias, el guardado y el modo de entrenamiento.

**Traducción al español:** Biblioteca de traducciones, hecha con ayuda de inteligencia artificial a partir del texto inglés oficial. Incluye las tildes, eñes y signos de apertura añadidos a la fuente del juego. El español ocupa el lugar del francés: en la pantalla de idiomas sale la bandera de España; el inglés y el alemán siguen intactos.

### Descarga
En [Releases](../../releases), el fichero `Legend_of_Kartia_ES_v0.9.0.zip` (parche xdelta). Aparte, en la release `kartia-es-v0.9.0-ppf`, el mismo parche en formato PPF (`Legend_of_Kartia_ES_v0.9.0_PPF.zip`), para PPF-O-Matic y para volcados que no son idénticos al de Redump.

### Cómo se aplica
Hace falta la edición europea (SLES-01710) en formato Redump, de una sola pista: `Legend of Kartia (Europe) (En,Fr,De).bin`, CRC32 0BA490B8. La americana (*Kartia: The Word of Fate*) no sirve.
- **Con la app de la Biblioteca:** acepta el juego en `.cue`/`.bin`, `.chd`, `.zip` o `.7z` y deja al lado un `.chd` traducido.
- **`.cue` y `.bin`:** Delta Patcher, Rom Patcher JS o xdelta3 (`xdelta3 -d -s "Legend of Kartia (Europe) (En,Fr,De).bin" Legend_of_Kartia_ES_v0.9.0.xdelta "Legend of Kartia (Español).bin"`), y se abre con el `.cue` que va en el zip.
- **`.chd`:** sin la app, se pasa antes a `.cue`/`.bin` con `chdman extractcd`.

En el juego, elige la bandera de España. El `LEEME.txt` explica cada caso y trae las sumas de comprobación.

### Qué queda en inglés
Los gráficos que la versión francesa ya traía en inglés: el menú del título (Start, Continue…), «Turn», «Phantom», «Weapon», «Gear», «Mix», «Ok», «Silk», «Mithril», «World Tree», los rótulos del mapa del mundo, los de capítulo y «KARTIA the Record of Fate».

### Problemas conocidos
- Es la versión 0.9.0: se ha probado en emulador (el comienzo de las dos historias y sus primeros combates, menús, creación de Fantasmas y armas, guardado), pero no se ha jugado de principio a fin. Si encuentras una frase rara o un fallo, abre un *issue* o escribe a contacto@bibliotecadetraducciones.com.
- La fuente pequeña de algunos datos de estado solo tiene la «á» como letra acentuada nueva, por eso se abrevia alguna palabra («Cap.»).

## Tenkuu no Escaflowne — La visión de Escaflowne (PlayStation, 1997)

Traducción completa al español del juego de Bandai basado en el anime: todos los diálogos de los siete capítulos, los menús y mensajes del sistema, los rótulos de capítulo, el logotipo de la pantalla de título y del vídeo de presentación, los subtítulos de los vídeos con diálogo y los créditos, con tildes, eñes y signos de apertura.

**Traducción al español:** Biblioteca de traducciones, hecha con ayuda de inteligencia artificial desde el japonés, con el inglés al lado.

**Agradecimientos.** Esta traducción parte de la traducción inglesa de [mtlgames (minhnhattonthat)](https://github.com/mtlgames/tenkuu-no-escaflowne-en), que publica su trabajo y sus herramientas con licencia MIT. Sin su trabajo, este juego no se podría leer en ningún idioma occidental. Si te gusta, pásate por su repositorio.

### Descarga
En [Releases](../../releases), el fichero `Tenkuu_no_Escaflowne_ES_v0.9.2.zip` (181 MB: el parche lleva los fotogramas de los vídeos con los subtítulos en español).

**Versión 0.9.2 (01-12-2026):** el círculo corta la voz que está sonando y el icono para pasar de página sale al momento (el juego no lo enseña hasta que acaba la voz, y en POPS de PS2 esperaba hasta medio minuto). Arregla el fallo de la 0.9.1, que para cortar la voz reiniciaba también el lector de CD, como hace el juego original cuando una voz no acaba en medio minuto, y eso dejaba mudas las voces siguientes y la pantalla en negro al empezar la persecución del dragón. Ahora el círculo corta la voz como hace el propio juego antes de empezar otra o de cargar algo del CD, y el medio minuto del original hace lo mismo. **Si tienes la 0.9.1, cámbiala por esta.** Gracias a quien lo probó y avisó en elotrolado. El parche se aplica siempre al disco original.

### Cómo se aplica
Hace falta el disco japonés normal (SLPS-01015, no la edición Genteiban) en formato Redump. El zip trae dos parches xdelta:
- **`.cue` y dos `.bin` (Redump):** `..._Pista1.xdelta` cambia solo la pista 1 (`Tenkuu no Escaflowne (Japan) (Track 1).bin`, CRC32 A6736AA6); la pista 2 y el `.cue` sirven tal cual. Con Delta Patcher, Rom Patcher JS o `xdelta3 -d -s "Tenkuu no Escaflowne (Japan) (Track 1).bin" Tenkuu_no_Escaflowne_ES_v0.9.2_Pista1.xdelta Pista1_ES.bin`, y la pista parcheada va en lugar de la original, con el mismo nombre.
- **Un solo `.bin` (lo que sale de un `.chd` con `chdman extractcd`, CRC32 8C2F5E22):** `..._imagen_unica.xdelta`.

El `LEEME.txt` explica cada caso y trae las sumas de comprobación.

### Qué queda en inglés
«GAME OVER» y «START / LOAD / OPTION», que el juego japonés ya traía en inglés, y el nombre de la partida en la pantalla de tarjetas de memoria de la consola (la BIOS solo lo escribe en caracteres japoneses). Las voces siguen en japonés y las canciones de los vídeos no llevan subtítulos.

### Problemas conocidos
- El español es más largo que el japonés: algunas frases ocupan una página más, y las voces, que van por páginas, pueden no cuadrar del todo.
- Es la versión 0.9.2: se ha probado en emulador (las 150 escenas del juego, unas tres horas de juego repartidas por los siete capítulos, guardar y cargar, y los cortes de voz y la persecución del dragón en dos emuladores), pero no se ha jugado de principio a fin ni se ha probado en POPS. Si encuentras una frase rara o un fallo, abre un *issue* o escribe a contacto@bibliotecadetraducciones.com.

### Licencia
La traducción inglesa y las herramientas de mtlgames son MIT; su aviso va en el `LICENCIA.txt` del zip. La traducción al español se publica con la misma licencia.

## Wizardry: Labyrinth of Lost Souls (PC, Steam, 2019)

Traducción completa al español del *dungeon crawler* de Acquire: eventos y diálogos del pueblo y de las mazmorras (también los Niveles Profundos), menús, combate, tiendas, objetos, bestiario, hechizos, habilidades y misiones. Es la primera traducción del juego a un idioma que no sea japonés ni inglés.

**Traducción al español:** Biblioteca de traducciones, hecha con ayuda de inteligencia artificial a partir del texto inglés oficial de XSEED Games.

### Descarga
En [Releases](../../releases), el fichero `Wizardry_LoLS_ES_v0.9.1.zip` (la 0.9.1 arregla textos que no cabían en su recuadro; se instala encima de la 0.9.0).

### Cómo se aplica
Hace falta la versión de Steam (AppID 948640) sin modificar. Descomprime el zip, cierra el juego y haz doble clic en `Instalar_traduccion.bat`: encuentra solo la carpeta del juego, comprueba los ficheros, añade la traducción al final de `labyrinth.dat` y cambia unas pocas cadenas de `LoLS_win32.exe` (guarda una copia del original). Para quitarla, `Desinstalar_traduccion.bat` o «Verificar la integridad de los archivos» en Steam. En Linux y Steam Deck, los dos parches xdelta de la carpeta `xdelta` dan los mismos ficheros; el `LEEME.txt` trae las órdenes y las sumas SHA-1.

### Qué queda en inglés
El logotipo del título, los créditos finales y lo que el juego trae dibujado (HP y LV en el panel de los personajes). Los nombres propios de personas y lugares no se traducen.

### Problemas conocidos
- Si Steam actualiza o verifica el juego, la traducción se quita: hay que volver a instalarla.
- Los recuadros están hechos a la medida del inglés, así que algunos nombres van abreviados en las listas («Perg. de salto»).
- Es la versión 0.9.1: se ha probado en el juego, pero no se ha jugado de principio a fin. Si encuentras una frase rara, un texto que se sale de su recuadro o un fallo, abre un *issue* o escribe a contacto@bibliotecadetraducciones.com.

## Brave Story: New Traveler (PSP, 2007)

Traducción completa al español del juego de rol de Game Republic basado en la novela de Miyuki Miyabe: historia y diálogos (unas 10.000 frases), nombres de personajes, lugares y zonas, menús, combate, tiendas, misiones, objetos, armas, armaduras, accesorios y recetas, habilidades, bestiario, la caza y las peleas de pinzones, la Red Pinzón y los subtítulos de las escenas, con tildes, eñes y signos de apertura dibujados en la fuente del juego.

**Traducción al español:** Biblioteca de traducciones, hecha con ayuda de inteligencia artificial a partir del texto inglés oficial de Xseed.

### Descarga
En [Releases](../../releases), el fichero `Brave_Story_New_Traveler_ES_v0.9.0.zip`.

### Cómo se aplica
Hace falta la versión estadounidense (ULUS-10279) en `.iso`: `Brave Story - New Traveler (USA).iso`, CRC32 66088A80. Con Delta Patcher, Rom Patcher JS o `xdelta3 -d -s "Brave Story - New Traveler (USA).iso" Brave_Story_New_Traveler_ES_v0.9.0.xdelta "Brave Story ES.iso"`. Si la tienes en `.cso`, descomprímela antes a `.iso`; si la tienes en `.chd`, sácala con `chdman extractdvd`. El `LEEME.txt` trae las sumas de comprobación.

En consola, el parche cambia `EBOOT.BIN` por el ejecutable sin cifrar del propio juego, como otras traducciones de PSP: hace falta un firmware personalizado o un cargador de ISO.

### Qué queda en inglés
Las voces, las imágenes con texto (logotipo, «PRESS START BUTTON», títulos de capítulo, rótulos dibujados del combate como «BP Boost» y las onomatopeyas) y los nombres del equipo en los créditos.

### Problemas conocidos
- Es la versión 0.9.0: se ha probado en PPSSPP (prólogo, llegada a Visión, Cueva de las Pruebas, menús y un combate), pero no se ha jugado de principio a fin ni se ha probado en una PSP de verdad. Si encuentras una frase rara, un texto cortado o un fallo, abre un *issue* o escribe a contacto@bibliotecadetraducciones.com.

## just volleyball (PC, Steam, 2026)

Traducción al español del juego de voleibol en línea de temkosoft: menús, tutorial, guía «cómo se juega», logros, tienda, objetos y títulos, ajustes, vestuario y estudio, y los avisos del modo en línea y del chat. Es la primera traducción del juego al español.

**Traducción al español:** Biblioteca de traducciones, hecha con ayuda de inteligencia artificial a partir de los textos ingleses del juego.

### Descarga
En [Releases](../../releases), el fichero `JustVolleyball_ES_v0.9.3.zip`. Está al día con la versión 1.1.8 del juego (actualización de Steam del 19-12-2026): traduce también el modo clasificatorio (beta) con su página de rangos, los avisos de conexión, chocar esos cinco, la línea de 3 m y los títulos nuevos.

### Cómo se aplica
Hace falta el juego de Steam (AppID 5037200). Descomprime el zip, cierra el juego y ejecuta `instalar.bat`: busca la carpeta del juego en tus bibliotecas de Steam (si no la encuentra, te la pide) y pone junto a `volleyball.exe` un `override.cfg` y una carpeta `es`. Para quitarla, ejecuta `desinstalar.bat` o borra esos dos. En Linux y Steam Deck, copia a mano el contenido de la carpeta `manual`.

No se modifica ningún fichero del juego: Godot lee `override.cfg` al arrancar y carga un script que cambia cada texto inglés por el español al dibujarlo. Por eso la traducción sigue puesta aunque Steam actualice el juego. El modo en línea funciona igual: solo cambia lo que ves en tu pantalla.

### Qué queda en inglés
- Los créditos.
- Lo que escriben los jugadores (nombres de perfil, chat y textos del estudio) y los nombres de los jugadores de la CPU.
- «reported», al pasar el ratón por la línea de tiempo de las repeticiones.

### Problemas conocidos
- El juego se actualiza a menudo: los textos nuevos o cambiados salen en inglés hasta la siguiente versión de la traducción.
- Es la versión 0.9.2: se ha probado en el juego, pero no todo. Si encuentras una frase rara, un texto en inglés o un fallo, abre un *issue* o escribe a contacto@bibliotecadetraducciones.com.

## Unlimited Saga (PlayStation 2, 2002)

Traducción completa al español del juego de rol de Square: la historia de los siete protagonistas y todos los diálogos (unas 7.000 frases distintas), los nombres de personajes, lugares, objetos, armas, técnicas, artes, hechizos y monstruos con sus descripciones, los menús, las ayudas, las tiendas, el trueque, la herrería, el combate, las trampas y el Diario de viaje, con tildes, eñes y signos de apertura dibujados en las dos fuentes del juego. También los rótulos dibujados del título, del menú de campo y del combate.

**Traducción al español:** Biblioteca de traducciones, hecha con ayuda de inteligencia artificial a partir del texto inglés oficial de Square Enix.

### Descarga
En [Releases](../../releases), el fichero `Unlimited_Saga_ES_v0.9.0.zip`.

### Cómo se aplica
Hace falta la versión estadounidense (SLUS-20678) en `.iso`: `Unlimited Saga (USA).iso`, CRC32 E3ADB160. Con Delta Patcher, xdelta UI o `xdelta3 -d -s "Unlimited Saga (USA).iso" Unlimited_Saga_ES_v0.9.0.xdelta "Unlimited Saga ES.iso"`. La imagen pesa casi 4 GB: los parcheadores del navegador suelen quedarse sin memoria. Si la tienes en `.chd`, sácala con `chdman extractdvd`. El `LEEME.txt` trae las sumas de comprobación.

Las partidas de la versión inglesa (las del Diario de viaje y el guardado rápido) se cargan en la traducida y siguen en español. Los estados guardados del emulador no: arranca de cero y carga desde la tarjeta.

### Qué queda en inglés
Las pantallas de la tarjeta de memoria (LOAD, SAVE, NO DATA…), «FIGHT» sobre el retrato del turno, los iconos «Hit!» y «Miss», las letras HP y LP, los carteles dibujados en los fondos, el logotipo y los nombres del equipo en los créditos.

### Problemas conocidos
- En Estado, «Madera» se junta con los valores de dos cifras («Madera11»).
- Es la versión 0.9.0: se ha probado unas seis horas en PCSX2 (el comienzo de los siete personajes y sus primeras aventuras), pero no se ha jugado de principio a fin ni se ha probado en una PS2 de verdad. Si encuentras una frase rara, un texto cortado o un fallo, abre un *issue* o escribe a contacto@bibliotecadetraducciones.com.

## White Knuckle (PC, Steam, acceso anticipado)

Traducción y doblaje al español del juego de escalada y terror en primera persona de Dark Machine Games: menús, ajustes, diario, tutorial, objetos, ventajas, notas, documentos del ordenador, avisos y subtítulos. También están en español los carteles y pintadas de las paredes, las máquinas, las tarjetas de aspecto y las imágenes de los menús. Desde la 0.10.0 van dobladas al castellano, con voces generadas por IA, la megafonía, los personajes, el robot Buddy, los informes, las grabaciones y los susurros (638 audios).

**Traducción y doblaje al español:** Biblioteca de traducciones, hechos con inteligencia artificial a partir de los textos y las voces en inglés del juego. Las voces son nuevas y no imitan a los actores.

### Descarga
En [Releases](../../releases), uno de estos dos ficheros:
- `WhiteKnuckle_ES_v0.10.0_doblaje.zip`: textos y voces en español.
- `WhiteKnuckle_ES_v0.10.0_solo_textos.zip`: textos en español y voces en inglés.

### Cómo se aplica
Hace falta el juego de Steam (AppID 3195790), versión 0.71f, en Windows. Descomprime el zip, cierra el juego y ejecuta `instalar.bat`: busca la carpeta del juego en tus bibliotecas de Steam (si no la encuentra, te la pide). Para quitarla, ejecuta `desinstalar.bat`. Las partidas no se tocan.

Se añaden `Managed\WKEspanol.dll` y la carpeta `Espanol` dentro de `White Knuckle_Data`, y una entrada en `ScriptingAssemblies.json` y otra en `RuntimeInitializeOnLoads.json`, de los que se guarda copia. Los textos, las imágenes y las voces se cambian en memoria; el resto de ficheros del juego queda igual.

### Qué queda en inglés
- Unas pocas risas, gritos y susurros que no se entienden (y todas las voces, en la descarga «solo textos»).
- Los nombres propios y las marcas (QuietOS, SB17, LAMBDA LABS…).
- Algunos rótulos muy pequeños o ilegibles de las texturas.

### Problemas conocidos
- Cuando Steam actualiza el juego, puede volver al inglés: ejecuta otra vez `instalar.bat`. Lo nuevo saldrá en inglés hasta la siguiente versión de la traducción.
- Es la versión 0.10.0: se ha probado en el juego, pero no se ha jugado una partida entera. Si encuentras una frase rara, un texto en inglés o un fallo, abre un *issue* o escribe a contacto@bibliotecadetraducciones.com.
