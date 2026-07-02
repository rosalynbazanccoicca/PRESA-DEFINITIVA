# -*- coding: utf-8 -*-
"""
Software de Diseño y Verificación de Presas de Gravedad
=========================================================
Basado en los apuntes del curso de Mecánica de Fluidos:
  - Análisis a presa vacía (peso propio)
  - Análisis a presa llena (con agua): vuelco, deslizamiento, excentricidad
  - Esfuerzos en el talón y en el pie de la presa
  - Subpresión (opcional) y peso del agua sobre el talud aguas arriba (opcional)

Cómo ejecutar:
    streamlit run app.py

Esto abre automáticamente una pestaña en tu navegador (http://localhost:8501)
con una ventana interactiva: la gráfica y los resultados se recalculan
en tiempo real cada vez que cambias un valor.
"""

import io
import xml.sax.saxutils as saxutils
from datetime import datetime

import numpy as np
import pandas as pd
import plotly.graph_objects as go
import streamlit as st

from reportlab.lib import colors
from reportlab.lib.pagesizes import letter
from reportlab.lib.styles import ParagraphStyle, getSampleStyleSheet
from reportlab.lib.units import cm
from reportlab.platypus import (
    PageBreak,
    Paragraph,
    SimpleDocTemplate,
    Spacer,
    Table,
    TableStyle,
)

# ----------------------------------------------------------------------
# Configuración general de la página
# ----------------------------------------------------------------------
st.set_page_config(
    page_title="Diseño de Presas de Gravedad",
    page_icon="🏞️",
    layout="wide",
    initial_sidebar_state="expanded",
)

# ----------------------------------------------------------------------
# Identidad visual — tema "plano de ingeniería" (blueprint técnico)
# Paleta y tipografías centralizadas para que la app, los gráficos y el
# PDF exportado se sientan como una sola pieza de trabajo, no como un
# formulario genérico.
# ----------------------------------------------------------------------
TEMA_OSCURO = {
    "bg": "#0c1622",
    "panel": "#131f30",
    "panel_alt": "#17263b",
    "linea": "#24405c",
    "texto": "#e9eff5",
    "texto_muted": "#8ea0b5",
    "estructura": "#5b8fc7",   # concreto / presa
    "agua": "#34b3d1",         # agua aguas arriba
    "cola": "#45c08a",         # agua de cola / éxito
    "acento": "#e8a33d",       # ámbar — realces y resultante
    "exito": "#3fc08a",
    "peligro": "#e2596b",
    "sombra": "0 1px 2px rgba(0,0,0,0.35)",
}

TEMA_CLARO = {
    "bg": "#f3f5f8",
    "panel": "#ffffff",
    "panel_alt": "#ffffff",
    "linea": "#dde3ec",
    "texto": "#182230",
    "texto_muted": "#647186",
    "estructura": "#3768a6",   # concreto / presa
    "agua": "#1791ac",         # agua aguas arriba
    "cola": "#1f9066",         # agua de cola / éxito
    "acento": "#b9740f",       # ámbar oscurecido — realces y resultante
    "exito": "#1f9066",
    "peligro": "#c53a51",
    "sombra": "0 1px 3px rgba(20,30,45,0.08)",
}

# ----------------------------------------------------------------------
# Selector de tema — claro / oscuro. Se coloca al inicio de todo para que
# la hoja de estilos, los gráficos y las tarjetas se generen ya con la
# paleta elegida por el usuario.
# ----------------------------------------------------------------------
if "modo_tema" not in st.session_state:
    st.session_state.modo_tema = "Oscuro"

with st.sidebar:
    st.session_state.modo_tema = st.radio(
        "Apariencia",
        ["Oscuro", "Claro"],
        horizontal=True,
        index=0 if st.session_state.modo_tema == "Oscuro" else 1,
        key="selector_modo_tema",
    )

TEMA = TEMA_OSCURO if st.session_state.modo_tema == "Oscuro" else TEMA_CLARO

def inyectar_estilos():
    st.markdown(
        f"""
        <style>
        @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500;600&display=swap');

        html, body, [class*="css"] {{
            font-family: 'IBM Plex Sans', sans-serif;
        }}

        /* Fondo con retícula sutil tipo plano técnico */
        [data-testid="stAppViewContainer"] {{
            background-color: {TEMA['bg']};
            background-image:
                linear-gradient(rgba(91,143,199,0.055) 1px, transparent 1px),
                linear-gradient(90deg, rgba(91,143,199,0.055) 1px, transparent 1px);
            background-size: 34px 34px;
        }}
        [data-testid="stHeader"] {{ background-color: rgba(0,0,0,0); }}

        [data-testid="stSidebar"] {{
            background-color: {TEMA['panel']};
            border-right: 1px solid {TEMA['linea']};
        }}
        [data-testid="stSidebar"] .block-container {{ padding-top: 1.2rem; }}

        /* Texto y campos de entrada — para que sigan el tema claro/oscuro */
        [data-testid="stWidgetLabel"] p, [data-testid="stWidgetLabel"] label {{
            color: {TEMA['texto']} !important;
        }}
        [data-testid="stNumberInput"] input,
        [data-testid="stTextInput"] input,
        [data-testid="stTextArea"] textarea {{
            background-color: {TEMA['panel_alt']} !important;
            color: {TEMA['texto']} !important;
            border-color: {TEMA['linea']} !important;
        }}
        [data-baseweb="select"] > div {{
            background-color: {TEMA['panel_alt']} !important;
            border-color: {TEMA['linea']} !important;
            color: {TEMA['texto']} !important;
        }}
        [data-baseweb="radio"] label, [data-baseweb="checkbox"] label {{
            color: {TEMA['texto']} !important;
        }}
        [data-testid="stMarkdownContainer"] p {{ color: {TEMA['texto']}; }}

        h1, h2, h3 {{
            font-family: 'Space Grotesk', sans-serif !important;
            letter-spacing: 0.01em;
        }}
        [data-testid="stSidebar"] h2 {{
            font-size: 0.95rem !important;
            text-transform: uppercase;
            letter-spacing: 0.08em;
            color: {TEMA['acento']} !important;
            border-bottom: 1px solid {TEMA['linea']};
            padding-bottom: 6px;
            margin-top: 1.6rem !important;
        }}
        [data-testid="stSidebar"] h1 {{
            font-size: 1.15rem !important;
            color: {TEMA['texto']} !important;
        }}

        /* Métricas nativas de Streamlit — estilo limpio, sin caja pesada:
           una simple línea inferior que se ilumina al pasar el cursor. */
        [data-testid="stMetric"] {{
            background: transparent;
            border: none;
            border-radius: 0;
            padding: 2px 4px 12px 4px;
            border-bottom: 1px solid {TEMA['linea']};
            transition: border-color 0.15s ease;
        }}
        [data-testid="stMetric"]:hover {{
            border-bottom: 1px solid {TEMA['acento']};
        }}
        [data-testid="stMetricLabel"] {{
            color: {TEMA['texto_muted']} !important;
            text-transform: uppercase;
            font-size: 0.68rem !important;
            font-weight: 500;
            letter-spacing: 0.08em;
        }}
        [data-testid="stMetricValue"] {{
            font-family: 'IBM Plex Mono', monospace !important;
            color: {TEMA['texto']} !important;
            font-size: 1.6rem !important;
            font-weight: 600 !important;
        }}

        /* Pestañas */
        .stTabs [data-baseweb="tab-list"] {{
            gap: 4px;
            border-bottom: 1px solid {TEMA['linea']};
        }}
        .stTabs [data-baseweb="tab"] {{
            background-color: transparent;
            border-radius: 8px 8px 0 0;
            padding: 8px 16px;
            color: {TEMA['texto_muted']};
            font-weight: 500;
        }}
        .stTabs [aria-selected="true"] {{
            background-color: {TEMA['panel_alt']} !important;
            color: {TEMA['texto']} !important;
            border-bottom: 2px solid {TEMA['acento']} !important;
        }}

        /* Expanders */
        [data-testid="stExpander"] {{
            border: 1px solid {TEMA['linea']} !important;
            border-radius: 8px !important;
            background-color: {TEMA['panel_alt']};
        }}

        /* Botón de descarga */
        .stDownloadButton button {{
            background-color: {TEMA['acento']} !important;
            color: #1a1206 !important;
            border: none !important;
            font-weight: 600 !important;
            border-radius: 8px !important;
        }}
        .stDownloadButton button:hover {{
            filter: brightness(1.08);
        }}

        /* Tablas / dataframes */
        [data-testid="stDataFrame"], [data-testid="stTable"] {{
            border: 1px solid {TEMA['linea']};
            border-radius: 8px;
        }}

        hr {{ border-color: {TEMA['linea']} !important; }}

        /* Banner de título tipo cajetín de plano */
        .cajetin {{
            display: flex; justify-content: space-between; align-items: center;
            background: linear-gradient(135deg, {TEMA['panel_alt']} 0%, {TEMA['panel']} 100%);
            border: 1px solid {TEMA['linea']};
            border-left: 4px solid {TEMA['acento']};
            border-radius: 10px;
            padding: 18px 24px;
            margin-bottom: 1.1rem;
        }}
        .cajetin-titulo {{
            font-family: 'Space Grotesk', sans-serif;
            font-size: 1.65rem; font-weight: 700; color: {TEMA['texto']};
            margin: 0;
        }}
        .cajetin-sub {{
            color: {TEMA['texto_muted']}; font-size: 0.92rem; margin-top: 4px; max-width: 62ch;
        }}
        .cajetin-meta {{
            text-align: right; font-family: 'IBM Plex Mono', monospace;
            font-size: 0.72rem; color: {TEMA['texto_muted']}; line-height: 1.6;
        }}
        .cajetin-meta b {{ color: {TEMA['agua']}; }}
        </style>
        """,
        unsafe_allow_html=True,
    )

