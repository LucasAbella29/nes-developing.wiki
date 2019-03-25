# Paletas
Antes de colocar cualquier gráfico en la pantalla, primero debe configurar la paleta de colores. Hay dos paletas separadas, cada una de 16 bytes. Una paleta se usa para el fondo y la otra para los sprites. El byte en la paleta corresponde a uno de los 64 colores base que puede mostrar NES. $0D es un mal color y no debe usarse. Estos colores no son exactos y se verán diferentes en emuladores y televisores.

![Paleta de colores](http://www.nintendoagemedia.com/users/142/photobucket/4924FAF3-9FC9-CED2-8403873F9EA75342.png)

Las paletas comienzan en la dirección PPU $3F00 y $3F10. Para establecer esta dirección, se utiliza el puerto de dirección PPU $2006. Este puerto debe escribirse dos veces, una para el byte alto y luego para el byte bajo:
``` ASM
  LDA $2002    ; read PPU status to reset the high/low latch to high
  LDA #$3F
  STA $2006    ; write the high byte of $3F10 address
  LDA #$10
  STA $2006    ; write the low byte of $3F10 address
```

Ese código le dice a la PPU que establezca su dirección en $3F10. Ahora el puerto de datos PPU en $2007 está listo para aceptar datos. La primera escritura irá a la dirección que estableció ($3F10), luego la PPU incrementará automáticamente la dirección ($3F11, $3F12, $3F13) después de cada lectura o escritura. Puedes seguir escribiendo datos y se irá incrementando. Esto establece los primeros 4 colores en la paleta:
``` ASM
  LDA #$32   ;code for light blueish
  STA $2007  ;write to PPU $3F10
  LDA #$14   ;code for pinkish
  STA $2007  ;write to PPU $3F11
  LDA #$2A   ;code for greenish
  STA $2007  ;write to PPU $3F12
  LDA #$16   ;code for redish
  STA $2007  ;write to PPU $3F13
```

Usted continuaría haciendo escrituras para completar el resto de la paleta. Afortunadamente, hay una forma más pequeña de escribir todo ese código. Primero puede usar la directiva **.db** para almacenar bytes de datos:
``` ASM
PaletteData:
  .db $0F,$31,$32,$33,$0F,$35,$36,$37,$0F,$39,$3A,$3B,$0F,$3D,$3E,$0F  ;background palette data
  .db $0F,$1C,$15,$14,$0F,$02,$38,$3C,$0F,$1C,$15,$14,$0F,$02,$38,$3C  ;sprite palette data
```

Luego se usa un bucle para copiar esos bytes a la paleta en la PPU. El registro X se usa como un índice en la paleta y se usa para contar cuántas veces se ha repetido el bucle. Desea copiar ambas paletas a la vez, lo que es de 32 bytes, por lo que el bucle comienza en 0 y cuenta hasta 32.
``` ASM
  LDX #$00                ; start out at 0
LoadPalettesLoop:
  LDA PaletteData, x      ; load data from address (PaletteData + the value in x)
                          ; 1st time through loop it will load PaletteData+0
                          ; 2nd time through loop it will load PaletteData+1
                          ; 3rd time through loop it will load PaletteData+2
                          ; etc
  STA $2007               ; write to PPU
  INX                     ; X = X + 1
  CPX #$20                ; Compare X to hex $20, decimal 32
  BNE LoadPalettesLoop    ; Branch to LoadPalettesLoop if compare was Not Equal to zero
                          ; if compare was equal to 32, keep going down
```
Una vez que el código termina, la paleta de colores completa está lista. Un byte o todo se puede cambiar mientras se ejecuta su programa.

# Sprites
Cualquier cosa que se mueva por separado del fondo estará hecha de sprites. Un sprite es solo un mosaico de 8x8 píxeles que la PPU procesa en cualquier lugar de la pantalla. Generalmente los objetos están hechos de múltiples sprites uno al lado del otro. Ejemplos serían Mario y cualquiera de los enemigos como Goombas y Bowser. El PPU tiene suficiente memoria interna para 64 sprites. Esta memoria está separada de todas las demás memorias de video y no se puede expandir.

### Sprite DMA
La forma más rápida y sencilla de transferir tus sprites a la memoria de sprites es mediante DMA (acceso directo a la memoria). Esto solo significa que un bloque de RAM se copia de la memoria de la CPU a la memoria de sprite PPU. El espacio RAM a bordo de $0200-02FF se usa generalmente para este propósito. Para iniciar la transferencia, se deben escribir dos bytes en los puertos PPU:
``` ASM
  LDA #$00
  STA $2003  ; set the low byte (00) of the RAM address
  LDA #$02
  STA $4014  ; set the high byte (02) of the RAM address, start the transfer
```

Una vez que se realiza la segunda escritura, la transferencia DMA se iniciará automáticamente. Todos los datos de los 64 sprites serán copiados. Al igual que todas las actualizaciones de gráficos, esto debe hacerse al comienzo del período VBlank, por lo que se incluirá en la sección de NMI de su código.