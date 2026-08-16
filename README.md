# Emergency Department Patient Flow & Capacity Optimization

## Project Overview

Emergency departments operate in complex environments where patient arrivals, length of stay (LOS), clinical acuity, disposition, and prolonged visits can affect patient flow and resource utilization.

This project analyzes emergency department data to explore patient-flow patterns, identify prolonged ED stays, evaluate periods of higher observed workload, and test whether information available around patient arrival contains predictive signal for extended ED stays.

The project demonstrates an end-to-end healthcare data science workflow combining:

- Data preparation and feature engineering
- Exploratory data analysis
- Patient-flow analysis
- Predictive modeling
- Workload and capacity-oriented analysis
- Translation of analytical findings into operational insights

The analysis is based on a small sample of **222 ED visits**. Therefore, the results should be interpreted as exploratory and hypothesis-generating rather than as validated estimates of hospital performance.

---

## Business Problem

Emergency Department performance depends not only on how many patients arrive, but also on how long those patients remain in the department and how patient characteristics and operational pathways interact with ED throughput.

Prolonged ED stays may increase resource utilization and contribute to operational pressure. Identifying when prolonged stays occur and which characteristics are associated with them can help healthcare organizations determine where deeper operational investigation may be warranted.

This project addresses three primary questions:

1. **What patterns can be observed in ED arrivals and length of stay?**
2. **Can patient and arrival characteristics help identify visits at higher risk of exceeding 12 hours in the ED?**
3. **Which time periods show relatively higher observed ED workload within the available sample?**

The goal is not to prescribe staffing levels or clinical interventions. Instead, the project demonstrates an analytical framework that could support ED capacity planning when applied to a larger and more comprehensive operational dataset.

---

## Dataset

The project uses data derived from the **MIMIC-IV Emergency Department (MIMIC-IV-ED) Demo dataset**.

The final analytical dataset contains:

- **222 ED visits**
- **17 analysis-ready variables**
- Patient arrival information
- Triage acuity
- Arrival transport
- ED disposition
- Arrival date and time characteristics
- Emergency Department length of stay
- Indicators for prolonged and extreme ED stays

A prolonged ED stay was defined for this exploratory analysis as:

> **ED Length of Stay > 12 hours**

Within the sample:

- **31 visits (14.0%)** exceeded 12 hours
- **6 visits (2.7%)** exceeded 24 hours
- Median ED LOS was approximately **5.8 hours**
- Mean ED LOS was approximately **8.1 hours**

The difference between the mean and median reflects a right-skewed LOS distribution influenced by a relatively small number of long ED stays.

---

## Analytical Workflow

### 1. Data Understanding

The initial analysis examined:

- Dataset structure and completeness
- ED arrival and departure timestamps
- Length-of-stay distribution
- Prolonged ED stays
- Patient disposition
- Arrival transport
- Triage acuity
- Temporal arrival patterns

Extreme LOS observations were investigated rather than automatically removed because prolonged encounters may represent operationally meaningful events.

---

### 2. Data Preparation & Feature Engineering

The ED and triage data were combined into an analysis-ready dataset.

Features engineered for downstream analysis included:

- `ed_los_hours`
- `arrival_hour`
- `arrival_day`
- `arrival_month`
- `arrival_shift`
- `is_weekend`
- `admitted`
- `prolonged_12h`
- `extreme_24h`
- `acuity_group`

Data-quality checks were performed to identify duplicate encounters, invalid timestamps, missing LOS values, and missing acuity information.

The final processed dataset contained **222 unique ED visits with no missing LOS values or duplicate stay IDs**.

---

## Exploratory Data Analysis

## Key Visualizations

### ED Arrival Patterns

![Emergency Department Arrivals by Hour](reports/figures/ed_arrivals_by_hour.png)

ED arrivals in the sample were concentrated from late morning through the evening, with the highest observed arrival volume at 18:00.

### Arrival Volume and Observed LOS Workload

![ED Arrival Volume and Observed LOS Workload](reports/figures/ed_hourly_workload.png)

Arrival volume alone did not fully capture the observed workload. Combining arrival counts with cumulative LOS hours provides an additional perspective on periods of potentially higher operational burden.

### Prolonged ED Stays by Arrival Shift

![Prolonged ED Stay Rate by Arrival Shift](reports/figures/prolonged_stays_by_shift.png)

The afternoon shift showed the highest observed proportion of ED visits exceeding 12 hours. These findings are descriptive patterns from the 222-visit sample.

---

### ED Length of Stay

The sample showed:

- **Median LOS:** ~5.8 hours
- **Mean LOS:** ~8.1 hours
- **LOS >12 hours:** 31 visits (14.0%)
- **LOS >24 hours:** 6 visits (2.7%)

The higher mean relative to the median indicates a right-skewed LOS distribution.