inyectar_estilos()

# ----------------------------------------------------------------------
# Funciones de geometría (polígono genérico -> área, centroide)
# ----------------------------------------------------------------------
def propiedades_poligono(puntos):
    """Área y centroide de un polígono cerrado (lista de tuplas x,y)
    usando el método del Shoelace. Los puntos deben ir en orden
    (horario o antihorario) recorriendo el contorno de la sección."""
    n = len(puntos)
    A = 0.0
    Cx = 0.0
    Cy = 0.0
    for i in range(n):
        x0, y0 = puntos[i]
        x1, y1 = puntos[(i + 1) % n]
        cross = x0 * y1 - x1 * y0
        A += cross
        Cx += (x0 + x1) * cross
        Cy += (y0 + y1) * cross
    A *= 0.5
    if abs(A) < 1e-9:
        return 0.0, 0.0, 0.0
    Cx /= (6 * A)
    Cy /= (6 * A)
    return abs(A), Cx, Cy


def cuna_agua_talud_poligono(puntos, hw):
    """Área y centroide horizontal (medido desde el talón, x = 0) de la cuña
    de agua que queda apoyada sobre la cara aguas arriba de la presa, para
    un polígono CUALQUIERA (triangular, trapezoidal, compuesto o
    personalizado), calculada con el método del Shoelace.

    Procedimiento:
      1. Se identifica la cara aguas arriba: el tramo del contorno que va
         desde el talón (primer punto, y = 0) hasta el primer vértice que
         alcanza la altura máxima de ese tramo (la corona). Esta es la
         secuencia de vértices con y no decreciente a partir del talón.
      2. Se recorta esa cara a la altura efectiva del embalse
         h_efectiva = min(hw, altura de la cara aguas arriba), interpolando
         el punto donde la cara cruza esa altura si es necesario.
      3. Se arma el polígono cerrado de la cuña de agua: el contorno de la
         cara aguas arriba (de abajo hacia arriba) + el cierre por la
         superficie libre del agua (horizontal) + la línea vertical del
         embalse en x = 0 de vuelta al talón.
      4. Se aplica el Shoelace sobre ese polígono para obtener el área
         exacta y su centroide horizontal.

    Si la cara aguas arriba es vertical (x = 0 en todo el tramo) no hay
    cuña de agua apoyada y la función devuelve (0.0, 0.0).
    """
    if hw <= 0 or len(puntos) < 3:
        return 0.0, 0.0

    # 1) Cara aguas arriba: desde el talón hasta la corona (y no decreciente)
    idx_corona = 0
    for i in range(1, len(puntos)):
        if puntos[i][1] >= puntos[i - 1][1]:
            idx_corona = i
        else:
            break
    cara_arriba = puntos[0:idx_corona + 1]
    y_max_cara = cara_arriba[-1][1]

    h_efectiva = min(hw, y_max_cara)
    if h_efectiva <= 1e-9:
        return 0.0, 0.0

    # 2) Recortar la cara aguas arriba a la altura h_efectiva
    contorno = [cara_arriba[0]]
    for i in range(1, len(cara_arriba)):
        x0, y0 = cara_arriba[i - 1]
        x1, y1 = cara_arriba[i]
        if y1 <= h_efectiva + 1e-12:
            contorno.append((x1, y1))
        else:
            t = (h_efectiva - y0) / (y1 - y0) if abs(y1 - y0) > 1e-12 else 0.0
            x_interp = x0 + t * (x1 - x0)
            contorno.append((x_interp, h_efectiva))
            break

    # Si toda la cara sumergida está en x = 0, la cara es vertical: no hay cuña
    if all(abs(p[0]) < 1e-9 for p in contorno):
        return 0.0, 0.0

    # 3) Polígono cerrado de la cuña de agua (cara + superficie libre + x=0)
    poligono_agua = contorno + [(0.0, h_efectiva)]

    # 4) Shoelace
    area, cx, _cy = propiedades_poligono(poligono_agua)
    return area, cx


def centroide_trapecio(h1, h2, B):
    """Centroide (medido desde el lado de altura h1, es decir x=0)
    de un diagrama trapezoidal de alturas h1 (en x=0) y h2 (en x=B)."""
    if (h1 + h2) <= 0:
        return B / 2
    return B * (h1 + 2 * h2) / (3 * (h1 + h2))


# ----------------------------------------------------------------------
# Generadores de perfiles (modelos) de presa
# ----------------------------------------------------------------------
def perfil_triangular(H, m_abajo):
    """Perfil triangular simple: talud aguas arriba vertical,
    talud aguas abajo con relación m (horizontal : vertical)."""
    B = m_abajo * H
    puntos = [(0, 0), (0, H), (B, 0)]
    return puntos, B


def perfil_trapezoidal(H, b_corona, m_arriba, m_abajo):
    """Perfil trapezoidal con corona, talud aguas arriba y aguas abajo."""
    x_corona_izq = m_arriba * H
    x_corona_der = x_corona_izq + b_corona
    B = x_corona_der + m_abajo * H
    puntos = [(0, 0), (x_corona_izq, H), (x_corona_der, H), (B, 0)]
    return puntos, B


def perfil_compuesto_ejemplo(H_total=3.0):
    """Perfil escalonado de referencia (similar al ejemplo trabajado en
    clase: corona + cuerpo + talud triangular). Solo es un punto de
    partida; puedes editarlo manualmente con la opción 'Personalizada'."""
    puntos = [
        (0.0, 0.0),
        (0.0, H_total),
        (0.9, H_total),
        (0.9, H_total - 0.93),
        (4.0, 0.0),
    ]
    B = 4.0
    return puntos, B


def parsear_poligono_custom(texto):
    """Convierte un texto tipo '0,0; 0,3; 1,3; 4,0' en lista de puntos.
    Se espera que el primer punto sea el talón (base izquierda, y=0) y
    el último el pie (base derecha, y=0)."""
    puntos = []
    for par in texto.split(";"):
        par = par.strip()
        if not par:
            continue
        x_str, y_str = par.split(",")
        puntos.append((float(x_str), float(y_str)))
    if len(puntos) < 3:
        raise ValueError("Se necesitan al menos 3 puntos para formar un polígono.")
    x0, y0 = puntos[0]
    xn, yn = puntos[-1]
    if abs(y0) > 1e-6 or abs(yn) > 1e-6:
        raise ValueError("El primer y el último punto deben tener y = 0 (la base de la presa).")
    B = abs(xn - x0)
    return puntos, B


