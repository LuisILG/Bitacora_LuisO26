---
titulo: "Sesión 7 — Visión por computadora"
fecha: 2026-10-02
autor: "Luis Ignacio Lozano González"
equipo: "N/A"
estado: borrador   # borrador | completa
---

# Sesión 7 — **Visión por computadora: cámara y detección de color**

## Qué debía lograr hoy

- [ ] Abrir la cámara de la computadora desde Python con OpenCV
- [ ] Entender los espacios de color (RGB, HSL, HSV) y detectar un color específico
- [ ] Limpiar la imagen y encontrar contornos de los objetos detectados

## Qué usé

- Laptop con cámara web
- Python con las librerías OpenCV y NumPy

## Qué hice y qué pasó (evidencia)

El objetivo a futuro es que el carro se mueva solo usando una cámara como sensor, así que esta clase fue la base de la visión por computadora.

### 1. Abrir la cámara

Con `cv2.VideoCapture(0)` se abre la cámara (si hay varias, se prueba con 0, 1 o 2). Dentro de un ciclo se lee cada cuadro y se muestra en pantalla; con la tecla `q` se sale.

```python
import cv2

cap = cv2.VideoCapture(0)
if not cap.isOpened():
    raise RuntimeError("No se pudo abrir la cámara")

while True:
    ok, frame = cap.read()
    if not ok:
        break
    cv2.imshow("Frame", frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

### 2. Espacios de color y máscara

Se explicaron las paletas RGB, HSL y HSV. Para detectar un color conviene HSV, porque separa el tono (H) de la saturación (S) y el brillo (V), y así la detección cambia menos con la iluminación. Se convierte la imagen y se define un rango de tonos; todo lo que cae dentro del rango se vuelve blanco en una **máscara** y lo demás negro. Nota: OpenCV usa BGR (no RGB) y el tono H va de 0 a 179.

```python
import numpy as np

hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)

# Ejemplo con verde (ajústalo según tu luz)
bajo = np.array([35, 60, 60], dtype=np.uint8)
alto = np.array([85, 255, 255], dtype=np.uint8)

mascara = cv2.inRange(hsv, bajo, alto)
segmentado = cv2.bitwise_and(frame, frame, mask=mascara)
```

### 3. Limpiar la máscara

Las máscaras suelen traer ruido (puntitos sueltos). Con operaciones morfológicas se limpia: dilatar agranda las zonas blancas y erosionar las reduce, y combinándolas se quitan los puntos pequeños.

```python
kernel = cv2.getStructuringElement(cv2.MORPH_RECT, (5, 5))
limpia = cv2.dilate(mascara, kernel, iterations=2)
limpia = cv2.erode(limpia, kernel, iterations=2)
```

### 4. Contornos y centro del objeto

A partir de la máscara limpia se buscan los contornos, se ignoran los muy pequeños y se dibuja el rectángulo y el centro de cada objeto.

```python
contornos, _ = cv2.findContours(limpia, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
for c in contornos:
    if cv2.contourArea(c) < 200:   # filtra ruido
        continue
    x, y, w, h = cv2.boundingRect(c)
    cv2.rectangle(frame, (x, y), (x + w, y + h), (255, 0, 0), 2)
    M = cv2.moments(c)
    if M["m00"] != 0:
        cx = int(M["m10"] / M["m00"])
        cy = int(M["m01"] / M["m00"])
        cv2.circle(frame, (cx, cy), 4, (0, 0, 255), -1)
```


<img src="../../../recursos/imgs/screamer.jpeg" alt="Probando" width="250">

*Yo probando la detección de color con la cámara.*

## Qué falló y cómo lo resolví

- ***Síntoma:*** En ciertos momentos no detectaba bien los colores
- ***Cómo lo encontré:*** Descubrí que la camara estaba algo sucia, y que el codigo no detectaba bien el color por ser de un tono distinto
- ***Solución:*** jugué con los tonos que me dejaba el código hasta llegar con el correcto y limpié la camara, ahi funcionó. 

## Qué aprendí

Durante esta clase conocí los fundamentos de la visión por computadora utilizando Python y OpenCV. Aprendí a utilizar una cámara, trabajar con diferentes espacios de color como RGB y HSV, y detectar objetos mediante filtros de color y contornos. Aunque al principio fue complicado comprender y replicar el código, logré realizar algunas pruebas y entender mejor cómo una computadora puede interpretar imágenes.

## Siguiente paso

Aprender a utilizar la información obtenida por la cámara para identificar objetos y controlar el comportamiento del vehículo.
