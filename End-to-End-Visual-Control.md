# Objetivo

Programar un coche de Fórmula 1 con una cámara frontal para que recorra distintos circuitos siguiendo la línea roja del centro de la pista. A diferencia de la solución clásica (procesamiento de imagen con OpenCV y controladores PID), aquí se resuelve con **Deep Learning**, mediante **Behavior Cloning (Imitation Learning)**:

1. **Dataset propio:** un experto (controlador PD) pilota el coche y se graban sus imágenes junto con las velocidades que manda.
2. **Modelo neuronal:** se elige **PilotNet**.
3. **Entrenamiento:** la red aprende a predecir la velocidad lineal (`v`) y la angular (`w`) a partir de la imagen de la cámara.

Después, en cada iteración del bucle, la imagen de la cámara se pasa a la red, se hace una inferencia y sus salidas se envían a los actuadores del coche.

# Solución

## 1. Experto y dataset propio

### Experto

El experto es un **controlador PD** sobre la posición de la línea roja en la imagen:

- La línea se detecta con una máscara de rojo en **HSV** y se calcula su centro con los **momentos** de la imagen.
- Se usan dos franjas horizontales de la imagen:
  - **Franja cercana** (65 %–72 % de la altura): con ella se calcula el error respecto al centro y, a partir de él, la velocidad angular `w` con el PD.
  - **Franja lejana** (48 %–54 %): sirve para **anticipar las curvas**. Si a lo lejos la línea se aparta del centro, el coche frena de forma progresiva entre `V_MAX = 20` (rectas) y `V_MIN = 5` (curvas).
- Si deja de ver la línea en la franja cercana, la busca en una **zona de rescate** grande (mitad inferior de la imagen) y va despacio hacia ella. Si no la ve en ningún sitio, **gira sobre sí mismo** hacia el último lado donde la vio, para no alejarse de la pista.

```python
error = near - width / 2
w = -KP * error - KD * (error - prev_error)
v = V_MAX - (V_MAX - V_MIN) * min(far_error / (width * 0.25), 1.0)
```

### Grabación

- En cada ciclo se guarda la imagen de la cámara junto con la `v` y la `w` del experto (una de cada 2 imágenes, para no guardar fotogramas casi iguales).
- Cada grabación es **una vuelta** al circuito y se guarda en su propia carpeta (`images_<circuito>_<sentido>_<hora>`). Las etiquetas se añaden a un único `label.csv` con el formato `image, v, w`.
- La grabación va primero a una **carpeta temporal** y solo se añade al dataset cuando termina completa. Si el coche pierde la línea más de 4 s o se para la grabación a mitad, se descarta, así que solo entran vueltas buenas.

### Variedad del dataset

Para que la red generalice, se grabaron **4 vueltas en cada circuito** (Montmeló, Montreal y Nürburgring), **sin usar el circuito simple**:

| Grabación | Descripción |
|---|---|
| Normal | Desde la salida, en el sentido habitual |
| Al revés | El coche gira 180° antes de empezar (sentido contrario) |
| Medio | Saliendo desde otro punto del circuito |
| Medio 2 | Saliendo desde otro punto distinto |

El giro de 180° se hace **por tiempo** (`t = π / w`), porque la HAL del ejercicio no da la orientación del coche. En total, el dataset tiene unas **29.200 muestras**.

## 2. Preprocesado y entrenamiento

### Preprocesado

- **Recorte:** se elimina la parte de la imagen por encima del horizonte (se descarta el 45 % superior), para que la red se centre en la pista.
- **Redimensionado** a 66×200 (entrada de PilotNet) y **normalización** de los píxeles a [0, 1].
- **Limpieza de etiquetas:** se descartan las muestras en las que el experto no veía la línea (`v < 0.5`) y los picos de `w` producidos por el término derivativo (`|w| > 6`).

### División y balanceo

- División **80 % entrenamiento / 20 % validación** con `train_test_split`.
- **Balanceo** del conjunto de entrenamiento según `w`, en 21 intervalos:
  - **Undersampling:** los intervalos con muchas muestras (sobre todo rectas, `w ≈ 0`) se recortan a 2 veces la mediana.
  - **Oversampling:** los intervalos con pocas muestras (curvas cerradas) se duplican hasta la mitad de la mediana, como mucho ×4.

### Aumentado de datos

Se aplica a cada lote durante el entrenamiento, directamente en la GPU:
- **Flip horizontal:** la curva cambia de sentido, así que **se cambia el signo de `w`**.
- **Rotación** aleatoria de ±5°.
- **Brillo** aleatorio entre 0,7 y 1,3.

### Modelo

**PilotNet**: 5 capas convolucionales (24, 36 y 48 filtros de 5×5 con stride 2, y dos de 64 filtros de 3×3) y capas totalmente conectadas de 100, 50 y 10 neuronas, con **2 salidas** (`v` y `w`). Se añade **dropout** (0,3) para evitar el sobreajuste.

### Entrenamiento

- **Loss:** MSE ponderado. Como `v` (hasta 20) y `w` (aprox. ±2) tienen escalas muy distintas, cada salida se pesa por 1/varianza para que las dos cuenten lo mismo.
- **Optimizador Adam** (lr = 1e-3), lotes de 256.
- **Reducción del learning rate** a la mitad si la validación no mejora en 3 épocas.
- **Early stopping:** se guarda el mejor modelo según la validación y se para si no mejora en 8 épocas.

