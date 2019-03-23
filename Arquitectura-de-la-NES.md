# Datos Utiles:

**KB**: el tamaño de la memoria aparece en KiloBytes o KB. 1KB = 1024 bytes. Todo es una potencia de 2, por lo que se usa 2 ^ 10 = 1024 en lugar de 1000. Si el uso de mayúsculas es diferente, el significado puede cambiar. Kb es Kilobits. Divide Kb por 8 para obtener KB, porque 1 byte = 8 bits.

**ROM** - Memoria de solo lectura, contiene datos que no se pueden cambiar. Aquí es donde el código del juego o los gráficos se almacenan en el cartucho.

**RAM** - Memoria de acceso aleatorio, contiene datos que se pueden leer y escribir. Cuando se quita la energía, el chip se borra. Se puede usar una batería para mantener la alimentación y los datos válidos.

**PRG** - Memoria del programa, el código del juego.

**CHR** - Memoria de caracteres, los datos para gráficos.

**CPU** - Unidad central de procesamiento, el chip del procesador principal.

**PPU** - Picture Processing Unit, el chip gráfico.

**APU** - Unidad de procesamiento de audio, el chip de sonido dentro de la CPU.

# Resumen del sistema

El NES incluye una CPU personalizada basada en 6502 con el manejo de la APU y el controlador dentro de un chip, y una PPU que muestra gráficos en otro chip. Las instrucciones del código se ejecutan en la CPU y envían comandos a la APU y la PPU. Los clones de NOAC (NES en un chip) como el Yobo y NEX ponen todas estas partes en un chip.

