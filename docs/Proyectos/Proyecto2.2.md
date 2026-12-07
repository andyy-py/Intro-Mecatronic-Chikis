
"""
Proyecto Final - Introducción a la Mecatrónica (Otoño 2026)
proyecto_final.py: la computadora piensa y el carro (ESP32) obedece.

Cámara -> detecta ArUco (carro y marcador objetivo) y pelota (roja o verde) redonda
       -> calcula errores -> 2 PID -> M,izq,der por Bluetooth (cada ciclo).

Niveles (teclas):
    1 = N1: ir al marcador ID_OBJETIVO y detenerse
    2 = N2: ir a la pelota, ponerse de frente y EMPUJARLA (sigue empujando)
    3 = N3: colocarse detrás de la pelota y empujarla a la portería
            (al empujar, igual que N2: de frente y con la pelota centrada)
    ESPACIO = PARO (manda S)      k = patear (manda K)
    clic derecho = marcar el centro de la portería
    clic izquierdo sobre la pelota = calibrar color, tamaño y forma automáticamente
                                     (reconoce solo si es roja o verde)
    c = cambiar la pelota entre ROJA y VERDE (cada color guarda su calibración)
    g = guardar calibración (calibracion.json)    p = imprimir parámetros
    q = salir (deja el carro detenido)

Distancias en CENTÍMETROS: el programa mide cuántos px es 1 cm con el tamaño
de nuestro marcador (MARCADOR_ANCHO_CM x MARCADOR_LARGO_CM), así que la
calibración sirve igual con la cámara de la competencia.

Todo lo que se calibra está en dos ventanas de deslizadores:
    "Controles: vision"  (IDs, HSV de la pelota, kernel, área mínima, forma)
    "Controles: control" (umbrales, distancias, ángulos, signo de giro, PID)
La calibración se carga sola al iniciar si existe calibracion.json.

Requisitos:
    pip install opencv-contrib-python numpy pyserial

Uso:
    python proyecto_final.py --puerto COM5
    python proyecto_final.py --puerto COM5 --fuente 192.168.1.50          # celular (DroidCam)
    python proyecto_final.py --puerto COM5 --fuente 192.168.1.50:8080     # celular (IP Webcam)
    python proyecto_final.py --puerto COM5 --fuente http://192.168.1.50:4747/video
    python proyecto_final.py --sin-bt        # prueba sin carro (no abre el puerto)

Cámara del celular (por Wi-Fi; la laptop y el celular en la MISMA red):
    DroidCam (Android/iPhone): puerto 4747  -> --fuente IP
    IP Webcam (Android):       puerto 8080  -> --fuente IP:8080
    Basta con la IP que muestra la app; el programa arma http://IP:puerto/video.
    Con una cámara en red, un hilo lee los cuadros sin parar y el control usa
    siempre el más reciente (si no, el video se va atrasando segundos).
"""
import argparse
import collections
import csv
import json
import math
import os
import re
import sys
import threading
import time
import traceback
from types import SimpleNamespace

import cv2
import numpy as np

try:
    import serial  # pyserial
except ImportError:
    serial = None

VENTANA = "Proyecto Final"
V_VIS = "Controles: vision"
V_CTL = "Controles: control"
V_MASC = "Mascara pelota"
ARCHIVO_CAL = "calibracion.json"
PUERTO_CELULAR = 4747       # DroidCam; IP Webcam usa 8080 (escríbelo como IP:8080)
ANCHO, ALTO = 640, 480

# Tamaño REAL del marcador de nuestro carro (solo la parte negra), en cm.
# Con él se calcula cuántos píxeles mide un centímetro en la cámara que sea,
# y todas las distancias se configuran en cm (sirven igual en otra cámara).
MARCADOR_ANCHO_CM = 7.2
MARCADOR_LARGO_CM = 7.2
ESCALA_INICIAL = 7.0        # px/cm que se usan hasta ver el marcador por primera vez

# (ventana, atributo, etiqueta, valor inicial, máximo, escala)
# El valor del deslizador es entero; el valor real = deslizador * escala.
PARAMS = [
    (V_VIS, "ID_CARRO",         "ID_CARRO (equipo 0-10)", 3,   20,   1),
    (V_VIS, "ID_OBJETIVO",      "ID_OBJETIVO (N1, 0-20)", 0,   20,   1),
    (V_VIS, "COLOR",            "COLOR (0=rojo 1=verde)", 1,   1,    1),
    (V_VIS, "H1_MAX",           "Rojo H1 max (0..x)",     10,  179,  1),
    (V_VIS, "H2_MIN",           "Rojo H2 min (x..179)",   170, 179,  1),
    (V_VIS, "S_MIN",            "Rojo S min",             120, 255,  1),
    (V_VIS, "V_MIN",            "Rojo V min",             70,  255,  1),
    (V_VIS, "VERDE_H_MIN",      "Verde H min",            35,  179,  1),
    (V_VIS, "VERDE_H_MAX",      "Verde H max",            85,  179,  1),
    (V_VIS, "VERDE_S_MIN",      "Verde S min",            80,  255,  1),
    (V_VIS, "VERDE_V_MIN",      "Verde V min",            50,  255,  1),
    (V_VIS, "CERRAR",           "Rellenar huecos px",     9,   31,   1),
    (V_VIS, "KERNEL",           "Kernel (limpieza)",      3,   15,   1),
    (V_VIS, "AREA_MIN_PELOTA",  "AREA_MIN_PELOTA px2",    150, 5000, 1),
    (V_VIS, "CIRC_MIN",         "Circularidad min (x0.01)", 75, 100, 0.01),
    (V_VIS, "RELLENO_MIN",      "Relleno circulo min (x0.01)", 70, 100, 0.01),
    # Distancias en CENTÍMETROS, medidas desde el CENTRO del marcador del carro.
    # Valores pensados para un carro de 21 x 20 cm y una pelota de ~5 cm.
    (V_CTL, "UMBRAL_LLEGADA_CM", "UMBRAL_LLEGADA cm",     15,  60,   1),
    (V_CTL, "UMBRAL_APROX_CM",  "UMBRAL_APROX cm",        18,  80,   1),
    (V_CTL, "D_APROX_CM",       "D_APROX cm (detras)",    20,  80,   1),
    (V_CTL, "R_EVITAR_CM",      "R_EVITAR cm",            15,  60,   1),
    (V_CTL, "R_RODEO_CM",       "R_RODEO cm",             22,  80,   1),
    (V_CTL, "GOL_RADIO_CM",     "GOL_RADIO cm",           8,   40,   1),
    (V_CTL, "ANG_PRIMERO_GIRA", "Gira primero > grados",  30,  180,  1),
    (V_CTL, "ANG_LLEGADA",      "Llegar de frente < grados", 8, 45,  1),
    (V_CTL, "VEL_EMPUJE",       "Vel. de empuje N2/N3 (0-255)", 150, 255, 1),
    (V_CTL, "ANG_EMPUJE",       "ANG_EMPUJE grados",      35,  180,  1),
    (V_CTL, "SIGNO_GIRO",       "SIGNO_GIRO (0=-1, 1=+1)", 0,  1,    1),
    (V_CTL, "GIRO_KP",          "Giro kp",                120, 400,  1),
    (V_CTL, "GIRO_KI",          "Giro ki (x0.01)",        0,   200,  0.01),
    (V_CTL, "GIRO_KD",          "Giro kd",                8,   100,  1),
    (V_CTL, "GIRO_LIM",         "Giro limite",            180, 255,  1),
    (V_CTL, "AVANCE_KP",        "Avance kp por cm (x0.1)", 60, 300,  0.1),
    (V_CTL, "AVANCE_KI",        "Avance ki (x0.01)",      0,   200,  0.01),
    (V_CTL, "AVANCE_KD",        "Avance kd (x0.01)",      0,   200,  0.01),
    (V_CTL, "AVANCE_LIM",       "Avance limite",          200, 255,  1),
]

