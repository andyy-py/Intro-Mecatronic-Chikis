---
titulo: "Fútbol autónomo con visión por computadora (Proyecto Final)"
fecha: 2026-12-06
autor: "Andrea Paola Carmona Casiano, Hernández Cruz Tania, Hernández Domínguez Jesús Emiliano, Francisco Javier Pérez Hernández"
estado: completa   # borrador | completa
---

# Fútbol autónomo con visión por computadora

## Objetivo
Convertir el carro del Proyecto 1 (ESP32 + driver TB6612, controlado por Bluetooth) en un **jugador de fútbol autónomo**: una cámara ve la cancha, la computadora detecta el carro (marcador ArUco ID 2) y la pelota (color verde oscuro), decide qué hacer y le manda las velocidades de las ruedas por Bluetooth. Al final se demuestra en el torneo VSSS 1v1. Nivel objetivo: **N4** (jugar 1 contra 1), con **N3** (meter gol a portería vacía en ≤ 60 s) como meta mínima y **N2** (llegar a la pelota) como boleto al torneo.

**Idea central:** la computadora piensa y el carro obedece. La única decisión propia del ESP32 es el failsafe (sin comandos por 500 ms, se detiene).

---

## Requisitos

### Funcionales (rúbrica del proyecto)
- **R1–R3:** el carro detecta su marcador y el objetivo con una cámara y calcula errores de distancia y de ángulo.
- **R4:** autonomía real: tras activar, nadie manda comandos.
- **R5:** failsafe: sin comandos en ≤ 1 s, alto total (se prueba cerrando el script).
- **R6:** paro desde la PC con una tecla.
- **R7:** marcador plano y horizontal, ≥ 5 cm por lado, con borde blanco y el borde superior al frente.
- **R8:** parámetros documentados: ganancias, rangos HSV, FPS y latencia.

### Niveles
| Nivel | El carro logra |
|---|---|
| N1 | Llegar solo al marcador ID 0 y detenerse |
| N2 | Llegar solo a la pelota, detectada por color |
| N3 | Colocarse detrás de la pelota y empujarla a la portería en ≤ 60 s |
| N4 | Jugar 1v1 autónomo contra otro carro (esquivarlo y no meter gol en contra) |

### Propios
- Que el carro decida solo: configurar antes (color de pelota, porterías) y arrancar con **una sola tecla**.
- Que la cámara pueda cambiarse por la de la competencia sin tocar la lógica (índice de cámara o dirección de red).
- Que la configuración quede guardada (`config_partido.json`) y se pueda recalibrar el color en vivo con un clic.

---

## Arquitectura

```
Cámara → proyecto_final.py (laptop) → Bluetooth (COM7) → ESP32 (carro_futbol.ino) → TB6612 → motores
```

![Arquitectura](./img_proyecto_2/arquitectura.png){ width=60% } <br>
*Diagrama de bloques: la cámara y la decisión están en la laptop; el ESP32 solo ejecuta `M,izq,der` y detiene los motores si pasan 500 ms sin comandos* <br>

**Cómo decide el carro (modo partido automático, nivel 0):**

| Lo que ve | Lo que hace |
|---|---|
| Pelota y portería | Se coloca detrás de la pelota (la rodea si está en medio) y la empuja a la portería |
| Pelota, sin portería | Va hacia la pelota |
| No ve la pelota | Gira en pequeños pulsos buscándola |
| Otro ArUco (rival) | Lo esquiva; retrocede si queda muy cerca de frente o si se atasca |
| La pelota entra a la portería | Se detiene (gol o gol en contra) |

![Diagrama de estados](./img_proyecto_2/estados.png){ width=45% } <br>
*Estados del modo automático: APROXIMAR, RODEAR, ENTRAR, EMPUJAR y BUSCAR* <br>

---

## Hitos y entregables

| Sesión | Qué se pide | Estado |
|---|---|---|
| 13 · Kickoff | Propuesta (nivel objetivo, plan por sprints, riesgos con plan B) y checklist de cirugía del carro | [COMPLETAR: fecha y entregada sí/no] |
| 14 · Revisión (20/11) | Demo mínima N1 en vivo, bitácora al día, defensa oral de 3–5 min | [COMPLETAR] |
| 15 · Entrega y torneo (27/11) | Demostración con rúbrica, torneo VSSS (equipos con N2 o más), repositorio y portafolio con video, reflexión individual | [COMPLETAR] |

Rúbrica (100 pts): funcionamiento por nivel 35 · robustez e integración 15 · documentación y proceso 20 · defensa oral 15 · torneo/demo final 15.

