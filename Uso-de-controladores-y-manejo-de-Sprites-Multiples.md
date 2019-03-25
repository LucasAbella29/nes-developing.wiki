# Sprites Múltiples
La última vez que solo hubo 1 sprite cargado, solo usamos unos pocos pares LDA/STA para cargar los datos del sprite. Esta vez tendremos 4 sprites en pantalla. Hacer tantas cargas/almacenes solo requiere demasiada escritura y espacio de código. En su lugar, se utilizará un bucle para cargar los datos, como se usó antes para cargar la paleta. Primero, los bytes de datos se configuran usando la directiva .db:
``` ASM
sprites:
  ;vert tile attr horiz
  .db $80, $32, $00, $80   ;sprite 0
  .db $80, $33, $00, $88   ;sprite 1
  .db $88, $34, $00, $80   ;sprite 2
  .db $88, $35, $00, $88   ;sprite 3
```

Hay 4 bytes por sprite, cada uno en una línea. Los bytes están en el orden correcto y se cambian fácilmente. Estos son solo los datos de inicio, cuando el programa está ejecutando la copia en la RAM se puede cambiar para mover el sprite.

A continuación, necesita el bucle para copiar los datos en la memoria RAM. Este bucle también funciona de la misma manera que la carga de la paleta, con el registro X como contador de bucles.
``` ASM
LoadSprites:
  LDX #$00              ; start at 0
LoadSpritesLoop:
  LDA sprites, x        ; load data from address (sprites + x)
  STA $0200, x          ; store into RAM address ($0200 + x)
  INX                   ; X = X + 1
  CPX #$10              ; Compare X to hex $10, decimal 16
  BNE LoadSpritesLoop   ; Branch to LoadSpritesLoop if compare was Not Equal to zero
                        ; if compare was equal to 16, continue down
```

Si quisiera agregar más sprites, agregaría líneas en la sección .db de sprite y luego aumentaría el valor de comparación de CPX. Eso ejecutará el bucle más veces, copiando más bytes.

Una vez que los sprites se han cargado en la memoria RAM, puede modificar los datos allí.

# Puertos del controlador
Se accede a los controladores a través de las direcciones de puerto de memoria $4016 y $4017. Primero debe escribir el valor $01 y luego el valor $00 al puerto $ 4016. Esto le dice a los controladores que bloqueen las posiciones actuales del botón. Luego lees desde $4016 para el primer jugador o $4017 para el segundo jugador. Los botones se envían de uno en uno, en el bit 0. Si el bit 0 es 0, no se presiona el botón. Si el bit 0 es 1, se presiona el botón.

El estado del botón para cada controlador se devuelve en el siguiente orden: A, B, Seleccionar, Iniciar, Arriba, Abajo, Izquierda, Derecha.
``` ASM
  LDA #$01
  STA $4016
  LDA #$00
  STA $4016     ; tell both the controllers to latch buttons

  LDA $4016     ; player 1 - A
  LDA $4016     ; player 1 - B
  LDA $4016     ; player 1 - Select
  LDA $4016     ; player 1 - Start
  LDA $4016     ; player 1 - Up
  LDA $4016     ; player 1 - Down
  LDA $4016     ; player 1 - Left
  LDA $4016     ; player 1 - Right


  LDA $4017     ; player 2 - A
  LDA $4017     ; player 2 - B
  LDA $4017     ; player 2 - Select
  LDA $4017     ; player 2 - Start
  LDA $4017     ; player 2 - Up
  LDA $4017     ; player 2 - Down
  LDA $4017     ; player 2 - Left
  LDA $4017     ; player 2 - Right
```

# Instrucción AND
La información del botón solo se envía en el bit 0, por lo que queremos borrar todos los otros bits. Esto se puede hacer con la instrucción AND. Cada uno de los 8 bits operado (mediante la operación lógica AND) con los bits de otro valor. Si el bit del primer y segundo valor es 1, entonces el resultado es 1. De lo contrario, el resultado es 0.
``` TXT
0 AND 0 = 0
0 AND 1 = 0
1 AND 0 = 0
1 AND 1 = 1
```

Para un valor aleatorio completo de 8 bits:
``` TXT
      01011011
AND   10101101
--------------
      00001001
```

Solo queremos el bit 0, por lo que ese bit se establece y los demás se borran:
``` TXT
      01011011    controller data
AND   00000001    AND value
--------------
      00000001    only bit 0 is used, everything else erased
```

Así que para borrar todos los otros bits al leer los controladores, el AND debe aparecer después de cada lectura de $4016 o $4017:
``` ASM
  LDA $4016       ; player 1 - A
  AND #%00000001

  LDA $4016       ; player 1 - B
  AND #%00000001

  LDA $4016       ; player 1 - Select
  AND #%00000001
```

# Instrucción BEQ
La instrucción BNE se usó anteriormente en los bucles para derivar cuando no es igual a un valor comparado. Aquí se utilizará BEQ sin la instrucción de comparación con Rama cuando EQual a cero. Cuando no se presiona un botón, el valor será cero, por lo que se toma la rama. Eso omite todas las instrucciones que hacen algo cuando se presiona el botón:
``` ASM
ReadA: 
  LDA $4016       ; player 1 - A
  AND #%00000001  ; erase everything but bit 0
  BEQ ReadADone   ; branch to ReadADone if button is NOT pressed (0)

                  ; add instructions here to do something when button IS pressed (1)

ReadADone:        ; handling this button is done
```

# Instrucciones CLC/ADC
Para esta demostración usaremos el controlador del jugador 1 para mover el sprite de Mario. Para hacer eso necesitamos poder agregar valores. La instrucción ADC significa Add with Carry. Antes de agregar, debe asegurarse de que el transporte esté despejado, utilizando CLC. Esta muestra cargará la posición del sprite en A, borrará el acarreo, agregará uno al valor y luego lo almacenará nuevamente en la posición del sprite:
``` ASM
  LDA $0203   ; load sprite X (horizontal) position
  CLC         ; make sure the carry flag is clear
  ADC #$01    ; A = A + 1
  STA $0203   ; save sprite X (horizontal) position
```

# Instrucciones SEC / SBC
Para mover el sprite en la otra dirección, se necesita una resta. SBC es Restar con Carry. Esta vez se debe establecer el acarreo antes de hacer la resta:
``` ASM
  LDA $0203   ; load sprite position
  SEC         ; make sure carry flag is set
  SBC #$01    ; A = A - 1
  STA $0203   ; save sprite position
```