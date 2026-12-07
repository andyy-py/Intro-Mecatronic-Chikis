# Proyecto Final: Carro Autónomo (Fútbol de robots VSSS)

**Institución:** Universidad Iberoamericana Puebla  
**Materia:** Introducción a la Mecatrónica  
**Periodo:** Otoño 2026  
**Integrantes:**  

* Daniel Alejandro Trejo Macías  
* Carlos Mario Díaz Moscoso  
* Johan Mauricio Cerqueda Rojas  
* Jose Pablo Sánchez Guerrero  
* Abraham Ramírez García  

**Equipo:** Grupo A, equipo 3 (marcador ArUco **ID 3**)

!!! abstract "En resumen"
    Convertimos el carro del Proyecto 1 en un **robot autónomo que juega fútbol solo**. Un celular con DroidCam funciona como cámara sobre la cancha, la laptop detecta el carro y la pelota verde con OpenCV, decide con dos PID hacia dónde moverse y le manda las velocidades al ESP32 por Bluetooth.
    
    **Resultado:** en la demostración con la maestra el carro **cumplió los niveles N1, N2 y N3**. En el torneo no pudimos jugar por problemas con la conexión de internet del lugar.

## Objetivo

En el Proyecto 1 el carro se manejaba con un control de Xbox. En el Proyecto Final **nadie lo maneja: el carro juega solo**. Es una versión simplificada (1 contra 1) de la categoría IEEE Very Small Size Soccer (VSSS) de la LARC, usando el mismo carro que construimos en el Proyecto 1.

| Nivel | El carro logra… | Nuestro resultado |
|---|---|---|
| N1 · Navegar | Llegar solo a un marcador objetivo (ID 0) y detenerse | ✅ Cumplido |
| N2 · Cazar | Llegar solo a la pelota, detectada por color y sin marcador | ✅ Cumplido |
| N3 · Anotar | Empujar la pelota y meter gol en portería vacía | ✅ Cumplido |
| N4 · Competir | Jugar 1 contra 1 contra otro carro autónomo en el torneo | ❌ No se pudo (conexión) |

## Arquitectura del sistema

La idea principal: **la laptop piensa y el carro obedece**. Todo el procesamiento vive en la laptop; el carro solo recibe las velocidades de sus ruedas. El ciclo se repite con cada cuadro de la cámara.

```mermaid
flowchart LR
    A["📱 Celular con DroidCam<br/>(cámara sobre la cancha)"] -- "Wi-Fi<br/>video" --> B["💻 Laptop (Python + OpenCV)<br/>1. Detecta el carro (ArUco ID 3)<br/>2. Detecta la pelota verde<br/>3. Calcula los errores<br/>4. PID de giro y de avance"]
    B -- "Bluetooth<br/>M,izq,der" --> C["🔌 ESP32<br/>+ puente H TB6612FNG"]
    C --> D["⚙️ Motores izquierdo<br/>y derecho"]
    D -. "el carro se mueve<br/>y la cámara vuelve a medir" .-> A
```

| Parte | Qué hace |
|---|---|
| Cámara | Un **celular con la app DroidCam**, fijo sobre la cancha. Manda el video a la laptop por Wi-Fi (los dos en la misma red) |
| Laptop | Corre `proyecto_final.py`: ve el carro y la pelota, calcula qué tan lejos y qué tan chueco está el carro, y decide las velocidades |
| ESP32 | Corre `carro_futbol.ino`: recibe las velocidades por Bluetooth y mueve los motores. Si dejan de llegar órdenes, se detiene solo |

### Los mensajes entre la laptop y el carro

La laptop le habla al carro con mensajes de texto muy cortos:

| Mensaje | Qué significa | Ejemplo |
|---|---|---|
| `M,izq,der` | Velocidad de cada rueda, de −255 (atrás) a 255 (adelante) | `M,150,150` avanza recto · `M,100,-100` gira en su lugar a la derecha |
| `S` | Alto total | Se manda con la tecla `ESPACIO` y siempre al cerrar el programa |
| `K` | Patear con el servo | Tecla `k` |

!!! tip "Un mensaje en cada ciclo"
    La laptop manda `M,izq,der` en **cada cuadro**, aunque sea `M,0,0`. Así el carro sabe que la conexión sigue viva; si deja de recibir mensajes, frena solo (failsafe).