# ----------------------------------------------------------------------
# Núcleo del cálculo estructural (estabilidad de la presa)
# ----------------------------------------------------------------------
def calcular_caso(puntos, B, L, gamma_c, gamma_w, hw, considerar_subpresion,
                   factor_reduccion_subpresion, h_cola, considerar_agua_talud,
                   m_arriba, fs_min_volteo, fs_min_deslizamiento, mu, cohesion):
    """Calcula peso, fuerzas, factores de seguridad y esfuerzos para un
    caso dado (hw = 0 -> presa vacía; hw > 0 -> presa con agua)."""

    A_poligono, Cx, Cy = propiedades_poligono(puntos)
    W_concreto = gamma_c * A_poligono * L

    fuerzas_verticales = [
        {"nombre": "Peso propio de la presa (W)", "valor": W_concreto, "x": Cx, "signo": 1}
    ]

    # Peso del agua que se apoya sobre el talud aguas arriba (si aplica).
    # Se calcula de forma automática y genérica con el método del Shoelace,
    # a partir de la geometría real del polígono de la presa (`puntos`), por
    # lo que funciona igual para los modelos Triangular, Trapezoidal,
    # Compuesto y Personalizado (polígono), incluyendo taludes escalonados.
    W_agua_talud = 0.0
    x_cuna = 0.0
    area_cuna = 0.0
    if considerar_agua_talud and hw > 0:
        area_cuna, x_cuna = cuna_agua_talud_poligono(puntos, hw)
        if area_cuna > 1e-9:
            W_agua_talud = gamma_w * area_cuna * L
            fuerzas_verticales.append(
                {"nombre": "Peso del agua sobre el talud aguas arriba", "valor": W_agua_talud, "x": x_cuna, "signo": 1}
            )

    # Empuje hidrostático horizontal aguas arriba (lado del talón, empuja hacia el pie)
    FH = 0.0
    y_FH = 0.0
    if hw > 0:
        FH = gamma_w * hw ** 2 / 2.0 * L
        y_FH = hw / 3.0

    # Empuje hidrostático horizontal aguas abajo / de cola (lado del pie, empuja
    # hacia el talón). Es una fuerza real, independiente de la subpresión.
    FH2 = 0.0
    y_FH2 = 0.0
    if h_cola > 0:
        FH2 = gamma_w * h_cola ** 2 / 2.0 * L
        y_FH2 = h_cola / 3.0

    FH_neto = FH - FH2  # fuerza horizontal neta que tiende a deslizar/voltear la presa

    # Subpresión (uplift)
    U = 0.0
    x_U = B / 2
    if hw > 0 and considerar_subpresion:
        U = factor_reduccion_subpresion * gamma_w * ((hw + h_cola) / 2.0) * B * L
        x_U = centroide_trapecio(hw, h_cola, B)
        fuerzas_verticales.append({"nombre": "Subpresión (U)", "valor": U, "x": x_U, "signo": -1})

    # Resultante vertical neta
    N = sum(f["valor"] * f["signo"] for f in fuerzas_verticales)

    # Momento resistente respecto al TALÓN (x = 0): mismas fuerzas verticales
    # de la lista `fuerzas_verticales` (peso propio, agua sobre el talud,
    # subpresión con su signo negativo, etc.), con el brazo medido
    # directamente desde el origen (x = 0 = talón).
    M_resistente_talon = sum(f["valor"] * f["signo"] * f["x"] for f in fuerzas_verticales)

    # Momento resistente respecto al PIE (x = B) — se conserva para el
    # reporte y el detalle del vuelco.
    M_resistente = sum(f["valor"] * f["signo"] * (B - f["x"]) for f in fuerzas_verticales)

    # Momento volcante neto (por el empuje hidrostático: FH aguas arriba,
    # resistido por FH2 de cola si la hay). Como ambas son fuerzas
    # HORIZONTALES, su momento respecto a CUALQUIER punto sobre la línea de
    # la base (y = 0) —sea el talón o el pie— es el mismo valor: el brazo de
    # palanca de una fuerza horizontal respecto a un punto sobre su misma
    # horizontal es simplemente su altura de aplicación. Por eso
    # M_volcante_talon = M_volcante = M_volcante_pie (no depende de la
    # referencia elegida).
    M_volcante = FH * y_FH - FH2 * y_FH2
    M_volcante_talon = M_volcante
    M_volcante_calc = max(M_volcante, 1e-9)

    # Factores de seguridad. No se recortan ni se toman valores absolutos:
    # si el momento volcante supera al resistente, FS_volteo cae por debajo
    # de 1 de forma estrictamente matemática, reflejando el fallo real.
    # ==================================================================
    # N y FS_deslizamiento — forma general, sin omitir componentes:
    #   N  = W_concreto + W_agua_talud − U            (fuerza normal neta)
    #   FR = N·μ + c·B·L                               (fricción + cohesión)
    #   FS_deslizamiento = FR / (FH − FH2)
    # W_agua_talud YA está sumado dentro de `fuerzas_verticales` (con
    # signo=+1) y U con signo=-1, así que la línea `N = sum(...)` de arriba
    # es exactamente N = W_concreto + W_agua_talud − U: ningún componente se
    # omite. Si W_agua_talud sale en 0, es porque la casilla "Considerar
    # peso del agua sobre el talud aguas arriba" está desactivada o la cara
    # aguas arriba de ese polígono es vertical (sin cuña real) — no porque
    # el cálculo lo esté ignorando.
    # ==================================================================
    FS_volteo = (M_resistente / M_volcante_calc) if M_volcante > 1e-9 else float("inf")
    FR = N * mu + cohesion * B * L
    FS_deslizamiento = (FR / FH_neto) if FH_neto > 1e-9 else float("inf")

    # Ubicación de la resultante y excentricidad, midiendo estrictamente
    # desde el talón (x = 0), tal como en la ecuación general de Navier:
    #   x_R = (M_resistente_talon + M_volcante_talon) / N
    # IMPORTANTE sobre el signo: el empuje del agua actúa empujando la presa
    # HACIA el pie, por lo que su momento respecto al talón EMPUJA la
    # resultante en esa misma dirección (hacia x = B) y por eso se SUMA, no
    # se resta. (Restarlo invertiría el efecto físico del empuje: el
    # programa reportaría, de forma incorrecta, tracción en el pie y
    # sobrecompresión en el talón —justo lo opuesto al modo de falla real de
    # una presa empujada por el agua, que es tracción en el talón cuando la
    # excentricidad es excesiva. Esto se verificó de forma independiente con
    # un cálculo de torque físico r×F sobre un caso extremo, y coincide
    # exactamente con esta fórmula.)
    # Este cálculo es completamente general: no hay recortes (clipping) ni
    # valores absolutos que oculten un fallo severo por subpresión o por
    # empuje excesivo; si la presa realmente falla, x_resultante puede caer
    # fuera de la base y sigma_talon o sigma_pie pueden salir negativos.
    if N > 1e-9:
        x_resultante = (M_resistente_talon + M_volcante_talon) / N
    else:
        x_resultante = B / 2
    e = x_resultante - B / 2  # positivo -> hacia el pie

    cumple_tercio_medio = abs(e) <= (B / 6) + 1e-9

    # Esfuerzos en la base (kgf/m2) — ecuación general de Navier.
    # Si e > 0 (resultante hacia el pie) el pie se comprime más y el talón
    # se descomprime (o entra en tracción si e > B/6); si e < 0, al revés.
    sigma_prom = N / (B * L) if B * L > 0 else 0
    sigma_pie = sigma_prom * (1 + 6 * e / B) if B > 0 else 0
    sigma_talon = sigma_prom * (1 - 6 * e / B) if B > 0 else 0

    return {
        "A_poligono": A_poligono, "Cx": Cx, "Cy": Cy,
        "W_concreto": W_concreto, "W_agua_talud": W_agua_talud,
        "FH": FH, "y_FH": y_FH, "FH2": FH2, "y_FH2": y_FH2, "FH_neto": FH_neto,
        "U": U, "x_U": x_U,
        "N": N, "M_resistente": M_resistente, "M_volcante": M_volcante,
        "M_resistente_talon": M_resistente_talon, "M_volcante_talon": M_volcante_talon,
        "FS_volteo": FS_volteo, "FS_deslizamiento": FS_deslizamiento,
        "x_resultante": x_resultante, "e": e,
        "cumple_tercio_medio": cumple_tercio_medio,
        "sigma_pie": sigma_pie, "sigma_talon": sigma_talon,
        "fs_min_volteo": fs_min_volteo, "fs_min_deslizamiento": fs_min_deslizamiento,
        "fuerzas_verticales": fuerzas_verticales,
    }


