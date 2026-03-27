# G:Profiler Exercise

**Date:** February 27th, 2026  
**Duration:** 2 hours

---

## Objectives

To explore ORA with g:profiler

---

## Procedures

- Copy the differentially expressed gene list to the [g:profiler web interface](https://biit.cs.ut.ee/gprofiler/gost).
- Select appropriate threshold filter such as False Discovery Rate(FDR).
- Select the desired annotated databases (e.g. GO:BP, KEGG)
- Query the analysis and filter out geneset that are too small (< 5) or too big (> 200). Then interpret results.

---

## Result

### Top term per data source

 - **GO:BP**: Immune system process (GO:0002376)
 - **Reactome**: Immune System (REAC:R-HSA-168256)
 - **WikiPathways**: Allograft rejection (TWP:WP2328)

### Number of genes in each geneset

 - **Immune system process (GO:0002376)**: 2871 genes
 - **Immune System (REAC:R-HSA-168256)**: 2085 genes
 - **Allograft rejection (TWP:WP2328)**: 88 genes

### Number of query genes in each geneset (Overlaps)

 - **Immune system process (GO:0002376)**: 429 genes
 - **Immune System (REAC:R-HSA-168256)**: 338 genes
 - **Allograft rejection (TWP:WP2328)**: 32 genes

### Effect of limiting geneset size (5–200 genes)

Yes, restricting geneset size to 5–200 genes would change the results. Broad terms such as “immune system process” were filtered out.  
Now **antigen processing and presentation (GO:0019882)** is the top result for GO.  
Similarly, **Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell (REAC:R-HSA-198933)** became the top result for Reactome.  

### Ovarian cancer subtype

The strong enrichment for immune-related processes (e.g., immune system process, phagocytosis, lymphocyte aggregation) indicates that this gene list most closely represents the **Immunoreactive** ovarian cancer subtype.

### Bonus: TFEC

TFEC (ENSG00000105967) is annotated to the following enriched biological processes:

- response to stimulus (GO:0050896)  
- response to stress (GO:0006950)  
- cellular response to stimulus (GO:0051716)  
- positive regulation of biological process (GO:0048518)  
- positive regulation of cellular process (GO:0048522)  
- positive regulation of biosynthetic process (GO:0009891)  
- positive regulation of macromolecule biosynthetic process (GO:0010557)  
- positive regulation of metabolic process (GO:0009893)  
- positive regulation of macromolecule metabolic process (GO:0010604)  
- negative regulation of biological process (GO:0048519)  
- negative regulation of cellular process (GO:0048523)  
- regulation of gene expression (GO:0010468)  
- regulation of biosynthetic process (GO:0009889)  
- regulation of macromolecule biosynthetic process (GO:0010556)  
- regulation of metabolic process (GO:0019222)  
- regulation of macromolecule metabolic process (GO:0060255)  
- negative regulation of metabolic process (GO:0009892)  
- negative regulation of biosynthetic process (GO:0009890)  
- negative regulation of macromolecule biosynthetic process (GO:0010558)  

Overall, TFEC is enriched in broad regulatory and stimulus/stress-response pathways, consistent with its role as a transcription factor involved in immune and cellular regulatory processes.

---

## Next Step

Perform non-thresholded analysis and compare the results.

---

## Reference

Raudvere, U. (2026, Feb 27). g:Profiler: a web server for functional enrichment analysis and conversions of gene lists. Nucleic Acids Research. https://biit.cs.ut.ee/gprofiler/
