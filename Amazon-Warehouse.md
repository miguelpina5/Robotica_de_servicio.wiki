
# Objetivo
 
Programar un robot logístico para que mueva de forma autónoma las 6 estanterías del almacén Warehouse-1 de un sitio a otro. Las rutas se calculan con la biblioteca de planificación OMPL y el robot las sigue con un pilotaje reactivo que solo usa su posición (`HAL.getPose3d()`). Cada vez que se traslada una estantería se actualiza el mapa, porque ya no está en su posición original. El ejercicio se resuelve en tres versiones, cada una más realista que la anterior:
 
1. **(a) Robot puntual y holonómico** con los obstáculos engordados.
2. **(b) Geometría real sin engordar**, distinta en la ida (robot solo) y en la vuelta (robot con la estantería encima).
3. **(c) Robot rectangular con dinámica Ackermann**, que no puede girar sobre sí mismo.
# Solución
 
Las tres versiones comparten la misma estructura: una máquina de estados que se repite para cada estantería.
 
- **PLAN_SHELF:** planifica una ruta desde la posición actual hasta la estantería.
- **GO_SHELF / TURN_SHELF:** sigue la ruta y se orienta para meterse debajo.
- **LIFT:** levanta la estantería y la borra del mapa.
- **PLAN_DEST / GO_DEST / TURN_DEST:** planifica y sigue la ruta hasta el destino.
- **PUTDOWN:** deja la estantería, la vuelve a pintar en el mapa en su nueva posición y pasa a la siguiente.
- **STOP:** al terminar las 6 estanterías.
## Mapa y coordenadas
 
- El mapa es una imagen que se convierte en un mapa binario: 1 es libre y 0 es obstáculo.
```python
free_map = (np.mean(warehouse_map, axis=2) > 0.5).astype(np.uint8)
```
 
- Para pasar de metros a píxeles se usan las dimensiones reales del almacén (20.62 × 13.6 m) y el tamaño de la imagen. El origen del mundo está en el centro del mapa, el eje x real va hacia arriba en la imagen y el eje y hacia la izquierda:
```python
col = int(round(ORIGIN_COL - y * SCALE_Y))
row = int(round(ORIGIN_ROW - x * SCALE_X))
```
 
## Planificación con OMPL
 
- Se usa el planificador **RRT\*** con un objetivo de longitud mínima (`PathLengthOptimizationObjective`), dentro de los límites del mapa.
- La validez de cada estado la decide la función `isStateValid`, que es lo que cambia entre versiones: un punto en (a), una malla de puntos en (b) y un rectángulo completo en (c).
- La ruta resultante se interpola para tener puntos cada poco espacio y que el pilotaje los pueda seguir.
## Actualización del mapa
 
- **Al levantar** una estantería (`clean_shelf`) se borra del mapa su zona, algo más grande que la propia estantería (1.2 × 0.6 m de semilado), para que no quede ningún resto que bloquee la salida.
- **Al dejarla** (`print_shelf`) se pintan solo sus **4 patas** en la nueva posición. Así, en la ida, el robot puede pasar por debajo de las estanterías ya colocadas igual que en el almacén real.
<!-- imagen: mapa antes y después de mover una estantería -->
 
## (a) Robot puntual con obstáculos engordados
 
- El robot se trata como un **punto** y como holonómico: puede girar sobre sí mismo y moverse en cualquier dirección.
- Para que un punto que no choca equivalga a un robot que no choca, se **engordan los obstáculos** con el radio del robot más un margen:
  - `ROBOT_RADIUS = 0.225` m (robot de 0.45 m).
  - `OBS_RADIUS = ROBOT_RADIUS + 0.05` m.
- El engordado (`build_free_map`) recorre todos los píxeles de obstáculo y pinta alrededor una máscara elíptica de ese radio (elíptica porque la escala en x y en y no es exactamente la misma).
- El espacio de estados es `SE2StateSpace` (x, y, yaw) y `isStateValid` solo comprueba si el píxel del centro está libre en el mapa engordado.
- Al dejar la estantería, sus 4 patas también se pintan engordadas con `OBS_RADIUS`, y al recogerla se borra su zona también ampliada con ese radio.
**Pilotaje:**
 