<img width="960" height="720" alt="image" src="https://github.com/user-attachments/assets/cc86852d-97fb-4254-873e-63f5777742fb" />

## 3. Inferencia

El programa del ejercicio es un **bucle infinito reactivo**:

1. Carga el modelo con ONNX Runtime usando la GPU (`CUDAExecutionProvider`).
2. En cada iteración obtiene la imagen con `HAL.getImage()`.
3. Aplica **exactamente el mismo preprocesado** que en el entrenamiento (recorte, redimensionado y normalización).
4. Hace la inferencia y envía la `v` y la `w` predichas con `HAL.setV()` y `HAL.setW()`.

## 4. Evaluación en el circuito simple

El circuito simple, que la red no ha visto nunca, se usa solo para evaluar:
- **Mismas imágenes:** se graba una vuelta del experto en el circuito simple y se comparan, imagen a imagen, las `v` y `w` del experto con las que predice la red (MSE, MAE y R²).
- **Conducción real:** la red conduce el coche en el circuito simple y se comprueba que completa la vuelta.

<img width="485" height="94" alt="image" src="https://github.com/user-attachments/assets/03a2ec45-4e0d-45ec-af6a-a1ef1a9901d9" />

<img width="1650" height="900" alt="image" src="https://github.com/user-attachments/assets/04b34160-5d52-4f51-ab7a-e67ce7686d50" />

# Problemas

Durante la realización de la práctica, me enfrenté a diferentes problemas:

- **El experto se perdía en las curvas cerradas:** en curvas muy cerradas, como la chicane de Montmeló, la línea se salía por el lateral de la franja cercana. Al perderla, el coche seguía avanzando mientras giraba poco y acababa chocando. Lo resolví añadiendo una **zona de rescate** grande donde buscar la línea y haciendo que, si no la ve en ningún sitio, **gire sobre sí mismo sin avanzar** hacia el último lado donde la vio.
- **La red giraba a la derecha nada más arrancar:** al comprobar las predicciones con imágenes del dataset, vi que la red devolvía **siempre los mismos valores** (`v ≈ 13,7`, `w ≈ -4,4`) para cualquier imagen. La causa estaba en las etiquetas: el término derivativo del experto (`KD = 0.1`) generaba **picos de `w` de hasta ±35** cuando la línea "saltaba" entre fotogramas (al arrancar o al recuperarla). Esos picos estropeaban el balanceo, porque los intervalos se calculaban con el valor máximo y los picos acababan multiplicados por el oversampling. Lo solucioné **descartando las muestras con `|w| > 6`** (aprox. el 1 %) y calculando los intervalos del balanceo entre -6 y 6.
- **Muestras grabadas con el coche cayendo:** al colocar el coche a mano para salir desde otros puntos, quedaba en el aire y caía al empezar. Durante esos instantes el experto no veía la línea y se grababan muestras de "girar buscando la línea", que no aportan información. Se eliminan en el entrenamiento descartando las muestras con `v < 0,5`.
- **Exportación a ONNX en dos archivos:** la versión nueva de PyTorch guardaba los pesos en un archivo aparte (`model.onnx.data`) y la plataforma solo permite subir uno. Lo resolví exportando con `external_data=False`.

# Conclusión

Esta práctica me ha permitido ver la diferencia entre programar el comportamiento a mano y **aprenderlo a partir de un experto**. El resultado depende sobre todo de la **calidad del dataset**: un experto suave y estable, variedad de situaciones (varios circuitos, los dos sentidos y distintos puntos de salida) y etiquetas limpias, sin picos ni muestras sin sentido. Un error en los datos, como los picos de `w`, puede hacer que la red no aprenda nada aunque el entrenamiento parezca ir bien. También he comprobado que unas buenas métricas no garantizan que el coche complete el circuito, por lo que siempre hay que probarlo conduciendo en el simulador.

# Vídeos de prueba

## Circuito simple

https://github.com/user-attachments/assets/1a239d97-a721-40f8-a807-c3a70aa089cd

https://github.com/user-attachments/assets/2dc45433-5926-4102-a0e1-cb0bd62d434d

## Circuito Montreal

https://github.com/user-attachments/assets/2c38cefa-e219-4140-939f-b7b42ecedc13

https://github.com/user-attachments/assets/1171deac-3e99-400e-9252-3c2c4c44e9f3

https://github.com/user-attachments/assets/d0a96e0b-2661-4c1f-afe9-0ed586f80440

https://github.com/user-attachments/assets/90d8f88f-a0a8-4373-bb79-c3159bdb4684

## Circuito Montmeló

https://github.com/user-attachments/assets/efb133e0-71b8-482c-a86d-cf6c3b44ef44

https://github.com/user-attachments/assets/52ecb043-55c3-478e-8fb9-052ca78f3109

https://github.com/user-attachments/assets/f4bba9ad-2ed4-4588-9383-4a874fdeb2f9

https://github.com/user-attachments/assets/6dc90e15-8317-416c-a0b7-c274f1140623

## Circuito Nürburgring

https://github.com/user-attachments/assets/6d7acbd6-175d-4fec-bd94-801f8082f396

https://github.com/user-attachments/assets/64f2219f-753b-45eb-8362-86a775a30aec

https://github.com/user-attachments/assets/3f149578-fe46-43ed-9b3d-cc54e2052994

https://github.com/user-attachments/assets/398f5089-c512-449e-af46-81a3106aa9ec





