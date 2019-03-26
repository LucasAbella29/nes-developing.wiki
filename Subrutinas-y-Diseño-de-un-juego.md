## Variables
Las variables son datos almacenados en la memoria RAM que puede cambiar en cualquier momento. Los datos del sprite en la memoria RAM son todas las variables. Necesitarás más variables para realizar un seguimiento de cosas como la puntuación en el juego. Para hacerlo, primero debe indicar a NESASM dónde se encuentra en la RAM para colocar la variable. Esto se hace usando las directivas .rsset y .rs. First .rsset se usa para establecer la dirección de inicio de la variable. Entonces .rs se utiliza para reservar espacio. Por lo general, solo 1 byte está reservado, pero puede tener tanto como desee. Cada vez que haces un .rs, la dirección se incrementa, por lo que no necesitas volver a hacer .rsset.
```ASM
  .rsset $0000    ;put variables starting at 0
  score1   .rs 1  ;put score for player 1 at $0000
  score2   .rs 1  ;put score for player 2 at $0001
  buttons1 .rs 1  ;put controller data for player 1 at $0002
  buttons2 .rs 1  ;put controller data for player 2 at $0003
```

Una vez que establezca la dirección para la variable, no necesita saber más la dirección. Puede simplemente referenciarlo usando el nombre de variable que creó. Puede insertar más variables por encima de las actuales y el ensamblador recalculará automáticamente las direcciones.

## Constantes
Las constantes son números que no cambias. Solo se utilizan para hacer que su código sea más fácil de leer. En Pong, un ejemplo de una constante sería la posición de las paredes exteriores. Tendrá que comparar la posición de la bola con las paredes para hacer que la bola rebote, pero las paredes no cambian, por lo que son buenas constantes. Hacer una comparación con LEFTWALL es más fácil de leer y entender que una comparación con $F6.

Para declarar constantes usas el signo **=**
```ASM
  RIGHTWALL      = $02 ; when ball reaches one of these, do something
  TOPWALL        = $20
  BOTTOMWALL     = $D8
  LEFTWALL       = $F6
```

El ensamblador luego hará una búsqueda/reemplazo cuando construya su código.