
## Máquina de estados finitos desde "Qfsm" hasta "Icestudio".

Vamos a intentar explicar como podemos crear una máquina de estados finitos desde el programa **Qfsm** , exportarlo a un fichero verilog y aprovechar este, para introducirlo, como un módulo Icestudio que será cargado en un ejemplo .ice  y así, grabarlo en nuestra FPGA.

### ¿Qué necesitamos?

* Software **Qfsm**, podemos seguir las instrucciones para su descarga en [Qfsm](http://qfsm.sourceforge.net/download.html)
* Software **Icestudio** [Icestudio](https://icestudio.io/#lk-download)
* Nuestra FPGA favorita soportada por **Icestudio** [Boards soportadas](https://github.com/FPGAwars/icestudio)

### Creando el diagrama de estados en QFSM.

Vamos a realizar el siguiente **Diagrama de estados** como ejercicio didáctico.  
Tendremos dos pulsadores A y B como valores de entrada y dos leds D2 D1 como salidas del sistema.

![Diagrama de Estados](./imagenes/03/00.png)

Desde **Qfsm**  

![Qfsm](./imagenes/03/00.jpg)

Creamos una nueva máquina de estados **File-->New** donde especificamos el nombre, cuantas entradas tenemos y salidas Moore/Mealy que contiene, también podemos añadir una pequeña descripción de nuestro sistema.

![Nueva FSM](./imagenes/03/01.jpg)

En nuestro caso configuramos:

* 2 entradas  A B
* 2 salidas Moore (El valor de salida depende única y exclusivamente del esrtado en el que nos encontramos)
* Añadimos una pequeña descripción

Empezaremos por introducir los Estados desde el menú  **State-->New** o desde el botón rápido de **Add State**

![Add State](./imagenes/03/02_estados.jpg)

Para cada estado, configuraremos en otras cosas, el **nombre del estado**, el **código** binario que se le asigna a dicho estado, valor que asignamos a las **salidas Moore** cuando nos encontramos en dicho estado, tamaño y grosor de la línea,etc.

Continuamos añadiendo las transiciones desde el menú **Transition-->New** o desde el botón rápido de **Add Transition**
A continuación podemos ver un ejemplo de como se añaden transiciones:

![Add Transition](./imagenes/03/03_transicion.gif)  

Con la herramienta de **selección** podemos mover los estados y las flechas de las transiciones a nuestro gusto para que quede todo ordenado.  

## Simulación del Diagrama de Estados.

Una vez montado nuestro diagrama de estados, se puede simular desde el menú ** Machine-->Simulate** o desde el menú rápido de **simulate**

Podemos ver la simulación en el siguiente fichero GIF  

![Machine-->Simulate](./imagenes/03/04_Simulate.gif)  

## Exportar Diagrama a Verilog.

**Qfsm** nos permite exportar a Verilog desde el menú  **File-->Export-->verilog HDL...** 
Tras la exportación, habremos creado un fichero **FPGA_01.v** (nombre elegido para este ejemplo)

[FPGA_01.v](https://github.com/jospicant/FSM_ASMD_Verilog_Icestudio/blob/master/FSM_moore/FPGA_01.v)

Una vez exportado, hay que editar el fichero verilog y corregir dos detalles:

* Inicializar los registros  a cero.
* Elmiminar punto y coma que añade de más en el primer "end" del primer bloque "always"

![Corregir Exportación](./imagenes/03/05_Export.jpg)  