---

## Plan por sprints
- **Sprint 1 — Ver:** generar el ArUco ID 2 y el ID 0, detectar el carro con la cámara y mostrar su centro y su orientación. Probar el enlace Bluetooth con `prueba_bt.py`. *Criterio de éxito:* el marcador se detecta de forma estable en pantalla y el carro obedece `M,izq,der` y se detiene solo sin comandos.
- **Sprint 2 — Llegar (N1 y N2):** control de giro y avance; detectar la pelota por color. *Criterio de éxito:* llega al marcador 0 y se detiene; llega a la pelota. [COMPLETAR: distancia o tiempo medido]
- **Sprint 3 — Anotar (N3):** punto de aproximación detrás de la pelota, rodeo y empuje a la portería. *Criterio de éxito:* gol a portería vacía en ≤ 60 s. [COMPLETAR: tiempo(s) logrado(s)]
- **Sprint 4 — Competir (N4):** modo automático de una sola tecla, esquivar al rival, evitar el gol en contra. *Criterio de éxito:* jugar un partido completo sin intervención.

---

## Checklist de cirugía del carro

| Elemento del Proyecto 1 | Qué se hizo |
|---|---|
| Control | Del control de Xbox (Bluepad32) a comandos de texto por Bluetooth Classic desde la laptop: `M,izq,der`, `S` |
| Failsafe | Se mantuvo el corte a 500 ms sin comandos |
| Superficie para el marcador | Capote con zona plana y horizontal para el ArUco (R7). Tamaño real del marcador: [COMPLETAR: cm] |
| Cableado de motores | Se detectó que los motores quedaron soldados en espejo (izquierda y derecha invertidas); se corrigió. [CONFIRMAR con el equipo] |
| Rueda loca | Se mantiene como tercer punto de apoyo; arrastra un poco al arrancar y puede desviar el avance |
| Alimentación | Motores y ESP32 con fuentes separadas y GND común (igual que en el Proyecto 1) |
| Servo para patear | No se usa: el carro no tiene servo; se quitó la tecla `k` del programa |

![Carro con marcador](./img_proyecto_2/carro_con_aruco.jpeg){ width=50% } <br>
*Carro con el marcador ID 2 montado, borde superior hacia el frente* <br>

---

## Criterios de éxito
- Cumplir R1–R8.
- Demostrar en vivo el mayor nivel posible (mínimo N2 para entrar al torneo).
- Operar con limpieza: arranque con una sola tecla y manos fuera.
- Tener la bitácora con ganancias, FPS, latencia y fallas con su solución.

---

## BOM

| Componente | Cantidad | Costo |
|---|---|---|
| Material del Proyecto 1 (ESP32, TB6612, motores, chasis, capote, batería) | — | [ver Proyecto 1] |

---

## Análisis de riesgos

| Riesgo | Plan B |
|---|---|
| El marcador se pierde por imagen borrosa o poca luz | Bajar la velocidad máxima, tolerar pérdidas cortas (0.3 s) y subir la luz |
| La luz del torneo cambia los colores | Llegar temprano a recalibrar la pelota con un clic y revisar la máscara |
| El carro no gira al arrancar (rozamiento) | Auto-ajuste de la fuerza de giro y pulsos más largos |
| El carro oscila de izquierda a derecha | Control por pulsos: gira, se detiene, espera a la cámara y vuelve a decidir |
| La cámara de la competencia es distinta | Fuente de cámara configurable (número o dirección de red) y recalibrar el frente con la tecla `c` |
| Se cae el Bluetooth | Failsafe de 500 ms en el carro; el programa reintenta reconectar |
| Chocar con el rival o atascarse | Esquivar al rival y retroceder 0.5 s |

---

> *Noviembre 29 de 2026*

## Bitácora de fallas

| ¿Qué falló? | ¿Cómo lo encontraron? | ¿Cómo lo resolvieron? |
|---|---|---|
| Pocos FPS y la imagen se atrasaba | Se notaba retraso entre el movimiento real y la imagen, y el marcador se perdía | Lectura de la cámara en un hilo aparte, formato MJPG y siempre usar el cuadro más reciente |
| El marcador se perdía y el carro "prendía y apagaba" | Parpadeos de la detección al moverse | Tolerancia de 0.30 s a pérdidas cortas antes de detener |
| El carro se movía sin que se le pidiera | Al abrir el programa ya mandaba comandos | Modo desactivado al inicio: solo se mueve con la tecla `A` y se detiene con ESPACIO |
| Puerto Bluetooth incorrecto | No conectaba | Se usa el puerto COM saliente `COM7` |
| Pelota verde oscuro no se detectaba bien | La máscara quedaba incompleta | Rango HSV propio para verde oscuro y calibración con clic |

