# Family ties and Titanic survival

Elevate Labs · Data Analyst Internship · Task 5

Did passengers with one to three recorded relatives have higher survival rates than passengers with no recorded relatives?

![Survival by number of relatives](family_rates.png)

## Findings

- Survival was 57.9% for passengers with one to three recorded relatives, 30.4% for those with none and 16.1% for those with four or more.
- The one-to-three group had higher survival than the zero group in all three passenger classes.
- Only two second-class passengers had four or more recorded relatives. Both survived. This small group cannot support a broad conclusion.

![Class comparisons with sample sizes](class_comparison.png)

## Method

The analysis adds SibSp and Parch to count siblings, spouses, parents and children aboard. A zero count does not rule out friends or other companions. Group comparisons include all 891 passengers. Age plots use the 714 available ages. The findings describe associations in the training sample.

## Run the notebook

Open [Titanic_Family_EDA.ipynb](Titanic_Family_EDA.ipynb) in Jupyter with [train.csv](train.csv) in the same directory. Install pandas, matplotlib and seaborn, then run all cells. In Google Colab, select train.csv when prompted. The notebook saves six PNG charts.

[Read the report](Family_Survival_Report.pdf) · [Kaggle dataset](https://www.kaggle.com/competitions/titanic/data)
