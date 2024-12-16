En el anexo se explicarán todos aquellos módulos y añadidos que no representan una funcionalidad directa del juego pero aún así son necesarios para su funcionamiento.  

# 1. Nuevos Tipos
Hemos tenido la necesidad de definir nuevos tipos para almacenar las distintas frecuencias de reloj deseadas y para los distintos tipos de carriles en la carretera. Estos tipos se han añadido en un paquete `MyPackage`.  

## 1.1 Positive_array.  
Hemos creado un vector de positivos donde almacenar las distintas frecuencias a generar en el generador de strobes.

## 1.2 road_tile y road_tile_array.  
Para facilitar el trabajo a la hora de codificar los distintos tipos de carreteras se ha creado un tipo `road_tile` donde se hayan los distintos tipos de carreteras. Este tipo de dato puede tomar los siguientes valores.  

    no_road: indica que el jugador está fuera de los límites de la carretera.  
    left_limit: indica el limite izquierdo de la carretera.  
    left_limit_obstacle: indica el limite izquierdo de la carretera con obstáculo.  
    right_limit: indica el límite derecho de la carretera.  
    right_limit_obstacle: indica el limite derecho de la carretera con obstáculo.  
    obstacle: indica la existencia de un obstáculo en la carretera.  
    road: indica que está dentro de los límites de la carretera y no hay obstáculo.  

Dado que nuestra carretera tiene siete carriles, también hemos añadido un vector de 1 a 7 para este tipo de dato. 

## 1.3 char_array
Para escribir el texto a imprimir en los BCDs se crea un vector de caracteres para facilitar la tarea
 
# 2. Generador de Strobes.  

## Estructra
La información de los botones pasa por dos fases distintas, una primera fase de tratamiento (--> introduzca nombre de la entidad del Sincronizador y flanco sesa) donde se sincronizan y se aplica un "debouncer"; y una segunda donde distintas entidades se encargan de controlar la lógica, que para el caso de los menús de selección, se realizan con la entidad SELECTOR.  

### 2.1. CLK_MANAGER.  
 Entidad encargada de gestionar los distintos Strobes para obtener las distintas frecuencias de trabajo. Ha sido generalizada para crear todas las frecuencias necesarias.  

##### Entradas y salidas.   
    FREQ_CLK: genérico, representa la frecuencia del reloj principal. Por defecto tiene un valor de 100_000_000 MHz.  
    FREQS: genérico que almacena todas las subfrecuencias deseadas en un vector de positivos `positive_array`.  
    RESET_N: in Reset, activo a nivel bajo.  
    CLK_MAIN: in Reloj principal del sistema, nivel lógico --> velocidad rápida (100MHz).  
    CLK_SUB: out Señal de relojes almacenadas en un vector de positivos `positive_array`. Incluye la frecuencia principal y las sub frecuencias definidas.  

##### Funcionamiento.  
 - Utiliza un for generate para crear tantos `TIMER` como necesite para obtener todas las frecuencias de reloj reducidas.  
 - Asigna al primer elemento de Strobe la frecuencia original del reloj.  

#### 2.1.1 TIMER. 
Temporizador que se encarga de generar los strobes. Para ello recibe la frecuencia que se desea obtener y la frecuencia del reloj para realizar el cálculo del valor del periodo.

##### Entradas y salidas.   
    FREQ_D: genérico, Frecuencia deseada.   
    FREQ_CLK: genérico, Frecuencia del reloj principal.  
    RESET_N: in Reset asíncrono activo a nivel bajo.  
    CLK: in Reloj del sistema, nivel lógico --> velocidad alta (100MHz).  
    STROBE: out CE a la frecuencia deseada.  

##### Variables internas.  
    count: almacena la cuenta (period * prescaler = period).  
##### Funcionamiento 
  - En caso de activar el reset la salida Strobe y la variable que almacena la cuenta se restablecen a '0' .  
  - En cada flanco de reloj, el contador se va incrementando en una unidad.
  - Siempre que se alcance el número de pulsos para cada subfrecuencia se reinicia la cuenta y se activa la salida strobe, en otro caso Strobe esta desactivada.   