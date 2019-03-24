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

# Descripción general del procesador 6502
El 6502 es un procesador de 8 bits con un bus de direcciones de 16 bits. Puede acceder a 64KB de memoria sin cambio de banco. En la NES, este espacio de memoria se divide en RAM, acceso a PPU, audio, controlador y ROM del juego.
``` TXT
$0000-0800 - Internal RAM, 2KB chip in the NES
$2000-2007 - PPU access ports
$4000-4017 - Audio and controller access ports
$6000-7FFF - Optional WRAM inside the game cart
$8000-FFFF - Game cart ROM
```
Cualquiera de las secciones del cartucho del juego se puede cambiar de banco para obtener acceso a más memoria.

# Descripción general del ensamblador del 6502
El lenguaje ensamblador para 6502 comienza con un código de 3 caracteres para la instrucción "opcode". Hay 56 instrucciones, 10 de las cuales usarás frecuentemente. Muchas instrucciones tendrán un valor después del código de operación, que puede escribir en decimal o hexadecimal. Si ese valor comienza con un **#**, entonces significa usar el número real. Si el valor no tiene, entonces # entonces significa usar el valor en esa dirección. Entonces, LDA #$05 significa cargar el valor 5, LDA $0005 significa cargar el valor que se almacena en la dirección $0005.

# 6502 registros
Un registro es un lugar dentro del procesador que tiene un valor. El 6502 tiene tres registros de 8 bits y un registro de estado que utilizará. Todo su procesamiento de datos utiliza estos registros.

### Acumulador
El Acumulador (A) es el registro principal de 8 bits para cargar, almacenar, comparar y hacer cálculos matemáticos con datos. Algunas de las operaciones más frecuentes son:
``` ASM
  LDA #$FF  ;load the hex value $FF (decimal 256) into A
  STA $0000 ;store the accumulator into memory location $0000, internal RAM
```

### Índice de registro X
El registro de índice X (X) es otro registro de 8 bits, generalmente utilizado para el conteo o acceso a la memoria. En los bucles, utilizará este registro para realizar un seguimiento de cuántas veces ha ido el bucle, mientras utiliza A para procesar los datos. Algunas operaciones frecuentes son:
``` ASM
  LDX $0000 ;load the value at memory location $0000 into X
  INX       ;increment X   X = X + 1
```

### Índice de registro Y
El registro de índice Y (Y) funciona casi igual que X. Algunas instrucciones solo funcionan con X y no con Y. Algunas operaciones son:
``` ASM
  STY $00BA ;store Y into memory location $00BA
  TYA       ;transfer Y into Accumulator
```

### Registro de estado
El registro de estado contiene indicadores con información sobre la última instrucción. Por ejemplo, al hacer una resta puede verificar si el resultado fue un cero.

# 6502 conjunto de instrucciones
Estas son solo las instrucciones más comunes y básicas. La mayoría tiene algunas opciones diferentes que se utilizarán más adelante. También hay algunas instrucciones más complicadas para cubrir más adelante.

### Opcodes de carga/almacenamiento comunes
``` ASM
LDA #$0A   ; LoaD the value 0A into the accumulator A
           ; the number part of the opcode can be a value or an address
           ; if the value is zero, the zero flag will be set.

LDX $0000  ; LoaD the value at address $0000 into the index register X
           ; if the value is zero, the zero flag will be set.

LDY #$FF   ; LoaD the value $FF into the index register Y
           ; if the value is zero, the zero flag will be set.

STA $2000  ; STore the value from accumulator A into the address $2000
           ; the number part must be an address

STX $4016  ; STore value in X into $4016
           ; the number part must be an address

STY $0101  ; STore Y into $0101
           ; the number part must be an address

TAX        ; Transfer the value from A into X
           ; if the value is zero, the zero flag will be set

TAY        ; Transfer A into Y
           ; if the value is zero, the zero flag will be set

TXA        ; Transfer X into A
           ; if the value is zero, the zero flag will be set

TYA        ; Transfer Y into A
           ; if the value is zero, the zero flag will be set
```

### Opcodes matemáticos comunes
``` ASM
ADC #$01   ; ADd with Carry
           ; A = A + $01 + carry
           ; if the result is zero, the zero flag will be set

SBC #$80   ; SuBtract with Carry
           ; A = A - $80 - (1 - carry)
           ; if the result is zero, the zero flag will be set

CLC        ; CLear Carry flag in status register
           ; usually this should be done before ADC

SEC        ; SEt Carry flag in status register
           ; usually this should be done before SBC

INC $0100  ; INCrement value at address $0100
           ; if the result is zero, the zero flag will be set

DEC $0001  ; DECrement $0001
           ; if the result is zero, the zero flag will be set

INY        ; INcrement Y register
           ; if the result is zero, the zero flag will be set

INX        ; INcrement X register
           ; if the result is zero, the zero flag will be set

DEY        ; DEcrement Y
           ; if the result is zero, the zero flag will be set

DEX        ; DEcrement X
           ; if the result is zero, the zero flag will be set

ASL A      ; Arithmetic Shift Left
           ; shift all bits one position to the left
           ; this is a multiply by 2
           ; if the result is zero, the zero flag will be set

LSR $6000  ; Logical Shift Right
           ; shift all bits one position to the right
           ; this is a divide by 2
           ; if the result is zero, the zero flag will be set
```

### Opcodes de comparación comunes
``` ASM
CMP #$01   ; CoMPare A to the value $01
           ; this actually does a subtract, but does not keep the result
           ; instead you check the status register to check for equal, 
           ; less than, or greater than

CPX $0050  ; ComPare X to the value at address $0050

CPY #$FF   ; ComPare Y to the value $FF
```

### Opcodes de flujo de control comunes
``` ASM
JMP $8000  ; JuMP to $8000, continue running code there

BEQ $FF00  ; Branch if EQual, contnue running code there
           ; first you would do a CMP, which clears or sets the zero flag
           ; then the BEQ will check the zero flag
           ; if zero is set (values were equal) the code jumps to $FF00 and runs there
           ; if zero is clear (values not equal) there is no jump, runs next instruction

BNE $FF00  ; Branch if Not Equal - opposite above, jump is made when zero flag is clear
```

