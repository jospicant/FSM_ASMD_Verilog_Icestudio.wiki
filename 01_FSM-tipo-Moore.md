
# Máquina de estado ( FSM ) tipo Moore.

En el desarrollo de sistemas digitales es muy habitual emplear máquinas de estado para diseñar la parte, digámoslo así, "Inteligente", que se encargará de llevar el control de los acontecimientos que irán sucediendo a lo largo del trabajo de un sistema digital, intentando que todo esté bajo control y nada se nos escape, consiguiendo que nuesrtro sistema digital haga exactamente lo que desamos y cuando lo deseamos.

Cuando se empieza a diseñar un sistema digital, tenemos una primera fase (quizás la más importante) de recoger toda la información disponible para captar con la mayor perfección posible los requerimientos que nuestro sistema digital tiene que cumplir.
Una vez recopiladas las especificaciones/requerimientos que debe cumplir nuestro sistema, se emplean herramientas gráficas para poder plasmar visualmente lo que deseamos, para ello, se emplean "diagramas de flujo" que pueden ser convertidos en  "diagramas de máquinas de estado" con el objetivo de ir acercándo la especificación hacia el desarrollo digital.

## Diagrama de estado.

Una máquina de estados del tipo Moore se forma usando un estructura de grafo como la que mostramos en la siguiente figura:

![Diagrama de estado](./imagenes/01/01.jpg)
![Diagrama de estado](./imagenes/01/01_a.jpg)

En estas imágenes podemos diferenciar las siguientes partes:

1. Un **"círculo"** que representará el **estado** en el que nos encontramos en el diagrama, normalmente, se le dará un nombre al estado ( S1, estado1, subiendo, bajando ...) para identificarlo fácilmente con la operación que el sistema está realizando o el momento en el cual nuestro sistema se encuentra. Cuando lleguemos al momento de transformarlo en circuito electrónico o descripción HDL ( verilog en nuestro caso), le asignaremos una numeración. Dentro del círculo, a parte del nombre, podemos ver la **"salida"** que el sistema nos mostrará (qué señales de salida se activarán). En este tipo de diagrama (Moore), destacaremos que la salida será función, única y exclusivamente del estado en el que nos encontremos (independientemente del valor de las entradas recibidas ), esta es la característica a destacar de una "máquina de Moore".
2. Alrededor del círculo, tendremos un conjunto de flechas que apuntan al propio círculo o salen en otra dirección (hacia otro **círculo/estado**), con estas flechas, se representará las transiciones/cambios de estado que pueda sufrir el sistema en función de la **entrada (señal/señales de entrada)** que estén presentes en ese momento. Sobre la flecha, se representa el valor que tienen las entradas en ese momento y con la flecha indicaremos hacia donde cambia/responde el estado cuando tenemos dichas entradas presentes.

### Ejemplo de Diagrama de estado

A continuación, podemos ver un ejemplo de un diagrama de estado con el fin de aclarar más los conceptos explicados.  
Dado un sistema compuesto de:
* Dos pulsadores A y B  
* Dos leds D1 y D2  

Representaremos el comportamiento que queremos que cumpla nuestro sistema al pulsar los pulsadores A y B mediante el siguiente diagrama de estado.

![Diagrama de estado](./imagenes/01/02.jpg)

En este ejemplo, se han definido cuatro posibles estados (E0,E1,E2 y E3), partimos de un estado inicial E0 e iremos cambiando de un estado a otro en función del valor obtenido en las entradas (pulsadores A y B), dependiendo  del estado en el que nos encontremos, obtendremos salidas diferentes, en el estado E0 el valor obtenido en la salida será 0 (00 en binario), en E1 la salida será 1 (01 bibario), en E2 la salida será 2 (10 binario) y en el estado E3 la salida será 3 (11 binario). Recalcar que en una máquina de Moore el valor que se obtiene en las salidas depende única y exclusivamente del estado en el que nos encontremos.

Podemos representar el comportamiento en la siguiente tabla de transiciones: 

| Estado Actual | (Entradas) A  B | Siguiente Estado |  (Salidas) D1 D2      |
| :-----------: | :--------------: | :--------------: | :------------------: |
| E0            |            0  0  | E0               |   0  0               |
| E0            |            1  0  | E1               |   0  1               |
| E0            |            0  1  | E3               |   1  1               |
|	            |                  |                  |                      |
| E1            |            0  0  | E1               |   0  1               |
| E1            |            1  0  | E0               |   0  0               |
| E1            |            0  1  | E2               |   0  1               |
|               |                  |                  |                      |
| E2            |            0  0  | E2               |   1  0               |
| E2            |            1  0  | E3               |   1  1               |
| E2            |            0  1  | E1               |   0  1               |
|               |                  |                  |                      |
| E3            |            0  0  | E3               |   1  1               |
| E3            |            1  0  | E2               |   1  0               |
| E3            |            0  1  | E0               |   0  0               |

*A=1         ( equivale a pulsar el pulsador A )*   
*B=1         ( Equivale a pulsar el pulsador B )*  
*Led1 = 1    ( Equivale a encender el diodo 1  )*   
*Led2 = 1    ( Equivale a encender el diodo 2  )*   

Esta tabla se leería de izquierda a derecha y de arriba hacia abajo de la siguiente forma:

* Si estamos en el estado E0 y las entradas A B están a 0 0  el siguiente estado al que pasaríamos sería el estado E0 (nos mantenemos en el mismo estado) y el valor de las salidas Led1 Led2 serían 0 0.

* Si estamos en el estado E0 y las entradas A B están a 1 0  el siguiente estado al que pasaríamos sería el estado E1 y el valor de las salidas Led1 Led2 serían 0 1.

* Si estamos en el estado E0 y las entradas A B están a 0 1  el siguiente estado al que pasaríamos sería el estado E3 y el valor de las salidas Led1 Led2 sería 0 0.

* .... (leemos de igual forma hasta llegar a la última línea de la tabla)

* Si estamos en el estado E3 y las entradas A B están a 0 1  el siguiente estado al que pasaríamos sería el estado E0 y el valor de las salidas Led1 Led2 sería 0 0.