# ----------------------------------------------------------------------
# Proceso de solución manual (paso a paso): fórmula -> sustitución -> resultado
# Reutilizado tanto para mostrarlo en pantalla (tab "Proceso") como para
# incluirlo en el informe PDF exportado.
# ----------------------------------------------------------------------
def generar_pasos_solucion(B, L, gamma_c, gamma_w, hw, h_cola, mu, cohesion,
                            resultado, considerar_subpresion, factor_reduccion):
    """Devuelve una lista de pasos (dicts con titulo/formula/sustitucion/
    resultado) que reproducen, en el mismo orden, el procedimiento manual
    que se seguiría con lápiz y papel para llegar a los resultados que
    entrega `calcular_caso` para un caso dado."""
    pasos = []

    A = resultado["A_poligono"]
    Cx = resultado["Cx"]
    W = resultado["W_concreto"]
    pasos.append({
        "titulo": "1. Área y peso propio de la presa",
        "formula": "A = Área del polígono de la sección (método del Shoelace)   |   W = γc · A · L",
        "sustitucion": f"A = {A:.3f} m²\nW = {gamma_c:,.0f} kgf/m³ × {A:.3f} m² × {L:.2f} m",
        "resultado": f"W = {W:,.1f} kgf, aplicado en x = {Cx:.3f} m desde el talón",
    })

    if resultado["W_agua_talud"] > 0:
        f_talud = next(f for f in resultado["fuerzas_verticales"] if "talud" in f["nombre"].lower())
        pasos.append({
            "titulo": f"{len(pasos)+1}. Peso del agua sobre el talud aguas arriba",
            "formula": (
                "Área de la cuña de agua = Shoelace de (cara aguas arriba sumergida "
                "+ superficie libre + x=0)   |   W_agua = Área · γw · L"
            ),
            "sustitucion": (
                f"Área de la cuña (Shoelace) = {f_talud['valor'] / (gamma_w * L):.4f} m²\n"
                f"W_agua = {f_talud['valor'] / (gamma_w * L):.4f} × {gamma_w:,.0f} × {L:.2f}"
            ),
            "resultado": f"W_agua = {f_talud['valor']:,.1f} kgf, aplicado en x = {f_talud['x']:.3f} m desde el talón",
        })

    if resultado["FH"] > 0:
        pasos.append({
            "titulo": f"{len(pasos)+1}. Empuje hidrostático aguas arriba (FH)",
            "formula": "FH = γw · hw² / 2 · L",
            "sustitucion": f"FH = {gamma_w:,.0f} × {hw:.2f}² / 2 × {L:.2f}",
            "resultado": f"FH = {resultado['FH']:,.1f} kgf, actuando a hw/3 = {resultado['y_FH']:.3f} m sobre la base",
        })

    if resultado["FH2"] > 0:
        pasos.append({
            "titulo": f"{len(pasos)+1}. Empuje hidrostático aguas abajo / de cola (FH2)",
            "formula": "FH2 = γw · h_cola² / 2 · L",
            "sustitucion": f"FH2 = {gamma_w:,.0f} × {h_cola:.2f}² / 2 × {L:.2f}",
            "resultado": f"FH2 = {resultado['FH2']:,.1f} kgf, actuando a h_cola/3 = {resultado['y_FH2']:.3f} m sobre la base",
        })

    if considerar_subpresion and resultado["U"] > 0:
        pasos.append({
            "titulo": f"{len(pasos)+1}. Subpresión (U)",
            "formula": "U = Cr · γw · ((hw + h_cola) / 2) · B · L",
            "sustitucion": (
                f"U = {factor_reduccion:.2f} × {gamma_w:,.0f} × "
                f"(({hw:.2f} + {h_cola:.2f}) / 2) × {B:.3f} × {L:.2f}"
            ),
            "resultado": f"U = {resultado['U']:,.1f} kgf, aplicado en x = {resultado['x_U']:.3f} m desde el talón",
        })

    terms_n = " + ".join(
        f"({'+' if f['signo'] > 0 else '-'}{f['valor']:,.1f})" for f in resultado["fuerzas_verticales"]
    )
    pasos.append({
        "titulo": f"{len(pasos)+1}. Resultante vertical neta (N)",
        "formula": "N = Σ (Fuerza vertical × signo)",
        "sustitucion": f"N = {terms_n}",
        "resultado": f"N = {resultado['N']:,.1f} kgf",
    })

    terms_m = " + ".join(
        f"({'+' if f['signo'] > 0 else '-'}{f['valor']:,.1f} × ({B:.3f} - {f['x']:.3f}))"
        for f in resultado["fuerzas_verticales"]
    )
    pasos.append({
        "titulo": f"{len(pasos)+1}. Momento resistente respecto al pie (ΣM_resistente)",
        "formula": "M_resistente = Σ [Fuerza vertical × signo × (B - x)]",
        "sustitucion": f"M_resistente = {terms_m}",
        "resultado": f"M_resistente = {resultado['M_resistente']:,.1f} kgf·m",
    })

    pasos.append({
        "titulo": f"{len(pasos)+1}. Momento volcante neto respecto al pie (ΣM_volcante)",
        "formula": "M_volcante = FH · (hw/3) − FH2 · (h_cola/3)",
        "sustitucion": (
            f"M_volcante = {resultado['FH']:,.1f} × {resultado['y_FH']:.3f} "
            f"− {resultado['FH2']:,.1f} × {resultado['y_FH2']:.3f}"
        ),
        "resultado": f"M_volcante = {resultado['M_volcante']:,.1f} kgf·m",
    })

    fs_v_txt = f"{resultado['FS_volteo']:.3f}" if np.isfinite(resultado["FS_volteo"]) else "∞ (no hay momento volcante neto)"
    pasos.append({
        "titulo": f"{len(pasos)+1}. Factor de seguridad al volteo (FSv)",
        "formula": "FSv = ΣM_resistente / ΣM_volcante",
        "sustitucion": f"FSv = {resultado['M_resistente']:,.1f} / {max(resultado['M_volcante'], 1e-9):,.1f}",
        "resultado": f"FSv = {fs_v_txt}",
    })

    FR = resultado["N"] * mu + cohesion * B * L
    fs_d_txt = f"{resultado['FS_deslizamiento']:.4f}" if np.isfinite(resultado["FS_deslizamiento"]) else "∞ (no hay empuje neto horizontal)"
    pasos.append({
        "titulo": f"{len(pasos)+1}. Factor de seguridad al deslizamiento (FSd)",
        "formula": "FR = N·μ + c·B·L     |     FSd = FR / (FH − FH2)",
        "sustitucion": (
            f"FR = {resultado['N']:,.1f} × {mu:.2f} + {cohesion:,.0f} × {B:.3f} × {L:.2f} = {FR:,.1f} kgf\n"
            f"FSd = {FR:,.1f} / ({resultado['FH']:,.1f} − {resultado['FH2']:,.1f})"
        ),
        "resultado": f"FSd = {fs_d_txt}",
    })

    terms_m_talon = " + ".join(
        f"({'+' if f['signo'] > 0 else '-'}{f['valor']:,.1f} × {f['x']:.3f})"
        for f in resultado["fuerzas_verticales"]
    )
    pasos.append({
        "titulo": f"{len(pasos)+1}. Momento resistente respecto al talón (ΣM_resistente,talón)",
        "formula": "M_resistente,talón = Σ [Fuerza vertical × signo × x]",
        "sustitucion": f"M_resistente,talón = {terms_m_talon}",
        "resultado": f"M_resistente,talón = {resultado['M_resistente_talon']:,.1f} kgf·m",
    })

    pasos.append({
        "titulo": f"{len(pasos)+1}. Momento volcante respecto al talón (ΣM_volcante,talón)",
        "formula": (
            "M_volcante,talón = FH · (hw/3) − FH2 · (h_cola/3)   "
            "(igual que respecto al pie: el brazo de una fuerza horizontal "
            "sobre la base no depende del punto de referencia elegido)"
        ),
        "sustitucion": (
            f"M_volcante,talón = {resultado['FH']:,.1f} × {resultado['y_FH']:.3f} "
            f"− {resultado['FH2']:,.1f} × {resultado['y_FH2']:.3f}"
        ),
        "resultado": f"M_volcante,talón = {resultado['M_volcante_talon']:,.1f} kgf·m",
    })

    pasos.append({
        "titulo": f"{len(pasos)+1}. Ubicación de la resultante y excentricidad (respecto al talón, x=0)",
        "formula": "x_R = (M_resistente,talón + M_volcante,talón) / N     |     e = x_R − B/2",
        "sustitucion": (
            f"x_R = ({resultado['M_resistente_talon']:,.1f} + {resultado['M_volcante_talon']:,.1f}) / {resultado['N']:,.1f}\n"
            f"e = {resultado['x_resultante']:.3f} − {B/2:.3f}"
        ),
        "resultado": (
            f"x_R = {resultado['x_resultante']:.3f} m ; e = {resultado['e']:.4f} m "
            f"(límite B/6 = {B/6:.4f} m) → "
            + ("dentro del tercio medio ✔" if resultado["cumple_tercio_medio"] else "fuera del tercio medio ✘")
        ),
    })

    pasos.append({
        "titulo": f"{len(pasos)+1}. Esfuerzos en la base (talón y pie)",
        "formula": "σ_prom = N / (B·L)     |     σ = σ_prom · (1 ± 6e/B)",
        "sustitucion": (
            f"σ_prom = {resultado['N']:,.1f} / ({B:.3f} × {L:.2f})\n"
            f"σ_talón = σ_prom × (1 − 6 × {resultado['e']:.4f} / {B:.3f})\n"
            f"σ_pie = σ_prom × (1 + 6 × {resultado['e']:.4f} / {B:.3f})"
        ),
        "resultado": f"σ_talón = {resultado['sigma_talon']:,.1f} kgf/m² ; σ_pie = {resultado['sigma_pie']:,.1f} kgf/m²",
    })

    return pasos


