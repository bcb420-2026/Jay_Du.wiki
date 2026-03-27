# GEOmetadb Exercise Log

**Date:** February 8th, 2026  
**Duration:** 3 hours

Completed the GEOmetadb exercises for the following series:  
**GSE IDs:** GSE201427, GSE166530, GSE162183, GSE186458  

---

## Objections

To demonstrate technical proficiency in programmatic metadata mining by utilizing the GEOmetadb SQLite framework to explore, filter, and extract high-fidelity biological information from the Gene Expression Omnibus.

---

## Procedures

Explore the database through filters and keywords using GEOmetadb.

---

## Result

**Summary of Findings per GSE:**

- **GSE201427**  
  - Type: High-throughput sequencing (RNA-seq)  
  - Organism/Disease: Human pancreatic ductal adenocarcinoma (PDAC) cell line (Panc1) under hypoxia. SF3B1 splicing factor knockdown was used to study its role in HIF1α-mediated gene expression and glycolysis.
  - Samples: 8 total (control vs SF3B1 knockdown)
  - Control vs Disease: 5 controls, 3 disease

- **GSE166530**  
  - Type: High-throughput sequencing (RNA-seq)   
  - Organism/Disease: Human COVID‑19 infection vs. control, focusing on transcriptional changes related to immune response and viral pathogenesis.
  - Samples: 41 total 
  - Control vs Disease: 5 controls, 36 disease

- **GSE162183**  
  - Type: Single‑cell expression profiling by high‑throughput sequencing (scRNA‑seq)
  - Organism/Disease: Human psoriasis. Lesional skin from psoriasis patients compared to healthy donor skin to identify immune and inflammatory cell populations.  
  - Samples: 6 (3 patients, 3 healthy donors) (scRNA‑seq)
  - Control vs Disease: 3 controls, 3 disease

- **GSE186458**  
  - Type: Whole-genome bisulfite sequencing (DNA methylation)   
  - Organism/Disease: Healthy human tissues. Atlas of DNA methylation across 39 cell types to map epigenetic regulation; no disease model.  
  - Samples: 253 total
  - Control vs Disease: all 205 samples healthy

**GSE264108 Note:**  
No, not via GEOmetadb, because it is not present in the SQLite snapshot.
However, it is available on [GEO](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE264108)

**Key Learnings:**  
- GEOmetadb allows reproducible querying of GEO metadata from R.  
- Sample labels are inconsistent; heuristic keyword searches are needed for control/disease assignment.  
- Filtering by platform and organism helps focus on relevant datasets.

All code and results are available on GitHub:  
👉 [Using GEOmetadb Exercises](https://github.com/bcb420-2026/Jay_Du/tree/main/in_class_exercises/using_geometadb/docs)  

---

## Next Step

Choose an interesting dataset for further analysis.

---

## Reference

Isserlin, R. (2026, Feb 10). Exercise_Finding_Expression_data. GitHub. https://github.com/bcb420-2026/Exercise_Finding_Expression_data