C = SimpleNamespace()      # configuración vigente (la actualizan los deslizadores)
DEBUG = {"A": None, "W": None, "E": None}   # puntos auxiliares de N3 (para dibujar)


# ======================= Configuración / calibración =====================
def _aplicar(valores):
    """Pasa valores crudos de deslizador (dict atributo->int) a C."""
    for _, attr, _, _, _, escala in PARAMS:
        setattr(C, attr, valores[attr] * escala)
    for attr in ("ID_CARRO", "ID_OBJETIVO", "COLOR", "H1_MAX", "H2_MIN", "S_MIN", "V_MIN",
                 "VERDE_H_MIN", "VERDE_H_MAX", "VERDE_S_MIN", "VERDE_V_MIN",
                 "AREA_MIN_PELOTA", "KERNEL", "CERRAR"):
        setattr(C, attr, int(getattr(C, attr)))
    C.KERNEL = max(1, C.KERNEL) | 1                      # impar y >= 1
    C.CERRAR = max(1, C.CERRAR) | 1
    C.NOMBRE_COLOR = "verde" if C.COLOR else "roja"
    C.SIGNO_GIRO = 1 if valores["SIGNO_GIRO"] else -1
    # UMBRAL_APROX debe ser mayor que UMBRAL_LLEGADA (si no, nunca pasa a EMPUJAR)
    C.APROX_CORREGIDO = C.UMBRAL_APROX_CM <= C.UMBRAL_LLEGADA_CM
    if C.APROX_CORREGIDO:
        C.UMBRAL_APROX_CM = C.UMBRAL_LLEGADA_CM + 1


ESCALA = {"px_cm": ESCALA_INICIAL, "medida": False}


def actualizar_escala(esquinas):
    """px por cm a partir del área de NUESTRO marcador en la imagen (suavizado).
    Usa el área y no un lado, así no importa cómo esté girado el marcador."""
    pts = esquinas.get(C.ID_CARRO)
    if pts is None:
        return                                            # se queda la última medida
    area_px = abs(cv2.contourArea(pts.astype(np.float32)))
    if area_px < 20:
        return
    px_cm = math.sqrt(area_px / (MARCADOR_ANCHO_CM * MARCADOR_LARGO_CM))
    if ESCALA["medida"]:
        ESCALA["px_cm"] = 0.9 * ESCALA["px_cm"] + 0.1 * px_cm
    else:
        ESCALA["px_cm"], ESCALA["medida"] = px_cm, True


def convertir_distancias():
    """Pasa las distancias de cm (deslizadores) a px (lo que usa el control)."""
    k = ESCALA["px_cm"]
    C.ESCALA = k
    for nombre in ("UMBRAL_LLEGADA", "UMBRAL_APROX", "D_APROX", "R_EVITAR",
                   "R_RODEO", "GOL_RADIO"):
        setattr(C, nombre, getattr(C, nombre + "_CM") * k)


def valores_por_defecto():
    return {attr: ini for _, attr, _, ini, _, _ in PARAMS}


def cargar_calibracion():
    valores = valores_por_defecto()
    if os.path.exists(ARCHIVO_CAL):
        try:
            with open(ARCHIVO_CAL, encoding="utf-8") as f:
                for k, v in json.load(f).items():
                    if k in valores:
                        valores[k] = int(v)
            print(f"Calibración cargada de {ARCHIVO_CAL}")
        except (OSError, ValueError) as e:
            print(f"No se pudo leer {ARCHIVO_CAL}: {e}")
    return valores


def nada(_):
    pass


def crear_controles(valores):
    cuenta = {}
    for ventana, attr, etiqueta, _, maximo, _ in PARAMS:
        if ventana not in cuenta:
            cv2.namedWindow(ventana, cv2.WINDOW_NORMAL)
            cuenta[ventana] = 0
        inicial = max(0, min(maximo, valores[attr]))
        cv2.createTrackbar(etiqueta, ventana, inicial, maximo, nada)
        cuenta[ventana] += 1
    for ventana, n in cuenta.items():
        cv2.resizeWindow(ventana, 460, min(55 * n, 850))


def leer_deslizadores():
    return {attr: cv2.getTrackbarPos(etiqueta, ventana)
            for ventana, attr, etiqueta, _, _, _ in PARAMS}


def guardar_calibracion(valores):
    with open(ARCHIVO_CAL, "w", encoding="utf-8") as f:
        json.dump(valores, f, indent=2)
    print(f"Calibración guardada en {ARCHIVO_CAL}")


# ============================ Utilidades =================================
def norm_ang(a):
    """Normaliza un ángulo a [-pi, pi]."""
    return math.atan2(math.sin(a), math.cos(a))


def lim(x, tope=255):
    return int(max(-tope, min(tope, round(x))))


def dist(p, q):
    return math.hypot(p[0] - q[0], p[1] - q[1])


def dist_punto_segmento(p, a, b):
    dx, dy = b[0] - a[0], b[1] - a[1]
    l2 = dx * dx + dy * dy
    if l2 == 0:
        return dist(p, a)
    t = max(0.0, min(1.0, ((p[0] - a[0]) * dx + (p[1] - a[1]) * dy) / l2))
    return dist(p, (a[0] + t * dx, a[1] + t * dy))


class PID:
    def __init__(self, kp, ki, kd, limite, limite_integral=100.0):
        self.kp, self.ki, self.kd = kp, ki, kd
        self.limite = limite
        self.limite_integral = limite_integral
        self.reiniciar()

    def reiniciar(self):
        self.integral = 0.0
        self.error_anterior = None
        self.t_anterior = time.time()

    def calcular(self, error):
        t = time.time()
        dt = max(t - self.t_anterior, 1e-3)              # dt real
        self.t_anterior = t
        self.integral += error * dt
        L = self.limite_integral                          # anti-windup
        self.integral = max(-L, min(L, self.integral))
        if self.error_anterior is None:                   # 1er ciclo: sin tirón
            self.error_anterior = error
        derivada = (error - self.error_anterior) / dt
        self.error_anterior = error
        u = self.kp * error + self.ki * self.integral + self.kd * derivada
        return max(-self.limite, min(self.limite, u))

    def actualizar_ganancias(self, kp, ki, kd, limite):
        self.kp, self.ki, self.kd, self.limite = kp, ki, kd, limite


# ============================ Percepción =================================
def crear_detector(nombre_dict):
    """Compatible con OpenCV >= 4.7 y versiones anteriores."""
    if not hasattr(cv2.aruco, nombre_dict):
        sys.exit(f"Diccionario desconocido: {nombre_dict}")
    dic = cv2.aruco.getPredefinedDictionary(getattr(cv2.aruco, nombre_dict))
    if hasattr(cv2.aruco, "ArucoDetector"):
        det = cv2.aruco.ArucoDetector(dic, cv2.aruco.DetectorParameters())
        return lambda g: det.detectMarkers(g)
    params = cv2.aruco.DetectorParameters_create()
    return lambda g: cv2.aruco.detectMarkers(g, dic, parameters=params)


