# Barra de progreso con LEDs
A medida que el jugador avanza en la carretera se indicará su progreso mediante los dieciseis LED de la FPGA. El indicador comenzará a la izquierda al comienzo de la ronda y se actualizará con la transición de la carretera.

# Estructra
La funcionalidad de la barra de progreso esta dividida en dos entidades; `Logica_LED` que es la encargada de transformar el nivel actual al número de LEDs a encender, y `Display_LED`, encargada de iluminar los LEDs desde el inicio hasta el actual.

Todo ello esta integrado en una entidad TOP llamada `Progreso_LED`.

## 1. `Progreso_LED`. 
Esta entidad agrupa el funcionamiento de la barra de progreso. Su misión es realizar la conexión entre las entidades de Lógica y Display y el entorno externo.  
#### Entradas y salidas.   
    TOTAL_LENGTH: generic Número de fases del escenario (varia con la dificultad).
    RESET_N: in Reset, activo a nivel bajo.  
    CLK: in Reloj del sistema, nivel lógico --> velocidad rápida (100MHz).  
    CE: in Reloj reducido (200Hz).
    ENABLE: in Habilitacion del módulo (se asociará a un estado de la máquina de estados).  
    PULSO: in Pulso que indica el cambio de escenario.
    FIN_OK: out Flag que indica la llegada al final del escenario.  
    LEDs: out vector donde se indican el numero de leds a encender, directo a constrains.  

#### Conexiones especiales 
   - Para el modulo de display se debe unir la señal `ENABLE` y `CE_200`. Por esto creamos una señal auxiliar `s_ce_enable` donde realizamos la operación `AND` de manera que solo estará habilitado si tanto el `ENABLE` y `CE_200` están a nivel alto.  

### 1.1 `Logica_LED`. 
Recibe la longitud total de la carretera mediante un genérico en su instanciación y un pulso cada vez que se actualiza el escenario. Con estos datos transforma la fase actual (progreso) a un numero de leds a encender de manera que al iniciar un escenario hay 0 LEDs encendidos y al terminarlo 16.
#### Entradas y salidas.   
    TOTAL_LENGTH: generic Número de fases del escenario (varia con la dificultad).
    RESET_N: in Reset, activo a nivel bajo.  
    CLK: in Reloj del sistema, nivel lógico --> velocidad rápida (100MHz).  
    CE: in Habilitación del módulo.  
    SEÑAL: in Pulso que indica el cambio de escenario.
    N_LED: out Número de leds a encender.  
    FIN_OK: out Flag que indica la llegada al final del escenario.  
#### Variables internas  
    fase: natural que indica el escenario actual.
#### Funcionamiento 
   - En caso de estar activo el reset, restableceremos a '0' el valor de la fase, y ambas salidas.  
   - En cada flanco de reloj, siempre que el Clock Enable esté activo, se actualizara el numero de LEDs a iluminar, y si recibe un pulso indicando el cambio de escenario, actualizará la variable fase.  
El cálculo del numero de leds a encender se realiza obtiene dividiendo el numero total de LEDs (16) entre el número total de escenarios (`TOTAL_LENGTH`) y multiplicándolo por la fase actual. Es importante añadir que el número de LEDs a encender está limitado a 16 mediante el código.

###  1.2 `Display_LED`
Recibe el numero de LEDs a encender y devuelve un vector de 1s y 0s para encenderlos LED.  
#### Entradas y salidas.   
    RESET_N: in Reset asincrono activo a nivel bajo.  
    CLK: in Reloj del sistema, nivel display --> velocidad media (200Hz).  
    CE: in Clock Enable (Habilitación del módulo).  
    N_LED: in numero de leds a encender.  
    LEDs: out vector donde se indican el numero de leds a encender.  
#### Funcionamiento 
   - En caso de estar activo el reset, se apagaran todas las luces.  
   - En cada flanco de reloj, siempre que el Clock Enable esté activo, se rellenarán con '1' los elementos de 0 a n-1, y el resto con '0'.  