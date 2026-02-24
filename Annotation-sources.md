# KEGG Annotation Dataset

**Date:** February 24th, 2026  

# KEGG – Example Annotation Dataset

## What sort of data is it? What sort of information does it offer?

[KEGG (Kyoto Encyclopedia of Genes and Genomes)](https://www.kegg.jp/) is a curated biological database that annotates genes in the context of:

- Biological **pathways** (metabolic, signaling, disease)
- **KEGG Orthology (KO)** functional groups  
- **Gene–disease** relationships  
- Drug and metabolic network information  

For human genes (organism code *hsa*), KEGG links genes to pathways, molecular systems, and diseases, providing systems-level functional annotation rather than ontology-based classification.

**Citation:**  
Kanehisa M, Goto S. (2000). *KEGG: Kyoto Encyclopedia of Genes and Genomes.* Nucleic Acids Research.

---

## When and where was it published?

KEGG was initiated in 1995 at Kyoto University, Japan.  
The foundational publication:

Kanehisa M, Goto S. (2000). KEGG: Kyoto Encyclopedia of Genes and Genomes. *Nucleic Acids Research*.

KEGG is regularly updated and described in subsequent *Nucleic Acids Research* database issues.

---

## Is this annotation set updated regularly or static?

KEGG is **actively maintained and updated** with continuous curation of pathways, orthology assignments, and disease data.

---

## Where can I find this data?

- Main site: https://www.kegg.jp/  
- Genome portal: https://www.genome.jp/kegg/  
- REST API: https://www.kegg.jp/kegg/rest/  

Note: Bulk FTP downloads may require a subscription license.

---

## How is the data formatted and released?

KEGG data are released as:

- Structured flat files (custom KEGG format)  
- **KGML (XML)** pathway files  
- REST API text outputs  
- BRITE hierarchical classification files  

---

## What identifiers are associated with these annotations?

KEGG uses:

- **KEGG Gene IDs** (e.g., `hsa:7157`)  
- **KO IDs** (e.g., `K04392`)  
- **Pathway IDs** (e.g., `hsa04110`)  
- Disease IDs (e.g., `H00096`)  

Cross-referenced identifiers include:

- Entrez Gene ID  
- HGNC symbol  
- UniProt ID  
- Ensembl Gene ID  

---

## Reference

Kanehisa, M., & Goto, S. (2000). KEGG: Kyoto Encyclopedia of Genes and Genomes. Nucleic Acids Research, 28(1), 27–30. https://doi.org/10.1093/nar/28.1.27  

Kanehisa, M., Furumichi, M., Sato, Y., Ishiguro-Watanabe, M., & Tanabe, M. (2023). KEGG: integrating viruses and cellular organisms. Nucleic Acids Research, 51(D1), D587–D592. https://doi.org/10.1093/nar/gkac963  

KEGG: Kyoto Encyclopedia of Genes and Genomes. (2026). [https://www.kegg.jp/](https://www.kegg.jp/?utm_source=chatgpt.com)  

{{CC-BY}}
