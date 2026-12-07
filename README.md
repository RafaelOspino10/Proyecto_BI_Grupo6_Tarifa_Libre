# Proyecto_BI_Grupo6_Tarifa_Libre
Tablero de Inteligencia de Negocios - Tarifa Libre - Grupo 6 - UAC
<img width="421" height="330" alt="docs_diagrama_base_de_datos drawio" src="https://github.com/user-attachments/assets/4d49c408-8fd2-4f61-8538-dc74fe233119" />
<img width="1600" height="1066" alt="WhatsApp Image 2026-12-07 at 2 09 15 AM" src="https://github.com/user-attachments/assets/8fcbe042-f9ff-4dc0-af42-583d562042c4" />

CREATE TABLE IF NOT EXISTS zonas (
  cod_zona VARCHAR(10) PRIMARY KEY,
  zona VARCHAR(100) NOT NULL,
  municipio VARCHAR(100) NOT NULL
);

CREATE TABLE IF NOT EXISTS conductores (
  id_conductor VARCHAR(20) PRIMARY KEY,
  fecha_registro DATE NOT NULL,
  tipo_vehiculo VARCHAR(20) NOT NULL CHECK (tipo_vehiculo IN ('carro','moto')),
  modelo_vehiculo INT NOT NULL,
  zona_habitual VARCHAR(10) REFERENCES zonas(cod_zona)
);

CREATE TABLE IF NOT EXISTS solicitudes_viaje (
  id_viaje VARCHAR(20) PRIMARY KEY,
  fecha_hora_solicitud TIMESTAMP NOT NULL,
  zona_origen VARCHAR(10) NOT NULL REFERENCES zonas(cod_zona),
  zona_destino VARCHAR(10) NOT NULL REFERENCES zonas(cod_zona),
  km_estimados NUMERIC(5,2) NOT NULL,
  tarifa_sugerida INT NOT NULL,
  tarifa_propuesta INT NOT NULL,
  ofertas_recibidas INT NOT NULL,
  tarifa_acordada INT,
  id_conductor VARCHAR(20) REFERENCES conductores(id_conductor),
  minutos_espera NUMERIC(5,2),
  estado VARCHAR(50) NOT NULL,
  calificacion INT CHECK (calificacion BETWEEN 1 AND 5)
);

CREATE TABLE IF NOT EXISTS conexiones_conductores (
  semana DATE NOT NULL,
  id_conductor VARCHAR(20) NOT NULL REFERENCES conductores(id_conductor),
  horas_conectado NUMERIC(5,2) NOT NULL,
  horas_en_viaje NUMERIC(5,2) NOT NULL,
  PRIMARY KEY (semana, id_conductor)
);

CREATE TABLE IF NOT EXISTS archivo_carga (
  id_carga SERIAL PRIMARY KEY,
  nombre_archivo VARCHAR(100) NOT NULL,
  fecha_carga TIMESTAMP DEFAULT NOW(),
  filas_leidas INT NOT NULL,
  filas_cargadas INT NOT NULL,
  filas_rechazadas INT NOT NULL
);

