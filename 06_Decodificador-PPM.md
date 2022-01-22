
## Decodificador PPM

* Vamos a realizar un pequeño circuito digital que se encargará de **decodificar los pulsos PPM** que se recibirían por ejemplo de un mando de Radio Control, en el ejemplo, haremos la decodificación de una trama de pulsos donde hay **8 canales codificados**.

* En la siguiente figura mostramos una **trama de pulsos PPM  ( 8 canales )** que recibirá el sistema digital encargado de decodificarlos y haremos una pequeña explicación de dicha trama.

![Trama PPM 8 Canales](./imagenes/06/01.jpg)

* En la **parte de arriba** podemos ver la **trama (8 canales) que se recibirá**, como se trata de una trama de **8 canales**, tendremos un total de **9 pulsos** seguidos de una pausa y luego se repetirá la trama **( 9 pulsos  + pausa ... )**. La codificación de cada canal viene dada por el **tiempo que transcurre entre pulsos**, por lo que el primer canal se codifica por el tiempo que transcurre desde el primer pulso al segundo pulso, el segundo canal por el tiempo que transcurre desde el segundo pulso al tercero... y el canal 8 por el tiempo que transcurre desde el 8º pulso al 9º, y tras una pausa determinada se volverá a inyectar otra trama de pulsos nuevos con la codificación de los 8 canales.

* En la **parte del medio** vemos **la trama invertida**, esta suele ser la forma real como se recibirían las tramas ya que es más eficiente la transmisión RC con la señal invertida.

* En la **parte inferior** se pretende mostrar que con cada pulso recibido nuestro **sistema digital recibirá un pulso de entrada (flanco positivo)** con el cual gestionará la máquina de estados adecuada. Se empleará por lo tanto un **detector de flancos negativos** para crear dichos pulsos.

* Como la **distancia entre pulsos** será un valor bajo ( entre **[0.8-2.5 ms]** en sistemas de radio control normales ), utilizaremos ese tiempo máximo para saber si estamos en la pausa de la trama o no, digamos que lo utilizaremos para **sincronizar la señal** y **saber donde nos encontramos** ya que la señal se podría perder momentáneamente, o algún pulso se podría perder y se estaría decodificando el canal incorrecto ( corrimiento de los canales) por lo cual se hará uso de un **contador de overflow/sincronismo** para detectar cuando hay una pausa mayor de 4 ms y así poder llevar la máquina de estados a su punto de partida inicial y saber que el próximo pulso entrante será el inicio del canal 1. Los **pulsos PPM recibidos** se usarán a su vez para **resetear el contador de overflow/sincronismo** de forma que entre los pulsos PPM recibidos nunca se desbordará el contador ya que nunca pasarán más de 4 ms y solo cuando aparezca la pausa entre tramas se reseteará llevando la máquina al estado inicial.

* En la siguiente figura mostramos un **esquema del sistema digital** a crear.

![Decodificador PPM 8 Canales](./imagenes/06/01_bloques.png)

* En la figura podemos distinguir el **Datapath** que estará formado por todos los **recursos que nuestro sistema digital necesita** y que serán controlados por nuestra **máquina de estados** que se realizará a partir de un **diagrama de estados ASMD** usando así los conceptos vistos hasta aquí.

* El **DATAPATH** estará formado por:
   - **Módulo de sincronismo**. Como el sistema digital es controlado al ritmo de un **reloj de sistema común** que gobierna a golpe de flancos de reloj el sistema digital y la señal que se recibe es una señal **asícrona** ( que llega en cualquier momento), esta se debe sincronizar con  la señal de reloj del sistema, este módulo sincronizador está basado en dos biestables D en cascada. 
  - **Detector de flanco negativos**. Dicho Módulo se encargará de crear un pulso positivo con la llegada de cada flanco negativo al sistema, este pulso será el que gobierne el ritmo de la máquina de estados.
  - **Contador de Overflow (4ms)**. Dicho contador es el encargado de la sincronización entre trasmas PPM.
  - **Varias puertas OR**. Encargadas de **resetear la máquina de estado** cuando el sistema recibe una señal de reset o el **reseteo del contador de overflow** con la llegada de cada pulso PPM y reseteo de la máquina de estados si el contador se desborda ( sincronismo entre tramas PPM ).

* La **Máquina de ESTADOS** encargada de **controlar el DATAPATH** se puede ver como una caja negra en la siguiente figura que contendrá la **máquina ASMD** propiamente dicha.

![Máquina de ESTADOS](./imagenes/06/02_CajaNegra.png)

## DATAPATH

* El **SINCRONIZADOR** será el mostrado en las siguientes figuras:

![CajaNegra_Sinc](./imagenes/06/Sinc.png)
![Sincronizador](./imagenes/06/Sincronizador.png)

* El **DETECTOR DE FLANCO NEGATIVO** sería:

![Detector_FlancoNeg](./imagenes/06/FlancoBajada.png)
![Detector_FlancoNeg](./imagenes/06/FlancoDown.png)

* El **CONTADOR DE OVERFLOW DE 4ms** sería:

![Overflow 4ms](./imagenes/06/Overflow.png)
![Overflow 4ms](./imagenes/06/03_overflow.png)

## MÁQUINA ASMD

* Siguiendo lo visto hasta este punto vamos a crear el **Algoritmo ASMD** necesario para implementar la máquina de estados deseada para controlar el **DATAPATH** que compone nuestro sistema digital, para ello recordamos la composición de un bloque ASMD en la siguiente figura:

![Bloque ASMD](./imagenes/06/04_a.png)

## ALGORITMO ASMD

* Para realizar nuestro **ALGORITMO ASMD** nos basamos en el tren de pulsos PPM que recibe el sistema, podemos ver el algoritmo creado en la siguente figura:

![ASMD](./imagenes/06/04_ASMD.jpg)

* Explicación del Algoritmo:

  * Vamos a crear un bloque que cumplirá el **Algoritmo ASMD** que desarrollaremos, este bloque tiene **3 entradas** ( reloj del sistema, **In_PPM_neg** por donde se reciben los pulsos de PPM, **reset** resetear la máquina y llevarla al estado inicial S0) y **8 salidas** por donde se crean los pulsos decodificados de cada canal ( estos atacarían a 8 servos distintos ).

  * El Algoritmo está formado por **9 bloques ASDM** que corresponderá con **cada uno de los estados por los que se compone el sistema** y donde hay que tener en cuenta que **el contenido de cada bloque ( cambios de señales/decisiones, etc) se realiza al completo en cada ciclo de reloj del sistema** ( 12MHz en nuestra Alhambra II ) .







