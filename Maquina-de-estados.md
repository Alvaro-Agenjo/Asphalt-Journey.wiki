# La máquina de estados
La máquina de estados es la encargada de gestionar el flujo del juego y los módulos que han de ser habilitados. 

## Estados
La máquina de estados tiene un total de _ estados que se utilizan a la hora de habilitar módulos. Los estados son los siguientes:
1. Menú (Pantalla de inicio).
2. Selección de dificultad.
3. Selección del coche.
4. Juego.
5. Pausa.
6. Fin_ok.
7. Fin_nok.

![Diagrama de estados](https://github.com/user-attachments/assets/771dc2c7-6baf-4a81-af89-50d3acc4e00d)

## Entradas y salidas
*  CLK: in Reloj del sistema, nivel: lógica -> velocidad rápida (100MHz).
*  DIF_SELECTED: in Señal que indica que se ha seleccionado la dificultad.
*  CAR_SELECTED: in Señal que indica que se ha seleccionado el vehículo.
*  PAUSE: in Señal que indica la selección de un estado de stand-by.
*  FIN_OK: in Señal que indica la finalización correcta del juego (Victoria).
*  FIN_NOK: in Señal que indica la finalización del juego (Derrota).
*  STATES: in Vector que contiene los estados. Estado activo = '1', Estado inactivo = '0'.