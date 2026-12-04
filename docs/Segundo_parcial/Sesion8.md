---
titulo: "Sesión 8 — Construcción del carro RC"
fecha: AAAA-MM-DD
autor: "Luis Ignacio Lozano González"
equipo: "N/A"
estado: borrador   # borrador | completa
---

# Sesión 8 — **Construcción del carro RC**

## Qué debía lograr hoy

- [ ] Organizar el trabajo del equipo para construir el carro
- [ ] Armar el circuito y el código de control por Bluetooth
- [ ] Construir la base y el chasis del carro

## Qué usé

- ESP32, puente H TB6612FNG y dos motores DC con caja reductora (ver `Proyecto.md` para la lista completa)
- Base de MDF cortada con láser
- Piezas impresas en 3D (soportes de ruedas)
- [TU PARTE: cautín, cinta, etc.]

## Qué hice y qué pasó (evidencia)

Esta sesión fue de trabajo libre para avanzar en el proyecto. El equipo se organizó para construir el chasis y la base.

### Circuito

El circuito conecta el ESP32 con el puente H TB6612FNG, y este con los dos motores. El ESP32 manda las señales de dirección (IN1, IN2) y de velocidad por PWM, y el puente H es el que entrega la potencia a los motores. Los pines que usé están en `Proyecto.md`.

[TU PARTE: cómo fue armar tu circuito y soldar el puente H.]

<img src="../../../recursos/imgs/Sesion8_1.jpeg" alt="[Describe la imagen]" width="250">

*[Pie de foto]*

### Código

El carro se controla desde el celular por Bluetooth con comandos de una letra. Tres ideas importantes del código:

- **Giros y curvas:** para girar sobre su eje, un motor va hacia adelante y el otro hacia atrás. Para una curva, ambos van hacia el mismo lado pero una rueda a menor velocidad que la otra.
- **Velocidad:** se ajusta con PWM (valores de 0 a 255).
- **Seguridad (requisito de la rúbrica):** si se pierde la conexión Bluetooth, el carro debe detenerse solo.

```c++
// Pega aquí tu código del carro (el de tu Proyecto.md)
```

*[Pie del código]*

[TU PARTE: qué fue lo más difícil del código y cómo lo resolviste. Si usaste IA como apoyo, menciónalo aquí con honestidad.]

### Chasis

La parte de la estructura incluyó la base de MDF, los soportes de las ruedas y una pieza al frente para empujar la pelota.

[TU PARTE: qué hizo tu equipo, qué problemas hubo y cómo quedó el carro terminado.]

<img src="../../../recursos/imgs/Sesion8_2.jpeg" alt="[Carro terminado]" width="250">

*[Pie de foto]*

## Qué falló y cómo lo resolví

- ***Síntoma:*** [TU PARTE]
- ***Cómo lo encontré:*** 
- ***Solución:*** 

## Qué aprendí

En esta sesión avancé considerablemente en la construcción de nuestro vehículo. Me encargué principalmente del circuito electrónico, la conexión de los motores mediante un puente H y la programación del ESP32 para controlar el carro por Bluetooth. También aprendí a soldar componentes y a solucionar problemas durante el montaje. A pesar de algunas dificultades con el chasis, conseguimos terminar nuestro vehículo Atom.

## Siguiente paso

Probar el carro y prepararnos para la competencia.