def detectar_poses(frame, detector):
    """Devuelve (poses, esquinas).
    poses[id] = ((cx, cy), heading_rad); heading: 0 = derecha, -90° = arriba.
    esquinas[id] = 4 puntos TL, TR, BR, BL (para dibujar)."""
    gris = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    esquinas_det, ids, _ = detector(gris)
    poses, esquinas = {}, {}
    if ids is not None:
        for c, id_ in zip(esquinas_det, ids.flatten()):
            pts = c.reshape(4, 2)                         # TL, TR, BR, BL
            centro = pts.mean(axis=0)
            frente = (pts[0] + pts[1]) / 2
            heading = math.atan2(frente[1] - centro[1], frente[0] - centro[0])
            poses[int(id_)] = ((float(centro[0]), float(centro[1])), heading)
            esquinas[int(id_)] = pts
    return poses, esquinas


def forma_redonda(c):
    """Qué tan circular es un contorno. Devuelve (circularidad, relleno, centro, radio).
    circularidad = 4*pi*área / perímetro² del contorno convexo (círculo = 1, cuadrado = 0.79)
    relleno      = área / área del círculo mínimo que lo encierra (círculo ~ 1,
                   cuadrado = 0.64, rectángulo 2:1 = 0.51, línea ~ 0).
    Las dos usan el contorno convexo: así los huequitos del borde (pelota impresa
    en 3D, brillos) no la hacen parecer menos redonda."""
    casco = cv2.convexHull(c)                             # quita bordes dentados
    area = cv2.contourArea(casco)
    per = cv2.arcLength(casco, True)
    circ = 4 * math.pi * area / (per * per) if per > 0 else 0.0
    (x, y), r = cv2.minEnclosingCircle(c)
    relleno = area / (math.pi * r * r) if r > 0 else 0.0
    return min(circ, 1.0), min(relleno, 1.0), (x, y), r


def mascara_color(frame, cerrar=None):
    """Máscara blanca donde está el color de la pelota (rojo o verde, según C.COLOR).
    Orden de limpieza pensado para pelotas con huecos (impresas en 3D):
      1) CERRAR rellena los huequitos y une los pedazos de la pelota,
      2) KERNEL (apertura) quita después los puntitos sueltos del fondo.
    Si se abriera primero, la apertura se comería la red de plástico entre huecos."""
    hsv = cv2.cvtColor(cv2.GaussianBlur(frame, (5, 5), 0), cv2.COLOR_BGR2HSV)
    if C.COLOR == 1:                                      # verde: un solo rango
        mascara = cv2.inRange(hsv, np.array((C.VERDE_H_MIN, C.VERDE_S_MIN, C.VERDE_V_MIN)),
                              np.array((C.VERDE_H_MAX, 255, 255)))
    else:                                                 # rojo: dos rangos
        m1 = cv2.inRange(hsv, np.array((0, C.S_MIN, C.V_MIN)),
                         np.array((C.H1_MAX, 255, 255)))
        m2 = cv2.inRange(hsv, np.array((C.H2_MIN, C.S_MIN, C.V_MIN)),
                         np.array((179, 255, 255)))
        mascara = m1 | m2
    n = cerrar or C.CERRAR
    kc = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (n, n))
    mascara = cv2.morphologyEx(mascara, cv2.MORPH_CLOSE, kc)   # 1) rellenar huecos
    ko = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (C.KERNEL, C.KERNEL))
    return cv2.morphologyEx(mascara, cv2.MORPH_OPEN, ko)       # 2) quitar ruido


def calibrar_pelota(frame, pt):
    """Clic izquierdo sobre la pelota: reconoce si es roja o verde, mide su color
    alrededor del clic y, con ese color, su tamaño y su forma.
    Devuelve (dict atributo->valor de deslizador, mensaje)."""
    x, y = int(pt[0]), int(pt[1])
    hsv = cv2.cvtColor(cv2.GaussianBlur(frame, (5, 5), 0), cv2.COLOR_BGR2HSV)
    r = 10
    parche = hsv[max(0, y - r):y + r + 1, max(0, x - r):x + r + 1].reshape(-1, 3).astype(float)
    if len(parche) == 0:
        return None, "Clic fuera de la imagen"
    clip = lambda val, lo, hi: int(max(lo, min(hi, round(val))))

    # Matiz "continuo": el rojo queda alrededor de 0 (de -90 a 90)
    h = np.where(parche[:, 0] > 90, parche[:, 0] - 180, parche[:, 0])
    color = parche[:, 1] > 50                             # ignora huecos/fondo grisáceo
    if color.sum() < len(parche) * 0.25:
        return None, "Ahi no hay color: haz clic en el centro de la pelota"
    h_med = np.median(h[color])
    if abs(h_med) <= 20:
        es_verde = False
    elif 30 <= h_med <= 95:
        es_verde = True
    else:
        return None, f"No es rojo ni verde (matiz {h_med:.0f}): haz clic en la pelota"

    # Solo los píxeles de la pelota (mismo matiz): fuera huecos, fondo y sombras raras
    de_pelota = color & (np.abs(h - h_med) < 15)
    hp, sp, vp = h[de_pelota], parche[de_pelota, 1], parche[de_pelota, 2]
    s_min = clip(np.percentile(sp, 10) * 0.6, 50, 200)
    v_min = clip(np.percentile(vp, 10) * 0.45, 30, 200)
    if es_verde:
        nuevo = {"COLOR": 1,
                 "VERDE_H_MIN": clip(np.percentile(hp, 5) - 8, 25, 90),
                 "VERDE_H_MAX": clip(np.percentile(hp, 95) + 8, 40, 100),
                 "VERDE_S_MIN": s_min, "VERDE_V_MIN": v_min}
    else:
        nuevo = {"COLOR": 0,
                 "H1_MAX": clip(max(np.percentile(hp, 95), 0) + 6, 4, 30),
                 "H2_MIN": clip(180 + min(np.percentile(hp, 5), 0) - 6, 150, 176),
                 "S_MIN": s_min, "V_MIN": v_min}
    for attr, val in nuevo.items():                       # probar el color nuevo
        setattr(C, attr, val)

    # Con el color nuevo, ¿qué mancha contiene el clic? -> tamaño y forma reales
    cerrar = max(C.CERRAR, 9)
    cnts, _ = cv2.findContours(mascara_color(frame, cerrar), cv2.RETR_EXTERNAL,
                               cv2.CHAIN_APPROX_SIMPLE)
    dentro = [c for c in cnts if cv2.pointPolygonTest(c, (float(x), float(y)), False) >= 0]
    nombre = "verde" if es_verde else "roja"
    if not dentro:
        return nuevo, f"Color {nombre} calibrado (no encontre la silueta: sube Rellenar huecos)"
    c = max(dentro, key=cv2.contourArea)
    circ, relleno, _, radio = forma_redonda(c)
    area_circulo = math.pi * radio * radio
    nuevo["AREA_MIN_PELOTA"] = clip(area_circulo * 0.3, 30, 5000)  # aguanta que la tapen
    nuevo["CIRC_MIN"] = clip(circ * 100 - 12, 50, 80)
    nuevo["RELLENO_MIN"] = clip(relleno * 100 - 12, 45, 75)
    # Rellenar huecos proporcional al tamaño de la pelota (~1/6 del diámetro)
    nuevo["CERRAR"] = clip(2 * radio / 6, 5, 21) | 1
    msg = (f"Pelota {nombre} calibrada: diametro ~{2 * radio:.0f}px c={circ:.2f} "
           f"r={relleno:.2f}  (g = guardar)")
    if circ < 0.7 or relleno < 0.6:
        msg += "  !! se ve poco redonda: sube Rellenar huecos"
    return nuevo, msg


