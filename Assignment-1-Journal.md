# Journal and Process Log: Assignment 1

**Date:** February 10th, 2026  
**Duration:** 17 hours  

Completed the data selection, preprocessing, and differential expression analysis for the following series:  
**GSE ID:** GSE223077

---

## Objectives

To identify, preprocess, and perform differential expression analysis on a high-quality human RNA-seq dataset (GSE223077) to investigate the transcriptomic response of Alveolar Type II cells to cigarette smoke and ADGRG6 knockdown

---

## Procedure

- Selection: Pivoted search from "nicotine" to "cigarette smoke" to find a dataset with sufficient biological replicates (n=3 per group).
- Cleaning: Filtered non-standard gene identifiers (e.g., "AL" and "AS" prefixes) using a biomaRt validation loop against the HUGO database.
- Normalization: Applied TMM normalization via edgeR to correct for library size variation (ranging from 40M to 80M reads).
- Analysis: Utilized the Quasi-Likelihood (QL) pipeline to estimate dispersion and test contrasts between groups.

---

## Result

All code and results are available on GitHub:  
👉 [BCB420 Assignment 1 - GSE223077 Analysis](https://github.com/bcb420-2026/Jay_Du/A1_JayDu.Rmd)  

Successfully mapped and retained 15,080 high-confidence genes. MDS plots showed distinct clustering, with Dimension 1 (36% variance) clearly separating samples by Genotype (ADGRG6-kd vs. WT).

---

## Conclusion

The primary driver of transcriptomic variance in this model is Genotype, suggesting that the loss of the ADGRG6 mechanosensor fundamentally reconfigures the cellular state even before environmental stress is applied. My interpretation of the Volcano plot results, specifically the high significance of detoxification genes like CYP1B1 confirms that the iAT2 model is biologically responsive to cigarette smoke in a way that mirrors human clinical pathology. The technical success of the clustering validates the preprocessing pipeline and ensures that downstream pathway analysis (Assignment 2) will be grounded in robust biological signal.

---

## Next Step

Transition to functional enrichment analysis (Assignment 2) to determine which specific biological pathways (e.g., oxidative stress, inflammatory signaling) are most affected by the ADGRG6 deficiency.

---

## Logs and Thoughts

### 1. Data Selection and Discovery
I began my data search by exploring datasets related to nicotine exposure; however, this initial query yielded no results that met the project's criteria for human RNA-seq data with sufficient replication. I pivotally shifted my search to "cigarette smoke," which surprisingly returned the **GSE223077** dataset. The associated paper, focusing on the **ADGRG6** mechanosensor's role in alveolar injury, was fascinating to me because it provided a molecular bridge between genetic vulnerability and the environmental stressors I observe in my father’s health. This specific experimental design—using human iPSC-derived alveolar type II cells—offered a high-fidelity model that made it the clear choice for my analysis.

### 2. Data Cleaning and Identity Mapping
When I first inspected the raw count matrix by printing the first 200 lines, the data appeared to be a mess of non-standard identifiers, including codes starting with "AL" and ending in "AS." I was initially confused as to how to reconcile these with a standard reference, so I systematically tested various attributes within the mapping tools. After discovering that none of these specific identifiers could be reliably converted to HUGO symbols, I relied on the course exercise notes to guide me through a more rigorous filtering process. By focusing strictly on valid gene symbols and removing these unmapped features, I successfully narrowed the dataset down to **15,080 high-confidence genes**, ensuring that my downstream analysis of the cigarette smoke response was grounded in recognized biological entities.

### 3. Data Visualization and Pattern Discovery
After the challenges of data cleaning, generating the initial visualizations was incredibly cheering. Seeing the very clear patterns emerge in the MDS plot was a major milestone; the distinct clustering of the 12 samples confirmed that the biological signal was strong enough to overcome technical noise. Specifically, seeing the genotype separation along the first dimension (accounting for **36% of the variance**) and the smoke exposure response along the second dimension provided the first visual evidence that the dataset was robust. This clarity carried over into the heatmap of the top differentially expressed genes, where the consistent expression blocks across replicates validated that my preprocessing steps had successfully preserved the most meaningful biological shifts.

### 4. Final Formatting and Technical Refinement
The final stage of this assignment was a logistical challenge, as adjusting the captions and formatting proved to be an absolute nightmare. Ensuring that every figure and table followed the "extreme detail" standard while maintaining a clean, professional layout required constant troubleshooting within the R Markdown environment. I struggled specifically with the placement of table captions—eventually moving them inside the `knitr::kable` function to prevent them from "floating" away from the data—and fine-tuning the CSS to make the high-contrast text readable.

---

## Reference

Lukas. (n.d.). Close-up photo of lighted cigarette stick [Photograph]. Pexels. https://www.pexels.com/photo/close-up-photo-of-lighted-cigarette-stick-70088  

Barnes, Peter J. 2017. “Cellular and Molecular Mechanisms of Chronic Obstructive Pulmonary Disease.” Clinics in Chest Medicine 38 (2): 155–68.  

Davis, Sean, and Paul S Meltzer. 2007. “GEOquery: A Bridge Between the Gene Expression Omnibus (GEO) and BioConductor.” Bioinformatics 23 (14): 1846–47.  

Durinck, Steffen, Paul T Spellman, Ewan Birney, and Wolfgang Huber. 2009. “Mapping Identifiers for the Integration of Genomic Datasets with the r/Bioconductor Package biomaRt.” Nature Protocols 4 (8): 1184–91.  

Hawkins, Finn, Paul Kramer, Aditya Jacob, et al. 2017. “Derivation and Expansion of Dynamic, Airway-Like and Alveolar-Like Organoids from Human Pluripotent Stem Cells.” Nature Protocols 12 (10): 2114–38.  

Isserlin, Ruth. 2026a. “Exercise_data_normalization.” In GitHub. https://github.com/bcb420-2026/Exercise_data_normalization.  

Isserlin, Ruth. 2026b. “Exercise_differential_expression.” In GitHub. https://github.com/bcb420-2026/Exercise_differential_expression.  

Isserlin, Ruth. 2026c. “Exercise_identifier_mapping.” In GitHub. https://github.com/bcb420-2026/Exercise_identifier_mapping.  

Isserlin, Ruth. 2026d. “Lecture 5 - Identifier Mapping.” In Quercus. https://q.utoronto.ca/courses/415975/files/41771201?module_item_id=7554149.  

Isserlin, Ruth. 2026e. “Lecture 6 - Differential Expression.” In Quercus. https://q.utoronto.ca/courses/415975/files/41929669?module_item_id=7568912.  

Isserlin, Ruth. 2026f. “Lecture_normalizations.html.” In Quercus. https://q.utoronto.ca/courses/415975/files/41771205?module_item_id=7568469&fd_cookie_set=1.  

Karlsson, Maria et al. 2013. “GPR126 Is Essential for Myelin Sheath Maintenance in Mice and Humans.” Journal of Clinical Investigation.  

Kolde, Raivo. 2019. Pheatmap: Pretty Heatmaps. https://cran.r-project.org/package=pheatmap.  

Robinson, Mark D, David J McCarthy, and Gordon K Smyth. 2010. “edgeR: A Bioconductor Package for Differential Expression Analysis of Digital Gene Expression Data.” Bioinformatics 26 (1): 139–40.  

Werder, Rhiannon B, Kayleigh A Berthiaume, Carly Merritt, et al. 2023. “The COPD GWAS Gene ADGRG6 Instructs Function and Injury Response in Human iPSC-Derived Type II Alveolar Epithelial Cells.” The American Journal of Human Genetics 110 (10): 1735–49. https://doi.org/10.1016/j.ajhg.2023.08.017.  