---
titulo: "Visión: ver y girar"
fecha: 2026-11-13
autor: "Andrea Paola Carmona Casiano, Johan Mauricio Cerqueda Rojas, Francisco Javier Pérez Hernández"
estado: completa   # borrador | completa
---

# Visión: ver y girar

## Objetivos
**Parte A · Ver el marcador**

- **Detección del carro con cámara fija:** ✔️ <br>
  - Se comprobó la lectura del ID y el dibujo de la flecha de orientación sobre el vehículo.
- **Detección del objetivo:** ✔️ <br>
  - Se verificó la identificación correcta del marcador del objetivo (`ID 0`).

**Parte B · Girar hacia el objetivo**

- **Prueba de enlace y failsafe:** ✔️ <br>
  - Se validó la recepción de comandos (`M,120,120` y `M,0,0`) y el paro automático por pérdida de señal.
- **Sintonización del giro (`pid_avance = 0`):** ✔️ <br>
  - Se realizó un barrido de ganancias y se ajustaron `Kp` y `Kd` hasta lograr que el carro apunte al objetivo sin oscilar.

**Tarea · Avance, perturbación y latencia (Nivel N1)**

- **Control combinado (avance + giro) con perturbación:** ✔️ <br>
  - Se activó el avance y se perturbó la posición del objetivo en plena trayectoria para validar la corrección.
- **Medición de desempeño del sistema:** ✔️ <br>
  - Se registraron los FPS, la latencia visual y el retardo de comando.
- **Registro de ganancias finales:** ✔️ <br>
  - Se documentaron los parámetros finales correspondientes al nivel N1 del Proyecto Final.


## Materiales
- (1×) Carro robot con ESP32, driver de motores y marcador ArUco superior <br>
- (1×) Marcador ArUco para el objetivo (`ID 0`) <br>
- (1×) Cámara fija cenital conectada a la computadora <br>
- Computadora con entorno de visión artificial en Python (OpenCV / ArUco) y comunicación Bluetooth <br>
- Cronómetro y cámara en modo lento para medición de retardos <br>


## Desarrollo

### Parte A · Ver el marcador

Se ejecutó el script de visión artificial utilizando la cámara fija para validar el reconocimiento espacial antes de enviar comandos de movimiento al robot.

**Evidencia de detección** <br>
![Detección de marcadores ArUco del carro y objetivo ID 0](./img_practica_8/deteccion_aruco.png){ width=60% } <br>
*Detección simultánea del marcador del carro (con vector de orientación) y del marcador objetivo (ID 0)* <br>

**Observaciones:**

- **Identificación del robot:** El sistema detecta de forma continua el marcador montado sobre el chasis y traza correctamente la flecha que indica el frente del carro.
- **Identificación del objetivo:** El marcador `ID 0` es reconocido sin pérdida de seguimiento dentro del área de trabajo de la cámara.

---

### Parte B · Girar hacia el objetivo

#### 1. Prueba de enlace y failsafe
Antes de activar el controlador, se verificó la comunicación inalámbrica entre la computadora y el ESP32 enviando tramas manuales de velocidad (`M,120,120` para avanzar y `M,0,0` para detener). Asimismo, se comprobó que el mecanismo de *failsafe* detiene los motores automáticamente si se interrumpe el envío de comandos.

[*Video: Prueba de comandos manuales y activación de failsafe*](./img_practica_8/prueba_enlace_failsafe.mp4) <br>

#### 2. Barrido de ganancias (`Kp` y `Kd`)
Con el controlador de avance desactivado (`pid_avance = 0`), se realizó un barrido sistemático de ganancias para evaluar el comportamiento del giro en su sitio frente a un objetivo a 60°.

| Kp | Kd | Cruces por cero | Sobreimpulso (%) | Tiempo de asentamiento (s) | Error final (°) | Corridas buenas | ¿Apunta sin oscilar? |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **20** | **0** | 0 | 14 % | 1.60 | 2.9 | 8/10 | Sí |
| **20** | **4** | **0** | **6 %** | **1.10** | **1.3** | **9/10** | **Sí** |
| **30** | **0** | 2 | 17 % | No asienta | 4.9 | 1/10 | No |
| **30** | **4** | 0 | 7 % | 0.98 | 1.8 | 6/10 | No |
| **40** | **0** | 4 | 19 % | No asienta | 6.2 | 0/10 | No |
| **40** | **4** | 0 | 10 % | 4.70 | 2.2 | 4/10 | No |
| **60** | **0** | 6 | 22 % | No asienta | 6.9 | 0/10 | No |
| **60** | **4** | 3 | 17 % | No asienta | 5.1 | 0/10 | No |
| **80** | **0** | 4 | 24 % | 5.90 | 8.2 | 0/10 | No |
| **80** | **4** | 6 | 18 % | No asienta | 6.3 | 0/10 | No |
| **120** | **0** | 7 | 29 % | No asienta | 10.0 | 0/10 | No |
| **120** | **4** | 7 | 25 % | No asienta | 7.8 | 0/10 | No |
| **200** | **0** | 8 | 45 % | 5.93 | 12.7 | 0/10 | No |
| **200** | **4** | 9 | 40 % | No asienta | 10.7 | 0/10 | No |
| **300** | **0** | 7 | 64 % | 5.97 | 17.1 | 0/10 | No |
| **300** | **4** | 8 | 60 % | No asienta | 14.5 | 0/10 | No |

*Resultados del barrido de parámetros PD para un giro de 60° en su propio eje* <br>

#### 3. Sintonía del giro (Selección de intentos)
A partir de las pruebas anteriores, se resumen los tres intentos principales que guiaron la sintonización:

