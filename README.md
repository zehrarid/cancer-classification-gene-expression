## Hematological Cancer Classification Using Gene Expression Data

**Project Overview**

This project investigates the classification of hematological malignancies using high-dimensional gene-expression data and machine learning techniques.

A central challenge in microarray-based classification is the high-dimensional, small-sample-size (p ≫ n) problem, where thousands of gene-expression features are available for relatively few patient samples.

The study aims to investigate how feature selection and dimensionality reduction can reduce the number of features while maintaining reliable classification performance across different hematological cancer datasets.

The project is being developed as part of a graduate-level Machine Learning course.

The repository includes fixed-split and nested CV results, a preprocessing ablation and probe-level interpretation.

**Research Questions**


**RQ1:** How do different feature selection methods affect the classification performance of machine learning models on cancer gene expression datasets?

**RQ2:** How does the number of selected genes affect classification performance across different cancer gene expression datasets and machine learning models?


**Datasets**

The data-loading notebooks use [Golub ALL/AML](https://www.kaggle.com/datasets/crawford/gene-expression) and [Shipp DLBCL/FL](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE68895). Downloads require network access. Feature counts refer to probes. Multiple probes can map to the same gene.

**Reproducibility**

The project uses Python 3.13. The five nested CV repeats use outer seeds 42–46. Patient assignments and fold seeds are stored in `splits/`.

Environment setup

Clone the repository.

Create and activate a Python virtual environment.

Install the required dependencies:


```bash
python -m pip install -r requirements.txt
```


To inspect saved experiments, open [05_results.ipynb](code/05_results.ipynb)
and run its cells in order. It reads the result CSVs without fitting models.
Tables and figures are written under `results/final_analysis/`.

| Notebook | Purpose |
| --- | --- |
| [01_eda](code/01_eda.ipynb) | Inspect the cohorts, check fixed splits and export EDA figures. |
| [02_modeling](code/02_modeling.ipynb) | Run fixed-split and nested CV experiments and generate training diagnostics. Full training takes several hours. |
| [03_ablation](code/03_ablation.ipynb) | Evaluate baseline models without log2 using the same folds. |
| [04_interpretability](code/04_interpretability.ipynb) | Map probe IDs, verify selected refits and estimate permutation importance. |
| [05_results](code/05_results.ipynb) | Compare experiments, test paired differences and export tables and plots. |

Use a separate kernel for each notebook. To reproduce the EDA and importance
figures, use notebooks 01 and 04 respectively. Keep a separate working copy
when running full experiments to preserve the original timing measurements.

The raw datasets are not committed to the repository.