A sensitivity analysis showed that removing visits longer than 24 hours reduced mean LOS from approximately **8.1 to 7.0 hours**, while the median changed only slightly.

For this reason, median LOS was emphasized when describing the typical ED stay.

---

### Prolonged Stays by Arrival Transport

Among the major arrival groups:

- **Ambulance:** 16.5% prolonged stays
- **Walk-in:** 12.0% prolonged stays

This represents an observed association within the sample and should not be interpreted as evidence that ambulance arrival causes longer ED stays.

Clinical severity and other patient characteristics may contribute to the observed difference.

---

### Prolonged Stays by Acuity

Prolonged stays were concentrated primarily among acuity levels **2 and 3**, which also represented most encounters in the dataset.

Observed prolonged-stay rates included:

- **Acuity 2:** 18.6%
- **Acuity 3:** 14.4%

These results suggest that acuity may contain useful information for investigating ED throughput, but the sample is not sufficiently large to establish stable population-level relationships.

---

### Length of Stay by Disposition

Disposition also showed differences in observed ED LOS.

Transfer patients had the highest observed prolonged-stay rate and median LOS, while patients ultimately discharged home also accounted for a meaningful number of prolonged encounters.

These patterns may warrant further investigation of patient transitions, discharge processes, and transfer pathways in a larger operational dataset.

---

## Predictive Modeling

A proof-of-concept classification model was developed to explore whether information available around the time of ED arrival could help identify visits at higher risk of exceeding 12 hours.

### Target

`prolonged_12h`

- Negative cases: **191 (86.0%)**
- Positive cases: **31 (14.0%)**

Because the target was imbalanced, model evaluation emphasized metrics beyond accuracy.

---

### Baseline Model

A majority-class baseline achieved approximately:

- **Accuracy:** 86.7%
- **Recall:** 0.00
- **Precision:** 0.00
- **F1:** 0.00
- **ROC-AUC:** 0.50

Although the accuracy appeared high, the baseline failed to identify any prolonged ED stays.

This demonstrates why accuracy alone can be misleading when evaluating imbalanced healthcare outcomes.

---

### Logistic Regression

A balanced logistic regression model was developed as an interpretable proof-of-concept.

On the held-out test sample, the model achieved approximately:

- **Accuracy:** 0.511
- **Precision:** 0.136
- **Recall:** 0.500
- **F1:** 0.214
- **ROC-AUC:** 0.607

Because the test set contained only **45 encounters and 6 positive cases**, these metrics are highly sensitive to individual observations and should not be interpreted as stable performance estimates.

---

### Cross-Validation

Five-fold stratified cross-validation was used to better assess model stability.

Average performance:

| Metric | Mean ± SD |
|---|---:|
| ROC-AUC | **0.602 ± 0.073** |
| Recall | **0.548 ± 0.194** |
| Precision | **0.175 ± 0.047** |
| F1 | **0.265 ± 0.076** |

The model showed modest discriminatory signal but insufficient stability and precision for operational or clinical deployment.

The largest logistic-regression coefficients were primarily associated with acuity, followed by arrival timing and transport characteristics. These coefficients are interpreted only as exploratory model signals, not as validated risk factors or causal relationships.

---

## Capacity & Workload Analysis

Arrival volume alone does not represent the full operational burden of an Emergency Department.

For this reason, the project also examined:

> **Total LOS hours associated with patients arriving during each period**

This was used as an exploratory **observed workload proxy**.

It does **not** represent actual simultaneous ED occupancy, required staffing, or bed utilization.

---

### Hourly Workload

ED activity was concentrated from late morning through the evening.

Within the sample, approximately **16:00–18:00** combined relatively high arrival volume with elevated cumulative LOS workload.

However, the hour with the highest arrival volume did not necessarily have the highest proportion of prolonged stays.

This suggests that:

> **Patient volume alone may not fully explain prolonged ED stays.**

Patient characteristics, disposition, acuity, and operational processes may also influence ED throughput.

---

### Workload by Shift

The afternoon shift accounted for:

- **85 visits**
- Median LOS of approximately **6.6 hours**
- **823.5 cumulative LOS hours**
- **17.6% prolonged stays**

The evening shift had a similar number of visits (**78**) but showed a lower prolonged-stay proportion (**10.3%**).

These differences are descriptive observations from the available sample rather than estimates of actual shift-level ED performance.

---

### Day-of-Week Patterns

Observed workload also varied across days.

Friday had the highest number of visits in the sample, while Sunday showed higher observed LOS measures and a larger proportion of prolonged stays.

Because the dataset contains only 222 encounters, these day-level differences cannot establish a consistent weekly operational pattern.

---

## Operational Interpretation

The analysis provides several exploratory signals that could guide a more comprehensive ED operations study:

- Demand was concentrated from late morning through the evening.
- The afternoon period accounted for the largest observed cumulative LOS workload.
- Approximately 14% of encounters exceeded 12 hours.
- High arrival volume did not consistently correspond with higher prolonged-stay rates.
- Acuity, arrival transport, disposition, and arrival timing showed potentially relevant relationships with prolonged ED stays.
- A small number of very long encounters had a meaningful effect on average LOS.
- Predictive modeling showed some signal but insufficient performance and stability for real-world use.

Together, these results suggest that ED throughput should be evaluated as a combination of **patient volume, patient mix, LOS, disposition, and operational processes**, rather than through arrival counts alone.

---

## Potential Operational Applications

With a sufficiently large and comprehensive dataset, this analytical framework could be expanded to support:

- Demand forecasting
- Shift-level staffing analysis
- ED occupancy forecasting
- Bed-capacity planning
- Early identification of patients at risk for prolonged stays
- Boarding analysis
- Admission and discharge process optimization
- Transfer workflow analysis
- Laboratory and imaging turnaround analysis
- Scenario modeling for staffing and capacity changes

---

## Major Limitation: Sample Size

The most important limitation of this project is the **small sample size of 222 ED visits**.

This limitation becomes increasingly important when the dataset is divided by:

- hour of arrival,
- day of week,
- arrival shift,
- transport mode,
- acuity,
- disposition,
- or combinations of these characteristics.

Some resulting subgroups contain very few observations. Consequently, estimates may be unstable and sensitive to individual encounters.

The limited number of prolonged stays (**31 positive cases**) also substantially constrains predictive modeling and prevents reliable assessment of model generalizability.

### How the results should be interpreted

The findings in this project should therefore be considered:

> **descriptive, exploratory, and hypothesis-generating.**

They should **not** be interpreted as:

- statistically validated estimates of ED performance,
- evidence of causal relationships,
- validated clinical risk factors,
- staffing recommendations,
- hospital capacity requirements,
- or a deployable predictive model.

The project instead provides a **glimpse into the types of patient-flow and workload patterns that can be investigated using ED operational data**.

The observed patterns provide useful hypotheses for further investigation, but a substantially larger dataset covering a longer period would be required to determine whether these patterns are reproducible, statistically stable, and generalizable to broader ED operations.

---

## Additional Data Needed for True Capacity Optimization

A comprehensive ED capacity-optimization analysis would benefit from additional operational variables such as:

- Continuous ED census
- Number of staffed ED beds
- Physician and nursing staffing by shift
- Boarding time
- Time from decision-to-admit to inpatient bed placement
- Inpatient bed availability
- Laboratory turnaround time
- Imaging turnaround time
- Consultation delays
- Waiting-room time
- Door-to-provider time
- Discharge processing time
- Patient arrivals over a substantially longer time period

These variables would allow patient demand to be linked more directly with available capacity and operational constraints.

---

## Repository Structure

```text
emergency-department-flow-analytics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_preparation.ipynb
│   ├── 03_exploratory_analysis.ipynb
│   ├── 04_predictive_modeling.ipynb
│   └── 05_capacity_optimization.ipynb
│
├── reports/
│   └── figures/
│
├── .gitignore
└── README.md
```

---

## Notebook Guide

### `01_data_understanding.ipynb`

Initial exploration of the ED data, including LOS validation, prolonged stays, disposition, arrival patterns, transport mode, acuity, and extreme encounters.

### `02_data_preparation.ipynb`

Data cleaning, validation, feature engineering, and creation of the analysis-ready dataset.

### `03_exploratory_analysis.ipynb`

Exploratory analysis of ED arrivals, LOS, prolonged stays, acuity, transport, disposition, shifts, and temporal patterns.

### `04_predictive_modeling.ipynb`

Proof-of-concept logistic regression model for identifying ED visits at risk of exceeding 12 hours, including baseline comparison and stratified cross-validation.

### `05_capacity_optimization.ipynb`

Operational analysis combining arrival volume and LOS workload to explore temporal demand patterns relevant to ED capacity planning.

---

## Technologies

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Scikit-learn**
- **Jupyter Notebook**
- **Git**
- **GitHub**

---

## Key Takeaway

This project demonstrates how Emergency Department data can be transformed from raw encounter records into an operational analytics framework spanning patient-flow analysis, prolonged-stay identification, predictive modeling, and capacity-oriented workload assessment.

The small sample prevents the findings from being generalized or used for real-world operational decision-making. However, the project demonstrates the analytical methodology and highlights the questions that a larger ED dataset could answer with substantially greater reliability.

In a production setting, the next step would be to apply this framework to a larger longitudinal dataset containing both patient-level and operational capacity data, validate the observed patterns, and develop models capable of supporting real-time ED flow and resource-planning decisions.