> *Diciembre 2 de 2026*

| ¿Qué falló? | ¿Cómo lo encontraron? | ¿Cómo lo resolvieron? |
|---|---|---|
| El carro oscilaba de derecha a izquierda sin centrarse | Se veía en pantalla que giraba hacia un lado y luego al otro sin llegar a apuntar | Latencia de la cámara más zona muerta de los motores producían oscilación. Se cambió a **control por pulsos**: giro corto, alto, espera a la cámara, y decide de nuevo |
| El carro zumbaba pero no giraba | Avanzaba bien pero con `a` las ruedas sonaban y no se movía | Girar en el sitio necesita más fuerza que avanzar y la rampa del firmware se come los pulsos cortos. Se agregó auto-ajuste de la fuerza de giro (sube sola si el giro es menor de 3°) |
| Se iba hacia un lado al avanzar | Desviaba aunque el rumbo fuera correcto | Corrección de rumbo mientras avanza y trim entre los motores (teclas `z` y `x`) |

> *Diciembre 3 de 2026*

| ¿Qué falló? | ¿Cómo lo encontraron? | ¿Cómo lo resolvieron? |
|---|---|---|
| Hacía falta una cámara tipo celular o de red | La cámara de la competencia no es la de la laptop | La fuente de cámara acepta un número (webcam) o una dirección de red; se probó el celular con Iriun Webcam y con la dirección de red del ejemplo de la profesora |

> *Diciembre 4 de 2026*

| ¿Qué falló? | ¿Cómo lo encontraron? | ¿Cómo lo resolvieron? |
|---|---|---|
| El carro perseguía un objeto que no era la pelota (zapato o cámara) y se estrellaba | Siempre se iba hacia el mismo punto del lado derecho de la imagen | La máscara tomaba cualquier mancha oscura con tinte verde. Ahora: hay que enseñarle el color con un clic antes de activar, y solo cuenta una mancha con tamaño y forma de pelota |
| El frente del carro parecía invertido | Funcionaba mejor con el marcador al revés | Los motores estaban soldados en espejo. Al corregir el cableado se volvió a los valores originales (offset 0 y sentido de giro −1). Se agregó calibración del frente y del sentido del giro (tecla `c`) |
| El carro se trababa cerca del rival | No avanzaba cuando había otro marcador cerca | El área alrededor del rival era demasiado grande. Se redujeron los radios (`R_RIVAL` 110→70 px, `R_PASO_RIVAL` 130→85, `R_FRENTE` 70→45) |

---

> *Diciembre 6 de 2026*

## Readme

### Instalación y uso
1. Python 3.10+ y `pip install opencv-python numpy pyserial` (OpenCV 4.7 o superior).
2. Arduino IDE con "esp32 by Espressif", placa **ESP32 Dev Module**; cargar `carro_futbol.ino`.
3. Emparejar `CARRO_2` en Windows y anotar el puerto COM saliente (`COM7`).
4. Generar los marcadores: `python generar_aruco.py` (ID 2 del carro, ID 0 de pruebas). Imprimir con borde blanco y ≥ 5 cm por lado.
5. Probar el Bluetooth: `python prueba_bt.py COM7`.
6. Elegir la cámara: `python probar_camaras.py` y poner el número (o la dirección de red) en `INDICE_CAMARA`.
7. Jugar: `python proyecto_final.py`.

### Protocolo de comandos
| Comando | Qué hace |
|---|---|
| `M,izq,der` | Velocidad de cada rueda, de −255 a 255. Se manda en cada ciclo |
| `S` | Alto total |
| (sin comandos 500 ms) | Failsafe: el ESP32 detiene los motores solo |

### Teclas del programa
| Tecla | Qué hace |
|---|---|
| `0` | Modo partido automático (el de la competencia) |
| `1`, `2`, `3` | Pruebas por partes: ir al marcador 0, ir a la pelota, meter gol |
| `A` | Activar: el carro juega solo |
| `ESPACIO` | Paro de emergencia (R6) |
| Clic izquierdo | Enseñar el color de la pelota |
| Clic derecho / clic central | Marcar la portería que se ataca / la que se defiende |
| `v` | Intercambiar porterías (cambio de cancha) |
| `m` | Ver la máscara de la pelota |
| `c` | Calibrar el frente y el sentido del giro |
| `p` | Guardar la configuración |
| `q` | Salir (deja el carro detenido) |

