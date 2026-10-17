# Objetivo

Programar un dron para que busque personas en el mar tras un accidente aéreo del que solo se conocen las coordenadas donde se perdió el contacto. El dron barre la zona, detecta caras con el clasificador Haar de OpenCV, evita contar varias veces a la misma persona y guarda su posición para dársela al equipo de rescate. Además, simula el desgaste de una batería: al bajar de un umbral interrumpe la búsqueda, vuelve a la lancha, recarga y retoma la búsqueda por donde iba. Para conseguirlo se resuelven cuatro tareas:

1. **Conversión de coordenadas GPS** a metros respecto a la lancha.
2. **Búsqueda sistemática** en zigzag sobre la zona de los supervivientes.
3. **Detección de caras** en cualquier orientación, sin repetidos.
4. **Batería simulada** con regreso a la lancha para recargar.

# Solución

## 1. Conversión de coordenadas

- Primero se pasan las coordenadas de grados, minutos y segundos a grados decimales con un conversor online

| Punto | Grados, minutos, segundos | Grados decimales |
|---|---|---|
| Lancha | 40º16'48.2" N, 3º49'03.5" W | 40.280056, -3.817639 |
| Supervivientes | 40º16'47.23" N, 3º49'01.78" W | 40.279786, -3.817161 |

<img width="655" height="243" alt="image" src="https://github.com/user-attachments/assets/4f90699e-554a-4d35-bf28-8522aa59e5f2" />

<img width="661" height="278" alt="Screenshot from 2026-10-15 17-49-36" src="https://github.com/user-attachments/assets/ad2d00e4-194e-4f9d-a03f-889a9285dccc" />

- Después se pasa la diferencia entre ambos puntos de grados a metros con la aproximación de tierra plana:
  - 1° de latitud ≈ 111 100 m.
  - 1° de longitud ≈ 111 320 m · cos(latitud).

```python
y_obj = (lat_obj - lat_barco) * 111100
x_obj = (lon_obj - lon_barco) * 111320 * math.cos(math.radians(lat_barco))
```

- El resultado es que los supervivientes están a unos 40 m en x y -30 m en y, es decir, a unos 50 m de la lancha. Como las coordenadas son orientativas, el dron no se limita a ir a ese punto: barre la zona alrededor.

## 2. Búsqueda en zigzag

- El dron vuela hasta las coordenadas de los supervivientes y desde ahí hace un barrido sistemático en zigzag a 3 m de altura.
- La primera pasada es de media longitud (desde el centro hasta un extremo). Después, en cada fila avanza de lado una separación fija y hace una pasada completa en sentido contrario a la anterior.
- Los parámetros de la zona de búsqueda son:
  - `LARGO = 30` m por pasada.
  - `SEP = 2.5` m entre pasadas.
  - `FILAS = 10` pasadas laterales.


- El dron recorre los waypoints con `HAL.set_cmd_pos` y pasa al siguiente al llegar a menos de `TOL_RUTA = 0.1` m. Con una tolerancia

## 3. Detección de caras

- Se usa el clasificador Haar frontal de OpenCV sobre la imagen de la **cámara ventral**, que es la que mira hacia abajo, convertida a gris.
- Desde arriba, las personas pueden aparecer en cualquier orientación, y el Haar frontal solo tolera unos ±15º de inclinación. Para detectar en cualquier orientación se **rota la imagen de 0º a 360º en pasos de 15º** y se prueba el detector en cada ángulo, hasta que alguno encuentra una cara.


- Para ver el resultado, el recuadro verde se dibuja en una capa en color, se devuelve a su orientación original y se pega sobre la imagen de la cámara. Así queda bien colocado aunque la cara se detectara con la imagen girada.
- Para evitar repetir supervivientes regitrados, una persona solo se registra si se detecta en **3 fotogramas seguidos**, para descartar falsos positivos sueltos del oleaje. Además, no se guarda si ya hay otra registrada a menos de 4 m.
- Al registrar a alguien se guarda la posición del dron en ese momento. Como la cámara mira hacia abajo, es una buena estimación de dónde está la persona.


## 4. Batería y regreso a la lancha

- La API no ofrece batería, así que se simula: baja con el tiempo de vuelo (0,4 % por segundo) y sube al recargar (2 % por segundo).
- Es una máquina de estados con cuatro estados:
  - **BUSQUEDA:** recorre el zigzag y detecta caras. Si la batería baja del 30 %, pasa a VUELTA.
  - **VUELTA:** vuelve al punto de despegue, siguiendo con la detección por el camino, y aterriza al llegar.
  - **ATERRIZAJE:** reinicia el reloj para no contar este tiempo en la carga.
  - **RECARGA:** espera en la lancha hasta el 100 %, despega y vuelve a BUSQUEDA.
- Al retomar la búsqueda se repite el último tramo, así no se salta la parte que quedó a medias.

# Problemas

Durante la realización de la práctica, me enfrenté a diferentes problemas:

- **No detectaba las caras:** al principio el detector apenas encontraba nada, aunque la persona se veía claramente en la cámara. El motivo es que el Haar frontal solo funciona con caras casi verticales, y desde arriba la cara puede estar girada a cualquier ángulo. Lo solucioné rotando la imagen en todos los ángulos (de 0º a 360º cada 15º), de modo que alguna de las rotaciones deje la cara derecha y el clasificador la reconozca.
- **Falsos positivos en el mar:** con parámetros permisivos, la textura de las olas se confundía con una cara. Subí `minNeighbors` a 5 y exigí detectar la cara en 3 fotogramas seguidos antes de registrarla.
- **Caras cortadas por el borde de la imagen:** con la primera versión de bisqueda(una espiral) muchas veces la cara aparecía cortada por el borde de la imagen y no se detectaba. Cambié la espiral por un zigzag con pasadas separadas solo 2,5 m: si una cara queda cortada en una pasada, en la siguiente aparece entera.
- **Recuadro en el sitio equivocado:** el detector trabaja sobre la imagen rotada, pero yo dibujaba el recuadro con esas mismas coordenadas sobre la imagen original, y solo coincidía cuando el ángulo era 0º. Lo resolví dibujando el recuadro en una capa aparte, rotándola de vuelta y pegándola sobre la imagen original.

# Conclusión

Esta práctica ha permitido ver cómo se conectan las partes de una misión de búsqueda con un dron: conversión de coordenadas (de GPS a metros), planificación del barrido, percepción (detección de caras) y gestión de recursos (batería). Ha sido especialmente útil comprobar que la detección no depende solo del clasificador, sino de cómo se le presenta la imagen, y que la forma del barrido influye tanto como el detector: un buen clasificador no sirve si la trayectoria deja caras cortadas en el borde de la imagen.

# Vídeo de prueba


https://github.com/user-attachments/assets/1bc89450-81a4-494c-be98-93113080291e

video en x4

