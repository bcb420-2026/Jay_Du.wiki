# GSEA Exercise

**Date:** February 27th, 2026  
**Duration:** 3 hours

---

## Objectives

Learn how to perform non thresholded analysis through Gene Set Enrichment Analysis(GSEA).

---

# Procedures

- Obtain the differentially expressed genes and generate the rankings.
- Choose a annotated pathwya GMT and specify a version for reproducability.
- Run GSEA with genes, rankings and GMT.
- Perform analysis on the pathway enrichment result.


---

## Results

### Why these parameters were used

#### Preranked Analysis
The dataset already contained a ranked gene list. Therefore, preranked GSEA was appropriate because:
- We are analyzing a ranking metric (e.g., logFC or statistic)
- It preserves both direction and magnitude of differential expression

#### no IEA + Pathways
- Excluding IEA removes electronically inferred annotations
- Improves biological confidence and reproducibility

#### Gene Set Size Filters
- **Min = 15**: Removes very small gene sets that inflate enrichment scores
- **Max = 200**: Removes overly broad gene sets that reduce interpretability

#### After filtering:
- 5,736 gene sets were analyzed
- 15,194 genes were included

#### Gene Set Permutation
Required for preranked GSEA because:
- Phenotype labels are not being permuted
- Ensures valid statistical inference

---

### Top gene set – Mesenchymal subtype (na_pos)

**Gene Set:** HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION  

- ES: 0.862835  
- NES: 2.579724  
- Nominal p-value: 0.0  
- FDR q-value: 0.0  
- Gene set size: 152  
- Leading edge: 56% (85 genes)  
- Top gene in leading edge: FBN1


The EMT hallmark gene set is strongly enriched in the mesenchymal subtype.  
The highest-ranked contributing gene is **FBN1 (Fibronectin 1)**, a key extracellular matrix component associated with stromal remodeling and mesenchymal transition.

The leading edge genes are dominated by:

- Collagens (COL1A1, COL1A2, COL3A1, COL5A2)
- Matrix remodeling genes (MMP2, MMP14)
- ECM regulators (SPARC, LOX, VCAN)
- EMT regulators (SNAI2)

This confirms strong extracellular matrix remodeling and EMT activation in the mesenchymal ovarian cancer subtype.

---

### Top gene set – Immunoreactive subtype (na_neg)

**Gene Set:** HALLMARK_INTERFERON_ALPHA_RESPONSE  

- ES: -0.852894  
- NES: -2.957406  
- Nominal p-value: 0.0  
- FDR q-value: 0.0  
- Gene set size: 82  
- Leading edge: 72% (59 genes)  
- Top gene in leading edge: SAMD9 


The interferon alpha response gene set is strongly enriched in the immunoreactive subtype.

The top contributing gene is **SAMD9**, an interferon-stimulated gene involved in antiviral defense.

The leading edge genes are dominated by:

- Interferon-stimulated genes (ISG15, IFIT1/2/3, OAS1, MX1)
- Immune regulators (IRF1, IRF7, IRF9)
- Antigen presentation genes (B2M, TAP1, PSMB8)

This confirms strong immune activation and interferon signaling in the immunoreactive ovarian cancer subtype.

---

Detailed report are available at Github:  
👉 [GSEA Report](https://github.com/bcb420-2026/Jay_Du/tree/main/in_class_exercises/gsea_analysis_result)

---

## Reference

Broad Institute & UC San Diego. (2026, Feb 27). Gene Set Enrichment Analysis (GSEA) software. https://www.gsea‑msigdb.org/gsea/index.jsp
