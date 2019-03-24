# Assembler 6502
**Bit**: La unidad más pequeña en las computadoras. Es un 1 (encendido) o un 0 (apagado), como un interruptor de luz.

**Byte**: 8 bits juntos forman un byte, un número de 0 a 255. Dos bytes juntos son de 16 bits, formando un número de 0 a 65535. Los bits en el byte se numeran comenzando desde 0 a la derecha.

**Instrucción**: un comando que ejecuta un procesador. Las instrucciones se ejecutan secuencialmente.

## Diseño de código
En el lenguaje ensamblador hay 5 partes principales. Algunas partes deben estar en una posición horizontal específica para que las use correctamente.

### Directivas
Las directivas son comandos que envían al ensamblador para hacer cosas como ubicar el código en la memoria. Comienzan con un **.** y por lo regular están tabulados una vez. Esta directiva de muestra le indica al ensamblador que coloque el código que comienza en la ubicación de memoria $ 8000, que se encuentra dentro del área de ROM del juego:
``` ASM
  .org $8000
```
### Etiquetas
La etiqueta está alineada con el extremo izquierdo y tiene una **:** al final. La etiqueta es solo algo que usa para organizar su código y facilitar su lectura. El ensamblador traduce la etiqueta en una dirección. Etiqueta de muestra:
``` ASM
  .org $8000
MyFunction:
```
Cuando el ensamblador se ejecute, realizará una búsqueda/reemplazo para establecer MyFunction en $ 8000. Entonces, si tienes algún código que use MyFunction como:
``` ASM
  STA MyFunction
```
Encontrará/reemplazará a:
``` ASM
  STA $8000
```

### Opcodes
El código de operación es la instrucción que ejecutará el procesador y lo precede una tabulación como las directivas. En este ejemplo, JMP es el código de operación que le dice al procesador que salte a la etiqueta MyFunction:
``` ASM
  .org $8000
MyFunction:
  JMP MyFunction
```

### Operandos
Los operandos son información adicional para el código de operación. Los códigos de operación tienen entre uno y tres operandos. En este ejemplo, el #$FF es el operando:
``` ASM
  .org $8000
MyFunction:
  LDA #$FF
  JMP MyFunction
```

### Comentarios
Los comentarios son para ayudarte a entender lo que está haciendo el código. Cuando escriba el código y vuelva más tarde, los comentarios lo salvarán. No necesita un comentario en cada línea, pero debería tener suficiente para explicar lo que está sucediendo. Los comentarios comienzan con **;** y son completamente ignorados por el ensamblador. Se pueden colocar en cualquier lugar horizontalmente, pero generalmente están espaciadas más allá de las líneas largas.
``` ASM
  .org $8000
MyFunction:        ; loads FF into accumulator
  LDA #$FF
  JMP MyFunction
```
Este código solo ejecutará continuamente el bucle, cargando el valor hexadecimal $FF en el acumulador cada vez.