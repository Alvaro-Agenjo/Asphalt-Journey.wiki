# Barra de progreso con LEDs
A medida que el jugador avanza en la carretera se indicará su progreso mediante los dieciseis LED de la FPGA. El indicador comenzará a la izquierda al comienzo de la ronda y se actualizará con la transición de la carretera.

# Estructra
La funcionalidad de la barra de progreso esta dividida en dos entidades, Logica_LED que es la encargada de transformar el nivel actual al número de LEDs a encender, y Display_LED, encargada de iluminar los LEDs desde el inicio hasta el actual.

Todo ello esta integrado en una entidad TOP llamada Progreso_LED.

## Progreso_LED. 

### Display_LED
Recibe el numero de LEDs a encender y devuelve un vector de 1s y 0s para encenderlos LED.  
#### 1. Entradas y salidas.   
   RESET_N: in Reset asincrono activo a nivel bajo.  
   CLK: in Reloj del sistema, nivel display --> velocidad media (200Hz).  
   N_LED: in numero de leds a encender.  
   LEDs: out vector donde se indican el numero de leds a encender.  
#### 2. Funcionamiento 
   - En caso de estar activo el reset, se apagaran todas las luces.  
   - En cada flanco de reloj, siempre que el Clock Enable esté activo, se rellenarán con '1' los elementos de 0 a n-1, y el resto con '0'.  

### Logica_LED. 