# ----------------------------------------------------------------------
# Funciones de graficación (Plotly)
# ----------------------------------------------------------------------
def grafico_seccion(puntos, B, H, hw, h_cola, resultado, titulo):
    xs = [p[0] for p in puntos] + [puntos[0][0]]
    ys = [p[1] for p in puntos] + [puntos[0][1]]

    fig = go.Figure()

    fig.add_trace(go.Scatter(
        x=xs, y=ys, fill="toself", mode="lines",
        line=dict(color=TEMA["estructura"], width=2),
        fillcolor="rgba(91,143,199,0.35)",
        name="Sección de la presa", hoverinfo="skip",
    ))

    if hw > 0:
        fig.add_trace(go.Scatter(
            x=[-0.6 * max(B, 1), 0], y=[hw, hw],
            mode="lines", line=dict(color=TEMA["agua"], width=2, dash="dash"),
            name=f"Nivel de agua aguas arriba (h={hw:.2f} m)",
        ))
        fig.add_shape(type="rect", x0=-0.6 * max(B, 1), x1=0, y0=0, y1=hw,
                      fillcolor="rgba(52,179,209,0.22)", line=dict(width=0))

    if h_cola > 0:
        fig.add_trace(go.Scatter(
            x=[B, B + 0.6 * max(B, 1)], y=[h_cola, h_cola],
            mode="lines", line=dict(color=TEMA["cola"], width=2, dash="dash"),
            name=f"Nivel de agua aguas abajo / cola (h={h_cola:.2f} m)",
        ))
        fig.add_shape(type="rect", x0=B, x1=B + 0.6 * max(B, 1), y0=0, y1=h_cola,
                      fillcolor="rgba(69,192,138,0.22)", line=dict(width=0))

    cx = resultado["x_resultante"]
    fig.add_trace(go.Scatter(
        x=[cx], y=[0], mode="markers+text",
        marker=dict(size=11, color=TEMA["acento"], line=dict(color=TEMA["bg"], width=1.5)),
        text=["R"], textposition="top center", textfont=dict(color=TEMA["acento"]),
        name="Ubicación de la resultante",
    ))

    fig.update_layout(
        title=dict(text=titulo, font=dict(family="Space Grotesk, sans-serif", size=16, color=TEMA["texto"])),
        xaxis_title="Ancho de la base B (m)", yaxis_title="Altura (m)",
        yaxis=dict(scaleanchor="x", scaleratio=1),
        height=420, margin=dict(l=40, r=20, t=50, b=40),
        showlegend=True, legend=dict(orientation="h", y=-0.2, font=dict(color=TEMA["texto_muted"])),
        paper_bgcolor="rgba(0,0,0,0)", plot_bgcolor=TEMA["panel_alt"],
        font=dict(family="IBM Plex Sans, sans-serif", color=TEMA["texto_muted"]),
        xaxis=dict(gridcolor=TEMA["linea"], zerolinecolor=TEMA["linea"]),
    )
    fig.update_yaxes(gridcolor=TEMA["linea"], zerolinecolor=TEMA["linea"])
    return fig


def grafico_esfuerzos(B, sigma_talon, sigma_pie):
    fig = go.Figure()
    xs = [0, B]
    ys = [sigma_talon, sigma_pie]

    fig.add_shape(type="rect", x0=B / 3, x1=2 * B / 3, y0=min(min(ys, [0]) or [0]) * 1.2 - 1,
                  y1=max(ys + [0]) * 1.2 + 1, fillcolor="rgba(232,163,61,0.15)", line=dict(width=0))

    colores = [TEMA["peligro"] if y < 0 else TEMA["exito"] for y in ys]
    fig.add_trace(go.Scatter(
        x=xs, y=ys, mode="lines+markers",
        line=dict(color=TEMA["estructura"], width=3),
        marker=dict(size=10, color=colores, line=dict(color=TEMA["bg"], width=1)),
        fill="tozeroy", fillcolor="rgba(91,143,199,0.15)",
        name="Distribución de esfuerzos",
    ))
    fig.add_hline(y=0, line=dict(color=TEMA["texto_muted"], width=1, dash="dot"))

    fig.add_annotation(x=0, y=sigma_talon, text=f"Talón: {sigma_talon:,.1f} kgf/m²",
                        showarrow=True, arrowhead=2, ax=0, ay=-40,
                        font=dict(color=TEMA["texto"]), arrowcolor=TEMA["texto_muted"])
    fig.add_annotation(x=B, y=sigma_pie, text=f"Pie: {sigma_pie:,.1f} kgf/m²",
                        showarrow=True, arrowhead=2, ax=0, ay=-40,
                        font=dict(color=TEMA["texto"]), arrowcolor=TEMA["texto_muted"])

    fig.update_layout(
        title=dict(text="Distribución de esfuerzos en la base",
                    font=dict(family="Space Grotesk, sans-serif", size=16, color=TEMA["texto"])),
        xaxis_title="Ancho de la base B (m)", yaxis_title="Esfuerzo σ (kgf/m²)",
        height=380, margin=dict(l=40, r=20, t=50, b=40), showlegend=False,
        paper_bgcolor="rgba(0,0,0,0)", plot_bgcolor=TEMA["panel_alt"],
        font=dict(family="IBM Plex Sans, sans-serif", color=TEMA["texto_muted"]),
        xaxis=dict(gridcolor=TEMA["linea"], zerolinecolor=TEMA["linea"]),
        yaxis=dict(gridcolor=TEMA["linea"], zerolinecolor=TEMA["linea"]),
    )
    return fig


def _tarjeta_html(nombre, valor_txt, detalle, estado, color, unidad=""):
    """Plantilla común de tarjeta: sin caja pesada ni barra lateral gruesa.
    Un filete superior fino en el color de estado, tipografía técnica y
    un punto de estado en vez de bloque de color — lectura de instrumento,
    más ligera y editorial."""
    return f"""
        <div style="border-top:2px solid {color};border-radius:2px;
                    padding:12px 14px 14px 14px;background:{TEMA['panel_alt']};
                    box-shadow:{TEMA['sombra']};height:100%;">
            <div style="font-size:0.68rem;color:{TEMA['texto_muted']};letter-spacing:0.08em;
                        text-transform:uppercase;font-weight:500;">{nombre}</div>
            <div style="font-family:'IBM Plex Mono',monospace;font-size:1.5rem;font-weight:600;
                        color:{TEMA['texto']};margin:6px 0 3px 0;">{valor_txt} <span style="font-size:0.9rem;
                        color:{TEMA['texto_muted']};">{unidad}</span></div>
            <div style="font-size:0.73rem;color:{TEMA['texto_muted']};font-family:'IBM Plex Mono',monospace;">{detalle}</div>
            <div style="font-size:0.76rem;font-weight:600;color:{color};margin-top:9px;
                        letter-spacing:0.02em;display:flex;align-items:center;gap:6px;">
                <span style="width:6px;height:6px;border-radius:50%;background:{color};display:inline-block;"></span>
                {estado}
            </div>
        </div>
        """


def tarjeta_estado(nombre, valor, minimo, unidad="", es_mayor_mejor=True, fmt="{:.3f}"):
    cumple = (valor >= minimo) if es_mayor_mejor else (valor <= minimo)
    color = TEMA["exito"] if cumple else TEMA["peligro"]
    estado = "✔ CUMPLE" if cumple else "✘ NO CUMPLE"
    valor_txt = fmt.format(valor) if np.isfinite(valor) else "∞"
    st.markdown(
        _tarjeta_html(nombre, valor_txt, f"mín. {minimo}", estado, color, unidad),
        unsafe_allow_html=True,
    )


def tarjeta_sigma(nombre, valor, sigma_adm=None, considerar_sigma_adm=False):
    """Tarjeta de estado unificada para un esfuerzo en la base (σ Talón o
    σ Pie). Marca 'NO CUMPLE' en rojo, de forma estrictamente matemática
    (sin recortes ni valores absolutos que oculten el fallo), en dos casos:
      - Esfuerzo negativo (tracción): no permitido en la base de una presa
        de gravedad.
      - Esfuerzo que supera el σ admisible del suelo (si esa verificación
        está activada).
    """
    en_traccion = valor < 0
    excede_admisible = considerar_sigma_adm and sigma_adm is not None and valor > sigma_adm
    cumple = not en_traccion and not excede_admisible
    color = TEMA["exito"] if cumple else TEMA["peligro"]
    if en_traccion:
        estado = "✘ NO CUMPLE (tracción)"
    elif excede_admisible:
        estado = "✘ NO CUMPLE (supera σ adm.)"
    else:
        estado = "✔ CUMPLE"
    st.markdown(
        _tarjeta_html(
            nombre, f"{valor:,.1f}",
            f"{valor/10000:.4f} kgf/cm² · mín. permitido: 0", estado, color, "kgf/m²",
        ),
        unsafe_allow_html=True,
    )


# ----------------------------------------------------------------------
# Exportación a PDF (reportlab)
# ----------------------------------------------------------------------
_SIMBOLOS_PDF = {
    "γ": "g", "σ": "s", "Σ": "SUMA ", "μ": "mu", "×": "x", "±": "+/-",
    "≤": "<=", "≥": ">=", "→": "->", "✔": "[OK]", "✘": "[NO]",
    "²": "^2", "·": "*", "∞": "inf",
}


def _limpiar_para_pdf(texto):
    """Convierte símbolos griegos/matemáticos a equivalentes ASCII (las
    fuentes base de reportlab no incluyen esos glifos) y escapa el texto
    para que sea válido dentro de un Paragraph de reportlab."""
    for k, v in _SIMBOLOS_PDF.items():
        texto = texto.replace(k, v)
    return saxutils.escape(texto)


def _estilo_tabla():
    return TableStyle([
        ("BACKGROUND", (0, 0), (-1, 0), colors.HexColor("#1b3a5c")),
        ("TEXTCOLOR", (0, 0), (-1, 0), colors.white),
        ("FONTNAME", (0, 0), (-1, 0), "Helvetica-Bold"),
        ("FONTSIZE", (0, 0), (-1, -1), 9),
        ("GRID", (0, 0), (-1, -1), 0.5, colors.HexColor("#bbbbbb")),
        ("ROWBACKGROUNDS", (0, 1), (-1, -1), [colors.white, colors.HexColor("#f2f4f7")]),
        ("VALIGN", (0, 0), (-1, -1), "MIDDLE"),
        ("LEFTPADDING", (0, 0), (-1, -1), 6),
        ("RIGHTPADDING", (0, 0), (-1, -1), 6),
        ("TOPPADDING", (0, 0), (-1, -1), 4),
        ("BOTTOMPADDING", (0, 0), (-1, -1), 4),
    ])


