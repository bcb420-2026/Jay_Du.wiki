# Differential Expression Analysis Log

**Date:** February 10th, 2026  
**Duration:** 4 hours

---

## Objections

Completed the differential expression analysis, statistical validation, and visualization for the following series:
**GSE ID:** GSE223077  

---

## Procedures

- Model Fitting: Utilized estimateDisp() and glmQLFit() to fit a generalized linear model.
- Statistical Testing: Executed the QL F-test
- Visualization (Volcano): Generated Volcano plots using ggplot2 to visualize the relationship between magnitude of change (logFC) and statistical significance (-log10 P-value).
- Visualization (Heatmap): Constructed a ComplexHeatmap of the top 50 DEGs.

---

## Results

All code and results are available on GitHub:  
👉 [Differential Expression Analysis Project](https://github.com/bcb420-2026/Jay_Du/tree/main/in_class_exercises/differential_expression/docs/)


**Key Learnings:** 
* **Model Selection:** Utilizing the **Quasi-Likelihood (QL) F-test** in `edgeR` offered a robust, conservative approach for estimating dispersion, which is essential for ensuring reliable results in studies with small replicate sizes.
* **Multiple Testing Correction:** Applying the **Benjamini-Hochberg (BH)** procedure was a critical step to control the False Discovery Rate (FDR); this correction filtered out approximately 750 expected false positives, resulting in a set of **2,487** statistically significant DEGs.
* **Threshold Strategy:** Setting an **FDR < 0.05** without an additional log-fold change filter allowed for a more comprehensive capture of the smoking response, highlighting coordinated shifts in oxidative stress and inflammatory pathways that might be missed with more restrictive magnitude cutoffs.
* **Clustering Dynamics:** Visualization through heatmap analysis revealed that **Genotype** (ADGRG6_kd vs. WT) served as the primary driver for sample clustering, indicating that the loss of the ADGRG6 mechanosensor fundamentally reshapes the cellular transcriptome even before the impact of acute smoke exposure.

---

## Next Step

Complete Assignment 1 and prepare for enrichment analysis.

---

## Reference

Isserlin, R. (2026, Feb 10). Exercise_differential_expression (GitHub). https://github.com/bcb420-2026/Exercise_differential_expression  

Isserlin, R. (2026, Feb 10). Lecture 6 - Differential Expression. BCB420H1 S LEC0101 (Quercus). https://q.utoronto.ca/courses/415975/files/41929669?module_item_id=7568912.

Robinson, Mark D., David J. McCarthy, and Gordon K. Smyth. 2010. “edgeR: A Bioconductor Package for Differential Expression Analysis of Digital Gene Expression Data.” Bioinformatics 26 (1): 139–40.