## Visión: cómo el programa "ve" la cancha

El programa tiene que encontrar dos cosas en cada imagen: **el carro** y **la pelota**. Cada una se detecta de forma distinta.

| | El carro | La pelota |
|---|---|---|
| ¿Cómo se reconoce? | Por su marcador ArUco | Por su color verde y su forma redonda |
| ¿Qué se obtiene? | Posición **y hacia dónde apunta** | Solo su posición |

### 1. El carro: marcador ArUco ID 3

Un marcador ArUco es un cuadro blanco y negro, parecido a un código QR, que OpenCV reconoce muy rápido. Al nuestro le tocó el **ID 3** del diccionario `DICT_4X4_50`.

<figure markdown>
  ![Marcador ArUco ID 3](../recursos/imgs/PF_aruco_id3.png){ width="200" }
  <figcaption>Figura 1. Nuestro marcador: ArUco DICT_4X4_50, ID 3.</figcaption>
</figure>

Lo imprimimos en papel mate de **7.2 × 7.2 cm**, con su borde blanco, pegado plano sobre el carro y con el borde superior hacia el frente. De ese marcador el programa saca:

* **Posición:** el centro del marcador (promedio de sus 4 esquinas).
* **Hacia dónde apunta (heading):** la dirección del centro hacia el punto medio del borde superior.

![Pose con ArUco](../recursos/imgs/PF_pose_aruco.jpg)
*Figura 2. Cómo se obtiene la pose del carro con las esquinas del marcador (fuente: presentación "Visión 101: Aplicaciones proyecto").*

!!! info "Distancias en centímetros"
    Como sabemos que el marcador mide 7.2 cm, el programa calcula **cuántos píxeles equivalen a un centímetro**. Así todas las distancias se ajustan en cm y funcionan igual aunque la cámara esté más alta o más baja:
    
    $$
    \text{px/cm} = \sqrt{\frac{\text{área del marcador en px}^2}{7.2 \times 7.2\ \text{cm}^2}}
    $$

### 2. La pelota: color verde + forma redonda

La pelota no lleva marcador, así que se busca por color. Se usa el espacio de color **HSV**, que separa el color (H) del brillo (V), y por eso aguanta mejor los cambios de luz.

```mermaid
flowchart LR
    A["Imagen<br/>de la cámara"] --> B["Pasar<br/>a HSV"]
    B --> C["Máscara:<br/>solo lo verde"]
    C --> D["Limpiar:<br/>rellenar huecos<br/>y quitar puntos"]
    D --> E{"¿La mancha<br/>es redonda?"}
    E -- sí --> F["✅ Centro (x, y)<br/>de la pelota"]
    E -- no --> G["Se descarta"]
```

1. **HSV:** se suaviza la imagen y se convierte a HSV.
2. **Máscara verde:** queda en blanco solo lo que está dentro del rango de verde.
3. **Limpieza:** primero un **cierre** para rellenar los huecos y unir los pedazos de la pelota que dejan los brillos o sombras, y después una **apertura** para quitar los puntos sueltos del fondo.
4. **Forma:** de todas las manchas verdes, solo se acepta la que es **redonda**. Así otras cosas verdes de la cancha no se confunden con la pelota.
5. **Centro:** se calcula el centro de la mancha.

!!! tip "Calibración con un clic"
    Para no ajustar los colores a mano, basta con **hacer clic sobre la pelota**: el programa mide su color, tamaño y forma y ajusta todo solo. Con la tecla `g` se guarda en `calibracion.json` y se carga sola la siguiente vez.

## Control: del error al movimiento

### Los dos errores

Con la posición del carro y la del objetivo (el marcador ID 0 o la pelota), el programa calcula dos errores:

![Errores](../recursos/imgs/PF_errores.jpg)
*Figura 3. Error de distancia y error de ángulo (fuente: presentación "Visión 101: Aplicaciones proyecto").*

| Error | Pregunta que responde | Controla |
|---|---|---|
| `e_dist` | ¿Qué tan **lejos** está el carro del objetivo? | La velocidad de avance \(v\) |
| `e_ang` | ¿Qué tan **chueco** está el carro respecto al objetivo? | La velocidad de giro \(w\) |

