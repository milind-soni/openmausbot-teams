---
name: jetsmart-flight-scraper
description: "JetSmart flight scraper for Colombian routes. Execute python3 viajes.py to search flights, or python3 generate_report.py for the enhanced ida+vuelta report. Use when user asks: buscar vuelos, vuelos baratos, escapada, micro-escapada, cheapest flights, flight prices, disponibilidad asientos, radar oportunidades, or natural queries like 'vuelos a Cartagena este finde', 'mejor precio Lima', 'cuántos asientos PEI-MDE', 'escapada caribe'. Maps natural language to specific --ruta and --fecha arguments."
---

# JetSmart Flight Scraper - Agent Protocol

## CRITICAL: How This Skill Works

**You are the BRIDGE between natural language and the VuelosBaratos scripts.**

Two scripts available:
1. **`viajes.py`** — Ejecuta la búsqueda de vuelos (scraping real)
2. **`generate_report.py`** — Genera reporte mejorado IDA + VUELTA desde datos históricos

---

## SCRIPT 1: viajes.py (Scraping)

### Natural Language → Command Mapping

**Date Extraction Patterns:**

| User says | Extract | Command |
|----------|---------|---------|
| "este fin de semana" | today + tomorrow | default 2-day |
| "este finde" | today + tomorrow | default 2-day |
| "la próxima semana" | next 7 days | calculate dates |
| "el 15 de junio" | 15/06/2026 | `--fecha 15/06/2026` |
| "entre el 15 y 20 de junio" | 15/06/2026 to 20/06/2026 | `--fecha 15/06/2026 20/06/2026` |
| "el sábado que viene" | next Saturday | calculate date |
| "mañana" | tomorrow | calculate date |
| "para hoy" | today | default (today is included) |
| "fin de mes" | last days of month | calculate dates |

**Route Extraction Patterns:**

| User says | Extract | Command |
|----------|---------|---------|
| "a Cartagena" | CTG | `--ruta PEI CTG` (assume PEI origin) |
| "desde Medellín a Santa Marta" | MDE→SMR | `--ruta MDE SMR` |
| "PEI a Lima" | PEI→LIM | `--ruta PEI LIM` |
| "vuelos Bogotá" | BOG | `--ruta PEI BOG` |
| "a San Andrés" | ADZ | `--ruta PEI ADZ` |
| "Cali a Bogotá" | CLO→BOG | `--ruta CLO BOG` |

**City Code Mapping:**
```
PEI = Pereira (Matecaña)
MDE = Medellín (José María Córdova)
BOG = Bogotá (El Dorado)
CLO = Cali (Alfonso Bonilla Aragón)
CTG = Cartagena (Rafael Núñez)
SMR = Santa Marta (Simón Bolívar)
ADZ = San Andrés (Gustavo Rojas Pinilla)
BAQ = Barranquilla (Ernesto Gerhart)
LIM = Lima, Perú (Jorge Chávez)
SCL = Santiago, Chile (Arturo Merino Benítez)
PUJ = Punta Cana, RD (Punta Cana International)
CUZ = Cusco, Perú (Alejandro Velasco Astete)
```

### Command Execution

**ALWAYS use full path:**
```bash
cd ~/Proyectos/VuelosBaratos && python3 viajes.py [ARGS]
```

**Available flags:**
```bash
# Default search (all routes, today + tomorrow)
python3 viajes.py

# Specific route
python3 viajes.py --ruta ORIGEN DESTINO

# With custom date
python3 viajes.py --ruta ORIGEN DESTINO --fecha DD/MM/YYYY

# With date range
python3 viajes.py --ruta ORIGEN DESTINO --fecha DD/MM/YYYY DD/MM/YYYY

# Optional flags
python3 viajes.py --headless  # Chrome sin interfaz
python3 viajes.py --verbose   # Logs de debug
python3 viajes.py --manual    # Modo Selenium completo
python3 viajes.py --no-cache  # Sin cache de 48h
```

---

## SCRIPT 2: generate_report.py (Reporte IDA + VUELTA)

**Genera el reporte mejorado con prioridad: ORIGEN → DESTINO → FECHA → HORARIO**

Cada línea de vuelo muestra:
- Horario: `HH:MM→HH:MM`
- Vuelo: código (ej: `JA5412`)
- Asientos + semáforo: `💺6🟡` (6 asientos, disponibilidad media)
- Precio: `USD 6.72`

**Ejecutar:**
```bash
cd ~/Proyectos/VuelosBaratos && python3 generate_report.py
```

**El reporte incluye:**
1. **Header** con contadores (vuelos ida, vuelos vuelta, ciudades origen)
2. **Sección IDA** — organizado por ORIGEN → DESTINO → FECHA → VUELOS
3. **Sección VUELTA** — organizado por ORIGEN → DESTINO → FECHA → VUELOS
4. **Mejores precios** — referencia rápida
5. **Asientos críticos** — vuelos con 💺2🔴 o menos, reservar YA

**Estructura del reporte:**
```
🛫 IDA — Rutas por ORIGEN → DESTINO → FECHA
  📍 *PEI* — 2 destino(s)
    ◈ PEI → CTG  (1 vuelos)
      📅 03/06/2026
        19:34→20:54  JA5540   💺6🟡  USD 6.74

🔄 VUELTA — Rutas por ORIGEN → DESTINO → FECHA
  📍 *← BOG*  (vuelos de regreso)
    ◈ CTG → BOG  (5 vuelos)
      📅 04/06/2026
        07:32→09:05  JA5169   💺6🟡  USD 6.72
```

---

## Data Flow: How Reports Connect

```
viajes.py (scraping)
    ↓
historico/vuelos_YYYY-MM-DD_HHMMSS.json
    ↓
generate_report.py (análisis + reporte ida+vuelta)
    ↓
Salida legible para usuario
```

El `generate_report.py` lee automáticamente el archivo JSON más reciente en `historico/`.

---

## Step-by-Step: Answering User Queries

### Query tipo "dame los vuelos de hoy"

**Execute:**
```bash
cd ~/Proyectos/VuelosBaratos && python3 viajes.py
```

**Present using generate_report.py:**
```bash
cd ~/Proyectos/VuelosBaratos && python3 generate_report.py
```

### Query tipo "buscar flights specific route"

**Execute viajes.py:**
```bash
cd ~/Proyectos/VuelosBaratos && python3 viajes.py --ruta PEI CTG
```

### Query tipo "cuántos asientos hay"

1. Execute viajes.py
2. Look for `💺X` in output
3. If `💺≤4🔴` → alert: "Reservar YA"

### Query tipo "escapada a la playa"

1. Execute viajes.py or generate_report.py
2. Look at Caribbean destinations (CTG, SMR, ADZ)
3. Check round-trip availability in radar section

---

## Output Reading Guide

### Semáforo de disponibilidad:
```
🟢 ALTA  = más de 10 asientos
🟡 MEDIA = 5-10 asientos  
🔴 BAJA  = menos de 5 asientos (RESERVAR YA)
```

### Formato de línea de vuelo:
```
HH:MM→HH:MM  VUELO   💺X🟡   USD XX.XX
```
Ejemplo: `11:35→12:41  JA5133   💺5🟡  USD 6.66`

---

## Complete Examples

### "Vuelos a Cartagena este finde"

**Thought:** Destination CTG, origin PEI (default), date this weekend
**Execute:**
```bash
cd ~/Proyectos/VuelosBaratos && python3 viajes.py --ruta PEI CTG
```

**Present:**
```
Encontré X vuelos de Pereira a Cartagena:

🛫 IDA:
  📍 PEI → CTG
    📅 04/06/2026
      11:55→13:14  JA5413   💺5🟡  USD 6.72
      19:26→20:45  JA5417   💺6🟡  USD 6.72

🔄 VUELTA:
  📍 ← CTG (vuelos de regreso)
    ◈ CTG → MDE  (7 vuelos)
      📅 04/06/2026
        16:08→17:20  JA5422   💺6🟡  USD 6.74
```

### "Cuántos asientos hay MDE→BOG mañana"

**Execute:**
```bash
cd ~/Proyectos/VuelosBaratos && python3 viajes.py --ruta MDE BOG --fecha 05/06/2026
```

**Then present generate_report.py:**
```bash
cd ~/Proyectos/VuelosBaratos && python3 generate_report.py | grep -A5 "MDE → BOG"
```

### "Escapada corta, qué puedo hacer"

**Execute:**
```bash
cd ~/Proyectos/VuelosBaratos && python3 generate_report.py
```

Look at:
- Caribbean destinations (CTG, SMR, ADZ) - top priority escapes
- Flights with `💺≥6🟢` - high availability
- Prices under USD 10

---

## Date Calculations

```python
from datetime import datetime, timedelta

# Today
hoy = datetime.now()

# Tomorrow
manana = (hoy + timedelta(days=1)).strftime("%d/%m/%Y")

# This weekend
if hoy.weekday() < 5:  # Mon-Fri
    dias_sabado = 5 - hoy.weekday()
    sabado = (hoy + timedelta(days=dias_sabado)).strftime("%d/%m/%Y")
    domingo = (hoy + timedelta(days=dias_sabado + 1)).strftime("%d/%m/%Y")

# Next Saturday
prox_sabado = (hoy + timedelta(days=(5 - hoy.weekday() + 7) % 7 or 7)).strftime("%d/%m/%Y")
```

---

## Error Handling

**"❌ No se pudo autenticar"**
→ Check credentials in `.env`: `grep JETSMART .env`

**"Sin vuelos disponibles"**
→ Try other dates or routes

**Timeout / API error**
→ Retry or suggest `--verbose`

**File not found for generate_report.py**
→ Run `viajes.py` first to generate historical data

---

## IMPORTANT: Always Execute Real Commands

**NEVER make up flight data. ALWAYS execute the script to get real results.**

Workflow:
1. Construct the correct command
2. Execute it
3. Parse the REAL output
4. Present REAL data to the user

---

## Project Path

```
~/Proyectos/VuelosBaratos/
├── viajes.py              # Scraper principal
├── generate_report.py     # Reporte IDA + VUELTA mejorado
├── historico/             # JSON outputs (auto-generated)
│   └── vuelos_YYYY-MM-DD_HHMMSS.json
├── chrome_profile/        # Sesión persistente Chrome
├── requirements.txt
├── .env.example
└── venv/
```