### Cómo funciona la visión (en palabras del equipo)
1. **ArUco:** la cámara busca los marcadores con OpenCV (diccionario 4×4). Del marcador se toma el **centro** (promedio de las 4 esquinas) y el **frente** (punto medio del borde superior). El ángulo del carro es la dirección del centro al frente.
2. **Pelota:** la imagen se pasa a HSV y se queda con los píxeles del verde oscuro (máscara). Se limpia con morfología y se elige la mancha con tamaño y forma redondos; su centro es la posición de la pelota.
3. **Errores:** distancia del carro al objetivo y diferencia entre el ángulo del carro y el ángulo hacia el objetivo (normalizada entre −180° y 180°).
4. **Control:** si el error de ángulo es grande, gira con pulsos cortos (se detiene y espera a que la cámara vea el resultado); cuando apunta bien, avanza corrigiendo el rumbo.
5. **Punto de aproximación (N3):** en vez de ir a la pelota, va a un punto detrás de ella en la línea pelota–portería; así la empuja hacia la portería y no a la propia.
6. **Rival (N4):** cualquier otro ArUco se trata como obstáculo: si está cerca de la ruta, el carro pasa por un lado.

### Parámetros (R8)
Valores de arranque del programa. Los resultados medidos van en la sección siguiente.

| Parámetro | Valor | Qué hace |
|---|---|---|
| `TOLERANCIA` / `TOLERANCIA_REENGANCHE` | 8° / 14° | Error de ángulo aceptado para empezar a avanzar / para volver a girar mientras avanza |
| `T_ESPERA` | 0.30 s | Tiempo quieto después de cada pulso de giro |
| `DUR_MIN` / `DUR_MAX` | 0.06 s / 0.60 s | Duración de un pulso de giro |
| `FUERZA_GIRO` | 255 | Fuerza del giro en el sitio (se ajusta sola) |
| `KP_RUMBO` / `RUMBO_MAX` | 120 / 60 | Corrección de rumbo al avanzar |
| `ORDEN_MIN_AVANCE` / `LIMITE_AVANCE` | 80 / 150 | Velocidad mínima y máxima al avanzar |
| `KP_AVANCE` | 0.9 | Velocidad proporcional a la distancia (px) |
| `UMBRAL_LLEGADA` | 40 px | Distancia a la que se considera que llegó |
| `D_APROX` / `R_EVITAR` / `R_RODEO` | 150 / 90 / 130 px | Punto detrás de la pelota y rodeo |
| `R_RIVAL` / `R_PASO_RIVAL` / `R_FRENTE` | 70 / 85 / 45 px | Esquivar al rival |
| `GRACIA_CARRO` | 0.30 s | Pérdida corta del marcador que se tolera |
| `SIGNO_GIRO` / `OFFSET_MARCADOR` | −1 / 0° | Sentido de giro y frente del carro |
| Firmware: `TIMEOUT_PC`, `PWM_MINIMO`, `PASO_ACEL_PC` | 500 ms, 60, 30 | Failsafe, PWM mínimo y rampa |

Las distancias están en píxeles y dependen de la altura y la cámara. Si cambia la cámara, hay que reajustarlas.

### Mediciones (R8)
| Medición | Valor |
|---|---|
| FPS promedio de la cámara usada | [COMPLETAR: sale en el informe de la consola o en el log] |
| Latencia del lazo completo (cámara → comando → movimiento) | [COMPLETAR: medida con el celular o con el método que usaron] |
| Fuerza de giro con la que funciona | [COMPLETAR: la imprime el programa al salir] |
| Giro medido del carro | [COMPLETAR: °/s que imprime al salir] |
| Tiempo para llegar al marcador 0 (N1) | [COMPLETAR] |
| Tiempo para llegar a la pelota (N2) | [COMPLETAR] |
| Tiempo de gol en portería vacía (N3, meta ≤ 60 s) | [COMPLETAR] |

### Esquemático
![Esquemático](./img_proyecto_2/esquematico.png){ width=70% } <br>
*Diagrama de conexiones del ESP32 con el driver TB6612* <br>

Conexiones del ESP32 al driver TB6612 (STBY 23; motor A: PWMA 13, AIN1 12, AIN2 14; motor B: PWMB 25, BIN1 27, BIN2 26), con alimentación de motores separada y GND común.

### Código del carro (firmware)