![Motherboard de una NES](https://taywee.github.io/NerdyNights/_images/nesarchitecture.png)

Solo hay 2KB de RAM conectados a la CPU para almacenar variables, y 2KB de RAM conectados a la PPU para sostener dos pantallas de TV con gráficos de fondo. Algunos cartuchos agregan RAM de CPU adicional, llamada RAM de trabajo o WRAM. Si un cartucho necesita almacenar juegos guardados, esta WRAM tendrá una batería adjunta para asegurarse de que no se borre. Algunos cartuchos agregan PPU RAM adicional para mantener cuatro pantallas de gráficos de fondo a la vez. Esto no es común.

Cada cartucho incluye al menos tres chips. Uno contiene el código del programa (PRG), otro contiene los gráficos de caracteres (CHR) y el último es el bloqueo. El chip de gráficos puede ser RAM en lugar de ROM, lo que significa que el código del juego copiaría los gráficos del chip ROM de PRG a la memoria RAM CHR. PRG es siempre un chip ROM.

# Chip de bloqueo

Dentro de la NES y el cartucho también hay dos fichas de bloqueo. El chip de bloqueo controla el reinicio de la consola. Primero, el bloqueo de NES envía un ID de flujo, 0-15. El bloqueo del cartucho registra este número. Luego, ambos chips de bloqueo ejecutan una ecuación compleja utilizando ese número y se envían los resultados entre sí. Ambos chips saben lo que se supone que debe enviar el otro, así que ambos saben cuándo algo está mal. Si eso sucede, el sistema entra en el bucle de reinicio continuo. Esta es la pantalla parpadeante que ves con un cartucho sucio.

Cuando corta el pin 4 del chip de bloqueo NES, está haciendo que piense que está dentro del cartucho. Permanece allí esperando la identificación de la NES, que nunca sucede, por lo que el sistema nunca se reinicia. Si tuviera que quitar completamente el chip de bloqueo NES, el sistema no funcionaría porque controla el botón de reinicio.

La mayoría de los derrotadores de bloqueo utilizados por las compañías de juegos sin licencia utilizaron grandes picos de voltaje enviados desde el cartucho hasta el bloqueo de NES. Cuando se cronometran correctamente, se bloquearía el bloqueo de NES, evitando que reinicie el sistema. Nintendo agregó lentamente protección contra aquellos en el tablero de NES. La próxima vez que abra su NES, verifique el número de revisión en la pizarra. Justo en el medio dirá NES-CPU, luego un número. Ese número es la revisión. Si tienes 05 es uno temprano. 07 y 09 añadieron alguna protección de bloqueo. 11 fue la última versión con más protección de bloqueo. Casi todos los cartucho sin licencia que usan desactivadores de bloqueo no funcionarán en un sistema NES-CPU-11.

# Resumen de CPU

La CPU NES es un 6502 modificado, un procesador de datos de 8 bits similar al Apple 2, Atari 2600, C64 y muchos otros sistemas. Cuando se creó el Famicom, tenía poca potencia para una computadora, pero excelente para un sistema de juegos.

La CPU tiene un bus de direcciones de 16 bits que puede acceder a hasta 64 KB de memoria. 2 ^ 16 = 65536, o 64KB. Incluido en ese espacio de memoria está el 2KB de RAM de la CPU, los puertos para acceder a los controladores / PPU, WRAM (si está en el cartucho) y 32KB para la ROM de PRG. Las direcciones de 16 bits se escriben en hexadecimal, por lo que se convierten en 4 dígitos comenzando con un símbolo $. Por ejemplo, la memoria RAM interna está en $ 0000-0800. $ 0800 = 2048 o 2KB. 32KB se convirtió rápidamente en demasiado pequeño para los juegos, por lo que se usaron mapeadores de memoria. Esos mapeadores pueden intercambiar en diferentes bancos de código PRG o gráficos CHR. Asignadores como el MMC3 permitieron hasta 512 KB de PRG y 256 KB de CHR. No hay límite para el tamaño de la memoria si crea un nuevo chip mapeador, pero 128KB PRG y 64KB CHR fue el tamaño más común.

![Mapa de memoria](http://www.nesmuseum.com/images/cpumemmap.png)

# Descripción general de PPU

El NES PPU es un chip personalizado que muestra todos los gráficos. Incluye RAM interna para sprites y la paleta de colores. Hay RAM en la placa NES que contiene el fondo, y todos los gráficos reales se recuperan de la memoria CHR del cartucho.

Su programa no se ejecuta en la PPU, la PPU siempre pasa por el mismo orden de visualización. Solo configuras algunas opciones como colores y desplazamiento. La PPU procesa una línea de exploración de TV a la vez. Primero se extraen los sprites del cartucho CHR de memoria. Si hay más de 8 sprites en la línea de escaneo, el resto se ignoran. Esta es la razón por la que algunos juegos como Super Dodge Ball parpadearán cuando hay muchos eventos en pantalla. Después de los sprites, el fondo se recupera de la memoria de CHR. Cuando se hacen todas las líneas de escaneo, hay un período en el que no se envían gráficos. Esto se llama VBlank y es la única vez que se pueden realizar actualizaciones de gráficos. PAL tiene un tiempo VBlank más largo (cuando la pistola de rayos catódicos del televisor vuelve a la parte superior de la pantalla), lo que permite más tiempo para actualizaciones de gráficos. Algunos juegos y demostraciones PAL no se ejecutan en sistemas NTSC debido a esta diferencia en el tiempo VBlank. Tanto el sistema NTSC como el PAL tienen una resolución de 256x240 píxeles, pero las 8 filas superiores e inferiores generalmente están cortadas por el televisor NTSC, lo que da como resultado 256x224. Las variaciones de TV cortarán 0-8 filas adicionales, por lo que debería permitir un borde antes de dibujar información importante.

NTSC funciona a 60Hz y PAL funciona a 50Hz. La ejecución de un juego NTSC en un sistema PAL será más lenta debido a esta diferencia de tiempo. Los sonidos también serán más lentos.

![Mapa de la PPU](http://www.nesmuseum.com/images/ppumemmap.png)

# Resumen del sistema gráfico

## Tiles
Todos los gráficos se componen de tiles de 8x8 píxeles. Los personajes grandes como Mario están hechos de múltiples tiles de 8x8. Todos los fondos también están hechos de estos tiles. El sistema de tiles significa que se necesita menos memoria (era costoso en ese momento) pero también significa que cosas como imágenes de mapa de bits y gráficos 3D no son realmente posibles. Para ver todas los tiles en un juego, descarga Tile Molester y abre tu archivo .NES. Desplácese hacia abajo hasta que vea gráficos que no parecen estáticos. Puedes ver que el juego organiza pequeños tiles para crear imágenes grandes.

## Sprites
La PPU tiene suficiente memoria para 64 sprites, o cosas que se mueven en la pantalla como Mario. Solo se permiten 8 sprites por línea de escaneo, más de eso será ignorado. Aquí es donde el parpadeo proviene de algunos juegos cuando hay demasiados objetos en la pantalla.

## Fondo
Estos son los gráficos de paisaje, que se desplazan todos a la vez. Los sprites se pueden mostrar delante o detrás del fondo. La pantalla es lo suficientemente grande como para los tiles de fondo de 32x30, y hay suficiente RAM interna para contener 2 pantallas. Cuando los juegos se desplazan, los gráficos de fondo se actualizan fuera de la pantalla antes de desplazarse en la pantalla.

## Tablas de patrones
Aquí es donde se almacenan los datos de tiles reales. Es ROM o RAM en el cartucho. Cada tabla de patrones tiene 256 tiles. Una tabla se usa para los fondos, y la otra para los sprites. Todos los gráficos actualmente en pantalla deben estar en estas tablas.

## Tablas de atributos
Estas tablas establecen la información de color en secciones de tiles de 2x2. Esto significa que un área de 16x16 píxeles solo puede tener 4 colores diferentes seleccionados de la paleta.

## Paletas
Estas dos áreas contienen la información de color, una para el fondo y otra para los sprites. Cada paleta tiene 16 colores.

Para mostrar un tile en la pantalla, el índice de color de píxeles se toma de la Tabla de patrones y la Tabla de atributos. Ese índice se busca en la Paleta para obtener el color real.

![Sistema de PPU](http://www.nesmuseum.com/images/pputile.png)

Para ver todos los gráficos, descargue el emulador [FCEUXD SP](http://www.fceux.com/web/home.html). Abre tu juego .NES y elige PPU Viewer en el menú Herramientas. Esto le mostrará todos los tiles de fondo activos, todos los tiles de sprites activos y las paletas de colores. A continuación, elija Nombre Visor de tabla en el menú Herramientas. Esto le mostrará los fondos como aparecerán en la pantalla. Si elige un juego que se desplaza como SMB, puede ver cómo se actualizan las secciones de fondo fuera de pantalla.