def crear_pdf_reporte(modelo, B, H, L, gamma_c, gamma_w, hw, h_cola,
                       considerar_subpresion, factor_reduccion, mu, cohesion,
                       fs_min_volteo, fs_min_deslizamiento, considerar_sigma_adm,
                       sigma_adm, res_sin_agua, res_con_agua, cumple_general):
    """Genera un informe en PDF (bytes) con los parámetros de entrada, la
    comparación de resultados sin agua / con agua, y el proceso de
    solución manual paso a paso (caso con agua)."""
    buffer = io.BytesIO()
    doc = SimpleDocTemplate(
        buffer, pagesize=letter,
        topMargin=1.6 * cm, bottomMargin=1.6 * cm,
        leftMargin=1.8 * cm, rightMargin=1.8 * cm,
    )

    base = getSampleStyleSheet()
    st_titulo = ParagraphStyle("TituloReporte", parent=base["Title"], fontSize=16)
    st_normal = base["Normal"]
    st_h2 = ParagraphStyle("H2Reporte", parent=base["Heading2"], spaceBefore=14, spaceAfter=6,
                            textColor=colors.HexColor("#1b3a5c"))
    st_h3 = ParagraphStyle("H3Reporte", parent=base["Heading3"], spaceBefore=10, spaceAfter=3,
                            textColor=colors.HexColor("#1b3a5c"), fontSize=11)
    st_formula = ParagraphStyle("Formula", parent=base["Normal"], fontName="Helvetica-Oblique",
                                 fontSize=9.5, textColor=colors.HexColor("#555555"), spaceAfter=2)
    st_sust = ParagraphStyle("Sustitucion", parent=base["Normal"], fontName="Courier",
                              fontSize=9, leftIndent=10, spaceAfter=2)
    st_result = ParagraphStyle("Resultado", parent=base["Normal"], fontName="Helvetica-Bold",
                                fontSize=10, textColor=colors.HexColor("#1f6b3a"), spaceAfter=10)

    story = []
    story.append(Paragraph("Informe de Diseno y Verificacion de Presa de Gravedad", st_titulo))
    story.append(Paragraph(f"Generado el {datetime.now().strftime('%d/%m/%Y %H:%M')}", st_normal))
    story.append(Spacer(1, 10))

    # 1. Parámetros de entrada
    story.append(Paragraph("1. Parametros de entrada", st_h2))
    datos_param = [
        ["Parametro", "Valor"],
        ["Modelo de geometria", modelo],
        ["Altura H", f"{H:.2f} m"],
        ["Ancho de base B", f"{B:.3f} m"],
        ["Longitud de analisis L", f"{L:.2f} m"],
        ["Peso especifico del concreto (gc)", f"{gamma_c:,.0f} kgf/m3"],
        ["Peso especifico del agua (gw)", f"{gamma_w:,.0f} kgf/m3"],
        ["Nivel de embalse hw (aguas arriba)", f"{hw:.2f} m"],
        ["Tirante de agua de cola (aguas abajo)", f"{h_cola:.2f} m"],
        ["Subpresion considerada", "Si" if considerar_subpresion else "No"],
        ["Coeficiente de friccion (mu)", f"{mu:.2f}"],
        ["Cohesion / adherencia (c)", f"{cohesion:,.0f} kgf/m2"],
        ["FS minimo de volteo", f"{fs_min_volteo:.2f}"],
        ["FS minimo de deslizamiento", f"{fs_min_deslizamiento:.2f}"],
    ]
    if considerar_sigma_adm:
        datos_param.append(["Esfuerzo admisible del suelo", f"{sigma_adm:,.0f} kgf/m2"])
    tabla_param = Table(datos_param, colWidths=[9 * cm, 6.5 * cm])
    tabla_param.setStyle(_estilo_tabla())
    story.append(tabla_param)

    # 2. Resultados comparativos
    story.append(Paragraph("2. Resultados: presa vacia vs presa llena", st_h2))
    fsv_txt = f"{res_con_agua['FS_volteo']:.3f}" if np.isfinite(res_con_agua["FS_volteo"]) else "inf"
    fsd_txt = f"{res_con_agua['FS_deslizamiento']:.4f}" if np.isfinite(res_con_agua["FS_deslizamiento"]) else "inf"
    datos_res = [
        ["Parametro", "Sin agua", "Con agua"],
        ["FS Volteo", "-", fsv_txt],
        ["FS Deslizamiento", "-", fsd_txt],
        ["Excentricidad e (m)", f"{res_sin_agua['e']:.4f}", f"{res_con_agua['e']:.4f}"],
        ["sigma Talon (kgf/m2)", f"{res_sin_agua['sigma_talon']:.1f}", f"{res_con_agua['sigma_talon']:.1f}"],
        ["sigma Pie (kgf/m2)", f"{res_sin_agua['sigma_pie']:.1f}", f"{res_con_agua['sigma_pie']:.1f}"],
        ["Dentro del tercio medio", "Si" if res_sin_agua["cumple_tercio_medio"] else "No",
         "Si" if res_con_agua["cumple_tercio_medio"] else "No"],
    ]
    tabla_res = Table(datos_res, colWidths=[6.5 * cm, 4.5 * cm, 4.5 * cm])
    tabla_res.setStyle(_estilo_tabla())
    story.append(tabla_res)
    story.append(Spacer(1, 8))

    # 3. Conclusión
    story.append(Paragraph("3. Conclusion", st_h2))
    if cumple_general:
        texto_conclusion = "La presa CUMPLE con todos los criterios de estabilidad evaluados (caso con agua)."
        color_concl = colors.HexColor("#1f6b3a")
    else:
        texto_conclusion = "La presa NO CUMPLE con uno o mas criterios de estabilidad evaluados (caso con agua). Se recomienda ajustar la geometria o los parametros."
        color_concl = colors.HexColor("#b03434")
    st_concl = ParagraphStyle("Conclusion", parent=base["Normal"], fontName="Helvetica-Bold",
                               fontSize=11, textColor=color_concl)
    story.append(Paragraph(texto_conclusion, st_concl))

    # 4. Proceso de solución manual (caso con agua)
    story.append(PageBreak())
    story.append(Paragraph("4. Proceso y solucion manual (caso: presa llena / con agua)", st_h2))
    story.append(Paragraph(
        "Se reproduce a continuacion el mismo procedimiento que se seguiria a mano: "
        "formula general, sustitucion con los valores del modelo actual y resultado, "
        "en el mismo orden en que se realizan los calculos.", st_normal,
    ))
    story.append(Spacer(1, 6))

    pasos = generar_pasos_solucion(
        B, L, gamma_c, gamma_w, hw, h_cola, mu, cohesion, res_con_agua,
        considerar_subpresion, factor_reduccion,
    )
    for paso in pasos:
        story.append(Paragraph(_limpiar_para_pdf(paso["titulo"]), st_h3))
        story.append(Paragraph(_limpiar_para_pdf(paso["formula"]), st_formula))
        for linea in paso["sustitucion"].split("\n"):
            story.append(Paragraph(_limpiar_para_pdf(linea), st_sust))
        story.append(Paragraph(_limpiar_para_pdf(paso["resultado"]), st_result))

    story.append(Paragraph("Formulas generales utilizadas:", st_h3))
    formulas_generales = [
        "FSvolteo = SUMA M resistentes / SUMA M volcantes (respecto al pie)",
        "FSdeslizamiento = (N*mu + c*B*L) / (FH - FH2)",
        "e = x_R - B/2  (criterio del tercio medio: |e| <= B/6)",
        "sigma = N/(B*L) * (1 +/- 6e/B)",
        "FH2 es el empuje hidrostatico del agua aguas abajo (de cola); resiste el volteo y el deslizamiento.",
    ]
    for f in formulas_generales:
        story.append(Paragraph(saxutils.escape(f), st_sust))

    doc.build(story)
    buffer.seek(0)
    return buffer.getvalue()


# ----------------------------------------------------------------------
# BARRA LATERAL: parámetros de entrada
# ----------------------------------------------------------------------
st.sidebar.markdown(
    f"""
    <div style="text-align:center;padding-bottom:0.6rem;border-bottom:1px solid {TEMA['linea']};margin-bottom:0.4rem;">
        <div style="font-size:1.9rem;line-height:1;">🏞️</div>
        <div style="font-family:'Space Grotesk',sans-serif;font-weight:700;font-size:1.05rem;
                    color:{TEMA['texto']};margin-top:4px;">Parámetros de diseño</div>
        <div style="font-size:0.72rem;color:{TEMA['texto_muted']};">Presas de gravedad · análisis de estabilidad</div>
    </div>
    """,
    unsafe_allow_html=True,
)

st.sidebar.header("1. Modelo de geometría")
modelo = st.sidebar.selectbox(
    "Selecciona el perfil de la presa",
    ["Triangular simple", "Trapezoidal con corona", "Compuesto (ejemplo de clase)", "Personalizado (polígono)"],
)

