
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