- `follow_step` apunta al siguiente waypoint: gira proporcional al error de rumbo (`w = 1.5·err`) y solo avanza (`v = 0.4` m/s) cuando el error es menor de 0.3 rad. Se pasa al siguiente waypoint al estar a menos de 0.15 m.
- Al final de la ruta, `turn_step` gira en el sitio hasta la orientación objetivo (π) con una tolerancia de 0.03 rad, y entonces levanta o deja la estantería.
- El destino de cada estantería es su posición de recogida desplazada (-2.5 m en x, +1.5 m en y).
<!-- imagen: mapa con obstáculos engordados -->
 
## (b) Geometría real en ida y vuelta
 
- Se dejan de engordar los obstáculos y la forma del robot se tiene en cuenta en la comprobación de colisiones. Como cambia según lleve o no la estantería, se usan **dos geometrías y dos mapas**:
| Trayecto | Geometría que se comprueba | Mapa |
|---|---|---|
| Ida (sin estantería) | Robot cuadrado de 0.45 × 0.45 m | Estanterías como sus 4 patas: el robot pasa por debajo |
| Vuelta (con estantería) | Estantería de 2 × 0.8 m | Estanterías del suelo como rectángulos completos |
 
- La geometría se representa como una **malla de puntos** cada 0.1 m (`adjust_dimension`). En `isStateValid` cada punto se rota con el yaw del estado y se traslada a su posición, y la pose solo es válida si todos los puntos caen en zona libre:
```python
for lx, ly in actual_dimension:
    wx = x + lx * c - ly * s
    wy = y + lx * s + ly * c
    if not point_is_free(wx, wy):
        return False
```
 
- Al levantar una estantería se construye el mapa de la vuelta (`build_obs_shelf_map`): una copia del mapa con las estanterías que siguen en el suelo (las que faltan por mover y las ya colocadas) rellenas como rectángulos. Con la estantería encima el robot ya no puede pasar por debajo de otra.
- Para ver qué se está comprobando, `draw_mesh` dibuja en cada iteración la malla del robot (rojo) o de la estantería (azul) en su pose actual.
<!-- imagen: robot con la malla de la estantería -->
 
## (c) Robot rectangular Ackermann
 
- Ahora el robot es rectangular (0.72 × 0.32 m) y tiene dinámica Ackermann: **no puede girar en el sitio** y tiene un radio de giro mínimo medido de unos 0.81-0.99 m. Esto cambia la planificación, la comprobación de colisiones y el pilotaje.
**Planificación:**
 
- El espacio de estados pasa a ser `ReedsSheppStateSpace`, que solo genera curvas que un vehículo con radio de giro mínimo puede recorrer, hacia delante o marcha atrás.
- Se planifica con un radio de giro (`PLAN_TURN_RADIUS = 1.15` m) mayor que el real (`MIN_TURN_RADIUS = 0.9` m). Así las curvas de la ruta no piden el giro máximo y al controlador le queda margen para corregir.
- Tras RRT\* se aplica `PathSimplifier.simplifyMax`, que quita las curvas sobrantes manteniendo las restricciones Reeds-Shepp y sin chocar.
- Como RRT\* es aleatorio, si no encuentra ruta se reintenta hasta 3 veces de 8 s cada una.
- La orientación objetivo es yaw = 0 tanto en la estantería como en el destino.
**Comprobación de colisiones:**
 
- La huella ya no es una malla de puntos sino el **rectángulo completo**. En `footprint_free` se calculan sus 4 esquinas en píxeles con precisión de subpíxel, se rellena con `cv2.fillConvexPoly` solo en la ventana que ocupa (para que sea rápido) y se comprueba que ningún píxel de dentro sea obstáculo.
- Se usa un semilado de 0.65 × 0.25 m, con margen sobre el tamaño real del robot.
- Antes de lanzar OMPL se comprueba que la huella esté libre en el inicio y en la meta, porque si no es imposible encontrar ruta.
**Pilotaje:**
 
- Las rutas Reeds-Shepp tienen tramos marcha atrás, así que `follow_step` divide la ruta en tramos según el sentido de la marcha (`segment_direction`) y recorre cada uno hasta el siguiente cambio de sentido.
- En cada iteración busca el punto de la ruta más cercano (sin retroceder) y calcula la velocidad angular con tres términos:
  - La **curvatura** de la ruta en ese punto (feedforward).
  - El **error de orientación** respecto al yaw de la ruta.
  - El **error lateral** respecto a la ruta, que cambia de signo en marcha atrás.
```python
w = abs(v) * (k_ff + K_HEADING * e_h - d * K_CROSS * e_ct)
w_max = abs(v) / MIN_TURN_RADIUS
w = max(-w_max, min(w_max, w))
```
 