| Intento | Kp giro | Kd giro | Comportamiento del carro | ¿Apunta sin oscilar? |
| :---: | :---: | :---: | :--- | :---: |
| **1** | 120 | 8 | No logra quedarse dentro de la banda de 5° (error final típico de 6.9°). Valor inicial del código. | No (0/10 corridas buenas) |
| **2** | 60 | 8 | Se pasa un poco (13 %) y se acomoda; queda apuntando en 5.7 s. | Casi: no oscila, pero tarda más de 3 s (0/10 corridas buenas) |
| **3** | **20** | **4** | **Se pasa ligeramente (6 %) y se acomoda rápido; queda apuntando en 1.1 s.** | **Sí (9/10 corridas buenas)** |

*Comparativa de los intentos clave durante la sintonización del control de orientación* <br>

[*Video: Giro hacia el objetivo sin oscilar con Kp = 20 y Kd = 4*](./img_practica_8/giro_sin_oscilar.mp4) <br>

**Explicación:**

- **Efecto de ganancias altas (`Kp >= 30`):** Valores elevados provocan que el carro cruce repetidamente la referencia angular debido al retardo del sistema, generando oscilaciones sostenidas y errores finales mayores.
- **Elección de parámetros finales (`Kp = 20`, `Kd = 4`):** Fue la combinación más rápida y estable del barrido. Presenta un sobreimpulso mínimo del 6 %, un tiempo de asentamiento de 1.10 s y un error estacionario promedio de apenas 1.3°, logrando apuntar correctamente en 9 de cada 10 intentos.

---

### Tarea · Avance activado, perturbación y latencia (Nivel N1)

Una vez sintonizado el giro, se habilitó el lazo de avance utilizando las ganancias ganadoras (`Kp_giro = 20`, `Kd_giro = 4`) y se evaluó el desempeño del robot en dos escenarios:

- **Trayectoria sin perturbar (objetivo a 300 px y 60°):** El carro orienta su frente, avanza y se detiene sobre el objetivo en **2.7 s** (éxito en 10/10 corridas).
- **Trayectoria con perturbación (+40° a los 1.5 s):** Al desplazar el marcador objetivo cuando el robot ya va en camino, el controlador recalcula el error angular, corrige la trayectoria sin oscilar y alcanza el objetivo en **3.6 s** (éxito en 10/10 corridas).

[*Video: Avance hacia el objetivo con corrección ante perturbación en tiempo real*](./img_practica_8/avance_perturbacion.mp4) <br>

#### Mediciones del sistema
Para caracterizar los tiempos de respuesta del lazo completo (visión $\rightarrow$ procesamiento $\rightarrow$ actuación), se midieron los retardos del sistema:

| Medición | Método de medición | Resultado |
| :--- | :--- | :--- |
| **FPS** | Título de la ventana de video | **30 FPS** (un cuadro cada 33 ms) |
| **Latencia visual** | Cronómetro frente a la cámara | **~68 ms** (2 cuadros $\times$ 33 ms + 1.0 ms de cálculo en servidor) |
| **Retardo de comando** | Grabación en cámara lenta | **~62 ms** (Bluetooth 33 ms + ciclo de firmware 20 ms + arranque motor 8 ms) |

*Caracterización de tiempos y latencias del lazo de control visual* <br>

- **Retardo total del lazo:** La suma de la latencia visual y el retardo de comando da un tiempo muerto total de **~129 ms**. Este valor se mantiene dentro de un margen seguro; si el retardo superara los ~200 ms, sería necesario reducir aún más `Kp` para evitar inestabilidad por desfase, incluso con un controlador bien sintonizado.


## Fallas
- **Síntoma:** Con las ganancias iniciales del código (`Kp = 120`, `Kd = 8`), el carro oscilaba violentamente alrededor del ángulo objetivo y nunca lograba estabilizarse dentro de la tolerancia de 5°.
- **Cómo lo encontré:** Al observar el comportamiento físico y analizar las métricas de retardo del sistema (~129 ms totales entre cámara, Bluetooth y motores), se identificó que una ganancia proporcional alta amplifica el error antes de que llegue la actualización del siguiente cuadro de video.
- **Solución:** Se realizó un barrido descendente de `Kp` combinado con amortiguamiento derivativo (`Kd`), encontrando el punto óptimo en `Kp = 20` y `Kd = 4`.


## Aprendizajes
En esta práctica se integró un sistema completo de control en lazo cerrado basado en visión artificial, alcanzando los requisitos del **Nivel N1 del Proyecto Final**. A diferencia de las simulaciones ideales, en un sistema físico real la latencia acumulada (captura de cámara, procesamiento, transmisión Bluetooth e inercia de los motores) limita qué tan agresivas pueden ser las ganancias del controlador.

Se comprobó que reducir la ganancia proporcional (`Kp = 20`) y acompañarla de una acción derivativa moderada (`Kd = 4`) permite compensar el retardo de ~129 ms, logrando un movimiento fluido, rápido (1.1 s en giro y 2.7 s en trayecto completo) y robusto frente a perturbaciones externas en la posición del objetivo.


## Siguiente paso
Con las ganancias del nivel N1 validadas (`Kp_giro = 20`, `Kd_giro = 4`), el siguiente paso consiste en escalar la lógica de navegación para el Proyecto Final, incorporando múltiples puntos de ruta (*waypoints*), evasión de obstáculos o seguimiento continuo de trayectorias dinámicas.

> **Nota sobre la orientación del marcador ArUco:** Por cuestiones técnicas que actualmente se están corrigiendo, en esta práctica el marcador ArUco se colocó al revés porque era la única forma en que funcionaba durante las pruebas. Esto se implementó únicamente para poder realizar la práctica y ya se encuentra en proceso de corrección.
