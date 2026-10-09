# Objetivo

Programar una aspiradora robótica de gama alta para que limpie una casa de forma eficiente. El robot dispone de un sistema de autolocalización robusto (visualSLAM o laserSLAM), por lo que se asume una buena estimación de su posición y orientación. Para conseguirlo se resuelven tres tareas:

1. **Registro del mapa** de la casa en una rejilla de celdas.
2. **Planificación del movimiento** con el algoritmo BSA (Backtracking Spiral Algorithm).
3. **Ejecución del camino** con un controlador reactivo que corrige las desviaciones debidas al ruido de los actuadores.

# Solución

## 1. Registro del mapa

- El mapa de la casa se divide en una rejilla de celdas de 35 px.
- Una celda es obstáculo si contiene algún píxel negro; en caso contrario se considera libre.
- Para pasar de píxeles a coordenadas reales se calcula una transformación afín por mínimos cuadrados a partir de 9 puntos de calibración. Con ella se guarda la coordenada real del centro de cada celda libre.
- La celda inicial es la celda libre más cercana a la posición actual del robot.
- Estos son los puntos utilizados para el registro y su estimación pintada en el mapa

```python
# Puntos de calibración: (x_pixel, y_pixel, x_real, y_real)
points = [
    (120, 80, 4.9620, -3.1116),
    (550, 80, 4.9562, 1.2451),
    (960, 80, 4.9646, 5.4296),
    (960, 450, 1.2830, 5.4271),
    (960, 800, -2.2110, 5.4296),
    (550, 940, -3.6307, 1.3670),
    (350, 940, -3.6013, -0.7695),
    (350, 500, 0.7738, -0.7461),
    (140, 340, 2.4097, -2.8127),
]
```
<img width="359" height="275" alt="Screenshot from 2026-10-08 18-03-40" src="https://github.com/user-attachments/assets/89dfb049-3745-42e4-b88f-c6f3f12f7be0" />


## 2. Planificación con BSA

- El robot sigue recto mientras la celda de delante esté libre. Si no puede, elige la primera vecina libre con prioridad norte, este, sur, oeste.
- Las demás vecinas libres se guardan como **puntos de retorno**.
- Cuando llega a un punto crítico, descarta los puntos de retorno que ya no están libres y busca el más cercano con una **búsqueda en anchura (BFS)** que solo pasa por celdas ya visitadas.
- El camino de vuelta se añade a `PATH` y desde el punto de retorno comienza un nuevo recorrido.
- El algoritmo termina cuando no quedan celdas libres o puntos de retorno alcanzables.

## 3. Pilotaje

- El robot recorre `PATH` celda a celda, pintando de verde las celdas ya alcanzadas.
- El controlador es un **PD sobre el error angular** hacia el objetivo, con la velocidad angular saturada.
- Tiene dos modos:
  - **Recta:** si las siguientes celdas del camino siguen la misma dirección, el robot apunta a la última de ellas y ajusta la velocidad según cuántas quedan.
  - **Giro:** si la siguiente celda cambia de dirección, se acerca frenando, se detiene en la celda y gira sin avanzar.


# Problemas

Durante la realización de la práctica, me enfrenté a diferentes problemas:

- **Choques con las paredes:** Al principio, el robot chocaba con frecuencia contra las paredes debido a errores en el registro del mapa, ya que algunos puntos de referencia estaban mal definidos. Para solucionarlo, rehice el registro y corregí los puntos para mejorar la correspondencia entre el mapa y el entorno. Además, desplacé la rejilla para ajustar mejor las celdas al espacio disponible y conseguir que la aspiradora pudiera limpiar la mayor superficie posible de la casa
- **Controlador que se detenía en cada casilla:** en la primera versión el robot iba celda a celda y se paraba al llegar a cada una, lo que daba un movimiento lento y a tirones. Lo resolví haciendo que el controlador mire hacia delante: cuenta cuántas de las siguientes celdas siguen en la misma dirección y apunta siempre a **la última celda de ese tramo recto**, de modo que no se detiene en las intermedias. Solo frena y se para cuando llega a una celda donde hay que girar disminuyendo la velocidad dependiendo de lo cerca que esté

# Conclusión

Esta práctica ha permitido comprender cómo se conectan las tres partes de un robot de limpieza: percepción del entorno (registro del mapa), planificación (BSA con puntos de retorno y BFS) y control (pilotaje reactivo basado en posición). Ha sido especialmente útil ver que un buen plan no sirve si el mapa no es fiel o si el controlador no es fluido, y que ajustar la rejilla y el control tiene tanto impacto como el propio algoritmo de cobertura. Además de comprender como funciona un robot que podemos ver usualmente en el día a día.
# Vídeo de prueba



https://github.com/user-attachments/assets/9a8fc71d-c876-49d6-b226-11a1775853bf


https://github.com/user-attachments/assets/1dd840fc-88da-43bc-9581-52196bfb67bb

video en x4

