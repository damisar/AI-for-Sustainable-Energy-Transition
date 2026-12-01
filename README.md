# AI for Sustainable Energy Transition

**Day-ahead solar forecasting, carbon-aware EV charging, and school heating audits with Python**
[Open the Jupyter notebook](./notebook/AI_transition_lab4_completed.ipynb)

How much is a better solar forecast worth? When should an EV depot charge to cut emissions? How much energy did an AI heating platform save after accounting for a warmer winter?

This city energy case study uses **28,464 hourly records** from January 2023 to March 2026 to investigate these questions.

## Key findings

| Analysis | What I tested | Result |
|---|---|---|
| Solar forecasting | A day-ahead Random Forest forecast for a **50 MW solar farm**, compared with a baseline that repeats the previous day's production. | Daylight test MAE fell from **2.96 MW to 1.36 MW**, a **54% reduction**. Estimated annual net savings were **€289,000** after the forecasting service fee. |
| EV charging | Overnight charging for **100 EVs**, scheduled using hourly grid carbon intensity under two depot power caps. | The **350 kW** schedule cut simulated emissions by **40%** and halved peak power compared with uncontrolled charging. |
| School heating | A baseline for **200 schools** fitted to pre-installation data using heating degree-days and a weekday indicator. | Energy use fell by **10.8% year over year**. Estimated net savings were **3.3%** after weather adjustment and accounting for the platform’s own energy use. |

## Solar forecasting and imbalance costs

The Random Forest uses day-ahead irradiance and cloud-cover forecasts, temperature, hour of day, and day of year. The data were split chronologically for training, validation, and testing. Both forecasts were scored on the same daylight hours using mean absolute error (MAE).

![Measured solar output, previous-day baseline, and Random Forest forecast from 4 to 10 August 2025](./figures/solar_forecast_test_week.png)

*The figure shows one test week. The 54% reduction in daylight MAE covers the full July–December 2025 test period.*

Across the six-month test period, estimated imbalance costs fell from **€407,000 to €188,000**. Doubling the six-month savings gives an estimated **€439,000 per year** in avoided costs and **€289,000 per year** after the **€150,000** service fee. Actual annual savings could differ as solar output, forecast errors, and imbalance prices vary by season.

## Carbon-aware EV charging

Each strategy delivers **2,000 kWh per night** within the same charging window, from **18:00 to 07:00**. Uncontrolled charging starts immediately. The carbon-aware schedule fills the lowest-carbon hours first, subject to the depot’s power cap.

![Annual charging emissions and peak charging power for three EV depot strategies](./figures/ev_charging_tradeoff.png)

| Charging strategy | Simulated annual emissions | Peak depot power |
|---|---:|---:|
| Uncontrolled | 295.4 t CO₂ | 700 kW |
| Carbon-aware, 700 kW cap | 171.0 t CO₂ | 700 kW |
| Carbon-aware, 350 kW cap | 176.1 t CO₂ | 350 kW |

The lower cap halves peak power at the cost of **5.1 additional tonnes of CO₂** compared with the 700 kW carbon-aware schedule. The simulation uses measured carbon intensity. A live depot would schedule from forecasts, so realised emissions savings could differ.

## School heating savings audit

A linear regression fitted to two pre-installation heating seasons estimates what the schools would have used under the weather and weekdays of the 2025–26 season. The baseline predicts **49.40 GWh** without the platform, compared with **47.73 GWh** measured.

![Raw year-over-year decline, weather-adjusted savings, and net school heating savings](./figures/school_heating_savings.png)

*The raw decline was 10.8%. The weather-adjusted estimate was 3.4%, falling to 3.3% after subtracting the platform’s own energy use.*

The baseline captures weather and weekdays. Holidays, occupancy, and changes to heating schedules could also influence the savings estimate.

## Run locally

Clone the repository and install the dependencies.

```bash
git clone https://github.com/damisar/AI-for-Sustainable-Energy-Transition.git
cd AI-for-Sustainable-Energy-Transition
python -m pip install -r requirements.txt
```

If the dataset is missing from your local copy, place the course-provided `energy_transition_hourly.csv` alongside the notebook. Launch Jupyter and run the cells from top to bottom.

```bash
jupyter notebook AI_transition_lab4_completed.ipynb
```

**Tools** · Python, Jupyter Notebook, pandas, NumPy, Matplotlib, and scikit-learn.

## Author and course context

**DAMISA Rasaq Oluwasegun**

Adapted from the *Sustainable Energy Transition Strategies* lab for the MSc in Sustainable Energy Futures at ECE Paris.