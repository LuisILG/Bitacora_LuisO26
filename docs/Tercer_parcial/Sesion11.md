---
titulo: "Sesión 11 — Marcadores Aruco y PID con cámara"
fecha: 2026-11-06
autor: "Luis Ignacio Lozano González"
equipo: "N/A"
estado: borrador   # borrador | completa
---

# Sesión 11 — **Marcadores Aruco y PID con cámara**

## Qué debía lograr hoy

- [ ] Detectar marcadores ArUco con la cámara para ubicar al carro
- [ ] Calcular el error entre la posición del carro y la meta
- [ ] Aplicar la fórmula del PID sobre ese error

## Qué usé

- Laptop con cámara web
- Python con OpenCV y NumPy
- Marcador ArUco impreso (diccionario 4x4)
- [TU PARTE]

## Qué hice y qué pasó (evidencia)

Esta fue la parte más importante del proyecto: pasar la información de la cámara al carro.

### Marcadores ArUco

Los ArUco son códigos cuadrados pequeños, parecidos a un QR pero más simples, diseñados para que la computadora los detecte rápido y con precisión. Cada uno tiene un ID. Al pegar uno sobre el carro, la cámara puede saber dónde está y hacia dónde apunta.

```python
import cv2

diccionario = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50)
detector = cv2.aruco.ArucoDetector(diccionario)
cap = cv2.VideoCapture(0)

while True:
    ok, frame = cap.read()
    if not ok:
        break

    esquinas, ids, _ = detector.detectMarkers(frame)
    if ids is not None:
        cv2.aruco.drawDetectedMarkers(frame, esquinas, ids)

    cv2.imshow("ArUco", frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

### Error en píxeles

La unidad de medida para la posición es el **píxel**. Se calcula el centro del marcador (promedio de sus 4 esquinas) y se compara con la meta, por ejemplo el centro de la imagen:

```python
mx, my = 320, 240                       # meta (centro de la imagen)
cx, cy = esquinas[0].reshape(4, 2).mean(axis=0)
error_x = mx - cx
error_y = my - cy
```

### PID con el error

Con el error de cada eje se calcula la derivada (cuánto cambió respecto al cuadro anterior) y la integral (el error acumulado), usando el tiempo transcurrido `dt`:

```python
dt = actual - anterior
derivada_x = (error_x - error_x_ant) / dt
integral_x += error_x * dt

Vx = Kp * error_x + Ki * integral_x + Kd * derivada_x

error_x_ant = error_x
anterior = actual
```

Lo mismo se hace para Y. En esta sesión la versión fue solo visual: en pantalla se ve el error en X y en Y y los valores de velocidad calculados en la consola.

[TU PARTE: tu captura de pantalla con el error y los valores de la consola]

<img src="../../../recursos/imgs/Sesion11_1.png" alt="[Describe la imagen]" width="400">

*[Pie de foto]*

## Qué falló y cómo lo resolví

- ***Síntoma:*** [TU PARTE]
- ***Cómo lo encontré:*** 
- ***Solución:*** 

## Qué aprendí

En esta sesión comenzamos a integrar los conocimientos de visión por computadora con el control PID. Aprendí a utilizar códigos QR y marcadores ArUco para identificar la posición de nuestro vehículo mediante una cámara. También comenzamos a calcular la distancia entre el vehículo y su objetivo utilizando píxeles, permitiendo que el sistema determine qué correcciones debe realizar para acercarse a su destino.

## Siguiente paso

Calcular el ángulo del carro y mandar las velocidades de las ruedas al ESP32.
