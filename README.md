# IoT Room Temperature Analysis

Exploratory data analysis of about 97,600 temperature readings from IoT sensors placed **inside** and **outside** a room, recorded between 28 July and 8 December 2018.

## Dataset
[Temperature Readings: IoT Devices](https://www.kaggle.com/datasets/atulanandjha/temperature-readings-iot-devices) on Kaggle. The CSV is not included in this repo, so please download it from the link.

## Key Findings
- **Outside is hotter and far more variable.** The average outside reading is about 36.3 °C versus 30.5 °C inside, and outside readings range from about 26 to 50 °C.
- **Inside is stable.** Hourly inside averages stay within about 29–31.5 °C, and almost all inside readings fall between 25 and 35 °C.
- **The month matters outside, not inside.** Outside averages jump from about 31–32 °C (July to September) to about 40 °C (October and November), while the inside stays roughly flat.
- **Daily pattern outside.** Temperatures rise sharply between 3 AM and 6 AM, peak around 6 AM, and then decline through the day.
- **Inside and outside are only weakly related** (correlation about 0.40).

![Average temperature by month](images/monthly_average.png)
![Temperature by hour of day](images/hourly_average.png)

## What I Did
- Cleaned the data (converted dates, removed a duplicate reading)
- Compared inside and outside temperatures by hour and by month
- Visualised distributions, spreads, and relationships with Seaborn and Matplotlib

## Limitations
The sensors were in a testing phase and recorded at irregular intervals, some readings look like outliers, and July and December are partial months. Some patterns, like the early-morning peak, may partly reflect when the data happened to be recorded.

## Tools
Python, Pandas, NumPy, Seaborn, Matplotlib

## How to Run
1. Download `IOT-temp.csv` from the Kaggle link above.
2. Open `iot-temperature-analysis.ipynb` in Google Colab or Jupyter.
3. Update the file path in the loading cell and run all cells.