```cpp
#include "BluetoothSerial.h"
#include "esp_system.h"

#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)
#error "Bluetooth no esta habilitado. Selecciona la placa ESP32 Dev Module."
#endif

#define NOMBRE_BT "CARRO_2"
#define DEBUG 1

const int STBY = 23;
const int PWMA = 13, AIN1 = 12, AIN2 = 14;
const int PWMB = 25, BIN1 = 27, BIN2 = 26;

#define INTERCAMBIAR_LADOS 0
#define INVERTIR_MOTOR_A 0
#define INVERTIR_MOTOR_B 0
const int PWM_MINIMO = 60;

const int PWM_FREQ = 5000;
const int PWM_BITS = 8;
const int CANAL_A = 0, CANAL_B = 1;

const unsigned long TIMEOUT_PC = 500;
const unsigned long PERIODO_CONTROL = 20;
const int PASO_ACEL_PC = 30;

#define TIENE_SERVO 0
#if TIENE_SERVO
#include <ESP32Servo.h>
Servo servoTiro;
const int PIN_SERVO = 18;
const int ANGULO_REPOSO = 0, ANGULO_TIRO = 90;
const unsigned long DURACION_TIRO = 250;
unsigned long inicioTiro = 0;
bool pateando = false;
#endif

BluetoothSerial SerialBT;

char bufPC[32];
int nBufPC = 0;
int objPCA = 0, objPCB = 0;
int actualA = 0, actualB = 0;
unsigned long ultimoComandoPC = 0;
unsigned long ultimoControl = 0;
bool estabaVivo = false;

void configurarPWM() {
#if defined(ESP_ARDUINO_VERSION_MAJOR) && ESP_ARDUINO_VERSION_MAJOR >= 3
  ledcAttach(PWMA, PWM_FREQ, PWM_BITS);
  ledcAttach(PWMB, PWM_FREQ, PWM_BITS);
#else
  ledcSetup(CANAL_A, PWM_FREQ, PWM_BITS);
  ledcAttachPin(PWMA, CANAL_A);
  ledcSetup(CANAL_B, PWM_FREQ, PWM_BITS);
  ledcAttachPin(PWMB, CANAL_B);
#endif
}

void escribirPWM(int motor, int duty) {
#if defined(ESP_ARDUINO_VERSION_MAJOR) && ESP_ARDUINO_VERSION_MAJOR >= 3
  ledcWrite(motor == 0 ? PWMA : PWMB, duty);
#else
  ledcWrite(motor == 0 ? CANAL_A : CANAL_B, duty);
#endif
}

void moverMotor(int motor, int in1, int in2, int v) {
  if (v > 0)      { digitalWrite(in1, HIGH); digitalWrite(in2, LOW);  }
  else if (v < 0) { digitalWrite(in1, LOW);  digitalWrite(in2, HIGH); }
  else            { digitalWrite(in1, LOW);  digitalWrite(in2, LOW);  }
  escribirPWM(motor, abs(v));
}

void escribirMotores(int izq, int der) {
  int a = izq, b = der;
  if (INTERCAMBIAR_LADOS) { a = der; b = izq; }
  if (INVERTIR_MOTOR_A) a = -a;
  if (INVERTIR_MOTOR_B) b = -b;
  moverMotor(0, AIN1, AIN2, a);
  moverMotor(1, BIN1, BIN2, b);
}

int rampa(int actual, int objetivo, int paso) {
  if (actual < objetivo) return min(actual + paso, objetivo);
  if (actual > objetivo) return max(actual - paso, objetivo);
  return actual;
}

int escalarPC(int v) {
  v = constrain(v, -255, 255);
  if (abs(v) < 3) return 0;
  int pwm = PWM_MINIMO + (int)((abs(v) / 255.0f) * (255 - PWM_MINIMO));
  return v > 0 ? pwm : -pwm;
}

void iniciarTiro() {
#if TIENE_SERVO
  servoTiro.write(ANGULO_TIRO);
  inicioTiro = millis();
  pateando = true;
#endif
}

void actualizarTiro(unsigned long ahora) {
#if TIENE_SERVO
  if (pateando && ahora - inicioTiro > DURACION_TIRO) {
    servoTiro.write(ANGULO_REPOSO);
    pateando = false;
  }
#endif
}

void procesarLineaPC(char* l) {
  int a, b;
  if (l[0] == 'M' && sscanf(l, "M,%d,%d", &a, &b) == 2) {
    objPCA = escalarPC(a);
    objPCB = escalarPC(b);
    ultimoComandoPC = millis();
  } else if (l[0] == 'S') {
    objPCA = 0;
    objPCB = 0;
    ultimoComandoPC = millis();
  } else if (l[0] == 'K') {
    iniciarTiro();
    ultimoComandoPC = millis();
  }
}

void leerPC() {
  while (SerialBT.available()) {
    char c = SerialBT.read();
    if (c == '\n') {
      bufPC[nBufPC] = 0;
      procesarLineaPC(bufPC);
      nBufPC = 0;
    } else if (c != '\r' && nBufPC < 31) {
      bufPC[nBufPC++] = c;
    }
  }
}

const char* motivoReinicio() {
  switch (esp_reset_reason()) {
    case ESP_RST_POWERON:  return "encendido normal";
    case ESP_RST_EXT:      return "boton EN";
    case ESP_RST_SW:       return "reinicio por software";
    case ESP_RST_PANIC:    return "ERROR del programa (panic)";
    case ESP_RST_BROWNOUT: return "BAJO VOLTAJE (brownout): revisa pilas y conexiones de alimentacion";
    case ESP_RST_INT_WDT:
    case ESP_RST_TASK_WDT:
    case ESP_RST_WDT:      return "watchdog (programa trabado)";
    default:               return "otro";
  }
}
void setup() {
  Serial.begin(115200);

  pinMode(STBY, OUTPUT);
  pinMode(AIN1, OUTPUT); pinMode(AIN2, OUTPUT);
  pinMode(BIN1, OUTPUT); pinMode(BIN2, OUTPUT);
  digitalWrite(STBY, HIGH);
  configurarPWM();
  escribirMotores(0, 0);

#if TIENE_SERVO
  servoTiro.attach(PIN_SERVO);
  servoTiro.write(ANGULO_REPOSO);
#endif

  bool okBT = SerialBT.begin(NOMBRE_BT);
#if DEBUG
  Serial.println();
  Serial.print("Motivo del ultimo reinicio: ");
  Serial.println(motivoReinicio());
  Serial.println(okBT ? "Bluetooth listo. Empareja el dispositivo: " NOMBRE_BT
                      : "ERROR: el Bluetooth no pudo iniciar");
#endif
}

void loop() {
  unsigned long ahora = millis();
  actualizarTiro(ahora);
  leerPC();

  bool vivo = SerialBT.hasClient() && (ahora - ultimoComandoPC <= TIMEOUT_PC);
  if (!vivo) {
    objPCA = 0;
    objPCB = 0;
  }
#if DEBUG
  static unsigned long ultimoLatido = 0;
  if (ahora - ultimoLatido >= 2000) {
    ultimoLatido = ahora;
    Serial.print("[latido] ");
    Serial.print(NOMBRE_BT);
    Serial.print(" | laptop conectada: ");
    Serial.print(SerialBT.hasClient() ? "SI" : "NO");
    Serial.print(" | recibiendo comandos: ");
    Serial.println(vivo ? "SI" : "NO");
  }
  if (vivo != estabaVivo) {
    Serial.println(vivo ? "Recibiendo comandos de la laptop." : "FAILSAFE: sin comandos, carro detenido.");
    estabaVivo = vivo;
  }
#endif

  if (ahora - ultimoControl >= PERIODO_CONTROL) {
    ultimoControl = ahora;
    actualA = rampa(actualA, objPCA, PASO_ACEL_PC);
    actualB = rampa(actualB, objPCB, PASO_ACEL_PC);
    escribirMotores(actualA, actualB);
  }
}
```