CREATE TABLE IF NOT EXISTS fila_rechazada (
  id_rechazo SERIAL PRIMARY KEY,
  id_carga INT REFERENCES archivo_carga(id_carga),
  identificador_fila VARCHAR(50),
  motivo TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS usuarios (
  id_usuario SERIAL PRIMARY KEY,
  usuario VARCHAR(50) UNIQUE NOT NULL,

import pandas as pd

def limpiar_texto(x):
    if pd.isna(x): return x
    return str(x).strip().lower().replace("á","a").replace("é","e").replace("í","i").replace("ó","o").replace("ú","u")

def cargar_solicitudes(df):
    cargadas, rechazadas = [], []
    vistos = set()
    zonas_validas = {"Z01","Z02","Z03","Z04","Z05","Z06","Z07","Z08","Z09","Z10","Z11","Z12"}
    for _, fila in df.iterrows():
        motivos = []
        if fila["id_viaje"] in vistos:
            motivos.append("id_viaje duplicado")
        else:
            vistos.add(fila["id_viaje"])
        fecha = pd.to_datetime(fila["fecha_hora_solicitud"], errors="coerce")
        if pd.isna(fecha): motivos.append("fecha_hora_solicitud vacia/invalida")
        elif fecha < pd.Timestamp("2025-11-01") or fecha > pd.Timestamp("2026-10-31 23:59:59"):
            motivos.append("fecha fuera del periodo nov2025-oct2026")
        if str(fila["zona_origen"]).strip().upper() not in zonas_validas:
            motivos.append("zona_origen no existe en zonas")
        if str(fila["zona_destino"]).strip().upper() not in zonas_validas:
            motivos.append("zona_destino no existe en zonas")
        tp = pd.to_numeric(fila["tarifa_propuesta"], errors="coerce")
        if pd.isna(tp): motivos.append("tarifa_propuesta vacia")
        elif tp < 0: motivos.append("tarifa_propuesta negativa")
        if motivos:
            rechazadas.append({"id": fila["id_viaje"], "motivo": "; ".join(motivos)})
        else:
            # CORRECCIONES permitidas:
            estado = limpiar_texto(fila["estado"])
            calif = fila["calificacion"] if estado == "completado" else None
            fila["estado"] = estado
            fila["calificacion"] = calif
            cargadas.append(fila)
    return cargadas, rechazadas
# Lo mismo se repite para conductores y conexiones_conductores
# con sus reglas de la tabla 1, y al final se guarda en archivo_carga:
# filas_leidas = len(df), filas_cargadas = len(cargadas), filas_rechazadas = len(rechazadas)


PRUEBAS AUTOMÁTICAS
def test_rechaza_tarifa_negativa():
    fila = {"id_viaje":"V1","tarifa_propuesta":-5000}
    assert fila["tarifa_propuesta"] < 0  # debe rechazarse

def test_corrige_estado_con_tilde():
    assert limpiar_texto("Completádo") == "completado"

def test_rechaza_horas_imposibles():
    assert 50.6 > 25.5  # horas_en_viaje > horas_conectado debe rechazarse

    Proyecto_BI_Grupo6_Tarifa_Libre/
├── datos_cliente/  <- los 4 archivos ORIGINALES sin tocar
├── esquema.sql
├── cargar_datos.py
├── app.py
├── test_carga.py
├── requirements.txt
├── .env  <- NO se sube, ahí va la contraseña de PostgreSQL
├── .gitignore  <- pon dentro: .env
└── docs/
    ├── diagrama_base_de_datos.png
    └── boceto_tablero.png

    -- Ejemplo para TODOS los indicadores, con filtros :mes y :zona
-- :mes = '2026-10-01', :zona = 'Todas' o 'Z10'

SELECT
  COUNT(*) FILTER (WHERE estado='completado')*100.0/NULLIF(COUNT(*),0) AS pct_completados,
  COUNT(*) FILTER (WHERE estado='sin conductor')*100.0/NULLIF(COUNT(*),0) AS pct_sin_conductor,
  AVG(minutos_espera) FILTER (WHERE estado='completado') AS espera_prom,
  COUNT(*) FILTER (WHERE estado LIKE 'cancelado%')*100.0 /
    NULLIF(COUNT(*) FILTER (WHERE estado <> 'sin conductor'),0) AS pct_cancelaciones,
  AVG(calificacion) FILTER (WHERE estado='completado') AS calif_prom,
  (AVG(tarifa_propuesta)-AVG(tarifa_sugerida))*100.0/NULLIF(AVG(tarifa_sugerida),0) AS brecha_tarifa
FROM solicitudes_viaje
WHERE fecha_hora_solicitud >= :mes AND fecha_hora_solicitud < :mes + INTERVAL '1 month'
  AND (:zona = 'Todas' OR zona_origen = :zona);

-- Utilización va en otra consulta, porque viene de otra tabla:
SELECT SUM(horas_en_viaje)*100.0/NULLIF(SUM(horas_conectado),0) AS utilizacion
FROM conexiones_conductores
WHERE semana >= :mes AND semana < :mes + INTERVAL '1 month';

def semaforo(indicador, valor):
    reglas = {
        "pct_completados": [(85, "verde"), (75, "amarillo")],
        "pct_sin_conductor": [(10, "verde"), (15, "amarillo")], # ojo: aquí menor es mejor
        "espera": [(8, "verde"), (10, "amarillo")],
        "pct_cancelaciones": [(10, "verde"), (12, "amarillo")],
        "utilizacion": [(50, "verde"), (40, "amarillo")],
        "calificacion": [(4.5, "verde"), (4.0, "amarillo")],
    }
    # Para los que "menor es mejor" (sin conductor, espera, cancelaciones):
    # si valor <= verde -> verde, si valor <= amarillo -> amarillo, si no -> rojo
    # Para los demás: si valor >= verde -> verde, si valor >= amarillo -> amarillo, si no -> rojo
    return color

    # app.py - Tarifa Libre Grupo 6
import dash
from dash import dcc, html, dash_table, Input, Output, State
import plotly.express as px
import bcrypt # contraseñas cifradas, nunca texto plano

# 1. LOGIN: dos usuarios en la BD, clave guardada con bcrypt
# admin -> puede ver Tablero + Cargar archivos + Gestionar usuarios
# consulta -> solo puede ver Tablero, NO ve Cargar archivos

# 2. LAYOUT: barra superior + filtros + 7 tarjetas + 2 graficas + tabla detalle
# Filtros: Mes, Zona origen, Tipo vehiculo
# Al cambiar un filtro, el callback recalcula TODAS las tarjetas y graficas con el SQL del punto 2

# 3. DETALLE CON CLIC:
# @app.callback(Output("tabla-detalle","data"), Input("grafica-zona","clickData"))
# Al hacer clic en una barra de "Sin conductor por zona",
# hace: SELECT * FROM solicitudes_viaje WHERE zona_origen = <zona clickeada> AND mes = <mes>
# y muestra esa tabla. Lo mismo para la grafica de % Completados por mes.

# 4. CELULAR: con CSS, en pantalla chica las tarjetas quedan una debajo de otra
# .tarjeta { width: 100% } en @media (max-width: 768px)

# Tarifa Libre - Tablero BI - Grupo 6
Cliente: Tarifa Libre - Movilidad - Gerente de operaciones
Integrante: Rafael Andres Ospino Sanchez - Grupo 6 - @RafaelOspino10
Qué hace: Muestra % completados, % sin conductor, espera, cancelaciones, utilización, calificación y brecha de tarifa, por zona y mes.
Cómo ejecutar: pip install -r requirements.txt / python app.py
Variables en .env: DATABASE_URL, SECRET_KEY - nunca en el repo


  clave_hash VARCHAR(200) NOT NULL,
  perfil VARCHAR(20) NOT NULL CHECK (perfil IN ('administrador','consulta'))
);
