# Detector de colisiones
Es el bloque lógico encargado de detectar si el jugador se ha salido de la carretera o ha chocado. Si se da alguna de las dos situaciones activará el flag para indicar la terminación del juego o "Game over" que será recogido por la MEF.

## COLISION_DTCTR. 
Recibe la carretera actual y la carretera futura codificadas. También recibe un positivo con el carril donde se encuentra el jugador.  
La detección de colisión solo tendrá lugar en el momento en el cual cambie la carretera, por esto el módulo también tiene una entrada para recibir dicho pulso.  
### Entradas y salidas.   
    RESET_N: in Reset, activo a nivel bajo.  
    CLK: in Reloj del sistema, nivel lógico --> velocidad rápida (100MHz).  
    CE: in Habilitación del módulo.  
    SENAL: in Pulso que indica el cambio de escenario.  
    ROAD_AC: in vector que contiene la carretera actual codificada.  
    ROAD_FT: in vector que contiene la carretera futura codificada.  
    CAR_POR: in positivo que indica el carril en el cual está el jugador.  
    FIN_NOK: out Flag que indica la llegada al final del escenario (Game over).  

### Funcionamiento 
   - En caso de estar activo el reset, restableceremos a '0' el valor del flag.  
   - En cada flanco de reloj, siempre que el Clock Enable esté activo, se comprueba si en el carril donde está el coche esta fuera de la carretera. Si además se ha recibido el pulso que indica el cambio de escenario, se evalúa la colisión.

En caso de que alguno sea cierto, se activara el flag de `FIN_NOK`. Cabe destacar que antes de la comprobación de colisión o "fuera de carretera", se comprueba que la posición del coche esté dentro de los límites posibles (carriles del 1 al 7) y en caso de que no lo esté se activa el flag