m_arriba_global = 0.0  # para el peso de agua sobre talud, solo aplica en algunos modelos

if modelo == "Triangular simple":
    H = st.sidebar.number_input("Altura H (m)", 0.5, 200.0, 8.0, 0.5)
    m_abajo = st.sidebar.number_input("Talud aguas abajo (m, H:V)", 0.0, 5.0, 0.8, 0.05)
    puntos, B = perfil_triangular(H, m_abajo)

elif modelo == "Trapezoidal con corona":
    H = st.sidebar.number_input("Altura H (m)", 0.5, 200.0, 8.0, 0.5)
    b_corona = st.sidebar.number_input("Ancho de corona (m)", 0.1, 20.0, 1.0, 0.1)
    m_arriba_global = st.sidebar.number_input("Talud aguas arriba (m, H:V)", 0.0, 3.0, 0.1, 0.05)
    m_abajo = st.sidebar.number_input("Talud aguas abajo (m, H:V)", 0.0, 5.0, 0.75, 0.05)
    puntos, B = perfil_trapezoidal(H, b_corona, m_arriba_global, m_abajo)

elif modelo == "Compuesto (ejemplo de clase)":
    H = st.sidebar.number_input("Altura total H (m)", 1.0, 50.0, 3.0, 0.1)
    puntos, B = perfil_compuesto_ejemplo(H)

else:  # Personalizado
    st.sidebar.caption(
        "Ingresa los puntos del contorno de la presa como pares x,y separados "
        "por punto y coma, recorriendo la sección en orden. El primer y el "
        "último punto deben estar sobre la base (y = 0): talón → corona → pie."
    )
    texto_puntos = st.sidebar.text_area(
        "Puntos (x,y; x,y; ...)",
        value="0,0; 0,8; 1,8; 4.6,0",
        height=90,
    )
    try:
        puntos, B = parsear_poligono_custom(texto_puntos)
        H = max(p[1] for p in puntos)
    except Exception as ex:
        st.sidebar.error(f"Error en los puntos: {ex}")
        st.stop()

st.sidebar.header("2. Propiedades de materiales")
gamma_c = st.sidebar.number_input("Peso específico del concreto γc (kgf/m³)", 1500.0, 4000.0, 2300.0, 50.0)
gamma_w = st.sidebar.number_input("Peso específico del agua γw (kgf/m³)", 900.0, 1100.0, 1000.0, 10.0)
L = st.sidebar.number_input("Longitud de análisis L (m)", 0.1, 1000.0, 1.0, 0.1,
                             help="Tramo de presa que se analiza; usa 1 m para un análisis por metro lineal.")

st.sidebar.header("3. Nivel de agua")
hw = st.sidebar.slider("Nivel de embalse hw, aguas arriba (m)", 0.0, float(H), float(min(H, H * 0.9)), 0.05)
h_cola = st.sidebar.number_input(
    "Tirante de agua aguas abajo / de cola (m)", 0.0, float(H), 0.0, 0.1,
    help="Si hay agua del lado del pie de la presa (aguas abajo), genera un empuje "
         "horizontal real que resiste el volteo y el deslizamiento. Pon 0 si no hay.",
)

with st.sidebar.expander("Opciones adicionales (subpresión / agua sobre talud)"):
    considerar_subpresion = st.checkbox("Considerar subpresión (U)", value=False)
    factor_reduccion = st.slider("Factor de reducción por drenes (Cr)", 0.0, 1.0, 1.0, 0.05,
                                  disabled=not considerar_subpresion)
    considerar_agua_talud = st.checkbox(
        "Considerar peso del agua sobre el talud aguas arriba", value=False,
        disabled=(modelo == "Triangular simple"),
        help=(
            "Calcula automáticamente (método del Shoelace) el peso del agua que "
            "queda apoyada sobre la cara aguas arriba si esta es inclinada o "
            "escalonada. Disponible para los modelos Trapezoidal, Compuesto y "
            "Personalizado (polígono); no aplica al Triangular simple, cuya cara "
            "aguas arriba es siempre vertical."
        ),
    )

st.sidebar.header("4. Fricción y cohesión en la base")
mu = st.sidebar.number_input("Coeficiente de fricción μ", 0.3, 1.0, 0.75, 0.01)
cohesion = st.sidebar.number_input("Cohesión / adherencia c (kgf/m²)", 0.0, 50000.0, 0.0, 500.0)

st.sidebar.header("5. Factores de seguridad mínimos")
fs_min_volteo = st.sidebar.number_input("FS mínimo de volteo", 1.0, 3.0, 1.5, 0.05)
fs_min_deslizamiento = st.sidebar.number_input("FS mínimo de deslizamiento", 1.0, 3.0, 1.3, 0.05)

st.sidebar.header("6. Capacidad portante del suelo (opcional)")
considerar_sigma_adm = st.sidebar.checkbox("Verificar contra esfuerzo admisible del suelo", value=False)
sigma_adm = st.sidebar.number_input(
    "σ admisible del suelo (kgf/m²)", 0.0, 1_000_000.0, 9500.0, 100.0,
    disabled=not considerar_sigma_adm,
    help="Esfuerzo de trabajo permitido por el suelo de fundación (de tu estudio de mecánica de suelos).",
)
st.sidebar.caption(
    "Nota: f'c (resistencia del concreto) no se usa aquí porque no afecta la estabilidad "
    "global de la presa (vuelco/deslizamiento/esfuerzos en el suelo); ese dato se usa para "
    "el diseño estructural del concreto, que es una verificación aparte."
)

# ----------------------------------------------------------------------
# CÁLCULOS
# ----------------------------------------------------------------------
res_sin_agua = calcular_caso(
    puntos, B, L, gamma_c, gamma_w, 0.0, False, 1.0, 0.0, False, m_arriba_global,
    fs_min_volteo, fs_min_deslizamiento, mu, cohesion,
)
res_con_agua = calcular_caso(
    puntos, B, L, gamma_c, gamma_w, hw, considerar_subpresion, factor_reduccion, h_cola,
    considerar_agua_talud, m_arriba_global, fs_min_volteo, fs_min_deslizamiento, mu, cohesion,
)

# ----------------------------------------------------------------------
# ENCABEZADO
# ----------------------------------------------------------------------
st.markdown(
    f"""
    <div class="cajetin">
        <div>
            <p class="cajetin-titulo">🏞️ Diseño y Verificación de Presas de Gravedad</p>
            <p class="cajetin-sub">Análisis de estabilidad — presa vacía y presa llena: vuelco, deslizamiento,
            excentricidad y esfuerzos en la base. Los resultados se recalculan al instante con cada cambio.</p>
        </div>
        <div class="cajetin-meta">
            MODELO&nbsp;&nbsp;<b>{modelo}</b><br>
            FECHA&nbsp;&nbsp;<b>{datetime.now().strftime('%d/%m/%Y')}</b><br>
            L&nbsp;=&nbsp;<b>{L:.2f} m</b>
        </div>
    </div>
    """,
    unsafe_allow_html=True,
)

c1, c2, c3, c4 = st.columns(4)
c1.metric("📐 Área de la sección", f"{res_sin_agua['A_poligono']:.2f} m²")
c2.metric("📏 Ancho de base B", f"{B:.2f} m")
c3.metric("⚖️ Peso de la presa (W)", f"{res_sin_agua['W_concreto']:,.0f} kgf")
c4.metric("📈 Altura H", f"{H:.2f} m")

tab1, tab2, tab3, tab4, tab5 = st.tabs([
    "💧 Sin Agua", "🌊 Con Agua", "📊 Resumen y Solución",
    "🧮 Proceso y Solución Manual", "📄 Exportar PDF",
])

# ----------------------------------------------------------------------
# TAB 1: SIN AGUA
# ----------------------------------------------------------------------
with tab1:
    colA, colB = st.columns([1.2, 1])
    with colA:
        st.plotly_chart(
            grafico_seccion(puntos, B, H, 0.0, 0.0, res_sin_agua, "Sección de la presa — Caso SIN AGUA"),
            use_container_width=True,
            key="grafico_seccion_sin_agua",
        )
    with colB:
        st.plotly_chart(
            grafico_esfuerzos(B, res_sin_agua["sigma_talon"], res_sin_agua["sigma_pie"]),
            use_container_width=True,
            key="grafico_esfuerzos_sin_agua",
        )

    col1, col2, col3 = st.columns(3)
    with col1:
        tarjeta_estado("Excentricidad |e| (m)", abs(res_sin_agua["e"]), B / 6, es_mayor_mejor=False)
    with col2:
        tarjeta_sigma("σ Talón", res_sin_agua["sigma_talon"], sigma_adm, considerar_sigma_adm)
    with col3:
        tarjeta_sigma("σ Pie", res_sin_agua["sigma_pie"], sigma_adm, considerar_sigma_adm)

