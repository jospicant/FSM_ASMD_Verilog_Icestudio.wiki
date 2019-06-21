
# Máquina de estado ( FSM ) tipo Moore.

En el desarrollo de sistemas digitales es muy habitual emplear máquinas de estado para diseñar la parte, digámoslo así, "Inteligente", que se encargará de llevar el control de los acontecimientos que irán sucediendo a lo largo del trabajo de un sistema digital, intentando que todo esté bajo control y nada se nos escape, consiguiendo que nuesrtro sistema digital haga exactamente lo que desamos y cuando lo deseamos.

Cuando se empieza a diseñar un sistema digital, tenemos una primera fase (quizás la más importante) de recoger toda la información disponible para captar con la mayor perfección posible los requerimientos que nuestro sistema digital tiene que cumplir.
Una vez recopiladas las especificaciones/requerimientos que debe cumplir nuestro sistema, se emplean herramientas gráficas para poder plasmar visualmente lo que deseamos, para ello, se emplean "diagramas de flujo" que pueden ser convertidos en  "diagramas de máquinas de estado" con el objetivo de ir acercándo la especificación hacia el desarrollo digital.

### Diagrama de estado.

Una máquina de estados del tipo Moore se forma usando un estructura de grafo como la que mostramos en la siguiente figura:

![Diagrama de estado](./imagenes/01/01.jpg)
![Diagrama de estado](./imagenes/01/01_a.jpg)

En estas imágenes podemos diferenciar las siguientes partes:

1. Un **"círculo"** que representará el **estado** en el que nos encontramos en el diagrama, normalmente, se le dará un nombre al estado ( S1, estado1, subiendo, bajando ...) para identificarlo fácilmente con la operación que el sistema está realizando o el momento en el cual nuestro sistema se encuentra. Cuando lleguemos al momento de transformarlo en circuito electrónico o descripción HDL ( verilog en nuestro caso), le asignaremos una numeración. Dentro del círculo, a parte del nombre, podemos ver la **"salida"** que el sistema nos mostrará (qué señales de salida se activarán). En este tipo de diagrama (Moore), destacaremos que la salida será función, única y exclusivamente del estado en el que nos encontremos (independientemente del valor de las entradas recibidas ), esta es la característica a destacar de una "máquina de Moore".
2. Alrededor del círculo, tendremos un conjunto de flechas que apuntan al propio círculo o salen en otra dirección (hacia otro **círculo/estado**), con estas flechas, se representará las transiciones/cambios de estado que pueda sufrir el sistema en función de la **entrada (señal/señales de entrada)** que estén presentes en ese momento. Sobre la flecha, se representa el valor que tienen las entradas en ese momento y con la flecha indicaremos hacia donde cambia/responde el estado cuando tenemos dichas entradas presentes.

### Ejemplo de Diagrama de estado

A continuación, podemos ver un ejemplo de un diagrama de estado con el fin de aclarar más los conceptos explicados.

![Diagrama de estado](./imagenes/01/02.jpg)

En este ejemplo tendremos se han definido cuatro posibles estados (E0,E1,E2 y E3), partimos de un estado inicial E0 e iremos cambiando de un estado a otro en función del valor obtenido en las entradas (pulsadores).