$$
e_{dist} = \sqrt{(x_o - x_c)^2 + (y_o - y_c)^2}
\qquad
e_{ang} = \operatorname{atan2}\big(\sin(\alpha - \theta),\ \cos(\alpha - \theta)\big),\quad \alpha = \operatorname{atan2}(y_o - y_c,\ x_o - x_c)
$$

!!! warning "Por qué se normaliza el ángulo"
    El error de ángulo siempre se deja entre −180° y 180°. Sin esto, un error de 350° haría que el carro diera la vuelta larga en lugar de girar 10° hacia el otro lado.

### Dos PID y mezcla de ruedas

Cada error entra a su propio PID: uno calcula cuánto **girar** (\(w\)) y otro cuánto **avanzar** (\(v\)). Después se combinan en la velocidad de cada rueda:

$$
\text{izq} = v - w \qquad \text{der} = v + w
$$

El carro no tiene volante: gira porque una rueda va más rápido que la otra. Si las dos van igual, avanza recto.

### Cómo decide en cada cuadro (N1 y N2)

```mermaid
flowchart TD
    A["Posición del carro<br/>y del objetivo"] --> B["Calcular e_dist y e_ang"]
    B --> C{"¿Está cerca?"}
    C -- no --> D["Avanza y gira con los PID<br/>(si está muy chueco, avanza menos)"]
    C -- sí --> E{"¿Está de frente?"}
    E -- no --> F["Se queda en su lugar<br/>y solo gira"]
    E -- sí --> G{"¿Qué nivel?"}
    G -- N1 --> H["🛑 Se detiene"]
    G -- N2 --> I["⚽ Empuja la pelota<br/>corrigiendo el giro"]
```

Lo que le agregamos al control básico:

* **Llegar de frente:** solo cuenta como "llegó" si está cerca **y** apuntando al objetivo. Así empuja la pelota con el centro del frente y no con una esquina.
* **Avance suave:** entre más chueco está el carro, más lento avanza; si está muy chueco, solo gira.
* **Empujar (N2):** al llegar de frente a la pelota no se detiene, sigue empujándola y corrigiendo para no perderla.

### N3: estrategia para anotar

Para meter gol no basta con ir a la pelota: si el carro llega por el lado equivocado, la mete en su propia portería. Por eso primero se coloca **detrás de la pelota** y luego empuja hacia la portería (que se marca con clic derecho).

| Punto | Dónde está | Para qué sirve |
|---|---|---|
| **A** | Detrás de la pelota, en línea con la portería | Lugar desde donde se empieza a empujar |
| **W** | A un lado de la pelota | Rodearla si está en medio del camino hacia A |
| **E** | Más allá de la pelota, hacia la portería | Hacia donde se empuja |

```mermaid
stateDiagram-v2
    [*] --> APROXIMAR
    APROXIMAR --> RODEAR: la pelota estorba
    APROXIMAR --> EMPUJAR: detrás y alineado
    RODEAR --> IR_A: ya rodeó la pelota
    IR_A --> EMPUJAR: detrás y alineado
    IR_A --> APROXIMAR: la pelota se movió
    EMPUJAR --> APROXIMAR: se desalineó
    EMPUJAR --> [*]: ¡GOL!
```

## Firmware del ESP32

