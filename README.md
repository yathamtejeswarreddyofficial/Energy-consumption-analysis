# Energy Consumption Pattern Analysis - Week 6

## Project Overview

This repository contains a **Week 6 Energy Consumption Pattern Analysis** project based on ACORN demographic/category data. The project analyzes consumption behavior across ACORN segments, detects unusual consumption patterns, groups similar patterns using clustering, and presents insights through Python visualizations and a Power BI dashboard.

The analysis is useful for understanding how different customer or household categories behave in terms of energy-related consumption and for suggesting energy-saving actions.

---

## Key Features

- Loads and prepares ACORN-based consumption data from a CSV file
- Handles multiple file encodings such as UTF-8, Latin-1, ISO-8859-1, CP1252, and UTF-16
- Extracts ACORN category columns from `ACORN-A` to `ACORN-Q`
- Builds a consumption matrix for analysis
- Extracts energy-related housing and finance features
- Detects anomalies using:
  - Z-score method
  - IQR method
- Applies K-Means clustering to identify consumption pattern groups
- Performs temporal/rolling pattern analysis
- Generates visual dashboards using Python
- Includes a Power BI dashboard file for interactive reporting
- Provides energy-saving recommendations based on cluster behavior

---

## Files in This Repository

```text
.
├── Untitled27.tex          # LaTeX export of the Python notebook/report
├── output_0_1.png         # Generated Python visualization dashboard
├── output_0_2.png         # Generated anomaly/analysis visualization
├── Week 6.pbix.zip        # Zipped Power BI report/dashboard file
└── README.md              # Project documentation
```

> Note: The original dataset file `acorn_details .csv` is referenced in the notebook/exported code but is not included in the uploaded ZIP. Add the dataset to the project folder before running the analysis.

---

## Dataset Information

The project expects an ACORN details CSV file with the following type of columns:

```text
MAIN CATEGORIES
CATEGORIES
ACORN-A
ACORN-B
ACORN-C
...
ACORN-Q
```

From the executed output, the dataset used in the analysis had:

- **826 rows**
- **19 columns**
- **17 ACORN category columns**
- Data loaded successfully using **Latin-1 encoding**

The code originally refers to this local path:

```python
C:\Users\Yatha\Downloads\acorn_details .csv
```

For GitHub usage, keep the CSV inside the repository and update the path like this:

```python
DATASET_PATH = "acorn_details.csv"
```

---

## Technologies Used

- **Python**
- **Pandas** - data loading and preprocessing
- **NumPy** - numerical operations
- **Matplotlib** - visualization
- **Seaborn** - statistical plots
- **Scikit-learn** - scaling, clustering, and PCA
- **SciPy** - statistical analysis and peak detection
- **Power BI** - dashboard/report creation
- **LaTeX** - exported notebook/report format

---

## Python Libraries Required

Install the required libraries using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

Optional, if you want to work with notebooks:

```bash
pip install notebook jupyter
```

---

