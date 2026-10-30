# Objetivo

Programar un coche autónomo para que aparque solo en una calle donde ya hay otros vehículos aparcados. El coche tiene dinámica **Ackermann** y se controla en **V-W** (V mueve el coche, W gira las ruedas). Dispone de GPS y brújula para la pose y de un **LIDAR 360** que da la distancia a los obstáculos. El aparcamiento se resuelve con el LIDAR, y la posición solo se usa de forma incremental para que funcione con la calle en cualquier orientación.

# Solución

El programa es una máquina de estados escrita solo con funciones. El rumbo de la calle (`yaw_ref`) se guarda al confirmar el hueco y sirve de referencia para todo lo demás, sin usar coordenadas absolutas del mundo.


- **Búsqueda:** el coche avanza recto filtrando los puntos del LIDAR del lado derecho. Si dos puntos consecutivos están a 7 m o más, hay un hueco. Se confirma cuando sigue ahí tras recorrer 3 m, para descartar lecturas falsas.
- **Colocación:** con un controlador PD sobre el error angular (`go_to`), el coche se sitúa al final del hueco. Si el objetivo queda detrás, cambia a marcha atrás con histéresis (entra a 110° y sale a 70°).
- **Orientación:** avanza despacio hasta formar 15° con la calle, con el morro hacia el lado contrario al hueco.
- **Aparcamiento:** va marcha atrás a un punto calculado respecto al rumbo de la calle (6 m atrás y 1.5 m a la derecha), frenando según la distancia libre que mide el LIDAR.
- **Maniobra:** si se bloquea antes de llegar, avanza 1.5 m corrigiendo el rumbo y reintenta, hasta 3 veces.
- **Enderezado:** marcha atrás con el volante girado hasta quedar paralelo a la calle.

# Problemas

Durante la realización de la práctica, me enfrenté a diferentes problemas:

- **Un solo punto no basta con un coche Ackermann:** al mandar el coche a un único punto dentro del hueco llegaba bien en x pero se quedaba corto en y, porque no puede hacer una curva tan cerrada. Lo resolví con los estados de orientación previa y de enderezado final.
- **Puntos en coordenadas del mundo:** el objetivo era un punto fijo que solo valía para una posición de salida concreta. Lo sustituí por un punto calculado con la pose y el rumbo de la calle.
- **Velocidad demasiado baja en marcha atrás:** la velocidad se multiplicaba por varios factores y con `D_SLOW = 4 m` el coche casi se paraba aunque hubiera hueco. Lo solucioné con límites de obstáculo propios para el parking.
- **Coche bloqueado sin haber llegado:** añadí el estado de maniobra, que avanza un poco y reintenta la entrada.

# Limitaciones

No se estima la dirección de la calle con el LIDAR: se asume que el coche arranca paralelo a ella. Tampoco se resuelve el caso de coche solo delante.

# Conclusión

Esta práctica ha permitido ver cómo se combinan percepción (detección del hueco con LIDAR), planificación (una secuencia de estados con puntos y ángulos relativos a la calle) y control (`go_to` con marcha atrás) en un vehículo Ackermann. Lo más útil ha sido comprobar que un solo punto objetivo no es suficiente en un coche que no puede girar sobre sí mismo, y que expresar todo respecto al rumbo de la calle es lo que permite aparcar con cualquier orientación.

# Vídeo de prueba
