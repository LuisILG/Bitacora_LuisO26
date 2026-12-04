---
titulo: "Sesión 10 — Control PID"
fecha: 2026-10-23
autor: "Luis Ignacio Lozano González"
equipo: "N/A"
estado: borrador   # borrador | completa
---

# Sesión 10 — **Control PID**

## Qué debía lograr hoy

- [ ] Entender qué es un control PID y qué hace cada una de sus partes
- [ ] Ver cómo se aplicará al proyecto final: un carro que se mueva solo
- [ ] Conocer el eje de rotación (centro de giro) de un vehículo

## Qué usé

- Sin material: clase teórica
- [TU PARTE: tus apuntes]

## Qué hice y qué pasó (evidencia)

Fue una clase teórica. Ahora el proyecto final consiste en que el carro RC se mueva completamente solo, y para eso hay que entender el control PID.

### ¿Qué es un control PID?

Es un controlador que corrige un valor hasta llevarlo al valor deseado, parecido a un piloto automático. Siempre trabaja con el **error**, que es la diferencia entre lo que quiero y lo que tengo:

```text
error = valor deseado − valor actual
salida = Kp · error + Ki · ∫ error dt + Kd · d(error)/dt
```

Sus siglas son Proporcional, Integral y Derivativo, y cada parte hace algo distinto:

**Proporcional (P).** Reacciona en proporción al error actual: si el error es grande, la corrección es fuerte. Su problema es que, si se usa sola, tiende a pasarse de la meta y a oscilar alrededor de ella.

**Integral (I).** Va sumando el error a lo largo del tiempo, así que funciona como la memoria del controlador. Sigue empujando hasta eliminar el error que se quedó acumulado.

**Derivativa (D).** Mide qué tan rápido cambia el error. Si cambia muy rápido, frena la corrección para evitar pasarse de la meta.

Al combinar las tres se logra una respuesta rápida y estable. Los valores Kp, Ki y Kd se ajustan probando.

### Aplicación en el proyecto

Para el proyecto se usarán dos controles PID: uno para que el carro llegue a la pelota y otro para que lleve la pelota a la portería. La cámara funcionará como sensor, con lo visto en la sesión 7.

### Eje de rotación

También se vio el eje de rotación del vehículo: el punto alrededor del cual gira el carro, que depende de dónde estén colocadas las ruedas. Es necesario para calcular cómo deben moverse las ruedas para girar hacia un punto.

[TU PARTE: tus apuntes o fotos del pizarrón]

<img src="../../../recursos/imgs/Sesion10_1.jpeg" alt="[Describe la imagen]" width="250">

*[Pie de foto]*

## Qué falló y cómo lo resolví

- ***Síntoma:*** [TU PARTE, o "Sin fallas en esta sesión"]
- ***Cómo lo encontré:*** 
- ***Solución:*** 

## Qué aprendí

Durante esta sesión aprendí los fundamentos del control PID y la función de cada uno de sus componentes: proporcional, integral y derivativo. Comprendí cómo este sistema permite corregir errores y ajustar el comportamiento de un mecanismo hasta alcanzar un objetivo determinado. También conocí su importancia para lograr que nuestro carro RC pueda desplazarse de manera autónoma utilizando la información de una cámara.

## Siguiente paso

Combinar la visión por computadora con el control PID.
