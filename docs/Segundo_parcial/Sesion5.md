---
titulo: "Sesión 5 — Mecanismos"
fecha: 2026-09-18
autor: "Luis Ignacio Lozano González"
equipo: "N/A" 
estado: borrador   # borrador | completa
---

# Sesión 5 — **Engranajes y transmisión de movimiento**

## Qué debía lograr hoy

- [ ] Entender cómo un par de engranajes cambia velocidad y fuerza 
- [ ] Calcular la relación de transmisión con una fórmula
- [ ] Identificar distintos mecanismos de engranes y para qué sirve cada uno

## Qué usé

- Engranajes de distintos tamaños
- Diferentes Mecanismos de distintos tipos
- Mi celular para anotar

## Qué hice y qué pasó (evidencia)

Ya habíamos visto electrónica y programación para el proyecto, así que esta sesión fue la parte mecánica. Primero se explicó cómo se transmite el movimiento entre dos engranajes: si el engrane que impulsa es chico y el que recibe es grande, la salida gira más lento pero con más fuerza; si es al revés, gira más rápido pero con menos fuerza.

La relación de transmisión (i) se calcula con el número de dientes:

```text
i = N_salida / N_entrada = ω_entrada / ω_salida = τ_salida / τ_entrada
```

Donde N son los dientes, ω la velocidad angular y τ el par. Una i mayor a 1 significa que reduce velocidad y multiplica el par.


### Mecanismos que revisamos

| Mecanismo | Qué hace | Relación típica | ¿Reversible o autobloqueante? | ¿Dónde lo he visto? | ¿Dónde lo usaría yo? |
|---|---|---|---|---|---|
| Diferencial | Cambia el eje 90° y reparte el giro entre dos salidas, así las ruedas pueden ir a distinta velocidad en una curva | Aprox. 3:1 a 4:1 | Reversible | [TU PARTE] | [TU PARTE] |
| Reductor cicloidal | Reduce mucho la velocidad y aumenta mucho el par en una sola etapa, con gran precisión | Aprox. 30:1 hasta 100:1 o más | Muy resistente al retroceso | [TU PARTE] | [TU PARTE] |
| Junta cardán | Transmite giro entre dos ejes que forman un ángulo | 1:1 | Reversible | [TU PARTE] | [TU PARTE] |
| Obturador de láminas | Convierte un accionamiento en apertura y cierre intermitente | Depende del diseño | Depende del mecanismo | [TU PARTE] | [TU PARTE] |
| Engrane intermitente / espiral de Arquímedes | Convierte giro continuo en movimiento por pasos, o giro en desplazamiento proporcional al ángulo | Depende de los dientes activos | Depende de la geometría | [TU PARTE] | [TU PARTE] |
| Engrane interno helicoidal / sinfín multi-hilo con corona | Reduce velocidad, aumenta el par y cambia el eje 90° | Alta (hilos del sinfín contra dientes de la corona) | Normalmente autobloqueante si entra por el sinfín | [TU PARTE] | [TU PARTE] |


<img src="../../../recursos/imgs/Sesion5_1.jpeg" alt="[Describe la imagen]" width="250">

*[Pie de foto]*

## Qué falló y cómo lo resolví

- ***Síntoma:*** 
- ***Cómo lo encontré:*** 
- ***Solución:*** 

## Qué aprendí

Durante esta sesión aprendí cómo funcionan los engranajes y cómo permiten modificar la velocidad y la fuerza de un mecanismo. También conocí diferentes tipos de transmisiones y sus aplicaciones en la vida cotidiana y en proyectos de ingeniería. Comprendí que elegir correctamente un engranaje es fundamental para conseguir el movimiento deseado en un mecanismo.

## Siguiente paso

Comenzar a aplicar los conocimientos mecánicos en el diseño y construcción de nuestro proyecto.
