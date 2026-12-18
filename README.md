# Artificial Intelligence & Soft Computing

**Amirkabir University of Technology** · Department of Civil and Environmental Engineering  
Instructor · Dr. Moghadam

Five civil engineering assignments explore how data quality affects decisions about buildings, roads and bridges. The first two notebooks focus on cleaning measurements. The remaining three estimate construction costs, prioritize pavement inspections and classify earthquake damage.

## Assignments

| HW | Case study | Methods | Files |
|:--:|:---|:---|:---|
| 01 | **Building energy audits** | NumPy timing, unit checks and missing data | [Notebook](HW01%20-%20Using%20Libraries/Code.ipynb) · [Report](HW01%20-%20Using%20Libraries/Report.pdf) · [Brief](HW01%20-%20Using%20Libraries/Assignment.pdf) · [CSV](HW01%20-%20Using%20Libraries/building_energy_audit.csv) |
| 02 | **Corridor 7 traffic** | Outlier detection, hourly aggregation and scaling | [Notebook](HW02%20-%20Data%20Preprocessing/Code.ipynb) · [Report](HW02%20-%20Data%20Preprocessing/Report.pdf) · [Brief](HW02%20-%20Data%20Preprocessing/Assignment.pdf) · [CSV](HW02%20-%20Data%20Preprocessing/corridor7_traffic.csv) |
| 03 | **Construction costs** | Simple and multiple linear regression | [Notebook](HW03%20-%20Regression/Code.ipynb) · [Report](HW03%20-%20Regression/Report.pdf) · [Brief](HW03%20-%20Regression/Assignment.pdf) · [XLSX](HW03%20-%20Regression/building_construction_cost.xlsx) |
| 04 | **Pavement inspections** | Decision trees and support vector machines | [Notebook](HW04%20-%20Classification%20with%20Decision%20Trees%20and%20SVM/Code.ipynb) · [Report](HW04%20-%20Classification%20with%20Decision%20Trees%20and%20SVM/Report.pdf) · [Brief](HW04%20-%20Classification%20with%20Decision%20Trees%20and%20SVM/Assignment.pdf) · [CSV](HW04%20-%20Classification%20with%20Decision%20Trees%20and%20SVM/PaveCare.csv) |
| 05 | **Bridge pier damage** | Neural networks and random forests | [Notebook](HW05%20-%20ANN%20and%20Random%20Forest/Code.ipynb) · [Report](HW05%20-%20ANN%20and%20Random%20Forest/Report.pdf) · [Brief](HW05%20-%20ANN%20and%20Random%20Forest/Assignment.pdf) · [CSV](HW05%20-%20ANN%20and%20Random%20Forest/ColDamage.csv) |

Open a **Report** for the findings or a **Notebook** for the calculations and saved outputs. Each **Brief** contains the original questions. The last link in each row opens the source dataset.

## A closer look at the energy audits

A threshold of 50 would miss 26 heating readings in a suspected unit conversion batch and change seven readings outside it. Grouping by audit firm and month revealed 69 ThermoScan records from January through June 2023 with the same recording precision. After conversion from MJ to kWh, their median heating-to-cooling ratio fell from 3.112 to 0.864, close to 0.846 for the other buildings. The first report explains the evidence and the limits of this inference.

## Run the notebooks

Use Python 3.12 and run the following commands from the repository root.

```bash
python -m venv .venv
```

Activate the environment in PowerShell with `.\.venv\Scripts\Activate.ps1` or on macOS and Linux with `source .venv/bin/activate`. Then install the dependencies and start JupyterLab.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open the chosen assignment folder in JupyterLab and select `Code.ipynb`. Use **Restart Kernel and Run All Cells**. Keep the CSV or Excel workbook beside the notebook with its original filename. HW02 writes generated figures and tables to its local `outputs/` folder. Benchmark timings vary by machine.

## Course materials

The assignment briefs and datasets are included for coursework. The reports credit the group members. Keep the repository private while the files contain student identifiers.