### Código del control (extracto de `proyecto_final.py`)
Control por pulsos: gira un poco, se detiene, espera a que la cámara vea el resultado y decide. El programa completo está en el repositorio.

```python
class ControlPulsos:

    def __init__(self):
        self.fuerza = FUERZA_GIRO
        self.piso = FUERZA_MIN_GIRO
        self.giro = GIRO_INICIAL
        self.trim = TRIM_MOTOR
        self.auto = AUTO_AJUSTE
        self.reiniciar()

    def reiniciar(self):
        self.fase, self.hasta = 'ESPERA', 0.0
        self.izq = self.der = 0
        self.avanzando = False
        self.ultimo = None
        self.mal = 0

    def _aprender(self, e_ang):
        if self.ultimo is None:
            return
        e_antes, dur, fuerza = self.ultimo
        self.ultimo = None
        giro = math.degrees(abs(norm_ang(e_antes - e_ang)))
        if giro < GIRO_MINIMO:
            if self.fuerza < 255:
                self.fuerza = min(255, self.fuerza + PASO_FUERZA)
                self.piso = self.fuerza
                print(f"[AUTO] el carro no giro con fuerza {fuerza}: la subo a {self.fuerza}")
        else:
            self.giro = 0.5 * self.giro + 0.5 * (giro / max(dur, 0.01))
            global SIGNO_GIRO
            if AUTO_INVERTIR_GIRO and abs(e_ang) > abs(e_antes) + math.radians(8):
                self.mal += 1
                if self.mal >= 3:
                    SIGNO_GIRO = -SIGNO_GIRO
                    self.mal = 0
                    print(f"[AUTO] 3 giros seguidos hacia el lado CONTRARIO: invierto el sentido (SIGNO_GIRO = {SIGNO_GIRO}).")
            else:
                self.mal = 0

    def buscar(self, ahora):
        if self.fase == 'PULSO':
            if ahora < self.hasta:
                return self.izq, self.der, 'BUSCAR'
            self.fase, self.hasta = 'ESPERA', ahora + T_ESPERA
            self.izq = self.der = 0
        if self.fase == 'ESPERA' and ahora < self.hasta:
            return 0, 0, 'BUSCAR'
        dur = max(DUR_MIN, min(DUR_MAX, 20.0 / self.giro))
        w = SIGNO_GIRO * self.fuerza
        self.izq, self.der = -w, w
        self.avanzando, self.ultimo = False, None
        self.fase, self.hasta = 'PULSO', ahora + dur
        return self.izq, self.der, 'BUSCAR'

    def paso(self, pose_carro, p_obj, ahora):
        e_dist, e_ang = calcular_errores(pose_carro, p_obj)
        if e_dist < UMBRAL_LLEGADA:
            self.reiniciar()
            return 0, 0, e_dist, e_ang, 'LLEGO'
        if self.fase == 'PULSO':
            if ahora < self.hasta:
                return self.izq, self.der, e_dist, e_ang, 'PULSO'
            self.fase, self.hasta = 'ESPERA', ahora + T_ESPERA
            self.izq = self.der = 0
        if self.fase == 'ESPERA':
            if ahora < self.hasta:
                return 0, 0, e_dist, e_ang, 'ESPERA'
            self.fase = 'DECIDIR'
            if self.auto:
                self._aprender(e_ang)
            else:
                self.ultimo = None
        a = abs(e_ang)
        if a > (TOLERANCIA_REENGANCHE if self.avanzando else TOLERANCIA):
            self.avanzando = False
            dur = DUR_MIN + 0.0
            if self.auto:
                dur = 0.8 * math.degrees(a) / self.giro
            else:
                dur = 0.18 if a > math.radians(30) else 0.12 if a > math.radians(15) else 0.07
            dur = max(DUR_MIN, min(DUR_MAX, dur))
            w = SIGNO_GIRO * (1 if e_ang > 0 else -1) * self.fuerza
            self.izq, self.der = -w, w
            self.ultimo = (e_ang, dur, self.fuerza)
            self.fase, self.hasta = 'PULSO', ahora + dur
            return self.izq, self.der, e_dist, e_ang, 'PULSO'
        self.avanzando = True
        v = max(ORDEN_MIN_AVANCE, min(LIMITE_AVANCE, KP_AVANCE * e_dist))
        err = 0.0 if a < RUMBO_ZONA_MUERTA else e_ang
        w = SIGNO_GIRO * max(-RUMBO_MAX, min(RUMBO_MAX, KP_RUMBO * err))
        return lim(v - w - self.trim), lim(v + w + self.trim), e_dist, e_ang, 'AVANZA'
```

