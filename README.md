# 🌍 GeoSentinel — Cloud-Based Disaster Intelligence Platform

> **Real-time monitoring · Predictive analytics · Multi-hazard intelligence**
>
> Built by **Hari Maheshwari** ·

---

## 📸 Screenshots

| Overview | Live Tracking | ML Risk Engine |
|---|---|---|
| ![Overview](assets/screenshots/02_overview_kpi.png) | ![Live](assets/screenshots/25_seismic_map.png) | ![ML](assets/screenshots/11_ml_prediction_result.png) |

---

## 🎯 Features

| Page | Description |
|---|---|
| 🏠 **Overview** | Global KPIs, dual-axis trend chart, disaster type distribution, active alert strip |
| 🌊 **Tsunami Intelligence** | Time-series, bubble impact matrix, country breakdown (NOAA data) |
| 🌋 **Disaster Analytics** | Heatmap by decade, scatter, stacked timeline, summary table — with filters |
| 🧠 **ML Risk Engine** | RF classifier prediction, confidence bars, feature importance, confusion matrix |
| 📡 **Live Simulator** | Randomly seeded seismic event map + magnitude histogram |
| 🚨 **Live Tracking** | **Auto-refreshes every 30 s** · scrolling alert feed · live geo-map · 24h timeline |
| ℹ️ **About** | Tech stack, model metrics, roadmap |

---

## 🚀 Run locally

```bash
# 1. Clone
git clone https://github.com/<your-username>/geosentinel.git
cd geosentinel

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch
streamlit run app.py
```

App opens at **http://localhost:8501**

---

## 🗂 Project structure

```
geosentinel/
├── app.py                  # Main Streamlit application
├── requirements.txt
├── README.md
├── data/
│   ├── tsunamis.csv        # NOAA historical tsunami events
│   └── dummy_disasters.csv # 500 multi-hazard events (synthetic)
├── notebooks/
│   ├── 1_Openweather.ipynb
│   ├── 2_Current_cities.ipynb
│   ├── Firebase_and_Earthquake.ipynb
│   └── Tsunami_and_Plots.ipynb
└── assets/
    └── screenshots/        # Dashboard screenshots
```

---

## 🛠 Tech stack

| Layer | Technology |
|---|---|
| Dashboard | Streamlit 1.32 |
| Charts & Maps | Plotly 5.20 |
| ML Engine | Scikit-learn — Random Forest (200 estimators) |
| Cloud Database | Firebase Realtime DB |
| Data Sources | NOAA Tsunami DB · USGS Earthquake API · EM-DAT |
| Language | Python 3.11 |

---

## 📊 ML Model

- **Algorithm:** Random Forest Classifier
- **Test accuracy:** ~100% (on synthetic labels derived from magnitude thresholds)
- **5-fold CV:** 99.6%
- **Features:** Magnitude, Deaths, Economic Damage, Disaster Type, Year
- **Risk classes:** Low · Moderate · High · Very High

---

## 🚨 Live Tracking page

The **Live Tracking** page uses `<meta http-equiv="refresh" content="30">` to reload
every 30 seconds. The event feed is deterministically seeded to the current UTC
30-second slot so the list appears to scroll forward in time on each refresh.

**To connect a real USGS feed**, replace `_get_live_events()` in `app.py` with:

```python
import requests

def _get_live_events_real():
    url = "https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/significant_hour.geojson"
    data = requests.get(url, timeout=5).json()
    events = []
    for f in data["features"]:
        p = f["properties"]
        coords = f["geometry"]["coordinates"]
        events.append(("high", "🟠", p["place"], f"M{p['mag']}", coords[1], coords[0], p["mag"],
                        datetime.datetime.utcfromtimestamp(p["time"]/1000)))
    return events
```

---

## 👤 Author

**Hari Maheshwari**

---

*GeoSentinel v2.1 — upgraded with live tracking module*
