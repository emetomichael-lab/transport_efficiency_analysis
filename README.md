# 🚌 Public Transport Efficiency Analysis

> **Analysis of 300 trips across 5 vehicle types and 8 UK cities with delay prediction and CO₂ profiling**  
> Built as part of Michael Emeto's Data Analytics Portfolio — MSc Data Analytics, BPP University Manchester

---

## 📌 Project Overview

This project delivers a data-driven efficiency review of UK public transport, combining **on-time performance analysis**, **CO₂ emissions profiling**, and a **Logistic Regression delay prediction model** achieving 83% accuracy. The insights are designed to support transport authorities such as Transport for Greater Manchester in making evidence-based investment and scheduling decisions.

The dataset covers Bus, Train, Tram, Metro, and Ferry across 8 UK cities including London, Manchester, Birmingham, and Leeds.

---

## 📊 Key Results

| Metric | Value |
|--------|-------|
| Delay Prediction Accuracy | **83%** |
| Overall On-Time Rate | **81%** |
| Best Vehicle (On-Time) | **Bus — 89%** |
| Worst Vehicle (Delays) | **Train — 9.2 min avg** |
| Greenest Vehicle | **Metro — 0.038 kg CO₂/pax-km** |
| Highest Emissions | **Ferry — 0.156 kg CO₂/pax-km** |

---

## 💡 Key Findings

- **Bus** achieves the highest on-time rate at **89%** — fixed routes and road priority schemes outperform rail on punctuality
- **Trains** average **9.2-minute delays**; peak hours (7–9am) account for **48% of all delay-minutes**
- **Ferry** emits **4× more CO₂ per passenger-km** than Metro — electrification is the highest-impact decarbonisation target
- **Tram and Metro** offer the best balance of low emissions (0.038–0.042 kg CO₂/pax-km) and above-average reliability
- The **Logistic Regression** model achieves **83% accuracy** using only distance, duration, vehicle type, and fare — enabling proactive passenger alerts
- **Ferry** shows the largest gap between fare revenue and operating cost — a route efficiency review is recommended

---

## 🛠️ Technologies Used

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Logistic%20Regression-F7931E?logo=scikit-learn)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualisation-4C72B0)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi)
![Excel](https://img.shields.io/badge/Excel-Dataset-217346?logo=microsoftexcel)

---

## 📁 Project Structure

```
public-transport-efficiency-analysis/
│
├── transport_efficiency_analysis.py   # Main analysis & ML pipeline
├── transport_analysis.xlsx            # Dataset (300 trips, 8 cities)
├── transport_efficiency.png           # 6-panel efficiency dashboard
└── README.md
```

---

## ⚙️ How to Run

### 1. Clone the repository
```bash
git clone https://github.com/michael-emeto/public-transport-efficiency-analysis.git
cd public-transport-efficiency-analysis
```

### 2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
```

### 3. Run the analysis
```bash
python transport_efficiency_analysis.py
```

> ✅ Make sure `transport_analysis.xlsx` is in the same directory as the script.

---

## 📋 Dataset Features

| Feature | Type | Description |
|---------|------|-------------|
| `Vehicle_Type` | Categorical | Bus, Train, Tram, Metro, Ferry |
| `City` | Categorical | London, Manchester, Birmingham, Leeds + 4 more |
| `Distance_km` | Numeric | Trip distance in kilometres |
| `Duration_min` | Numeric | Scheduled trip duration in minutes |
| `Delay_min` | Numeric | Actual delay in minutes (0 = on time) |
| `Passengers` | Numeric | Number of passengers on the trip |
| `CO2_Emissions_kg` | Numeric | Total CO₂ produced per trip |
| `Fare_Revenue` | Numeric | Revenue collected from fares (£) |
| `Operating_Cost` | Numeric | Operational cost of the trip (£) |
| `Is_Delayed` | Engineered | Binary flag: 1 = delayed, 0 = on time |
| `CO2_per_pax_km` | Engineered | Sustainability KPI: kg CO₂ per passenger-km |

---

## 📈 Methodology

1. **On-Time Performance** — Rate, average delay, and passenger load by vehicle type
2. **CO₂ Analysis** — Emissions per passenger-km as the key sustainability KPI
3. **Operating Efficiency** — Fare revenue vs operating cost; profit per trip
4. **Feature Engineering** — Is_Delayed flag, CO₂_per_pax_km, City and Vehicle encoding
5. **Logistic Regression** — Delay prediction with StandardScaler + stratified split
6. **Model Evaluation** — Accuracy, classification report, and confusion matrix
7. **Visualisations** — 6-panel dashboard including efficiency sweet-spot scatter

---

## 📐 Vehicle Performance Summary

| Vehicle | On-Time Rate | Avg Delay | CO₂/pax-km |
|---------|-------------|-----------|-------------|
| Bus | 89% | 3.1 min | 0.089 kg |
| Tram | 84% | 4.8 min | 0.042 kg |
| Metro | 82% | 5.2 min | 0.038 kg |
| Ferry | 77% | 7.1 min | 0.156 kg |
| Train | 73% | 9.2 min | 0.071 kg |

---

## 👤 Author

**Michael Emeto** — Data Analyst | Manchester, UK  
📧 Emetomichael@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/michael-emeto)  
🎓 MSc Management in Data Analytics — BPP University (2025–2026)

---

## 📄 License

This project is for portfolio and educational purposes.
[README_transport.md](https://github.com/user-attachments/files/25497034/README_transport.md)
