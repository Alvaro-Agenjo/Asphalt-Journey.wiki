# Carretera 
/*divisiones por funcion */

## /*Funcion 1 (generar carretera)*/
/*plantear general como se hace*/

## Estructra /*Componentes internos si los tiene, si es una unica entdiad seguir esquema de Display led y borrar la plantilla de progrso led*/
________________________________________________
### 1. /*nombre entidad que genera carretera (TOP) */. 
Esta entidad agrupa el funcionamiento de la barra de progreso. Su misión es realizar la conexión entre las entidades de Lógica y Display y el entorno externo.  
##### Entradas y salidas.   
    TOTAL_LENGTH: generic Número de fases del escenario (varia con la dificultad). 

##### Conexiones especiales 
   - Para el modulo de display se debe unir la señal 'ENABLE' y 'CE_200'. Por esto creamos una señal auxiliar 's_ce_enable' donde realizamos la operacion 'AND' de manera que solo estará habilitado si tanto el 'ENABLE' y 'CE_200' están a nivel alto.  

/*Seguir solo en caso de ser una entidad TOP si no borrar lo de antes y seguir en Logica_LED */
#### 1.1 Logica_LED. /*Nombre de generacion de carretera (Si no es TOP)*/
explicacion general  (corta).

##### Entradas y salidas.   
    TOTAL_LENGTH: generic Número de fases del escenario (varia con la dificultad).
    RESET_N: in Reset, activo a nivel bajo.  
    CLK: in Reloj del sistema, nivel lógico --> velocidad rápida (100MHz).  
    CE: in Habilitación del módulo.  
    **ROAD_AC out vector de integer (1 to 7)donde se codifica los distintos tipos de carretera.**
    **ROAD_FC out vector de integer (1 to 7)donde se codifica los distintos tipos de carretera.**

##### Variables internas  
    ______________________________
##### Funcionamiento 
   descripcion tipo explicar tesbench si reset --> tal, si esta enable y le llega flanco de reloj --> tal

## /*Funcion 2 (display carretera)*/
/*plantear general como se hace*/

## Estructra /*Componentes internos si los tiene, si es una unica entdiad seguir esquema de Display led y borrar la plantilla de progrso led*/
________________________________________________
### 1. /*nombre entidad que genera carretera (TOP) */. 
Esta entidad agrupa el funcionamiento de la barra de progreso. Su misión es realizar la conexión entre las entidades de Lógica y Display y el entorno externo.  
##### Entradas y salidas.   
    TOTAL_LENGTH: generic Número de fases del escenario (varia con la dificultad). 

##### Conexiones especiales 
   - Para el modulo de display se debe unir la señal 'ENABLE' y 'CE_200'. Por esto creamos una señal auxiliar 's_ce_enable' donde realizamos la operacion 'AND' de manera que solo estará habilitado si tanto el 'ENABLE' y 'CE_200' están a nivel alto.  

/*Seguir solo en caso de ser una entidad TOP si no borrar lo de antes y seguir en Logica_LED */
#### 1.1 Logica_LED. /*Nombre de generacion de carretera (Si no es TOP)*/
explicacion general  (corta).

##### Entradas y salidas.   
    RESET_N: in Reset, activo a nivel bajo.  
    CLK: in Reloj del sistema, nivel lógico --> velocidad rápida (100MHz).  
    CE: in Habilitación del módulo.  

##### Codificacion 
    * 0 --> fuera de la carretera.  
    * 1 --> límite izquierdo.  
    * 2 --> límite derecho.  
    * 3 --> obstaculo.  
    * 4 --> carretera central.  

##### Variables internas  
    ______________________________
##### Funcionamiento 
   descripcion tipo explicar tesbench si reset --> tal, si esta enable y le llega flanco de reloj --> tal

