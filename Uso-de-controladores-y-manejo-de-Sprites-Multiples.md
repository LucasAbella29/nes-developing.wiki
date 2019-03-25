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