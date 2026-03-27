# Normalisation Exercise Log

**Date:** February 9th, 2026  
**Duration:** 3-4 hours

---

## Objectives

To learn and implement various normalization strategies for transcriptomic data.

---

## Procedures

- Library size scaling with CPM and TPM
- Use either TMM from edgeR or RLE from DESeq2 to adjust effective library size and outliers.

---

## Result

Completed the GEOmetadb exercises for the following series:  
**GSE IDs:** GSE119732, GSE122380

**Key Learnings:**  
- Design-Aware Filtering: Without the design matrix, filtering is "blind" and can lead to the accidental removal of genes that are only active in a specific disease state.
- Compositional Correction: TMM is essential because it ensures that the "relative" abundance of mRNA is comparable across different biological samples.
- Integer Requirement: I learned that while normalization creates scaling factors, tools like DESeq2 still require the original raw integer counts, whereas edgeR and limma work with the normalized DGEList


All code and results are available on GitHub:  
👉 [Normalization Exercises](https://github.com/bcb420-2026/Jay_Du/tree/main/in_class_exercises/normalization/docs)  

---

## Next Step

Learn how to perform analysis.

---

## Reference

Isserlin, R. (2026, Feb 10). Exercise_data_normalization (GitHub). https://github.com/bcb420-2026/Exercise_data_normalization

Isserlin, R. (2026, Feb 10). Lecture 6 - Normalization. BCB420H1 S LEC0101 (Quercus). https://q.utoronto.ca/courses/415975/files/41771204?module_item_id=7568468.

Love, Michael I., Wolfgang Huber, and Simon Anders. 2014. “Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2.” Genome Biology 15 (12): 550.

Robinson, Mark D., David J. McCarthy, and Gordon K. Smyth. 2010. “edgeR: A Bioconductor Package for Differential Expression Analysis of Digital Gene Expression Data.” Bioinformatics 26 (1): 139–40. https://doi.org/10.1093/bioinformatics/btp616.