## How to Run the Python Analysis

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/energy-consumption-pattern-analysis.git
cd energy-consumption-pattern-analysis
```

### 2. Add the Dataset

Place your dataset file in the project folder:

```text
acorn_details.csv
```

If your file name contains spaces, either rename it or update the path in the Python code.

Recommended name:

```text
acorn_details.csv
```

### 3. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

### 4. Run the Analysis

The uploaded file is a LaTeX export of a notebook. To run the project easily, copy the Python code from the notebook/export into a file such as:

```text
energy_consumption_analysis.py
```

Then run:

```bash
python energy_consumption_analysis.py
```

---

## Power BI Dashboard

The repository includes a zipped Power BI file:

```text
Week 6.pbix.zip
```

### To Open It

1. Extract `Week 6.pbix.zip`.
2. Open the extracted `.pbix` file using **Microsoft Power BI Desktop**.
3. Refresh or reconnect the data source if required.
4. Explore the dashboard visuals.

The Power BI dashboard is titled around **Energy Consumption Analysis** and contains interactive visualizations based on ACORN category consumption values.

---

## Analysis Workflow

### Step 1: Data Loading and Preparation

The project loads the ACORN CSV dataset and tries different encodings to avoid file-reading errors. It extracts the `MAIN CATEGORIES`, `CATEGORIES`, and ACORN segment columns.

### Step 2: Energy Feature Extraction

The code focuses on housing and finance-related categories because these are useful for energy consumption analysis. It extracts features such as:

- House value
- House size
- Housing expenditure

### Step 3: Consumption Matrix Creation

The project converts ACORN category values into a numerical matrix where each feature can be analyzed across ACORN groups.

### Step 4: Anomaly Detection

Two anomaly detection techniques are used:

- **Z-score anomaly detection**
- **IQR-based anomaly detection**

The analysis output detected:

- **167 Z-score outliers**
- **202 IQR outliers**

### Step 5: Clustering

K-Means clustering is used to divide consumption patterns into groups.

The executed output showed:

| Cluster | Number of Features | Average Consumption |
|--------:|-------------------:|--------------------:|
| Cluster 1 | 132 | 105.63 |
| Cluster 2 | 45 | 106.93 |

### Step 6: Visualization

The project generates visual dashboards showing:

- Consumption pattern clusters
- Distribution of consumption values
- ACORN category comparisons
- PCA-based cluster separation
- Rolling average patterns
- Anomaly analysis

Generated images included:

```text
output_0_1.png
output_0_2.png
```

### Step 7: Recommendations

The project generates energy-saving recommendations based on consumption clusters and anomaly patterns.

---

## Sample Recommendations

The analysis suggests actions such as:

- Implement real-time energy monitoring systems
- Use smart metering for high-consumption groups
- Conduct energy audits for properties with abnormal usage
- Promote smart thermostats and lighting controls
- Encourage energy-efficient appliances and LED lighting
- Use time-based pricing to reduce peak demand
- Provide personalized energy-saving tips for different ACORN segments
- Run community energy-efficiency challenges and incentive programs

---

## Results Summary

From the available executed output:

- Dataset loaded successfully using `latin1` encoding
- Final dataset shape: `(826, 19)`
- ACORN categories found: `17`
- Consumption matrix shape: `(177, 17)`
- Features analyzed: `177`
- Energy features extracted: `2 categories`
- Z-score anomalies detected: `167`
- IQR anomalies detected: `202`
- K-Means clustering created `2 consumption pattern clusters`

---

## Screenshots / Visual Outputs

Add the generated images to your README using GitHub markdown:

```markdown
![Consumption Dashboard](output_0_1.png)

![Anomaly Dashboard](output_0_2.png)
```

Preview:

![Consumption Dashboard](output_0_1.png)

![Anomaly Dashboard](output_0_2.png)

---

## Suggested Repository Name

```text
energy-consumption-pattern-analysis
```

Alternative names:

```text
acorn-energy-consumption-analysis
week-6-energy-analysis-dashboard
energy-usage-pattern-detection
```

---

## Project Applications

This project can be used for:

- Energy consumption behavior analysis
- Customer segmentation
- Smart meter planning
- Energy-saving recommendation systems
- Utility company decision support
- Power BI dashboard reporting
- Data analytics portfolio projects

---

## Future Improvements

- Add the original CSV dataset or a sample dataset
- Convert the LaTeX-exported notebook into a clean `.ipynb` or `.py` file
- Add a Streamlit dashboard for web-based interaction
- Improve anomaly detection using Isolation Forest or DBSCAN
- Add predictive modeling for future consumption
- Include more detailed Power BI dashboard screenshots
- Add automated report generation

---

## Author

**Yatham Tejeswar Reddy**

---

## License

This project is for educational and portfolio purposes. You may add an open-source license such as MIT if you want others to reuse the code.
