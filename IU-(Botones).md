# IU (botones)
Los botones son la manera de comunicar al usuario con la FPGA. Los botones se utilizan a la hora de seleccionar la dificultad, el tipo de coche y son la manera de mover el coche. Además se utilizán en la máquina de estados para hacer alguna de las transiciones de estado.  


# Estructra
La informacion de los botones pasa por dos fases distintas, una primera fase de tratamiento (--> introduzca nombre de la entidad del Sincronizador y flanco sesa) donde se sincronizan y se aplica un "debouncer"; y una segunda donde distintas entidades se encargan de controlar la lógica, que para el caso de los menús de selección, se realizan con la entidad SELECTOR.  

## 1.(--> introduzca nombre de la entidad del Sincronizador y flanco sesa TOP). 
 descripcion general del funcionamiento  
#### Entradas y salidas.   

#### Conexiones especiales 

### 1.1 Sincronizador. 
breve descripcion

#### Entradas y salidas.   

#### Variables internas (solo si las tiene).  
 
#### Funcionamiento 

### 1.2 Detector de flancos. 
breve descripcion

#### Entradas y salidas.   

#### Variables internas (solo si las tiene).  
 
#### Funcionamiento 

## 2. SELECTOR.  
Es la entidad encargada de gestionar y almacenar el nivel de un campo. Dado que el funcionamiento es casi idéntico tanto al seleccionar dificultad como tipo de coche, **fin del juego y pausa**, hemos decidido implementarlo en una sola entidad.  

#### Entradas y salidas.   
    MAX: generic Número máximo de niveles en el campo a seleccionar.  
    RESET_N: in Reset, activo a nivel bajo.  
    CLK: in Reloj del sistema, nivel lógico --> velocidad rápida (100MHz).  
    CE: in Habilitación del módulo.
    PLUS: in señal tratada del botón superior, indica aumentar el nivel.  
    MINUS: in señal tratada del botón inferior, indica disminuir el nivel.  
    VAL: out salida del nivel del campo.

#### Funcionamiento 
   - En caso de estar activo el reset, restableceremos el valor del campo al mínimo (1).  
   - En cada flanco positivo del reloj, y solo si el módulo está habilitado, se comprueban las entradas de la IU. En caso de que estén activas y no se vayan a superar los valores límite, se realiza la acción correspondiente.