**Nota sobre el código:** el programa del Proyecto Final se desarrolló con asistencia de Claude (IA). Todos los integrantes del equipo deben poder explicar cómo funciona cada parte, incluida la visión.

---

## Video de demostración

[*Detección del carro, la pelota y el objetivo funcionando*](./img_proyecto_2/deteccion.mp4) <br>
**se pierde un poco la conexion pues la pelota es de dos colores y no la detecta bien (era la unica q teniamos para probar el codigo). Funciona mejor con una pelota de un mismo color**
---

## Requisitos vs. resultados

| # | Requisito | ¿Se cumple? |
|---|---|---|
| R1 | Detecta el carro y el objetivo con la cámara | [COMPLETAR: Sí/No] |
| R2 | Calcula errores de distancia y de ángulo | [COMPLETAR] |
| R3 | Envía velocidades al carro por Bluetooth | [COMPLETAR] |
| R4 | Autonomía real: nadie manda comandos tras activar | [COMPLETAR] |
| R5 | Failsafe en ≤ 1 s (se prueba cerrando el script) | [COMPLETAR] |
| R6 | Paro desde la PC con una tecla | [COMPLETAR] |
| R7 | Marcador plano, ≥ 5 cm, con borde blanco y borde superior al frente | [COMPLETAR] |
| R8 | Parámetros documentados (ganancias, HSV, FPS, latencia) | [COMPLETAR: faltan FPS y latencia medidos] |