# ----------------------------------------------------------------------
# TAB 2: CON AGUA
# ----------------------------------------------------------------------
with tab2:
    colA, colB = st.columns([1.2, 1])
    with colA:
        st.plotly_chart(
            grafico_seccion(puntos, B, H, hw, h_cola, res_con_agua, "Sección de la presa — Caso CON AGUA"),
            use_container_width=True,
            key="grafico_seccion_con_agua",
        )
    with colB:
        st.plotly_chart(
            grafico_esfuerzos(B, res_con_agua["sigma_talon"], res_con_agua["sigma_pie"]),
            use_container_width=True,
            key="grafico_esfuerzos_con_agua",
        )

    st.subheader("🛡️ Factores de seguridad")
    cols_fs = st.columns(5)
    with cols_fs[0]:
        tarjeta_estado("FS Volteo", res_con_agua["FS_volteo"], fs_min_volteo)
    with cols_fs[1]:
        tarjeta_estado("FS Deslizamiento", res_con_agua["FS_deslizamiento"], fs_min_deslizamiento, fmt="{:.4f}")
    with cols_fs[2]:
        tarjeta_estado("Excentricidad |e| (m)", abs(res_con_agua["e"]), B / 6, es_mayor_mejor=False)
    with cols_fs[3]:
        tarjeta_sigma("σ Talón", res_con_agua["sigma_talon"], sigma_adm, considerar_sigma_adm)
    with cols_fs[4]:
        tarjeta_sigma("σ Pie", res_con_agua["sigma_pie"], sigma_adm, considerar_sigma_adm)

    st.markdown("<div style='height:0.6rem;'></div>", unsafe_allow_html=True)
    g1, g2, g3, g4 = st.columns(4)
    g1.metric("💧 Empuje FH (aguas arriba)", f"{res_con_agua['FH']:,.0f} kgf")
    g2.metric("🌊 Empuje de cola FH2 (aguas abajo)", f"{res_con_agua['FH2']:,.0f} kgf")
    g3.metric("⬆️ Subpresión U", f"{res_con_agua['U']:,.0f} kgf" if considerar_subpresion else "No considerada")
    g4.metric("📊 σ Talón / σ Pie", f"{res_con_agua['sigma_talon']:,.0f} / {res_con_agua['sigma_pie']:,.0f} kgf/m²")

    with st.expander("🔎 Ver detalle de fuerzas verticales consideradas"):
        df_fuerzas = pd.DataFrame(res_con_agua["fuerzas_verticales"])
        df_fuerzas["valor (kgf)"] = df_fuerzas["valor"].map(lambda v: f"{v:,.1f}")
        df_fuerzas["x desde el talón (m)"] = df_fuerzas["x"].map(lambda v: f"{v:.3f}")
        st.dataframe(df_fuerzas[["nombre", "valor (kgf)", "x desde el talón (m)"]], use_container_width=True)

# ----------------------------------------------------------------------
# TAB 3: RESUMEN
# ----------------------------------------------------------------------
with tab3:
    st.subheader("Comparación Sin Agua vs Con Agua")

    tabla = pd.DataFrame({
        "Parámetro": [
            "FS Volteo", "FS Deslizamiento", "Excentricidad e (m)",
            "σ Talón (kgf/m²)", "σ Pie (kgf/m²)", "¿Dentro del tercio medio?",
        ],
        "Sin Agua": [
            "—", "—", f"{res_sin_agua['e']:.4f}",
            f"{res_sin_agua['sigma_talon']:.1f}", f"{res_sin_agua['sigma_pie']:.1f}",
            "Sí" if res_sin_agua["cumple_tercio_medio"] else "No",
        ],
        "Con Agua": [
            f"{res_con_agua['FS_volteo']:.3f}" if np.isfinite(res_con_agua['FS_volteo']) else "∞",
            f"{res_con_agua['FS_deslizamiento']:.4f}" if np.isfinite(res_con_agua['FS_deslizamiento']) else "∞",
            f"{res_con_agua['e']:.4f}",
            f"{res_con_agua['sigma_talon']:.1f}", f"{res_con_agua['sigma_pie']:.1f}",
            "Sí" if res_con_agua["cumple_tercio_medio"] else "No",
        ],
    })
    st.table(tabla)

    cumple_general = (
        res_con_agua["FS_volteo"] >= fs_min_volteo
        and res_con_agua["FS_deslizamiento"] >= fs_min_deslizamiento
        and res_con_agua["cumple_tercio_medio"]
        and res_con_agua["sigma_talon"] >= 0
        and res_con_agua["sigma_pie"] >= 0
    )
    if considerar_sigma_adm:
        cumple_general = cumple_general and max(res_con_agua["sigma_talon"], res_con_agua["sigma_pie"]) <= sigma_adm

    if cumple_general:
        st.success("✅ La presa CUMPLE con todos los criterios de estabilidad evaluados.")
    else:
        st.error("❌ La presa NO CUMPLE con uno o más criterios de estabilidad. Ajusta la geometría o los parámetros.")

    st.caption(
        "Fórmulas: FSvolteo = ΣM resistentes / ΣM volcantes neto (respecto al pie) · "
        "FSdeslizamiento = (N·μ + c·B·L) / (FH − FH2) · "
        "e = x̄ − B/2 (criterio del tercio medio: |e| ≤ B/6) · "
        "σ = N/(B·L) · (1 ± 6e/B). FH2 es el empuje hidrostático del agua aguas abajo (de cola), "
        "si la hay; resiste el volteo y el deslizamiento."
    )

# ----------------------------------------------------------------------
# TAB 4: PROCESO Y SOLUCIÓN MANUAL
# ----------------------------------------------------------------------
with tab4:
    st.subheader("🧮 Proceso y solución manual, paso a paso")
    st.caption(
        "El mismo procedimiento que seguirías con lápiz y papel: fórmula general, "
        "sustitución con los valores actuales del modelo y resultado, en el mismo "
        "orden en que el programa realiza los cálculos internamente."
    )

    caso_pasos = st.radio(
        "Caso a mostrar",
        ["Con agua (caso crítico)", "Sin agua (peso propio)"],
        horizontal=True,
    )

    if caso_pasos == "Con agua (caso crítico)":
        pasos_mostrar = generar_pasos_solucion(
            B, L, gamma_c, gamma_w, hw, h_cola, mu, cohesion, res_con_agua,
            considerar_subpresion, factor_reduccion,
        )
    else:
        pasos_mostrar = generar_pasos_solucion(
            B, L, gamma_c, gamma_w, 0.0, 0.0, mu, cohesion, res_sin_agua,
            False, 1.0,
        )

    for paso in pasos_mostrar:
        st.markdown(f"**{paso['titulo']}**")
        st.markdown(f"*Fórmula:* `{paso['formula']}`")
        for linea in paso["sustitucion"].split("\n"):
            st.code(linea, language=None)
        st.success(paso["resultado"])
        st.markdown("---")

    st.caption(
        "Este mismo desarrollo (caso con agua) se incluye automáticamente en el "
        "informe PDF que puedes generar en la pestaña 'Exportar PDF'."
    )

# ----------------------------------------------------------------------
# TAB 5: EXPORTAR PDF
# ----------------------------------------------------------------------
with tab5:
    st.subheader("📄 Exportar resultados en PDF")
    st.write(
        "Genera un informe en PDF con los parámetros de entrada, la comparación "
        "de resultados (presa vacía / presa llena) y el proceso de solución manual "
        "paso a paso del caso con agua — listo para imprimir o entregar."
    )

    cumple_general_pdf = (
        res_con_agua["FS_volteo"] >= fs_min_volteo
        and res_con_agua["FS_deslizamiento"] >= fs_min_deslizamiento
        and res_con_agua["cumple_tercio_medio"]
        and res_con_agua["sigma_talon"] >= 0
        and res_con_agua["sigma_pie"] >= 0
    )
    if considerar_sigma_adm:
        cumple_general_pdf = cumple_general_pdf and max(
            res_con_agua["sigma_talon"], res_con_agua["sigma_pie"]
        ) <= sigma_adm

    try:
        pdf_bytes = crear_pdf_reporte(
            modelo, B, H, L, gamma_c, gamma_w, hw, h_cola,
            considerar_subpresion, factor_reduccion, mu, cohesion,
            fs_min_volteo, fs_min_deslizamiento, considerar_sigma_adm, sigma_adm,
            res_sin_agua, res_con_agua, cumple_general_pdf,
        )
        st.download_button(
            label="📥 Descargar informe en PDF",
            data=pdf_bytes,
            file_name=f"informe_presa_{datetime.now().strftime('%Y%m%d_%H%M')}.pdf",
            mime="application/pdf",
            use_container_width=True,
        )
        st.caption("El PDF se genera con los valores actuales de la barra lateral; cualquier cambio se refleja al volver a descargarlo.")
    except Exception as ex:
        st.error(
            "No se pudo generar el PDF. Verifica que la librería 'reportlab' esté "
            f"instalada (`pip install reportlab`). Detalle: {ex}"
        )

st.markdown(
    f"""
    <div style="margin-top:2.5rem;padding-top:1rem;border-top:1px solid {TEMA['linea']};
                text-align:center;color:{TEMA['texto_muted']};font-size:0.75rem;">
        Diseño y Verificación de Presas de Gravedad · Análisis basado en los apuntes del curso de Mecánica de Fluidos
    </div>
    """,
    unsafe_allow_html=True,
)
