# Styrene-plant-data-analysis
Cleans hourly sensor data from a styrene plant (synthetic dataset), detects shutdowns and restarts. Calculates yield and energy KPIs across catalyst cycles.

## How to run
1. Open the notebook in Google Colab.
2. Upload `styrene_plant_data.csv`.
3. Select Runtime → Run all.

## Power BI Dashboard

To explore it interactively, download `styrene_plant_dashboard.pbix` and open it in Power BI Desktop.

### Steady-State Performance
![Steady-state performance](performance.png)

Shows average feed, production and yield by month and catalyst cycle. Monthly yield declines within each cycle and is higher again at the start of the next.

### Energy Intensity
![Energy intensity](energy.png)

Shows fuel energy and electricity used per tonne of styrene. Across the six months, higher yield coincides with lower fuel energy per tonne.

### Plant Availability
![Plant availability](availability.png)

Shows the share of recorded hours in steady operation, which is 96.6% overall. July is lowest at 89.2%.