def detectar_pelota(frame):
    """Busca la pelota: rojo Y redondo.
    Devuelve (centro | None, contorno | None, máscara limpia, candidatos).
    candidatos = [(contorno, circularidad, relleno, aceptado)] de todos los objetos
    rojos con área suficiente (para dibujar por qué se rechazó cada uno)."""
    mascara = mascara_color(frame)
    cnts, _ = cv2.findContours(mascara, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

    candidatos, mejor, area_mejor = [], None, 0
    for c in cnts:
        area = cv2.contourArea(c)
        if area < C.AREA_MIN_PELOTA:
            continue                                      # ruido: ni se dibuja
        circ, relleno, _, _ = forma_redonda(c)
        redondo = circ >= C.CIRC_MIN and relleno >= C.RELLENO_MIN
        candidatos.append([c, circ, relleno, False])
        if redondo and area > area_mejor:                 # el redondo más grande
            mejor, area_mejor = len(candidatos) - 1, area
    if mejor is None:
        return None, None, mascara, candidatos
    candidatos[mejor][3] = True
    c = candidatos[mejor][0]
    M = cv2.moments(c)
    if M["m00"] == 0:
        return None, None, mascara, candidatos
    return (M["m10"] / M["m00"], M["m01"] / M["m00"]), c, mascara, candidatos


# ============================== Control ==================================
def calcular_errores(pose_carro, p_obj):
    (cx, cy), heading = pose_carro
    ang_obj = math.atan2(p_obj[1] - cy, p_obj[0] - cx)
    e_ang = norm_ang(ang_obj - heading)
    e_dist = math.hypot(p_obj[0] - cx, p_obj[1] - cy)
    return e_dist, e_ang


def paso_control(pose_carro, p_obj, pid_giro, pid_avance, empujar=False,
                 de_paso=False, v_max=None):
    """Llegar al objetivo DE FRENTE, no solo tocarlo.
    - Solo se da por llegado si está cerca (UMBRAL_LLEGADA) Y apuntando al
      objetivo con menos de ANG_LLEGADA grados de error.
    - Lejos, puede avanzar con hasta ANG_PRIMERO_GIRA de error (curva suave).
      Al acercarse, ese margen se va cerrando hasta ANG_LLEGADA: así llega
      alineado y empuja con el centro del frente, no con una esquina.
    - Si ya está a distancia pero chueco, se queda en su lugar girando hasta
      quedar de frente.
    - empujar=True (nivel 2): al llegar de frente NO se detiene; sigue avanzando
      a VEL_EMPUJE corrigiendo la dirección para mantener la pelota al centro.
    - de_paso=True (puntos A y W del nivel 3): es solo un punto por donde pasar,
      no hay que "llegar de frente". Se considera alcanzado a 4 cm y la máquina
      de estados decide el siguiente objetivo.
    - v_max: tope de velocidad de avance (al empujar en el nivel 3)."""
    e_dist, e_ang = calcular_errores(pose_carro, p_obj)
    ang_llegada = math.radians(C.ANG_LLEGADA)
    if de_paso:
        if e_dist < 4 * C.ESCALA:
            pid_avance.reiniciar()
            return 0, 0, e_dist, e_ang
        umbral = 4 * C.ESCALA
    else:
        umbral = C.UMBRAL_LLEGADA
    if not de_paso and e_dist < umbral and abs(e_ang) <= ang_llegada:
        if not empujar:
            pid_giro.reiniciar()                          # llegó, de frente: alto
            pid_avance.reiniciar()
            return 0, 0, e_dist, e_ang
        # Pegado a la pelota y de frente: empujarla, corrigiendo para no perderla
        w = C.SIGNO_GIRO * pid_giro.calcular(e_ang)
        v = C.VEL_EMPUJE
        return lim(v - w), lim(v + w), e_dist, e_ang
    w = C.SIGNO_GIRO * pid_giro.calcular(e_ang)
    v = pid_avance.calcular(e_dist / C.ESCALA)            # en cm: igual en cualquier cámara

    # Margen de ángulo para avanzar: ANG_PRIMERO_GIRA lejos, ANG_LLEGADA al llegar
    ang_lejos = max(math.radians(C.ANG_PRIMERO_GIRA), ang_llegada)
    cerca = 2.5 * umbral                                 # desde aquí se va cerrando
    if de_paso or e_dist >= cerca:
        margen = ang_lejos
    else:
        f = max(0.0, (e_dist - umbral) / max(cerca - umbral, 1e-6))
        margen = ang_llegada + f * (ang_lejos - ang_llegada)
    # Avance suave: de frente avanza completo; con error = margen ya solo gira
    v *= max(0.0, 1.0 - abs(e_ang) / max(margen, 1e-3))
    if not de_paso and e_dist < umbral:
        v = 0                                             # ya está ahí: solo alinearse
    if v_max is not None:
        v = min(v, v_max)
    return lim(v - w), lim(v + w), e_dist, e_ang


def punto_aproximacion(bola, porteria, d=None):
    d = C.D_APROX if d is None else d
    bx, by = bola
    gx, gy = porteria
    n = math.hypot(gx - bx, gy - by) or 1.0
    ux, uy = (gx - bx) / n, (gy - by) / n                 # pelota -> portería
    return (bx - d * ux, by - d * uy)                     # detrás de la pelota


def punto_con_rodeo(carro, bola, A, porteria):
    DEBUG["W"] = None
    if dist_punto_segmento(bola, carro, A) >= C.R_EVITAR:
        return A                                          # camino libre
    n = math.hypot(porteria[0] - bola[0], porteria[1] - bola[1]) or 1.0
    ux, uy = (porteria[0] - bola[0]) / n, (porteria[1] - bola[1]) / n
    px, py = -uy, ux                                      # perpendicular
    lado = 1 if ((carro[0] - bola[0]) * px + (carro[1] - bola[1]) * py) >= 0 else -1
    W = (bola[0] + lado * px * C.R_RODEO, bola[1] + lado * py * C.R_RODEO)
    if dist(carro, W) < C.UMBRAL_APROX:
        return A                                          # ya rodeó: sigue a A
    DEBUG["W"] = W
    return W                                              # primero rodea


def objetivo_n3(estado, carro, bola, porteria):
    """Nivel 3 por pasos (cada paso se compromete hasta cumplirse):
      APROXIMAR -> decide: si el camino a A está libre va a A, si no, RODEAR.
      RODEAR    -> va al punto W (a un lado de la pelota) hasta llegar a él.
      IR_A      -> ya rodeó: va directo a A (detrás de la pelota).
      EMPUJAR   -> va hacia E (más allá de la pelota, en la línea a la portería).
    Entrar a EMPUJAR exige estar cerca de A y BIEN alineado (ANG_EMPUJE / 2);
    salir solo si se desalinea más que ANG_EMPUJE (histéresis: no titubea)."""
    if dist(bola, porteria) < C.GOL_RADIO:
        return None, estado                               # ¡gol! alto
    A = punto_aproximacion(bola, porteria)
    DEBUG["A"] = A
    ang_cb = math.atan2(bola[1] - carro[1], bola[0] - carro[0])
    ang_bg = math.atan2(porteria[1] - bola[1], porteria[0] - bola[0])
    desvio = abs(norm_ang(ang_cb - ang_bg))               # 0 = carro justo detrás
    E = punto_aproximacion(bola, porteria, -C.D_APROX)    # más allá de la pelota

    if estado == "EMPUJAR":
        if desvio <= math.radians(C.ANG_EMPUJE):
            DEBUG["E"] = E
            return E, estado                              # sigue empujando
        estado = "APROXIMAR"                              # perdió la línea
    if dist(carro, A) < C.UMBRAL_APROX and desvio <= math.radians(C.ANG_EMPUJE) / 2:
        DEBUG["E"] = E
        return E, "EMPUJAR"                               # detrás y alineado

    libre = dist_punto_segmento(bola, carro, A) >= C.R_EVITAR
    if estado == "IR_A":
        # Ya rodeó. Solo regresa a APROXIMAR si la pelota se movió y quedó
        # claramente en medio del camino.
        if dist_punto_segmento(bola, carro, A) >= 0.6 * C.R_EVITAR:
            return A, estado
        estado = "APROXIMAR"
    if estado == "APROXIMAR":
        if libre:
            return A, estado
        estado = "RODEAR"
    # RODEAR: W a un lado de la pelota (del lado donde ya está el carro)
    n = math.hypot(porteria[0] - bola[0], porteria[1] - bola[1]) or 1.0
    ux, uy = (porteria[0] - bola[0]) / n, (porteria[1] - bola[1]) / n
    px, py = -uy, ux
    lado = 1 if ((carro[0] - bola[0]) * px + (carro[1] - bola[1]) * py) >= 0 else -1
    W = (bola[0] + lado * px * C.R_RODEO, bola[1] + lado * py * C.R_RODEO)
    if dist(carro, W) < 6 * C.ESCALA:
        return A, "IR_A"                                  # ya rodeó: ahora a A
    DEBUG["W"] = W
    return W, "RODEAR"


def elegir_objetivo(modo, estado, pose_carro, poses, bola, porteria):
    """Devuelve (punto objetivo | None, estado). None = alto."""
    DEBUG["A"] = DEBUG["W"] = DEBUG["E"] = None
    if modo == "1":                                       # N1: ir al marcador
        if C.ID_OBJETIVO != C.ID_CARRO and C.ID_OBJETIVO in poses:
            return poses[C.ID_OBJETIVO][0], estado
        return None, estado
    if modo == "2":                                       # N2: ir a la pelota
        return bola, estado
    if modo == "3" and bola and porteria:                 # N3: anotar
        return objetivo_n3(estado, pose_carro[0], bola, porteria)
    return None, estado


# ============================== Bluetooth ================================
def puertos_disponibles():
    """Texto con los puertos COM que existen ahora (para el mensaje de error)."""
    try:
        from serial.tools import list_ports
        lista = sorted(list_ports.comports(), key=lambda p: p.device)
    except Exception:
        lista = []
    if not lista:
        return ("No hay NINGUN puerto COM. Empareja el carro por Bluetooth (encendido)\n"
                "y revisa: Configuracion > Bluetooth > Mas opciones de Bluetooth > Puertos COM.")
    txt = "Puertos que existen ahora:\n"
    for p in lista:
        bt = "  <- Bluetooth" if "bluetooth" in (p.description or "").lower() else ""
        txt += f"   {p.device:7} {p.description}{bt}\n"
    txt += ("Usa el SALIENTE del carro. Para saber cual es: Configuracion > Bluetooth >\n"
            "Mas opciones de Bluetooth > pestana Puertos COM (Direccion: Saliente).")
    return txt


class Enlace:
    """Envía los comandos al carro desde un HILO APARTE.
    - El ciclo principal nunca se congela esperando al Bluetooth (antes, con la
      conexión fallando, cada write bloqueaba hasta 0.2 s y la imagen se trababa).
    - Solo se envía el comando M más reciente (los viejos ya no sirven);
      S y K nunca se descartan.
    - Si la conexión se cae (p. ej. el ESP32 se reinició), reintenta abrir el
      puerto cada 2 s. Al reconectar, el programa pasa a PARO por seguridad."""

    def __init__(self, puerto, simulado):
        self.puerto = puerto
        self.ser = None
        self.error = ""
        self.simulado = simulado
        self.conectado = False
        self.reconexiones = 0
        self.lentos = 0                                   # envíos que tardaron demasiado
        self._lento_desde = None
        self._ultimo_m = None
        self._urgentes = collections.deque()
        self._cond = threading.Condition()
        self._vivo = True
        self._hilo = None
        if simulado:
            return
        if serial is None:
            sys.exit("Falta pyserial: pip install pyserial (o usa --sin-bt)")
        try:
            self.ser = self._abrir()
        except Exception as e:
            sys.exit(f"No se pudo abrir {puerto}: {e}\n\n" + puertos_disponibles())
        self.conectado = True
        self._hilo = threading.Thread(target=self._enviar, daemon=True)
        self._hilo.start()

    def _abrir(self):
        return serial.Serial(self.puerto, 115200, timeout=0, write_timeout=0.5)

    def write(self, datos):
        """No bloquea: deja el comando para que el hilo lo envíe."""
        if self.simulado:
            return
        with self._cond:
            if datos.startswith(b"M,"):
                self._ultimo_m = datos                    # reemplaza al anterior
            else:
                self._urgentes.append(datos)              # S, K: siempre se mandan
            self._cond.notify()

    def _reconectar(self):
        try:
            ser = self._abrir()
        except Exception as e:
            self.error = f"desconectado, reintentando... ({str(e)[:60]})"
            time.sleep(2)
            return
        with self._cond:                                  # lo pendiente ya es viejo
            self._ultimo_m = None
            self._urgentes.clear()
        self.ser = ser
        self.conectado, self.error = True, ""
        self.reconexiones += 1
        print(f"Bluetooth reconectado ({self.puerto}).")

    def _enviar(self):
        while self._vivo:
            if self.ser is None:
                self._reconectar()
                continue
            with self._cond:
                self._cond.wait_for(lambda: self._urgentes or self._ultimo_m
                                    or not self._vivo, timeout=0.5)
                if not self._vivo:
                    break
                if self._urgentes:
                    datos = self._urgentes.popleft()
                elif self._ultimo_m:
                    datos, self._ultimo_m = self._ultimo_m, None
                else:
                    continue
            try:
                self.ser.write(datos)
                self.error = ""
                self._lento_desde = None
                continue
            except Exception as e:
                es_lento = type(e).__name__ == "SerialTimeoutException"
                if es_lento:
                    # Un envío lento NO es una desconexión: el Bluetooth de la
                    # laptop a veces se atrasa (sobre todo si comparte antena con
                    # el Wi-Fi de la cámara). Se descarta ese comando y se sigue.
                    # Solo si lleva 3 s seguidos sin poder enviar, se reconecta.
                    ahora = time.time()
                    if self._lento_desde is None:
                        self._lento_desde = ahora
                    self.lentos += 1
                    if ahora - self._lento_desde < 3.0:
                        self.error = f"envio lento ({self.lentos} comandos descartados)"
                        continue
                    self._lento_desde = None
                if self.conectado:
                    print(f"Bluetooth caido: {e}")
                self.error = str(e)[:80]
                self.conectado = False
                try:
                    self.ser.close()
                except Exception:
                    pass
                self.ser = None

    def cerrar(self):
        """Detiene el hilo y manda S directamente antes de cerrar."""
        self._vivo = False
        with self._cond:
            self._cond.notify_all()
        if self._hilo is not None:
            self._hilo.join(timeout=1.5)
        if self.ser is not None:
            try:
                self.ser.write(b"S\n")
                self.ser.flush()
            except Exception:
                pass
            self.ser.close()


# ============================== Dibujo ===================================
def texto(img, t, pos, escala=0.55, color=(255, 255, 255), grosor=1):
    cv2.putText(img, t, pos, cv2.FONT_HERSHEY_SIMPLEX, escala, (0, 0, 0), grosor + 3)
    cv2.putText(img, t, pos, cv2.FONT_HERSHEY_SIMPLEX, escala, color, grosor)


def entero(p):
    return (int(round(p[0])), int(round(p[1])))


def linea_punteada(img, p1, p2, color, paso=8):
    p1, p2 = np.array(p1, float), np.array(p2, float)
    largo = np.linalg.norm(p2 - p1)
    if largo == 0:
        return
    d = (p2 - p1) / largo
    for t in np.arange(0, largo, paso * 2):
        a, b = p1 + d * t, p1 + d * min(t + paso, largo)
        cv2.line(img, entero(a), entero(b), color, 1)


def dibujar_carro(img, pts, heading):
    """Elementos de dirección: esquinas, centro, frente, línea, arco y heading."""
    tl, tr, br, bl = pts
    centro = pts.mean(axis=0)
    frente = (tl + tr) / 2
    cv2.polylines(img, [pts.astype(int)], True, (0, 255, 255), 2)
    for nombre, p, off in [("TL", tl, (-30, -8)), ("TR", tr, (8, -8)),
                           ("BR", br, (8, 18)), ("BL", bl, (-32, 18))]:
        cv2.circle(img, entero(p), 5, (0, 0, 255), -1)
        texto(img, nombre, (int(p[0]) + off[0], int(p[1]) + off[1]), 0.5)
    c, f = entero(centro), entero(frente)
    r = max(int(np.linalg.norm(frente - centro) * 0.6), 15)
    linea_punteada(img, c, (c[0] + r + 40, c[1]), (160, 160, 160))   # referencia 0°
    cv2.line(img, c, f, (200, 150, 255), 3)
    grados = math.degrees(heading)
    cv2.ellipse(img, c, (r, r), 0, min(0, grados), max(0, grados), (255, 100, 0), 2)
    cv2.circle(img, c, 6, (200, 80, 0), -1)
    cv2.circle(img, f, 6, (80, 140, 90), -1)
    texto(img, f"heading {grados:.0f}", (c[0] + r + 6, c[1] - 6), 0.5)


def dibujar_todo(img, poses, esquinas, bola, cnt, porteria, p_obj, pose_carro,
                 candidatos=()):
    # Marcadores
    for id_, pts in esquinas.items():
        if id_ == C.ID_CARRO:
            dibujar_carro(img, pts, poses[id_][1])
            texto(img, f"CARRO (ID {id_})", (int(pts[:, 0].min()), int(pts[:, 1].min()) - 24),
                  0.55, (0, 255, 255))
        else:
            es_obj = id_ == C.ID_OBJETIVO
            cv2.polylines(img, [pts.astype(int)], True,
                          (0, 200, 0) if es_obj else (150, 150, 150), 2)
            texto(img, f"ID {id_}" + (" objetivo" if es_obj else ""),
                  (int(pts[0][0]), int(pts[0][1]) - 8), 0.5)
    # Objetos rojos que NO son la pelota: gris, con sus números de forma
    for c, circ, relleno, aceptado in candidatos:
        if aceptado:
            continue
        cv2.drawContours(img, [c], -1, (140, 140, 140), 1)
        x, y, w, h = cv2.boundingRect(c)
        texto(img, f"no redondo c={circ:.2f} r={relleno:.2f}", (x, y - 6), 0.4,
              (170, 170, 170))
    # Pelota
    if bola is not None:
        cv2.drawContours(img, [cnt], -1, (0, 255, 0), 2)
        cv2.circle(img, entero(bola), 5, (0, 0, 255), -1)
        circ, relleno = next((ci, re) for c, ci, re, ok in candidatos if ok)
        texto(img, f"pelota {C.NOMBRE_COLOR} c={circ:.2f} r={relleno:.2f}",
              (int(bola[0]) + 8, int(bola[1]) - 8), 0.5, (0, 255, 0))
    # Portería
    if porteria is not None:
        cv2.circle(img, entero(porteria), int(C.GOL_RADIO), (255, 200, 0), 2)
        cv2.drawMarker(img, entero(porteria), (255, 200, 0), cv2.MARKER_CROSS, 16, 2)
        texto(img, "porteria", (int(porteria[0]) + 8, int(porteria[1]) - 8), 0.5, (255, 200, 0))
    # Puntos auxiliares de N3
    if DEBUG["A"] is not None:
        cv2.circle(img, entero(DEBUG["A"]), 6, (255, 255, 0), 2)
        texto(img, "A", (int(DEBUG["A"][0]) + 8, int(DEBUG["A"][1])), 0.5, (255, 255, 0))
    if DEBUG["E"] is not None:
        cv2.circle(img, entero(DEBUG["E"]), 6, (0, 255, 0), 2)
        texto(img, "E", (int(DEBUG["E"][0]) + 8, int(DEBUG["E"][1])), 0.5, (0, 255, 0))
    if DEBUG["W"] is not None:
        cv2.circle(img, entero(DEBUG["W"]), 6, (0, 140, 255), 2)
        texto(img, "W", (int(DEBUG["W"][0]) + 8, int(DEBUG["W"][1])), 0.5, (0, 140, 255))
    # Línea carro -> objetivo
    if p_obj is not None and pose_carro is not None:
        cv2.line(img, entero(pose_carro[0]), entero(p_obj), (255, 0, 255), 2)
        cv2.circle(img, entero(p_obj), 8, (255, 0, 255), 2)


# ============================== Principal ================================
def normalizar_fuente(fuente):
    """'0' -> 0 (cámara USB).  '192.168.1.50' o '192.168.1.50:8080' -> URL /video.
    Una URL completa (http://..., rtsp://...) se deja igual."""
    fuente = str(fuente).strip()
    if fuente.isdigit():
        return int(fuente)
    m = re.fullmatch(r"(\d{1,3}(?:\.\d{1,3}){3})(?::(\d+))?", fuente)
    if m:
        return f"http://{m.group(1)}:{m.group(2) or PUERTO_CELULAR}/video"
    return fuente


class CamaraEnRed:
    """Lee una cámara en red en un hilo aparte y guarda solo el cuadro más nuevo.
    read() espera un cuadro NUEVO (hasta 1 s); así el control nunca trabaja
    con imágenes atrasadas ni repite el mismo cuadro."""

    def __init__(self, cap):
        self.cap = cap
        self.cuadro = None
        self.numero = 0          # cuántos cuadros han llegado
        self.leido = 0           # último número entregado a read()
        self.vivo = True
        self.cond = threading.Condition()
        self.hilo = threading.Thread(target=self._leer, daemon=True)
        self.hilo.start()

    def _leer(self):
        while self.vivo:
            ok, f = self.cap.read()
            if not ok:
                break                              # se cayó la conexión
            with self.cond:
                self.cuadro = f
                self.numero += 1
                self.cond.notify_all()
        self.vivo = False
        with self.cond:
            self.cond.notify_all()

    def read(self):
        with self.cond:
            self.cond.wait_for(lambda: self.numero != self.leido or not self.vivo,
                               timeout=1.0)
            if self.numero == self.leido:          # no llegó nada nuevo
                return False, None
            self.leido = self.numero
            return True, self.cuadro

    def isOpened(self):
        return self.vivo

    def release(self):
        self.vivo = False
        self.hilo.join(timeout=2)
        self.cap.release()


def abrir_camara(fuente):
    """Prueba varios backends hasta recibir un cuadro (el primero puede tardar).
    Siempre devuelve algo con read()/release() (si no hubo imagen, uno cerrado)."""
    fuente = normalizar_fuente(fuente)
    en_red = not isinstance(fuente, int)
    if en_red:
        backends = [cv2.CAP_FFMPEG, cv2.CAP_ANY]           # URL de cámara en red
        print(f"Conectando a la cámara en red {fuente} ...")
    else:
        backends = ([cv2.CAP_DSHOW, cv2.CAP_MSMF, cv2.CAP_ANY]
                    if sys.platform == "win32" else [cv2.CAP_ANY])
    for backend in backends:
        cap = cv2.VideoCapture(fuente, backend)
        if not cap.isOpened():
            cap.release()
            continue
        if not en_red:                                     # en red el tamaño lo fija la app
            cap.set(cv2.CAP_PROP_FRAME_WIDTH, ANCHO)
            cap.set(cv2.CAP_PROP_FRAME_HEIGHT, ALTO)
        cap.set(cv2.CAP_PROP_BUFFERSIZE, 1)               # menos retraso
        t = time.time()
        while time.time() - t < (8 if en_red else 4):     # calentamiento
            ok, _ = cap.read()
            if ok:
                print(f"Cámara lista (fuente {fuente}, backend {backend}).")
                return CamaraEnRed(cap) if en_red else cap
            time.sleep(0.05)
        print(f"Sin imagen con el backend {backend}, probando otro...")
        cap.release()
    if en_red:
        print(f"No se obtuvo imagen de {fuente}.\n"
              "  - ¿La app de cámara está abierta en el celular y con la pantalla encendida?\n"
              "  - ¿El celular y la laptop están en la MISMA red Wi-Fi?\n"
              "  - Abre esa misma dirección en el navegador: si ahí no se ve, el problema es la red o la app.\n"
              "  - IP Webcam usa el puerto 8080: --fuente IP:8080")
    else:
        print(f"No se obtuvo imagen de la fuente {fuente}. "
              "Prueba otro índice con --fuente 1 (o 2), o cierra otras apps que usen la cámara.")
    return cv2.VideoCapture()


def mouse(evento, x, y, flags, S):
    if evento == cv2.EVENT_RBUTTONDOWN:                   # clic derecho: portería
        S["porteria"] = (x, y)
    elif evento == cv2.EVENT_LBUTTONDOWN:                 # clic izquierdo: calibrar pelota
        S["clic_cal"] = (x, y)


def poner_deslizador(attr, valor):
    """Mueve el deslizador de un atributo (valor crudo, entero)."""
    for ventana, a, etiqueta, _, maximo, _ in PARAMS:
        if a == attr:
            cv2.setTrackbarPos(etiqueta, ventana, max(0, min(maximo, int(valor))))
            return


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--puerto", default="COM5", help="COM saliente del carro (PUERTO_BT)")
    ap.add_argument("--fuente", default="0",
                    help="índice de cámara (0, 1...), IP del celular (192.168.1.50 o IP:puerto) o URL")
    ap.add_argument("--dict", default="DICT_4X4_50", help="diccionario ArUco")
    ap.add_argument("--sin-bt", action="store_true", help="no abrir el puerto (prueba en seco)")
    ap.add_argument("--log", default="log.csv", help="archivo de registro (R8)")
    args = ap.parse_args()

    valores = cargar_calibracion()
    _aplicar(valores)
    cap = abrir_camara(args.fuente)
    bt = Enlace(args.puerto, args.sin_bt)
    detector = crear_detector(args.dict)

    cv2.namedWindow(VENTANA)
    crear_controles(valores)
    S = {"porteria": None, "clic_cal": None, "msg": None, "t_msg": 0}
    cv2.setMouseCallback(VENTANA, mouse, S)

    pid_giro = PID(C.GIRO_KP, C.GIRO_KI, C.GIRO_KD, C.GIRO_LIM)
    pid_avance = PID(C.AVANCE_KP, C.AVANCE_KI, C.AVANCE_KD, C.AVANCE_LIM)

    f_log = open(args.log, "w", newline="", encoding="utf-8")
    log = csv.writer(f_log)
    log.writerow(["t", "modo", "e_dist", "e_ang", "izq", "der", "fps", "e_dist_cm"])

    modo, estado = "PARO", "APROXIMAR"        # arranca detenido por seguridad
    t0 = t_prev = time.time()
    fps = 0.0
    t_sin_imagen = None
    reconexiones_vistas = 0

    try:
        while True:
            ok, frame = cap.read()
            if not ok:
                bt.write(b"M,0,0\n")                      # sin imagen: alto
                if t_sin_imagen is None:
                    t_sin_imagen = time.time()
                    print("Sin imagen de la cámara, esperando...")
                espera = time.time() - t_sin_imagen
                vacio = np.zeros((ALTO, ANCHO, 3), np.uint8)
                texto(vacio, "Sin imagen de la camara", (150, 230), 0.8, (80, 80, 255), 2)
                texto(vacio, f"esperando... {espera:.0f} s   (q = salir)", (150, 265), 0.6)
                cv2.imshow(VENTANA, vacio)                # la ventana sigue viva
                if cv2.waitKey(30) & 0xFF == ord("q"):
                    break
                if espera > 5:                            # reintenta abrir la cámara
                    print("Reabriendo la cámara...")
                    cap.release()
                    cap = abrir_camara(args.fuente)
                    t_sin_imagen = time.time()
                continue
            t_sin_imagen = None
            if frame.shape[1] != ANCHO or frame.shape[0] != ALTO:
                frame = cv2.resize(frame, (ANCHO, ALTO))

            # --- Calibración en vivo ---
            valores = leer_deslizadores()
            _aplicar(valores)
            pid_giro.actualizar_ganancias(C.GIRO_KP, C.GIRO_KI, C.GIRO_KD, C.GIRO_LIM)
            pid_avance.actualizar_ganancias(C.AVANCE_KP, C.AVANCE_KI, C.AVANCE_KD, C.AVANCE_LIM)

            # --- Percepción ---
            poses, esquinas = detectar_poses(frame, detector)
            if S["clic_cal"] is not None:                 # clic izquierdo: autocalibrar
                nuevo, S["msg"] = calibrar_pelota(frame, S["clic_cal"])
                S["clic_cal"], S["t_msg"] = None, time.time()
                print(S["msg"])
                if nuevo:
                    for attr, val in nuevo.items():
                        poner_deslizador(attr, val)
                    print("  " + ", ".join(f"{a}={v}" for a, v in nuevo.items()))
                    valores = leer_deslizadores()
                    _aplicar(valores)
            bola, cnt, mascara, candidatos = detectar_pelota(frame)  # siempre (para calibrar)
            actualizar_escala(esquinas)                   # px/cm con nuestro marcador
            convertir_distancias()
            bola_ctrl = bola if modo in ("2", "3") else None

            # --- Decisión y control ---
            izq = der = 0
            e_dist = e_ang = None
            p_obj = None
            pose_carro = poses.get(C.ID_CARRO)
            if modo != "PARO" and pose_carro is not None:
                p_obj, estado = elegir_objetivo(modo, estado, pose_carro, poses,
                                                bola_ctrl, S["porteria"])
                if p_obj is not None:
                    n3 = modo == "3"
                    izq, der, e_dist, e_ang = paso_control(
                        pose_carro, p_obj, pid_giro, pid_avance,
                        empujar=(modo == "2"),
                        de_paso=(n3 and estado != "EMPUJAR"),
                        v_max=(C.VEL_EMPUJE if n3 and estado == "EMPUJAR" else None))
                else:
                    pid_giro.reiniciar()
                    pid_avance.reiniciar()
            else:
                DEBUG["A"] = DEBUG["W"] = DEBUG["E"] = None

            # Si el Bluetooth se cayó y volvió (el ESP32 se reinició): PARO
            if bt.reconexiones != reconexiones_vistas:
                reconexiones_vistas = bt.reconexiones
                modo, izq, der = "PARO", 0, 0
                pid_giro.reiniciar()
                pid_avance.reiniciar()
                S["msg"], S["t_msg"] = ("Bluetooth reconectado: PARO por seguridad"
                                        " (si se repite, revisa pilas)"), time.time()

            # Un comando en CADA ciclo: así el failsafe del ESP32 vigila
            bt.write(f"M,{izq},{der}\n".encode())

            # --- FPS y registro ---
            ahora = time.time()
            fps = 0.9 * fps + 0.1 / max(ahora - t_prev, 1e-6) if fps else 1 / max(ahora - t_prev, 1e-6)
            t_prev = ahora
            if modo in ("1", "2", "3"):
                log.writerow([f"{ahora - t0:.2f}", modo,
                              "" if e_dist is None else f"{e_dist:.1f}",
                              "" if e_ang is None else f"{e_ang:.2f}",
                              izq, der, f"{fps:.1f}",
                              "" if e_dist is None else f"{e_dist / C.ESCALA:.1f}"])

            # --- Dibujo ---
            img = frame.copy()
            dibujar_todo(img, poses, esquinas, bola, cnt, S["porteria"], p_obj, pose_carro,
                         candidatos)
            lineas = [f"MODO: {modo}" + (f"  estado: {estado}" if modo == "3" else "")
                      + f"   FPS {fps:.0f}   pelota: {C.NOMBRE_COLOR.upper()}"
                      + f"   escala {C.ESCALA:.1f} px/cm   SIGNO_GIRO {C.SIGNO_GIRO:+d}",
                      f"M,{izq},{der}"
                      + (f"   e_dist={e_dist / C.ESCALA:.0f}cm ({e_dist:.0f}px)"
                         f" e_ang={math.degrees(e_ang):.0f}deg"
                         if e_dist is not None else "")]
            if modo == "3" and estado == "EMPUJAR" and e_dist is not None:
                lineas.append("Empujando hacia la porteria (sigue la linea A-pelota-E)")
            elif modo in ("1", "2") and e_dist is not None and e_dist < C.UMBRAL_LLEGADA:
                if abs(e_ang) > math.radians(C.ANG_LLEGADA):
                    lineas.append("Alineando: ya esta cerca, girando para quedar de frente")
                elif modo == "2":
                    lineas.append("Empujando la pelota  (ESPACIO = paro)")
            if pose_carro is None:
                lineas.append(f"!! No se ve el marcador del carro (ID {C.ID_CARRO})")
            if modo == "1" and C.ID_OBJETIVO == C.ID_CARRO:
                lineas.append("!! ID_OBJETIVO es igual a ID_CARRO")
            if modo == "1" and C.ID_OBJETIVO not in poses:
                lineas.append(f"!! No se ve el marcador objetivo (ID {C.ID_OBJETIVO})")
            if modo in ("2", "3") and bola is None:
                lineas.append(f"!! No se ve la pelota {C.NOMBRE_COLOR}" +
                              (" (hay manchas de ese color, pero ninguna es redonda:"
                               " sube Rellenar huecos o baja Circularidad/Relleno)"
                               if candidatos else ""))
            if modo == "3" and S["porteria"] is None:
                lineas.append("!! Marca la porteria con clic derecho")
            if not ESCALA["medida"]:
                lineas.append("!! Escala aun no medida: falta ver el marcador del carro")
            if C.APROX_CORREGIDO:
                lineas.append("!! UMBRAL_APROX debe ser > UMBRAL_LLEGADA (corregido)")
            if bt.simulado:
                lineas.append("(modo --sin-bt: no se envia nada al carro)")
            if not bt.simulado and not bt.conectado:
                lineas.append("!! Bluetooth DESCONECTADO: reconectando solo..."
                              " (el carro se detiene por su failsafe)")
            elif bt.error:
                lineas.append(f"!! Error Bluetooth: {bt.error}")
            if S["msg"] and time.time() - S["t_msg"] < 4:
                lineas.append(S["msg"])
            for i, t in enumerate(lineas):
                texto(img, t, (8, 20 + 20 * i),
                      color=(80, 80, 255) if t.startswith("!!") else (255, 255, 255))
            texto(img, "clic izq en la pelota = calibrar | c = cambiar rojo/verde",
                  (8, ALTO - 28), 0.45, (0, 255, 0))
            texto(img, "1/2/3 nivel | ESPACIO paro | k patear | clic der porteria | g guardar | q salir",
                  (8, ALTO - 10), 0.45)

            cv2.imshow(VENTANA, img)
            cv2.imshow(V_MASC, mascara)

            # --- Teclado ---
            tecla = cv2.waitKey(1) & 0xFF
            if tecla == ord("q"):
                break
            elif tecla == ord(" "):                       # R6: paro desde la PC
                modo = "PARO"
                bt.write(b"S\n")
            elif tecla in (ord("1"), ord("2"), ord("3")):
                modo, estado = chr(tecla), "APROXIMAR"
                pid_giro.reiniciar()
                pid_avance.reiniciar()
            elif tecla == ord("c"):                       # cambiar color de la pelota
                poner_deslizador("COLOR", 0 if C.COLOR else 1)
                S["msg"] = f"Pelota: {'ROJA' if C.COLOR else 'VERDE'}"
                S["t_msg"] = time.time()
            elif tecla == ord("k"):
                bt.write(b"K\n")                          # patear (servo)
            elif tecla == ord("g"):
                guardar_calibracion(valores)
            elif tecla == ord("p"):
                print(json.dumps(valores, indent=2))
    finally:
        bt.cerrar()                                       # manda S: nunca dejar el carro andando
        cap.release()
        f_log.close()
        cv2.destroyAllWindows()


def pausa():
    try:
        input("\nPresiona Enter para cerrar...")
    except EOFError:
        pass


if __name__ == "__main__":
    try:
        main()
    except SystemExit as e:                               # sys.exit("mensaje")
        if e.code not in (None, 0):
            print(e.code)
            pausa()
    except Exception:                                     # que el error no se pierda
        traceback.print_exc()
        pausa()