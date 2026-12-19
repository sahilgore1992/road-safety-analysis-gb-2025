# Road Safety Data Analysis in Great Britain – 2025

AI & Data Science Programming project using open government data.
The notebook analyses the Department for Transport (DfT) road safety open data for 2025 to find out
what is associated with a road collision being fatal or serious rather than slight.

## Research questions
1. **When** do collisions happen, and when are they most serious?
2. **Where and in what conditions** (speed limit, urban/rural, lighting, weather) are they most serious?
3. **Who** is hurt (road-user type, age, sex)?
4. **Which vehicles and drivers** are involved?
5. **Which factor** is most strongly associated with severity?

## Main findings
- 101,525 injury collisions, 183,948 vehicles and 127,883 casualties (1,538 killed) in 2025.
- The busiest hours (weekday 15:00–18:00) have a below-average share of serious collisions; midnight to 05:00 has the highest (about 1 in 3).
- The share of fatal or serious (KSI) collisions rises from 22% on 20 mph roads to 36% on 60 mph roads, then falls to 26% on 70 mph roads, which are separated dual carriageways.
- Rain makes almost no difference to severity once a collision has happened; unlit darkness does (36% vs 25% in daylight).
- Pedestrians, cyclists, motorcyclists and e-scooter riders are 41% of casualties but 58% of those killed or seriously injured.
- Police force area shows the strongest statistical association with severity, mostly because forces record severity in two different ways.

## Files
| File | Purpose |
|---|---|
| `Road_Safety_Analysis_GB_2025.ipynb` | The full analysis (code, charts and commentary) |
| `data/` | The three DfT CSV files and the DfT data guide (optional, see below) |
| `requirements.txt` | Python libraries used |

## How to run
1. Open `Road_Safety_Analysis_GB_2025.ipynb` in Jupyter Notebook (for example in VLab).
2. Choose **Kernel → Restart & Run All**. It takes under a minute.

The notebook looks for the data files in a `data/` folder next to it. If they are not there it downloads
them from the official DfT links, so it also runs from a fresh clone with an internet connection.

Libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`. `openpyxl` is optional: if it is not installed, the notebook reads the data guide spreadsheet with its own standard-library reader.

```
pip install -r requirements.txt
```

## Data source
Department for Transport, *Road Safety Data*, https://www.data.gov.uk/dataset/cb7ae6f0-4be6-4935-9277-47e5ce24a11f/road-safety-data

- Collisions: https://data.dft.gov.uk/road-accidents-safety-data/dft-road-casualty-statistics-collision-2025.csv
- Vehicles: https://data.dft.gov.uk/road-accidents-safety-data/dft-road-casualty-statistics-vehicle-2025.csv
- Casualties: https://data.dft.gov.uk/road-accidents-safety-data/dft-road-casualty-statistics-casualty-2025.csv
- Data guide: https://assets.publishing.service.gov.uk/media/6ab2a71d997a4b2950cced58/dft-road-casualty-statistics-road-safety-open-dataset-data-guide-2025.xlsx

Contains public sector information licensed under the Open Government Licence v3.0.
