# Identifier Mapping Log

**Date:** February 9th, 2026  
**Duration:** 3 hours

---

## Objections

To master the standardization of transcriptomic data by stripping version suffixes from Ensembl identifiers and mapping them to validated HGNC symbols using the biomaRt frameworks.

---

## Procedures

- Database Connection: Connected to the Ensembl BioMart database using useMart(). 
- Dataset Selection: Targeted the hsapiens_gene_ensembl dataset to focus exclusively on human genomic annotations.
- Attribute Identification: Selected ensembl_gene_id as the input "filter" and hgnc_symbol as the desired "attribute" (output).
- Data Cleaning: Developed a "strip" function using sub("\\..*$", "", x) to remove version suffixes (the dot and trailing digits) from the raw IDs.
- Mapping: Executed the query using getBM().

---

## Result

Completed the identifying mapping and distribution exercises for the following series:
GSE IDs: GSE119732, GSE233947

**Key Learnings:**  
- ID Cleaning: Different GEO records use inconsistent Ensembl formats; checking for version suffixes (the . digit) is a critical first step.
- Biotype Variance: Mapping success rates vary wildly depending on whether the study focuses on protein-coding regions or the whole transcriptome (including the "dark matter" of lncRNAs).

All code and results are available on GitHub:  
👉 [Using Identifier Mapping Exercises](https://github.com/bcb420-2026/Jay_Du/tree/main/in_class_exercises/id_mapping/docs/)  

---

## Reference

Isserlin, R. (2026, Feb 10). Exercise_identifier_mapping (GitHub). https://github.com/bcb420-2026/Exercise_identifier_mapping  

Isserlin, R. (2026, Feb 10). Lecture 5 - Identifier Mapping. BCB420H1 S LEC0101 (Quercus). https://q.utoronto.ca/courses/415975/files/41771201?module_item_id=7554149.

{{CC-BY}}
