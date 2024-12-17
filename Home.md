# Welcome to the Asphalt-Journey wiki!

Hemos estado trabajando para traeros la implementación en FPGA de este juego.  
Vuestro objetivo será llegar al final de la carretera sin chocaros o saliros de la misma. 
Controlareis vuestro coche con los botones para moveros a izquierda o a derecha. 
En el último display podréis ver el tiempo restante para que "avancéis" por la carretera, así que aseguraos de estar en el carril correcto!  


Esperamos que disfruteis con nuestro trabajo, 
> The Devs
> - Álvaro Agenjo 
> - César Alonso 
> - Manuel Arteche 



***
# Tabla de contenido
Con el objetivo de facilitar la búsqueda de cuales son las funcionalidades del juego y cómo se han implementado se añade a continuación una lista de las mismas.

## Funcionalidades
1. [Control del juego (Máquina de estados)](https://github.com/Alvaro-Agenjo/Asphalt-Journey/wiki/Maquina-de-estados).  
2. [IU botones](https://github.com/Alvaro-Agenjo/Asphalt-Journey/wiki/IU-(Botones)).  
2.1 Adquisición y tratamiento de entradas.  
2.2 [Selector de dificultad/coche](https://github.com/Alvaro-Agenjo/Asphalt-Journey/wiki/IU-(Botones)#2-selector).  
3. [IU salida de texto].  
4. Carretera.  
4.1. Generación de carretera.(Random)  
4.2. Visualización de la carretera.(Displays)  
4.3. Cambio de carretera. (cuenta atrás)  
5. [Coche](https://github.com/Alvaro-Agenjo/Asphalt-Journey/wiki/Coches).  
5.1 [Detección de habilidad](https://github.com/Alvaro-Agenjo/Asphalt-Journey/wiki/Coches#1car_ctrl).  
5.2 [Movimiento](https://github.com/Alvaro-Agenjo/Asphalt-Journey/wiki/Coches#12-selector).    
5.3 [Gestión de habilidad](https://github.com/Alvaro-Agenjo/Asphalt-Journey/wiki/Coches#habilidades).  
6. [Detector de colisiones](https://github.com/Alvaro-Agenjo/Asphalt-Journey/wiki/Detector-de-colisiones).  
7. [Barra de progreso](https://github.com/Alvaro-Agenjo/Asphalt-Journey/wiki/Barra-de-progreso).  

## Anexo.
1. [Nuevos Tipos](https://github.com/Alvaro-Agenjo/Asphalt-Journey/wiki/Anexo#1-tipos-positive_array-e-integer_array).  
1.1.[Positive_array](https://github.com/Alvaro-Agenjo/Asphalt-Journey/wiki/Anexo#11-positive_array).  
1.2. [road_tile y road_tile_array](https://github.com/Alvaro-Agenjo/Asphalt-Journey/wiki/Anexo#12-road_tile-y-road_tile_array).  
1.3. [char_array](https://github.com/Alvaro-Agenjo/Asphalt-Journey/wiki/Anexo#13-char_array).  
2. [Generador de Strobes](https://github.com/Alvaro-Agenjo/Asphalt-Journey/wiki/Anexo#2-generador-de-strobes).  
2.1 [CLK_MANAGER](https://github.com/Alvaro-Agenjo/Asphalt-Journey/wiki/Anexo#1clk_manager).  
2.1.1 [TIMER](https://github.com/Alvaro-Agenjo/Asphalt-Journey/wiki/Anexo#11-timer).  