Frida Lizett Zavala Pérez

A01275226


# Evaluación 7.1 (Trayectorias en lazo abierto)

### Implementar el código requerido para generar las siguientes trayectorias a partir del tiempo y de las velocidades angulares y lineales en un plano 2D, según corresponda. La altura de cada letra debe ser de 3m., el ancho puede ser ajustable a criterio propio y la separación entre cada letra debe ser de 0.5m.

**L I Z E**

### Responder las siguientes preguntas en base al procedimiento empleado para obtener las trayectorias propuestas:

**1. ¿Cuál fue el o los parámetros que se modifican para obtener una trayectoria recta? ¿Porqué?**

Para generar una trayectoria recta el parámetro que se modifica es la velocidad lineal de referencia, ya que es la genera el movimiento de avance del robot, para generar las líneas rectas se mantiene la velocidad lineal en 1 y la velocidad angular en 0. 


**2. ¿Cuál fue el o los parámetros que se modifican para obtener una trayectoria curva? ¿Porqué?**

Para generar curvas se tienen que modificar ambas velocidades de referencia, tanto la lineal como la angular, ya que la velocidad angular hace los giros del robot, que en conjunto con la velocidad lineal que provoca el avance, se forman las curvas. Se considera el ángulo que se requiera, así como el tiempo del trazo. 


**3. ¿Cuál fue el o los parámetros que se modifican para obtener un giro? ¿Porqué?**

Para tener hacer un giro con el robot, se modifica la velocidad angular, de acuerdo a la dirección que se quiera, mientras que la velocidad lineal se mantiene en 0, esto para que el giro se realice en el mismo lugar y unicamente se cambie la dirección del robot manteniendo la posición de su centro. 

**4. ¿Qué papel desempeña el vector del tiempo en la generación de la trayectoria?**

El vector de tiempo juega un papel muy importante, ya que este es el encargado de definir el tiempo de simulación de la trayectoria. Para cada tramo de ésta, es necesario definir una velocidad lineal y una angular, las cuales se ejecutarán por determinado tiempo, lo cual determina cual sería la posición del robot al terminar dicho tramo, considerando lo anterior, al unir todos los tramos con sus respectivos tiempos, el tiempo total debe coincidir con el tiempo de simulación (considerando una muestra para la ecuación de Euler).

**5. ¿Cuáles fueron los parámetros que se ajustaron para obtener las dimensiones de las trayectorias deseadas?**

Para empezar, identificamos que estamos trabajando en m/s. Ahora a partir del tiempo de muestreo se definirá la escala en la que se trabajará, por ejemplo, en este caso se trabajó con un tiempo de muestreo de 0.1 (s), por lo que 10 muestras son equivalentes a 1 metro.  
Sabiendo esto, se ajusta el tiempo de muestreo deseado en cada tramo de la trayectoria. 


### Para generar la trayectoria y escribir **L I Z E** se realizaron los siguientes pasos:
