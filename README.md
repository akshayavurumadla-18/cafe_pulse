# Cafe Pulse - Understanding Food Trends

A Python data analysis and visualization prototype built for the B.Tech (CSE - Cyber Security) academic project at Geethanjali College of Engineering and Technology (2026-2027).

- **Team:** K. Vaishnavi (25R11A6234), V. Akshaya (25R11A6264)
- **Guide:** Ms. G. Sri Lavanya, Assistant Professor
- LIVE PROTOTYPE:https://akshayavurumadla-18.github.io/cafe_pulse/

## Features
- Creates and processes a 20-record simulated cafe dataset (`2026-01-01` to `2026-01-20`)
- Computes `Total_Sales` and order `Hour` using Pandas
- Generates 7 charts: Popular Food Items, Category-wise Revenue, Revenue by Food Item, Day-wise Sales, Ordering Pattern Heatmap, Peak Ordering Hours, and Date-wise Sales Trend
- Interactive Streamlit prototype (`app.py`) with date/category/item filters, KPIs, and custom CSV upload

## Run Locally

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# Windows CMD:        .venv\Scripts\activate.bat
# macOS / Linux:      source .venv/bin/activate

pip install -r requirements.txt

# Option A: Generate CSV + 7 PNG charts in outputs/
python cafe_pulse.py

# Option B: Launch interactive dashboard prototype
streamlit run app.py
