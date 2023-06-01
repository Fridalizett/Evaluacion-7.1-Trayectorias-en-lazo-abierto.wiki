#Evaluación 7.2 (Planeación de Trayectorias)

Obtener el mapa de puntos para generar la planeación de trayectorias a partir de tu rostro, marcando set-points con el software Geogebra.
Planear la trayectoria que debe seguir el algoritmo empleando el mapa de puntos obtenido, considerando la descripción mas próxima a los rasgos físicos de tu rostro (Forma de la cara, forma del cabello, ojos, cejas, nariz, boca y orejas), (barba en caso de que aplique).
Implementar el código requerido para generar la planeación de trayectorias empleado la técnica que consideres más eficiente para esta aplicación (Control en lazo abierto, control de posición, control de trayectorias ó PurePursuit (way-points)). Considerando el ajuste de los parámetros cinemáticos del robot móvil como: Velocidad angular (w), velocidad lineal (v), ancho de la muestra (ts), tiempo de simulación (t), ganancias, etc.

![image](https://github.com/Fridalizett/Evaluacion-7.1-Trayectorias-en-lazo-abierto/assets/100945720/1f5d422e-4aa2-4acb-beb1-ee58cfb07db9)


![image](https://github.com/Fridalizett/Evaluacion-7.1-Trayectorias-en-lazo-abierto/assets/100945720/01a9fb3f-b2b2-49be-9183-07641f793e66)


Para generar esta trayectoria decidí usar la técnica de PurePursuit (way-points), ya que es más eficiente y rápida al momento de la implementación, ya que al definir los way-points se asegura que el robot llegará justo a esa posición. 
Es más rapido de implementar ya que si se tienen bien definidas las coordenadas, junto con la trayectoria deseada, se puede seguir un camino en específico de acuerdo a las necesidades de la aplicación. 