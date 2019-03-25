Hay tres componentes utilizados para generar fondos en la NES. Primero está la paleta de colores de fondo, que se usa para seleccionar los colores que se usarán en la pantalla. A continuación se encuentra la tabla de nombres que indica el diseño de los gráficos. Finalmente, está la tabla de atributos que asigna los colores de la paleta a las áreas en la pantalla.

## Paleta de fondo
Al igual que los sprites, hay 16 colores en la **paleta de fondo**. Nuestras aplicaciones anteriores ya estaban cargando una paleta de fondo, pero aún no estaba siendo utilizada. Puede utilizar el Visor de PPU en FCEUXD SP para ver las paletas de colores.

## Nametables
Al igual que los sprites, las imágenes de fondo se componen de mosaicos de 8x8 píxeles. La resolución de video de la pantalla es de 32x30 mosaicos, o 256x240 píxeles. Los sistemas PAL mostrarán esta resolución completa, pero NTSC recorta las filas de píxeles superior 8 y inferior 8 para una resolución final de 256x224. Además, los televisores en cualquier sistema pueden recortar otras pocas filas en la parte superior o inferior.

Una pantalla llena de mosaicos de fondo se denomina tabla de nombres, y la NES tiene suficiente RAM interna conectada a la PPU para dos tablas de nombre. Solo se utilizará uno aquí. La tabla de nombres tiene un byte (0-255) para el que los gráficos de 8x8 píxeles se dibujan en la pantalla. La tabla de nombres que usaremos comienza en la dirección PPU $2000 y ocupa 960 bytes (32x30). Puede utilizar el visor de nombres en FCEUXD SP para ver todas las tablas de nombres.

## Tablas de atributos
Las tablas de atributos pueden ser las cosas más difíciles de entender y establecen muchas de las limitaciones gráficas. Cada tabla de nombres tiene una tabla de atributos que establece qué colores de la paleta se utilizarán en las secciones de la pantalla. La tabla de atributos se almacena en la misma RAM interna que la tabla de nombres, y usaremos la que comienza en la dirección PPU $23C0 ($2000 + 960).

Primero, la pantalla se divide en una cuadrícula de 32x32 píxeles, o 4x4. Cada byte en la tabla de atributos establece el grupo de colores (0-3) en la paleta de fondo que se usará en esa área. Esa área de baldosas 4x4 se divide nuevamente en 4 cuadrículas de baldosas 2x2. Se asignan dos bits del byte de la tabla de atributos a cada área 2x2. Ese es el tamaño de un bloque en SMB. Esta limitación significa que solo se pueden usar 4 colores (un grupo de colores) en cualquier sección de fondo de 16x16 píxeles. Una sección de tubería SMB verde no puede usar el color rojo porque ya usa 4 colores.

Cuando se mira una pantalla SMB de muestra, primero se agrega la cuadrícula de mosaicos 4x4 y la paleta se muestra en la parte inferior:

![División del fondo](http://www.nintendoagemedia.com/users/142/photobucket/F837623F-9C98-E50B-F4D377EE82FA2BDA.png)

Puede ver que hay 8 cuadrados de cuadrícula horizontalmente, por lo que habrá 8 bytes de atributo horizontalmente. Luego, cada uno de esos cuadros de cuadrícula se divide en secciones de mosaico de 2x2 para generar el byte de atributo:

![](http://www.nintendoagemedia.com/users/142/photobucket/F8376193-9343-AF0D-B8DA7BD8B7DD9301.png)

Ninguna área de 16x16 puede usar más de 4 colores, por lo que el signo de interrogación y el bloque no pueden usar los verdes de la paleta.

## Cargando los datos
Para configurar los gráficos de fondo, sus datos deben definirse en su ROM mediante la directiva .db y luego copiarse a la RAM de PPU. Algunas herramientas gráficas generarán estos datos, pero aquí solo se hará de forma manual. Para mantenerlo más corto, solo se crearán unas pocas filas de gráficos. El mismo archivo CHR de SMB se usará aquí también. Primero se definen los datos de la tabla de nombres, con cada fila de gráficos dividida en dos secciones de 16 bytes para mantener las líneas más cortas:
``` ASM
nametable:
  .db $24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24  ;;row 1
  .db $24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24  ;;all sky ($24 = sky)

  .db $24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24  ;;row 2
  .db $24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24  ;;all sky

  .db $24,$24,$24,$24,$45,$45,$24,$24,$45,$45,$45,$45,$45,$45,$24,$24  ;;row 3
  .db $24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$53,$54,$24,$24  ;;some brick tops

  .db $24,$24,$24,$24,$47,$47,$24,$24,$47,$47,$47,$47,$47,$47,$24,$24  ;;row 4
  .db $24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$24,$55,$56,$24,$24  ;;brick bottoms
```

Luego se definen los datos de la tabla de atributos. Cada byte cubre tiles de 4x4, por lo que solo se necesitan 8 bytes aquí. Se usa binario, por lo que editar los 2 bits por área de mosaico 2x2 es más fácil:
``` ASM
attribute:
  .db %00000000, %00010000, %0010000, %00010000, %00000000, %00000000, %00000000, %00110000
```

Y finalmente se utiliza la misma paleta de colores que SMB:
``` ASM
palette:
  .db $22,$29,$1A,$0F,  $22,$36,$17,$0F,  $22,$30,$21,$0F,  $22,$27,$17,$0F
```

Al igual que nuestra carga de paletas anterior, se utiliza un bucle para copiar un número específico de bytes desde una ubicación de memoria a la PPU. Primero, la dirección de PPU se establece al comienzo de la tabla de nombres en $2000. Entonces nuestros 128 bytes de datos de fondo son copiados. A continuación, la dirección PPU se establece al comienzo de la tabla de atributos en $23C0 y se copian 8 bytes.
``` ASM
LoadBackground:
  LDA $2002             ; read PPU status to reset the high/low latch
  LDA #$20
  STA $2006             ; write the high byte of $2000 address
  LDA #$00
  STA $2006             ; write the low byte of $2000 address
  LDX #$00              ; start out at 0
LoadBackgroundLoop:
  LDA background, x     ; load data from address (background + the value in x)
  STA $2007             ; write to PPU
  INX                   ; X = X + 1
  CPX #$80              ; Compare X to hex $80, decimal 128 - copying 128 bytes
  BNE LoadBackgroundLoop  ; Branch to LoadBackgroundLoop if compare was Not Equal to zero
                        ; if compare was equal to 128, keep going down
              
LoadAttribute:
  LDA $2002             ; read PPU status to reset the high/low latch
  LDA #$23
  STA $2006             ; write the high byte of $23C0 address
  LDA #$C0
  STA $2006             ; write the low byte of $23C0 address
  LDX #$00              ; start out at 0
LoadAttributeLoop:
  LDA attribute, x      ; load data from address (attribute + the value in x)
  STA $2007             ; write to PPU
  INX                   ; X = X + 1
  CPX #$08              ; Compare X to hex $08, decimal 8 - copying 8 bytes
  BNE LoadAttributeLoop
```

Los cambios finales son para decirle a la PPU que use los gráficos de la Tabla de patrones 0 para sprites, y la Tabla de patrones 1 para el fondo:
``` ASM
  LDA #%10010000 ;enable NMI, sprites from Pattern 0, background from Pattern 1
  STA $2000
```

Habilitar la representación en segundo plano:
``` ASM
  LDA #%00011110 ; enable sprites, enable background
  STA $2001
```

Y para decirle a la PPU que no estamos haciendo ningún desplazamiento al final de NMI:
``` ASM
  LDA #$00
  STA $2005
  STA $2005
```