- La velocidad angular se limita a `v / MIN_TURN_RADIUS` para no pedir giros que el robot no puede hacer, y la velocidad lineal se reduce al acercarse al final de cada tramo.
**Nuevos estados:**
 
- **ALIGN:** al llegar a la estantería o al destino, el robot no siempre queda con yaw 0. Como no puede girar en el sitio, corrige la orientación con pequeñas maniobras adelante y atrás a curvatura máxima, sin alejarse más de 0.25 m del punto, hasta que el error es menor de 0.01 rad (unos 0.6º) o pasan 30 s.
- **WAIT:** espera 1 s parado antes de levantar o dejar la estantería, para que el robot se estabilice.
- **EXIT:** después de dejar una estantería el robot está debajo de ella, entre sus patas. Antes de volver a planificar sale recto hacia delante 1.6 m, comprobando un poco por delante que la huella no choca.
**Destinos:**
 
- Las estanterías se dejan en fila: la primera 7 m por debajo de su posición original y el resto a su derecha, separadas 0.6 m entre sí. La última va a un sitio fijo `(-5.0, -1.5)`.
- Las patas de las estanterías depositadas se pintan con un radio de 0.1 m, para que el rectángulo del robot las detecte siempre.
<!-- imagen: estanterías colocadas en fila -->
 
# Problemas
 
Durante la realización de la práctica, me enfrenté a diferentes problemas:
 
- **El robot no cabía bajo las estanterías en la ida:** si las estanterías del suelo se pintaban como rectángulos, el planificador no dejaba al robot meterse debajo de ninguna, ni siquiera de la que tenía que recoger. Lo solucioné con dos mapas: en la ida solo se pintan las 4 patas y en la vuelta, con la estantería encima, los rectángulos completos.
- **Restos de la estantería recogida:** al levantar la estantería, si solo se borraba su tamaño exacto quedaban píxeles sueltos de las patas que bloqueaban la salida. Lo resolví borrando una zona algo mayor (`SHELF_HALF_CLEAN_X/Y`).
- **La malla de puntos dejaba huecos:** en (b) la geometría se comprueba en puntos cada 0.1 m, así que un obstáculo fino como una pata podía caer entre dos puntos. En (c) lo cambié por el rectángulo completo relleno con `fillConvexPoly`, que comprueba todos los píxeles de dentro.
- **El rectángulo dibujado era más grande de la cuenta al girar:** al redondear cada esquina a un píxel entero, el rectángulo girado aparecía descentrado y más grande. Lo arreglé calculando las esquinas con precisión de subpíxel (`shift=4`, coordenadas en 1/16 de píxel).
- **El robot Ackermann se chocaba y hacía eses:** las rutas pedían justo el giro máximo y el controlador no tenía margen para corregir. Planificar con un radio de giro mayor que el real (1.15 m frente a 0.9 m) y limitar `w` a `v / MIN_TURN_RADIUS` lo resolvió. Además, la resolución de comprobación de OMPL no está en metros sino en fracción del espacio, así que la calculé como `CHECK_STEP / space.getMaximumExtent()` para comprobar cada 2 cm de verdad.
- **Levantaba la estantería torcida:** el robot llegaba al punto final de la ruta pero no con yaw 0, y levantaba la estantería girada. Como no puede girar en el sitio, añadí el estado ALIGN con maniobras adelante y atrás hasta quedar alineado.
- **No encontraba ruta tras dejar una estantería:** el robot se quedaba entre las patas de la estantería que acababa de dejar y su huella chocaba ya en el inicio. Lo solucioné con el estado EXIT, que lo saca recto antes de planificar la siguiente ruta.
# Conclusión
 
Esta práctica ha permitido ver cómo cambia un mismo problema de navegación según lo realista que sea el modelo del robot. Con un robot puntual y holonómico basta con engordar los obstáculos, pero en cuanto se tiene en cuenta la geometría real hay que comprobar la huella completa en cada orientación y distinguir si lleva carga o no. Con la dinámica Ackermann aparece la mayor dificultad: el planificador tiene que generar rutas que el robot pueda recorrer de verdad (Reeds-Shepp) y el controlador tiene que seguirlas con marcha atrás y sin pasarse del giro máximo. También ha sido importante mantener el mapa actualizado al mover cada estantería, porque una estantería que ya no está en su sitio, o una recién colocada que no aparece en el mapa, hace que el planificador falle o que el robot choque.
 
# Vídeo de prueba
 
<!-- vídeo (a) -->
 
<!-- vídeo (b) -->
 
<!-- vídeo (c) -->
 
