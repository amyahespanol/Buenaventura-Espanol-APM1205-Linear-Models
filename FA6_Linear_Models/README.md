# Formative Assessment 6: Analysis of Covariance (ANCOVA) and Orthogonal Linear Contrasts

**Author:** Bonn Andrei M. Buenaventura

## Assessment Overview
This repository contains the complete, reproducible statistical analysis for **Formative Assessment 6: Analysis of Covariance and Linear Contrasts**, implemented in Python using a Jupyter Notebook (`.ipynb`) alongside its rendered HTML report (`.html`).

## Dataset Description
- **Dataset:** Fisher's Iris Dataset (`sklearn.datasets.load_iris`)
- **Observations:** 150 flowers balanced equally across three species (`setosa`, `versicolor`, `virginica`; $n = 50$ per species)
- **Prescribed Model Variables:**
  - **Response Variable ($Y$):** `Sepal_Width` (cm)
  - **Categorical Factor:** `Species` (ordered as `setosa`, `versicolor`, `virginica`)
  - **Covariate ($X$):** `Sepal_Length` (cm)

## Research Objective
Investigate whether mean sepal width differs significantly among the three Iris species after controlling for sepal length using Analysis of Covariance (ANCOVA), evaluate the homogeneity of regression slopes assumption, and test two mutually orthogonal linear contrasts:
- **$C_1 = (1, -0.5, -0.5)$:** *Setosa* versus the average of *Versicolor* and *Virginica*
- **$C_2 = (0, 1, -1)$:** *Versicolor* versus *Virginica*

## Key Statistical Findings
- **Parallel-Slopes Assumption Violated:** The `Species:Sepal_Length` interaction is highly statistically significant ($F(2, 144) = 10.2011$, $p = 7.19 \times 10^{-5}$), so the **interaction ANCOVA model** (`Sepal_Width ~ Species * Sepal_Length`) is retained ($R^2 = 0.6227$, Adjusted $R^2 = 0.6096$).
- **Other Model Assumptions Met:** Linearity, normality of residuals (Shapiro-Wilk $W = 0.9897$, $p = 0.3389$), and homogeneity of variance (median-centered Levene's $F(2, 147) = 0.3508$, $p = 0.7047$; Breusch-Pagan $BP = 6.7797$, $p = 0.2375$) are all satisfied.
- **Orthogonal Linear Contrasts (evaluated at grand mean `Sepal_Length` $= 5.8433$ cm):**
  - **$C_1$ (Setosa vs. Avg of Versicolor & Virginica):** Highly significant for both adjusted mean sepal width ($+1.3258$ cm, $t(144) = 12.4735$, $p = 1.13 \times 10^{-24}$) and regression slope ($+0.5227$ cm/cm, $t(144) = 4.3353$, $p = 2.72 \times 10^{-5}$).
  - **$C_2$ (Versicolor vs. Virginica):** Not statistically significant for adjusted mean sepal width ($-0.0609$ cm, $t(144) = -0.8542$, $p = 0.3944$) or regression slope ($+0.0878$ cm/cm, $t(144) = 0.9047$, $p = 0.3671$).
  - Sensitivity checks at the shared covariate overlap midpoint (`Sepal_Length` $= 5.4$ cm) confirm identical conclusions ($C_1 = +1.0940$ cm, $p = 1.88 \times 10^{-29}$; $C_2 = -0.0999$ cm, $p = 0.3167$).

## Repository Contents
| File | Description |
| :--- | :--- |
| `FA6_ANCOVA_Contrasts.ipynb` | Complete, pre-executed Jupyter Notebook containing all Python source code, statistical outputs, tables, plots, and interpretations. |
| `FA6_ANCOVA_Contrasts.html` | Self-contained rendered HTML report ready for browser viewing or PDF printing. |
| `README.md` | Assessment overview, dataset summary, key findings, and reproduction instructions. |
| `requirements.txt` | Exact Python package dependencies for reproducible execution. |

## Instructions for Reproducing the Results
1. Clone this repository:
   ```bash
   git clone <your-repository-url>
   cd <your-repository-folder>
   ```
2. Install the required Python libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter Notebook or VS Code and run all cells in `FA6_ANCOVA_Contrasts.ipynb`, or re-render the HTML report from the command line:
   ```bash
   jupyter nbconvert --to html --execute FA6_ANCOVA_Contrasts.ipynb
   ```
