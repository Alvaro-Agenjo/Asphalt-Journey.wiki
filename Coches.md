El objetivo del juego es evitar los obstáculos que hay en la carretera y llegar el final del escenario. Para ello hará uso de los botones izquierdo y derecho de la FPGA. Además podrá usar una habilidad única para cada coche mediante el botón central.  

# Estructra
La señal tratada de los botones entra a la primera entidad, un pseudo TOP llamada ’CAR_CTRL’. Desde ahí se gestionan el movimiento del coche y las habilidades.  

## 1.CAR_CTRL
Esta entidad tiene tres funciones, modificar la posición del coche a través de la entidad ’SELECTOR’; gestionar el cooldown de las habilidades mediante la entidad ’Cooldown’; y notificar las activaciones de habilidades a los respectivos módulos en un proceso.  

#### Entradas y salidas.   

#### Funcionamiento (notificación de habilidad activa).  

#### Conexiones 

### 1.1 Cooldown. 
Es la que gestiona la activación de la habilidad. Para ello utiliza variables tipo time para calcular si se ha pasado el tiempo de recarga de habilidad.  

#### Entradas y salidas.   

#### Variables internas (solo si las tiene).  
 
#### Funcionamiento 

### 1.2 SELECTOR. 
Se trata del ’SELECTOR’ utilizado en los menús de selección. Como valor máximo se introduce el número de carriles (7).

#### Entradas y salidas.   

#### Variables internas (solo si las tiene).  
 
#### Funcionamiento 
