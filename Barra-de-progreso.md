# Barra de progreso con LEDs
A medida que el jugador avanza en la carretera se indicará su progreso mediante los dieciseis LED de la FPGA. El indicador comenzará a la izquierda al comienzo de la ronda y se actualizará con la transición de la carretera.

#Estructra
La funcionalidad de la barra de progreso esta dividida en dos entidades, Logica_LED que es la encargada de transformar el nivel actual al número de LEDs a encender, y Display_LED, encargada de iluminar los LEDs desde el inicio hasta el actual.
Todo ello esta integrado en una entidad TOP llamada Progreso_LED.

## Display_LED
Recibe el numero de LEDs a encender y devuelve un vector de 1s y 0s para encenderlos LED.

       entity Display_LED is
           port (
               RESET_N: in std_logic;
               CLK: in std_logic;
               N_LED: in natural;
               LEDS: out std_logic_vector(0 to 15)-- := (others=>'0')
           );
       end Display_LED;
architecture Behavioral of Display_LED is
    signal s_leds: std_logic_vector(LEDS'range);
begin
    process(RESET_N, CLK)
    begin
        if RESET_N = '0' then
            s_leds <= (others=> '0');
        elsif rising_edge(CLK) then 
            if N_LED > 0 then 
                s_leds (0 to N_LED-1) <= (others => '1');
            else
                s_leds <= (others => '0');
            end if;
        end if;     
    end process;
    LEDS <= s_leds;
end Behavioral;

