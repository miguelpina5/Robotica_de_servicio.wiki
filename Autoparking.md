# Objetivo

Programar un coche autónomo con dinámica Ackermann para que encuentre un hueco libre en una calle con coches aparcados y aparque dentro de él. El coche percibe el entorno con un LIDAR 3D y usa la odometría solo de forma incremental. Para conseguirlo se resuelven tres tareas:

1. **Percepción** del entorno con el LIDAR: filtrado de puntos y paso a los ejes de la calle.
2. **Búsqueda del hueco** en la franja donde están los coches aparcados.
3. **Maniobra** de aparcamiento con una máquina de estados.

# Solución

## 1. Percepción y orientación

- Solo se conservan los puntos del LIDAR a la altura de los coches (entre 0,3 y 1,5 m sobre el suelo), descartando el suelo y los puntos del propio coche.
- Los puntos se pasan a 2D (`adelante`, `derecha`) con el origen en el centro del coche y, cuando hace falta.
- La dirección de la calle es el eje del mundo más cercano a la orientación inicial del coche. Con ella se calculan la posición a lo largo de la calle, la posición lateral y el ángulo relativo.

## 2. Acercamiento a la fila y detección del hueco

- Al arrancar se mide la distancia al punto más cercano de la fila y se fija una posición lateral objetivo para circular a 1,5 m de los coches. Un controlador proporcional corrige el rumbo.
- El hueco se busca en una franja lateral de 1,0 a 3,5 m a la derecha. Está libre si no hay puntos en esa franja en un tramo de 5,5 m.
- Si se ve el coche de detrás, el inicio del hueco es su punto más cercano. Si no, es el inicio del tramo libre.

## 3. Maniobra

| Estado | Qué hace |
|---|---|
| `ALINEAR_EMPEZAR_BUSQUEDA` | Se coloca paralelo a la fila. |
| `BUSQUEDA` | Avanza buscando un hueco libre. |
| `ALINEAR_HUECO_ENCONTRADO` | Rebasa el hueco para tener espacio de maniobra. |
| `APARCAR` | Retrocede con el volante a tope hasta 32° respecto a la calle. |
| `ENDEREZAR_ATRAS` | Retrocede con el volante al lado contrario hasta quedar recto. |
| `ENDEREZAR_ALANTE` | Si no hay espacio atrás, avanza para terminar de enderezar. |
| `APARCADO` | Se detiene. |

# Problemas

Durante la realización de la práctica me enfrenté a diferentes problemas:

- **Acercamiento a la fila:** al principio el coche no calculaba bien la distancia a la fila y se chocaba con los coches aparcados. Lo arreglé midiendo la distancia al punto más cercano de la fila y fijando a partir de ella la posición lateral objetivo.
- **Ajuste de la maniobra:** al principio el coche se chocaba o se pasaba de largo al entrar en el hueco. Lo resolví ajustando poco a poco el ángulo de entrada hasta llegar al adecuado (32°).

# Conclusión

Esta práctica ha permitido comprender cómo se conectan percepción, decisión y control en un coche autónomo: filtrar bien el LIDAR, detectar el hueco de forma robusta. Ha sido especialmente útil ver que el aparcamiento depende tanto de las decisiones de percepción como de los límites de seguridad en cada fase. Además, ayuda a entender cómo funcionan los sistemas de aparcamiento automático que existen en los coches actuales, que cada vez lo estamos viendo más diariamente.

# Vídeo de prueba

Aparcamiento entre dos coches

[Screencast from 2026-10-30 19-18-44.webm](https://github.com/user-attachments/assets/4909ccec-9d64-41b3-9f5b-bb6ef5cf4825)

Aparcamiento sin coche adelante

[Screencast from 2026-10-30 19-22-44.webm](https://github.com/user-attachments/assets/3e0f5ef9-4b71-4c66-869e-b221473b1fef)

Aparcamiento sin coche atras

[Screencast from 2026-10-30 19-39-33.webm](https://github.com/user-attachments/assets/b4491f18-7bae-4965-8f23-05e6b80c687b)
