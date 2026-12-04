---
titulo: "Sesión 12 — Ángulo de giro y envío de velocidades al carro"
fecha: 2026-11-13
autor: "Luis Ignacio Lozano González"
equipo: "N/A"
estado: borrador   # borrador | completa
---

# Sesión 12 — **Ángulo de giro y envío de velocidades al carro**

## Qué debía lograr hoy

- [ ] Calcular el ángulo que debe girar el carro para quedar apuntando a la meta
- [ ] Convertir ese cálculo en velocidades para las ruedas
- [ ] Mandar las velocidades desde Python al ESP32 por Bluetooth

## Qué usé

- Laptop con cámara, Python, OpenCV, NumPy y PySerial
- ESP32 con el carro RC
- Marcador ArUco sobre el carro
- [TU PARTE]

## Qué hice y qué pasó (evidencia)

[TU PARTE: si llegaste tarde o te perdiste una parte, aquí lo puedes mencionar.]

### Cálculo del ángulo

Con las esquinas del ArUco se obtienen dos puntos: el centro del marcador y el punto medio de su borde superior, que representa el frente del carro. Con la trigonometría básica (`atan2`) se calcula hacia dónde apunta el carro. Luego se calcula hacia dónde debería apuntar para ver la meta, y la diferencia es el **error de ángulo**. Ese ángulo se normaliza entre −π y +π para que el carro siempre gire por el lado más corto.

```python
frente = (pts[0] + pts[1]) / 2
theta = math.atan2(centro[1] - frente[1], frente[0] - centro[0])

theta_deseada = math.atan2(Vy, Vx)
error_theta = math.atan2(math.sin(theta_deseada - theta),
                         math.cos(theta_deseada - theta))
```

### De ángulo a velocidad de ruedas

Para un carro diferencial (dos ruedas con motores independientes), con una velocidad lineal V y una velocidad angular w, las velocidades de cada rueda son:

```text
izquierda = (V − L · w) / R
derecha   = (V + L · w) / R
```

donde L es la mitad de la distancia entre ruedas y R es el radio de las ruedas. Si el carro está muy desalineado respecto a la meta, primero gira (V = 0) y después avanza. La fórmula cambia según la posición de las ruedas, pero para la configuración más común ya está calculada.

### Enviar las velocidades al ESP32

Python manda un mensaje de texto con el formato `izquierda,derecha` y un salto de línea, y el ESP32 lo separa por la coma para obtener ambos valores:

```c++
#include "BluetoothSerial.h"
BluetoothSerial SerialBT;

void setup() {
  Serial.begin(115200);
  SerialBT.begin("Atom");   // cambia por el nombre de tu carro
}

void loop() {
  if (SerialBT.available()) {
    String mensaje = SerialBT.readStringUntil('\n');
    int coma = mensaje.indexOf(',');
    if (coma >= 0) {
      float izq = mensaje.substring(0, coma).toFloat();
      float der = mensaje.substring(coma + 1).toFloat();
      // Aquí se aplican izq y der a los motores
      Serial.printf("L: %.1f R: %.1f\n", izq, der);
    }
  }
}
```

*Código del ESP32 que recibe las velocidades.*

El código completo de Python (parámetros, PID de posición, control de orientación y bucle principal) se organizó en secciones para entender qué hace cada parte.

```python
# Pega aquí el código completo de Python que usaste en clase
```

[TU PARTE: qué probaste, qué resultados obtuviste y fotos o video.]

<img src="../../../recursos/imgs/Sesion12_1.jpeg" alt="[Describe la imagen]" width="250">

*[Pie de foto]*

## Qué falló y cómo lo resolví

- ***Síntoma:*** [TU PARTE]
- ***Cómo lo encontré:*** 
- ***Solución:*** 

## Qué aprendí

Durante esta sesión aprendí cómo calcular el ángulo de rotación de nuestro vehículo para determinar hacia dónde debe orientarse al desplazarse hacia un objetivo. También conocí cómo transformar esos cálculos en velocidades para las ruedas, dependiendo de su posición y configuración. Finalmente, dimos un paso importante al comenzar a comunicar Python con el ESP32 mediante Bluetooth, permitiendo transmitir las instrucciones calculadas por la computadora directamente al vehículo.

## Siguiente paso

Probar el carro autónomo completo y ajustar los valores de Kp, Ki y Kd.