| Nivel | ¿Se demostró en vivo? |
|---|---|
| N1 | [COMPLETAR] |
| N2 | [COMPLETAR] |
| N3 | [COMPLETAR: tiempo] |
| N4 | [COMPLETAR] |

---

## Lecciones aprendidas

1. *Medir la latencia y aislar el giro antes de ajustar ganancias*  
   El carro oscilaba de izquierda a derecha no por mala ganancia, sino porque la cámara tarda en ver lo que el carro ya hizo y los motores tienen zona muerta. Un control continuo no se arregla con ese retraso; uno por pulsos (girar, parar, esperar a la cámara, decidir) sí.
2. *Girar en el sitio pide más fuerza que avanzar*  
   Con la misma orden el carro avanzaba pero solo zumbaba al girar. La fuerza mínima para girar es mayor, y la rampa de aceleración del firmware se come los pulsos cortos.
3. *Confirmar qué es "la pelota" antes de activar el carro*  
   Con un rango de color muy amplio, el carro persiguió un zapato. Enseñar el color con un clic, revisar la máscara y filtrar por tamaño y forma evitó los falsos positivos.
4. *El cableado también cuenta como código*  
   Motores soldados en espejo hacían parecer que el "frente" y el sentido de giro estaban invertidos. Antes de cambiar el programa, verificar la parte física.
5. *Las distancias en píxeles dependen de la cámara*  
   Al cambiar de cámara hay que reajustar radios de rodeo y de esquiva, y volver a calibrar el frente y el color. También conviene probar con la cámara de la competencia lo antes posible.
6. *Guardar una versión que funciona antes de mejorar*  
   Cuando una mejora empeoró el comportamiento, volver a los valores originales ahorró tiempo.

<br>

## Reflexión individual
**ANDY** <br>
Con este proyecto aprendí mucho más de lo que esperaba sobre cómo se arma un carro desde cero. Aprendí a soldar con el cautín y cómo se conectan y trabajan en conjunto todos los componentes: el ESP32, el driver de motores, los motores y la alimentación. Antes veía cada pieza por separado; ahora entiendo cómo se comunican entre sí y por qué cada conexión importa.
<br>
Lo que más me dejó claro la importancia de cuidar los detalles fue un error de soldadura. Al soldar los cables de los motores al revés se invirtió la polaridad, y eso hizo que el carro girara hacia el lado contrario y que pareciera que su "frente" estaba al revés. Pasé tiempo pensando que era un problema del programa. Aprendí que un detalle físico puede cambiar todo el comportamiento y que conviene revisar primero lo físico antes de culpar al código. También aprendí que ese tipo de error se puede corregir de varias formas más sencillas que rehacer todo: volver a soldar o invertir el sentido del motor desde la programación.
<br>
Entendí también por qué la programación es tan importante: el carro solo obedece, y todo lo que "piensa" (ver la pelota, decidir hacia dónde ir, esquivar al rival) lo decide el programa de la computadora. Ver cómo cada parámetro cambia lo que hace el carro me ayudó a entender cómo funciona un sistema que percibe y actúa.
<br>
Este proyecto lo desarrollé con apoyo de Claude, una herramienta de inteligencia artificial. Me ayudó a escribir el código y a resolver las fallas, y yo probé el carro, soldé, calibré y reporté lo que pasaba para ir corrigiendo. Por eso me comprometo a poder explicar con mis propias palabras cómo funciona cada parte, incluida la visión.
<br>
Si lo hiciera de nuevo, revisaría el cableado desde el principio, probaría los motores antes de armar todo y guardaría una versión que funcione antes de hacer cambios.

## Resultado Final

![Carro final](./img_proyecto_2/carro_con_aruco.jpeg){ width=60% } <br>
*Carro final con el marcador ID 2 montado* <br>

![Detección en pantalla](./img_proyecto_2/pantalla_deteccion.png){ width=70% } <br>
*Pantalla del programa: carro, pelota, portería y objetivo detectados* <br>
