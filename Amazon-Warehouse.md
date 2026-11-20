
# Objetivo
 
Programar un robot logístico para que mueva de forma autónoma las 6 estanterías del almacén Warehouse-1 de un sitio a otro. Las rutas se calculan con la biblioteca de planificación OMPL y el robot las sigue con un pilotaje reactivo que solo usa su posición. Cada vez que se traslada una estantería se actualiza el mapa, porque ya no está en su posición original. El ejercicio se resuelve en tres versiones, cada una más realista que la anterior:
 
1. **(a) Robot puntual y holonómico** con los obstáculos engordados.
2. **(b) Geometría real sin engordar**, distinta en la ida (robot solo) y en la vuelta (robot con la estantería encima).
3. **(c) Robot rectangular con dinámica Ackermann**, que no puede girar sobre sí mismo.
# Solución
 
Las tres versiones siguen la misma idea: una máquina de estados que, para cada estantería, planifica una ruta hasta ella, la sigue, la levanta, planifica otra ruta hasta el destino, la deja y pasa a la siguiente.
 
- El mapa del almacén se convierte en un mapa binario de zonas libres y obstáculos, y se pasa de metros a píxeles con las dimensiones reales del almacén.
- Las rutas se calculan con **RRT\*** de OMPL buscando el camino más corto. Lo que cambia entre versiones es cómo se decide si una posición del robot es válida.
- **Actualización del mapa:** al levantar una estantería se borra del mapa, y al dejarla se pintan solo sus 4 patas en la nueva posición. Así el robot puede seguir pasando por debajo de las estanterías ya colocadas.
## (a) Robot holonómico con obstáculos engordados
 
- El robot se trata como un punto que puede moverse en cualquier dirección y girar sobre sí mismo.
- Para que el punto no se acerque demasiado a las paredes, se **engordan los obstáculos** con el radio del robot más un pequeño margen. Así, si el punto no choca, el robot tampoco.
- El pilotaje es sencillo: el robot gira hacia el siguiente punto de la ruta y avanza cuando está bien orientado. Al llegar al final gira en el sitio hasta la orientación correcta para levantar o dejar la estantería.
<!-- imagen: mapa con obstáculos engordados -->
 
## (b) Geometría real en ida y vuelta
 
- Ya no se engordan los obstáculos: se tiene en cuenta la forma real de lo que se mueve, comprobando que quepa en cada posición y orientación.
- Esa forma cambia según el trayecto, así que se usan **dos geometrías y dos mapas**:
  - **Ida:** se comprueba el tamaño del robot, y las estanterías del suelo son solo sus patas, porque el robot cabe por debajo.
  - **Vuelta:** se comprueba el tamaño de la estantería que lleva encima, y las demás estanterías son rectángulos completos, porque ya no puede pasar por debajo.
- El pilotaje es el mismo que en (a).
<!-- imagen: robot con la estantería encima -->
 
## (c) Robot rectangular Ackermann
 
- El robot es ahora rectangular y se mueve como un coche: no puede girar en el sitio y tiene un radio de giro mínimo.
- Para planificar se usa el espacio **Reeds-Shepp** de OMPL, que solo genera curvas que el robot puede recorrer, hacia delante o marcha atrás. Se planifica con un radio de giro algo mayor que el real para que al robot le quede margen al seguir la ruta.
- Se comprueba que todo el rectángulo del robot (o de la estantería) esté libre en cada posición.
- El pilotaje sigue la ruta corrigiendo la orientación y la desviación lateral, y respeta los tramos marcha atrás y el giro máximo del robot.
- Se añaden tres estados nuevos:
  - **Alineación:** como no puede girar en el sitio, corrige la orientación con pequeñas maniobras adelante y atrás antes de levantar o dejar la estantería.
  - **Salida:** después de dejar la estantería avanza recto para salir de debajo antes de planificar la siguiente ruta.
- Las estanterías se dejan colocadas en fila, una al lado de la otra.
<!-- imagen: estanterías colocadas en fila -->
 
# Problemas
 
Durante la realización de la práctica, me enfrenté a diferentes problemas:
 
- **El robot no cabía bajo las estanterías en la ida:** si las estanterías del suelo se pintaban como rectángulos, el planificador no dejaba al robot meterse debajo de ninguna, ni siquiera de la que tenía que recoger. Lo solucioné con dos mapas: en la ida solo se pintan las 4 patas y en la vuelta, con la estantería encima, los rectángulos completos.

- **El robot Ackermann se chocaba y hacía eses:** las rutas pedían justo el giro máximo y el controlador no tenía margen para corregir. Por lo que decidir planificar con un radio de giro mayor que el real y limitar el giro en el controlador.

- **Levantaba la estantería torcida:** el robot llegaba al final de la ruta pero no con la orientación correcta. Como no puede girar en el sitio, añadí el estado de alineación con maniobras adelante y atrás.

- **No encontraba ruta tras dejar una estantería:** el robot se quedaba entre las patas de la estantería que acababa de dejar y chocaba al salir. Lo solucioné con el estado de salida, que avanza 1.5 metros en linea recta para salir de la estanteria.

# Conclusión
 
Esta práctica ha permitido ver cómo cambia un mismo problema de navegación según lo realista que sea el modelo del robot. Con un robot puntual y holonómico basta con engordar los obstáculos, pero en cuanto se tiene en cuenta la geometría real hay que comprobar la forma completa en cada orientación y distinguir si lleva carga o no. Con la dinámica Ackermann aparece la mayor dificultad: el planificador tiene que generar rutas que el robot pueda recorrer de verdad y el controlador tiene que seguirlas con marcha atrás y sin pasarse del giro máximo. También ha sido importante mantener el mapa actualizado al mover cada estantería, porque si no el planificador falla o el robot choca.
 
# Vídeo de prueba
 
<!-- vídeo (a) -->
 
<!-- vídeo (b) -->
 
<!-- vídeo (c) -->
 
