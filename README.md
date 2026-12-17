# Hackathon Final Air Pollution App 🚀

- Predict PM2.5 using AI
- Animated heatmap with timeline
- City filtering
- Cloud haze overlay for high pollution
- Fully deployable on Streamlit Cloud!

<!-- ARCH-OVERVIEW:START -->
## 🏗️ Architecture at a Glance

### Architecture diagram

```mermaid
flowchart LR
    F["Features per city and date<br/>satellite AOD · temperature · humidity<br/>wind speed · pressure"] --> M["PM2.5 regression model<br/>(scikit-learn, trained offline)"]
    M --> P[("predictions.csv<br/>Predicted_PM2.5 · lat · lon · date · city")]
    P --> APP["Streamlit app (app.py)"]
    APP --> FL["Sidebar filters<br/>city · date range · PM2.5 threshold"]
    FL --> MAP["Folium map<br/>HeatMapWithTime + haze overlay"]
```

### Basic workflow

1. PM2.5 is predicted from satellite **aerosol optical depth (AOD)** and weather data for Indian cities. The predictions are stored in `predictions.csv`.
2. The **Streamlit** app loads the predictions.
3. The user filters by city, date range and a PM2.5 alert threshold.
4. A **Folium** map shows an animated heatmap over time, with a haze overlay where pollution is above the threshold.

### Tech stack

| Layer | Technologies |
|---|---|
| App | Streamlit |
| Data | pandas |
| Maps | Folium, `HeatMapWithTime`, streamlit-folium |
| ML | scikit-learn (model trained outside this repository) |
| Hosting | Streamlit Community Cloud (ready to deploy) |

### Algorithms & models

| Algorithm / model | Purpose |
|---|---|
| **Regression on AOD + meteorology** (scikit-learn) | Estimates PM2.5 from satellite and weather features |
| **Time-indexed heatmap** | Shows how pollution changes day by day |
| **Threshold classification** | Marks cities above the chosen PM2.5 level |
<!-- ARCH-OVERVIEW:END -->
