# Normalisation Exercise Log

**Date:** February 9th, 2026  

Completed the GEOmetadb exercises for the following series:  
**GSE IDs:** GSE119732, GSE122380

**Key Learnings:**  
- Design-Aware Filtering: Without the design matrix, filtering is "blind" and can lead to the accidental removal of genes that are only active in a specific disease state.
- Compositional Correction: TMM is essential because it ensures that the "relative" abundance of mRNA is comparable across different biological samples.
- Integer Requirement: I learned that while normalization creates scaling factors, tools like DESeq2 still require the original raw integer counts, whereas edgeR and limma work with the normalized DGEList


All code and results are available on GitHub:  
👉 [Using GEOmetadb Exercises](https://github.com/bcb420-2026/Jay_Du/tree/main/in_class_exercises/normalization/docs)  

{{CC-BY}}