El ESP32 corre [`carro_futbol.ino`](https://github.com/Josepablo-png/Planeta-vegeta-/blob/main/ProyectoFinal/carro_futbol/carro_futbol.ino). Tiene dos modos que se eligen con una constante: `MODO_AUTONOMO 1` (obedece a la laptop por **Bluetooth Classic**, el del Proyecto Final) y `MODO_AUTONOMO 0` (control de Xbox, el del Proyecto 1). En Windows se empareja con el nombre `CarroFutbol_ID3`.

```mermaid
flowchart LR
    A["Llega un mensaje<br/>por Bluetooth"] --> B{"¿Qué es?"}
    B -- "M,izq,der" --> C["Ajusta la velocidad<br/>de cada rueda"]
    B -- "S" --> D["Alto"]
    B -- "K" --> E["Patada<br/>con el servo"]
    F{"¿Pasaron 500 ms<br/>sin mensajes?"} -- sí --> G["🛑 FAILSAFE:<br/>alto total"]
```

| Función | Qué hace |
|---|---|
| **Failsafe** | Si pasan **500 ms** sin mensajes, las ruedas se detienen y el LED parpadea. Con mensajes llegando, el LED queda fijo |
| PWM mínimo | Cualquier velocidad distinta de 0 se ajusta para no bajar de 110, porque con menos los motores no arrancan |
| Rampa | La velocidad sube poco a poco (15 unidades cada 10 ms); frenar es inmediato |
| Ajustes de ruedas | Corrige en software qué salida del puente H es cada rueda, su sentido y su balance |
| Diagnóstico | Por el Monitor Serie describe cada movimiento en palabras ("AVANZA RECTO", "GIRA EN SU SITIO A LA DERECHA"…) y avisa si el último reinicio fue por bajo voltaje |

??? note "Conexiones del ESP32 (clic para ver)"

    | Función | Pin del ESP32 | Pin del componente |
    |---|---|---|
    | PWM motor A | GPIO14 | PWMA (TB6612FNG) |
    | Dirección motor A | GPIO27 / GPIO26 | AIN1 / AIN2 |
    | Dirección motor B | GPIO25 / GPIO33 | BIN1 / BIN2 |
    | PWM motor B | GPIO32 | PWMB |
    | Standby del driver | GPIO4 | STBY |
    | Señal del servo | GPIO13 | Señal (SG90) |
    | LED indicador | GPIO2 | LED integrado |

## Seguridad

| Medida | Cómo funciona |
|---|---|
| Arranca detenido | El carro solo se mueve cuando se elige un nivel |
| Paro desde la PC | `ESPACIO` lo detiene de inmediato |
| Failsafe | Sin mensajes durante 500 ms, el ESP32 frena solo |
| Sin imagen o sin objetivo | Si la cámara se corta o no se ve el carro, el objetivo o la pelota, la velocidad es 0 |
| Reconexión | Si el Bluetooth se cae y vuelve, el programa pasa a paro por seguridad |
| Al salir | Siempre manda `S`: nunca se deja el carro andando |

## Parámetros

Todo se ajusta en vivo con deslizadores en dos ventanas ("Controles: vision" y "Controles: control"). Estos son los valores con los que arranca el programa:

| Parámetro | Valor |
|---|---|
| ID del carro / ID del objetivo | 3 / 0 |
| Color de la pelota (HSV) | H 35–85, S ≥ 80, V ≥ 50 |
| PID de giro | Kp = 120, Ki = 0, Kd = 8 |
| PID de avance | Kp = 6.0 por cm, Ki = 0, Kd = 0 |
| Distancia para "llegó" | 15 cm |
| Ángulo para "de frente" | menos de 8° |
| Velocidad al empujar | 150 de 255 |

??? note "Todos los parámetros (clic para ver)"

    | Parámetro | Valor |
    |---|---|
    | Diccionario ArUco | `DICT_4X4_50` |
    | Tamaño del marcador | 7.2 × 7.2 cm |
    | Limpieza de la máscara | Cierre 9 px, apertura 3 px, área mínima 150 px² |
    | Forma de la pelota | Circularidad ≥ 0.75, relleno ≥ 0.70 |
    | Límites de los PID | Giro 180, avance 200 |
    | Umbral de aproximación (N3) | 18 cm |
    | Distancia del punto A detrás de la pelota | 20 cm |
    | Radio para rodear la pelota | 22 cm |
    | Gira primero si el error es mayor a | 30° |
    | Ángulo de empuje (N3) | 35° |
    | Signo de giro | −1 |
    | Resolución de trabajo | 640 × 480 |
    | PWM mínimo (firmware) | 110 |
    | Failsafe (firmware) | 500 ms |

!!! note "FPS y latencia"
    No los medimos. El programa muestra los FPS en pantalla y guarda un registro (`log.csv`) de cada ciclo, pero no hicimos las mediciones de latencia que pedía la práctica.

## Pruebas y resultados

Las pruebas las hicimos usando **el celular como cámara con la app DroidCam**, conectado por Wi-Fi a la laptop.

!!! failure "Torneo"
    El carro **no funcionó en el torneo**: la conexión a internet del lugar no nos dejó mantener el enlace entre la cámara del celular y la laptop.

!!! success "Demostración con la maestra"
    Después le mostramos el carro a la maestra con nuestra propia conexión y **funcionó correctamente, cumpliendo N1 (navegar), N2 (cazar la pelota) y N3 (anotar)**.

### Video de funcionamiento

<iframe width="315" height="560" src="https://www.youtube.com/embed/LCi0_zI_6mM" title="Proyecto Final: Carro Autónomo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

[Ver el video en YouTube](https://www.youtube.com/shorts/LCi0_zI_6mM)

## Bitácora de fallas

| ¿Qué falló? | ¿Cómo lo encontramos? | ¿Cómo lo resolvimos? |
|---|---|---|
| La conexión entre la cámara y el carro era muy difícil de mantener | El video se trababa o se atrasaba y el Bluetooth se desconectaba mientras el carro navegaba | Hicimos que la cámara y el Bluetooth trabajaran por separado, que el programa se reconecte solo y que al reconectar se detenga. Aun así, en el torneo la red no nos dejó conectar |
| Uno de los motores no respondía bien | El carro no avanzaba derecho y una rueda no reaccionaba a los comandos | Encontramos que, sin querer, habíamos soldado mal unos cables. Revisamos las conexiones y las volvimos a soldar |

**Otros ajustes que quedaron en el código:**

* Si el Bluetooth se atrasa, los mensajes viejos se descartan en lugar de trabar el programa.
* Las ruedas estaban cruzadas e invertidas respecto al puente H; se corrigió en el firmware.
* La rueda izquierda iba un poco más rápido; se balanceó al 90 %.
* Con velocidades bajas los motores no arrancaban; se fijó un PWM mínimo de 110.
* Para no confundir otras cosas verdes con la pelota, solo se aceptan manchas redondas.

## Requisitos vs resultados

| # | Requisito | ¿Se cumplió? |
|---|---|---|
| R1 | Detecta el marcador ArUco del equipo (posición y orientación) en video en vivo | ✅ Sí |
| R2 | El carro navega de forma autónoma a un objetivo y se detiene (N1) | ✅ Sí |
| R3 | Detecta la pelota por color (HSV); la pelota no lleva marcador | ✅ Sí |
| R4 | Cero intervención humana en modo autónomo | ✅ Sí, en la demostración con la maestra |
| R5 | Failsafe: sin comandos en ≤ 1 s, alto total | ✅ Sí (se detiene a los 500 ms) |
| R6 | Paro desde la PC con una tecla | ✅ Sí (`ESPACIO`) |
| R7 | Marcador plano y horizontal, ≥ 5 cm por lado, con borde blanco y el borde superior al frente | ✅ Sí (7.2 cm) |
| R8 | Parámetros documentados: ganancias PID, rangos HSV, FPS y latencia | ⚠️ Parcial: FPS y latencia no se midieron |

## Código

| Archivo | Qué es |
|---|---|
| [`ProyectoFinal/proyecto_final.py`](https://github.com/Josepablo-png/Planeta-vegeta-/blob/main/ProyectoFinal/proyecto_final.py) | Programa de la laptop: visión, PID y envío de mensajes |
| [`ProyectoFinal/carro_futbol/carro_futbol.ino`](https://github.com/Josepablo-png/Planeta-vegeta-/blob/main/ProyectoFinal/carro_futbol/carro_futbol.ino) | Firmware del ESP32 |
| [`ProyectoFinal/README.md`](https://github.com/Josepablo-png/Planeta-vegeta-/blob/main/ProyectoFinal/README.md) | Instrucciones de uso |

```bash
pip install opencv-contrib-python numpy pyserial
python proyecto_final.py --puerto COM5 --fuente 192.168.1.50   # IP que muestra DroidCam
```

| Tecla | Acción |
|---|---|
| `1` / `2` / `3` | Nivel N1 / N2 / N3 |
| `ESPACIO` | Paro |
| `k` | Patear |
| Clic izquierdo sobre la pelota | Calibrar la pelota |
| Clic derecho | Marcar la portería |
| `g` | Guardar calibración |
| `q` | Salir |

## Lecciones aprendidas

1. **La conexión es parte del sistema:** el mejor código no sirve si la cámara y el carro no se pueden comunicar. Hay que probar en las condiciones del lugar y tener un plan B (por ejemplo, una red propia o una cámara USB).
2. **Revisar las soldaduras antes de culpar al código:** una mala soldadura hizo que un motor no respondiera, y eso parecía un problema de control.
3. **Medir mientras se prueba:** no registramos FPS ni latencia, y son datos que ayudan a entender por qué el carro oscila o reacciona tarde.

## Reflexiones individuales

=== "Daniel"

    **Daniel Alejandro Trejo Macías**

    Este proyecto me hizo ver la diferencia entre que algo funcione en la mesa y que funcione en la cancha. En el Proyecto 1 todo dependía de quien manejaba; aquí el carro tenía que decidir solo, y cada error se notaba de inmediato. Lo que más me costó fue entender cómo el error de ángulo se convierte en giro y por qué hay que normalizarlo; cuando lo vi en pantalla con la flecha del heading, por fin tuvo sentido. Me quedo con la frustración del torneo, porque sabíamos que el carro funcionaba y la conexión no nos dejó demostrarlo, pero también con la satisfacción de verlo funcionar frente a la maestra. Para la próxima llevaría siempre un plan B para la conexión.

=== "Carlos Mario"

    **Carlos Mario Díaz Moscoso**

    Lo que más aprendí fue a no confiar en que el hardware está bien solo porque ya funcionó antes. Pasamos tiempo buscando el problema en el código cuando en realidad era una soldadura mal hecha que hacía que un motor no respondiera. También me gustó trabajar con la visión: ver la máscara de la pelota y ajustar los deslizadores hasta que solo quedara la pelota hizo que entendiera mucho mejor qué hace cada paso. Si lo volviera a hacer, revisaría todas las conexiones antes de empezar a ajustar el control y mediría la latencia desde el principio.

=== "Johan"

    **Johan Mauricio Cerqueda Rojas**

    Este proyecto me enseñó lo importante que es la comunicación entre las partes de un sistema, y no solo entre nosotros como equipo. La cámara, la laptop y el carro tenían que hablar todo el tiempo, y cuando una conexión fallaba, todo lo demás dejaba de servir. Usar el celular con DroidCam fue una solución práctica para probar en cualquier lugar, pero también nos hizo depender de la red. Me quedo con haber entendido cómo funciona un lazo de control real: medir, calcular, actuar y volver a medir. Aunque en el torneo no salió, me siento contento de que al final el carro hiciera lo que tenía que hacer.

=== "Jose Pablo"

    **Jose Pablo Sánchez Guerrero**

    Para mí lo más interesante fue ver cómo todo lo que vimos en el semestre se juntaba en un solo proyecto: el carro del Proyecto 1, el PID, la visión con OpenCV y el Bluetooth. Me tocó ver de cerca la parte del programa y aprendí que gran parte del trabajo no es hacer que el carro se mueva, sino que sea seguro: que arranque detenido, que se pare si se pierde la conexión y que nunca se quede andando solo. La experiencia del torneo fue difícil, porque el carro no funcionó por la conexión, pero cuando se lo mostramos a la maestra funcionó perfectamente, y eso me dejó tranquilo. Me llevo la lección de probar siempre en las condiciones reales antes del día importante.

=== "Abraham"

    **Abraham Ramírez García**

    Lo que más me sorprendió fue lo mucho que influye el ambiente en un sistema con cámara: la luz cambiaba los colores de la pelota y la red decidía si el carro podía o no recibir órdenes. Por eso me pareció muy útil que el programa pudiera calibrar la pelota con un clic y guardar la calibración. También aprendí a trabajar con más paciencia, porque muchas veces el problema no estaba donde creíamos, como pasó con los cables mal soldados. Me hubiera gustado que en el torneo saliera bien, pero el proyecto me dejó claro cómo se integran la mecánica, la electrónica y la programación en un robot autónomo.

*Nota: se utilizó IA como apoyo para la estructura y redacción de este reporte. Las figuras 2 y 3 provienen de la presentación "Visión 101: Aplicaciones proyecto" de la materia.*
