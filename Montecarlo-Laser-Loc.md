# Objetivo
 
Programar un robot de servicio para que se localice de forma autónoma dentro de una casa, utilizando únicamente el mapa de la casa, su sensor láser y la odometría. Para ello se implementa el algoritmo **AMCL (Adaptive Monte Carlo Localization)**, un filtro de partículas que se resuelve en estas tareas:
 
1. **Inicialización** de las partículas repartidas por las zonas libres del mapa.
2. **Modelo de movimiento** usando la odometría para estimar los incrementos de posición.
3. **Modelo de observación** comparando el láser real con el láser simulado desde cada partícula.
4. **Estimación** de la posición del robot.
5. **Algoritmo de la ruleta** para remuestrear las partículas.
6. **Reseteo de la población** cuando el robot está perdido.
7. **Navegación reactiva** para que el robot recorra la casa sin chocar.
 
# Solución
 
## 1. Inicialización de las partículas
 
- Cada partícula es una hipótesis de dónde está el robot: `[x, y, yaw, peso]`, en coordenadas reales del mundo.
- Se eligen píxeles aleatorios del mapa y solo se aceptan si el píxel y los de su alrededor (±5 px) son libres, para que ninguna partícula nazca pegada a una pared.
- Cada píxel se convierte a coordenadas reales con `WebGUI.mapToPose` y se le asigna una orientación aleatoria entre -π y π.
- Al empezar se crean **500 partículas** con el mismo peso, ya que el robot no sabe dónde está.
 
## 2. Modelo de movimiento
 
- En cada iteración se lee la odometría con ruido (`HAL.getOdom()`) y se calcula el incremento respecto a la lectura anterior.
- Ese incremento se expresa en el sistema de referencia del robot, para poder aplicarlo a cualquier partícula independientemente de su orientación.
- Cada partícula se mueve con ese incremento girado según su propio `yaw`, añadiendo **ruido gaussiano proporcional** a lo que se ha avanzado y girado. Así las partículas se abren un poco y cubren el error de la odometría.
 
## 3. Modelo de observación
 
- Para cada partícula se simula el láser: se lanzan 18 rayos (uno cada 10°, igual que los del láser real) y cada rayo avanza en pasos de 5 cm sobre el mapa hasta chocar con una pared o llegar al alcance máximo de 7 m.
- Las lecturas del láser real que son `inf`, `nan` o mayores que el alcance máximo se sustituyen por 7 m, para que el láser real y el simulado se comparen en las mismas condiciones.
- Se calcula el error cuadrático medio entre ambos láseres y se convierte en un peso con una gaussiana. Si la partícula cae dentro de un obstáculo, su peso es 0.

 
## 4. Estimación de la posición
 
- Se busca la partícula de mayor peso y se hace la **media ponderada** solo de las partículas que están a menos de 0.5 m de ella. De esta forma, si hay dos grupos de partículas, la estimación no cae en medio de los dos.
- La posición estimada se muestra en el mapa con `WebGUI.showPosition`.
 
## 5. Algoritmo de la ruleta
 
- Se calcula la suma acumulada de los pesos: cada partícula ocupa en la ruleta un trozo proporcional a su peso.
- Para crear cada partícula nueva se saca un número aleatorio y se busca en qué trozo cae. Las partículas buenas salen muchas veces y las malas desaparecen.
- Cada copia se desplaza con un ruido pequeño (2 cm y 0.02 rad) para que no queden todas en el mismo punto.
- Tras la primera ruleta la población pasa de 500 a **100 partículas**.
- Solo se remuestrea cuando el robot ha avanzado 5 cm o girado 0.1 rad. Si se remuestrea con el robot parado, el láser mide siempre lo mismo y todas las partículas acaban siendo copias de una sola hipótesis.
 
## 6. Reseteo de la población
 
Es la parte "adaptativa" del AMCL: el filtro detecta cuándo se ha perdido y reacciona metiendo partículas aleatorias por la casa.
 
- **Empeoramiento repentino:** se llevan dos medias del peso medio, una general (`w_slow`) y una más reciente (`w_fast`). Si `w_fast` cae por debajo de `w_slow`, se mete hasta un **10 %** de partículas aleatorias en la ruleta.
- **Mal localizado:** si la mejor partícula pesa menos de 0.4 durante 5 remuestreos seguidos, se mete un **20 %** de partículas aleatorias.
- **Perdido:** si la mejor partícula pesa menos de 0.4 durante 30 remuestreos seguidos, se reinicia toda la población con 500 partículas nuevas.
 
## 7. Navegación del robot
 
- El robot mira al frente y a los lados con el láser.
- Si el frente está libre, avanza.
- Si el frente está ocupado, gira 90° hacia el lado que esté libre (el más despejado si lo están los dos).
- Si el frente y los dos lados están ocupados, da media vuelta (180°).
- Los giros se controlan con la orientación de la odometría, girando hasta llegar al ángulo objetivo.
 
# Problemas
 
Durante la realización de la práctica, me enfrenté a diferentes problemas:
 
- **Le costaba mucho localizarse al principio y después de cada reinicio:** con 100 partículas repartidas por toda la casa era muy poco probable que alguna cayera cerca del robot y además con la orientación correcta. Como consecuencia, el filtro tardaba mucho en encontrarlo y, a veces, convergía en un sitio equivocado que se parecía al real. Para solucionarlo, al empezar y en cada reinicio se crean **500 partículas** en lugar de 100, de modo que es mucho más probable que alguna caiga cerca de la posición real. Después de la primera ruleta la población se reduce a 100, porque una vez que el robot está localizado no hacen falta tantas para seguirlo y así cada actualización es más rápida.

- **`WebGUI.showParticles` no mostraba las partículas:** al pintar las partículas con esta función no aparecían en el mapa, o solo se veían un instante mientras el robot se movía. Para solucionarlo, creé un nodo de ROS 2 y publiqué las partículas en el tópico `/webgui/particles` como un `PoseArray`, usando la función que venía en la documentación de la práctica. Con la QoS `TRANSIENT_LOCAL` la WebGUI guarda el último mensaje y las partículas se mantienen en pantalla.
 
# Conclusión
 
Esta práctica ha permitido comprender cómo un robot puede saber dónde está cuando no tiene ninguna pista inicial, combinando las tres partes de la localización probabilística: el modelo de movimiento (predecir a partir de la odometría), el modelo de observación (comparar lo que mide el láser con lo que debería medir en cada sitio) y la fusión mediante el remuestreo con la ruleta. Ha sido especialmente útil ver que no basta con que el algoritmo sea correcto: el número de partículas, el ruido y cuándo se remuestrea deciden si el robot se localiza rápido o se queda convencido de una posición equivocada. También ha sido interesante comprobar en la práctica problemas como la ambigüedad entre zonas que se parecen, y cómo la parte adaptativa del AMCL permite recuperarse cuando el robot se pierde.
 
# Vídeo de prueba

[video_Montecarlo_Laser_Loc.webm](https://github.com/user-attachments/assets/ea5630b3-90c0-43a5-90e8-cf6779b50b2c)
