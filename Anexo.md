En el anexo se explicarán todos aquellos módulos y añadidos que no representan una funcionalidad directa del juego pero aún así son necesarios para su funcionamiento.  

# 1. Tipos 'positive_array' e 'integer_array'. 

 
# 2. Generador de Strobes.  

## Estructra
La informacion de los botones pasa por dos fases distintas, una primera fase de tratamiento (--> introduzca nombre de la entidad del Sincronizador y flanco sesa) donde se sincronizan y se aplica un "debouncer"; y una segunda donde distintas entidades se encargan de controlar la lógica, que para el caso de los menús de selección, se realizan con la entidad SELECTOR.  

### 1.CLK_MANAGER.  
 Entidad encargada de gestionar los distintos Strobes para obtener las distintas frecuencias de trabajo. Ha sido generalizada para crear todas las frecuencias necesarias.  

##### Entradas y salidas.   
    FREQ_CLK: generico, representa la frecuencia del reloj principal. Por defecto tiene un valor de 100_000_000 MHz.  
    FREQS: generico, vector de positivos que almacena todas las subfrecuencias deseadas almacenados en un vector de positivos 'positive_array'.  
    RESET_N: in Reset, activo a nivel bajo.  
    CLK_MAIN: in Reloj principal del sistema, nivel lógico --> velocidad rápida (100MHz).  
    CLK_SUB: out Strobes generados almacenados en un vector de positivos 'positive_array'.  

##### Funcionamiento.  

#### 1.1 TIMER. 
Temporizador que se encarga de generar los strobes ___

##### Entradas y salidas.   
 generic (
        FREQ_D: positive;                       --Frecuencia deseada 
        FREQ_CLK: positive := 100_000_000       --Frecuencia del reloj
    );
    port(
        RESET_N: in std_logic;                  --Reset asynchronus (active low).
        CLK: in std_logic;                      --Clock
        STROBE: out std_logic                   --new frec output.
    );
end TIMER;

##### Variables internas (solo si las tiene).  
  variable count: natural:=0;
##### Funcionamiento 
