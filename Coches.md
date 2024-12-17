El objetivo del juego es evitar los obstáculos que hay en la carretera y llegar el final del escenario. Para ello hará uso de los botones izquierdo y derecho de la FPGA. Además podrá usar una habilidad única para cada coche mediante el botón central.  

# Estructra
La señal tratada de los botones entra a la primera entidad, un pseudo TOP llamada `CAR_CTRL`. Desde ahí se gestionan el movimiento del coche y las habilidades.  

## 1.CAR_CTRL
Esta entidad tiene tres funciones, modificar la posición del coche a través de la entidad `SELECTOR` ; gestionar el cooldown de las habilidades mediante la entidad `Cooldown`; y notificar las activaciones de habilidades a los respectivos módulos en un proceso.  

#### Entradas y salidas.   

    COOLDOWN_TIME: genérico, tiempo de enfriamiento de habilidad.  
        
    RESET_N: in Reset asincrono, activo a nivel bajo
    CLK: in Reloj del sistema
    CE: in Habilitación del módulo
    LEFT: in Boton izquierdo tratado
    RIGHT: in Boton derecho tratado
    CENTER: in Boton central tratado 
    CAR: in Tipo de coche en formato positivo
    CAR_POS: out Posicion actual del coche
    HAB_RACE: out Flag que indica que se ha activado la habilidad del coche tipo 1
    HAB_TANK: out Flag que indica que se ha activado la habilidad del coche tipo 2  

#### Variables internas (solo si las tiene).  
 Tiene una señal interna, `s_hability_flag`, que comunica si se ha activado la habilidad.  

#### Funcionamiento (notificación de habilidad activa).  
- En cada flanco de subida de reloj, si el módulo está habilitado comprueba la señal `s_hability_flag` y en caso de que esté activa, pone a '1' la salida de habilidad correspondiente al tipo de coche.  

### 1.1 Cooldown. 
Es la que gestiona la activación de la habilidad. Para ello utiliza variables tipo time para calcular si se ha pasado el tiempo de recarga de habilidad.  

#### Entradas y salidas.   
    WAIT_TIME: generico, tiempo de enfriamiento de la habilidad.  
         
    RESET_N: in Reset asincrono, activo a nivel bajo.   
    CLK: in Reloj del sistema, nivel lógico --> velocidad alta (100MHz).  
    CE: in Habilitación de módulo.  
    CENTER: in Boton central tratado.  
    HABILITY_FLAG: out Flag que indica la activación de la habilidad.  

#### Señales internas.  
 - hability: señal que sirve para actualizar la salida `HABILITY_FLAG`.  

#### Variables internas.  
 - base_t: tiempo en el que se pulsó el botón por primera vez.  
 - actual_t: tiempo actual.  
 - espera: flag que indica si estamos en el tiempo de enfriamiento. (Si se ha activado o no la habilidad).  

#### Funcionamiento 
- En caso de reset el flag de espera se activa a 1 (se debe esperar a que pase el cooldown).  
- En cada flanco de subida de reloj:
    - Si el módulo está desactivado, se actualiza `base_t` para ajustar el primer cooldown.  
    - En caso de que el módulo esté activo:  
        - Se resetea la señal `hability` y se actializa el tiempo actual.  
        - Se comprueba la señal del boton y en caso de que esté pulsado por primera vez (espera = '0') actualiza el flag `espera` y el tiempo `base_t`. Además activa la señal `hability` para indicar que se ha activado la habilidad.
        - Si se ha superado el tiempo de espera se restablece el flag `espera` a '0'.  

### 1.2 SELECTOR. 
Se trata del `SELECTOR` utilizado en los menús de selección. Como valor máximo se introduce el número de carriles (7) y se utilizan los botones izquierdo y derecho para cambiar la posición.
***

# Habilidades
En el juego los coches pueden activar habilidades para ayudar a superar el nivel. La habilidad se activa mediante el boton central y tiene un tiempo de enfriamiento. Actualmente existen dos tipos de coches cada uno con una habilidad única:  

## Coche de carreras
Aumenta el tiempo restante hasta el cambio de carretera, se consigue a través de la precarga del contador `Cuenta atras (manu)`.

## Tanque
Es capaz de destruir el obstáculo frente a él. Utiliza una nueva entidad `TANK_HAB` que realiza la "Destrucción" del obstáculo.  

#### Entradas y salidas.   
    CLK: in Reloj del sistema, nivel lógico --> velocidad alta (100MHz).  
    CE: in Habilitación de módulo.  
    TANK_POS: in Posición del vehículo.
    HAB_TANK: in Señal que indica la activación de habilidad
    RAW_ROAD_AC: in Carretera antes de habilidad
    ROAD_AC: out Carretera tras la habilidad
#### Señales internas.  
 - new_road: señal con la que se trabaja antes de que actualice la salida `ROAD_AC`.  

#### Funcionamiento 
- En caso de reset el flag de espera se activa a 1 (se debe esperar a que pase el cooldown).  
- En cada flanco de subida de reloj:
    - Si el módulo está desactivado, se actualiza `base_t` para ajustar el primer cooldown.  
    - En caso de que el módulo esté activo:  
        - Se resetea la señal `hability` y se actializa el tiempo actual.  
        - Se comprueba la señal del boton y en caso de que esté pulsado por primera vez (espera = '0') actualiza el flag `espera` y el tiempo `base_t`. Además activa la señal `hability` para indicar que se ha activado la habilidad.
        - Si se ha superado el tiempo de espera se restablece el flag `espera` a '0'.  

