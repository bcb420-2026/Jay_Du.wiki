# Journal and Process Log: Assignment 2

**Date:** March 10th, 2026  
**Duration:** 16 hours   

Completed the thresholded(g:profiler) and non threshold over-representation analysis(GSEA) and generated visual presentations:  
**GSE ID:** GSE223077

---

## Objectives  

To perform functional enrichment analysis—utilizing both thresholded (g:Profiler) and non-thresholded (GSEA) methods—to identify the biological pathways and emergent networks driven by ADGRG6 knockdown in smoke-exposed alveolar cells.

---

## Procedure  

- ORA (Thresholded): Used gprofiler2 with FDR < 0.05 on split gene lists (Up, Down, All). Annotated against GO:BP, KEGG, REAC, and WP.
- GSEA (Non-thresholded): Created a .rnk file using the metric $sign(logFC) \times -\log_{10}(PValue)$. Then ran GSEA against the Bader Lab (Sept 2025) custom GMT to ensure high-fidelity, non-redundant pathway sets.
- Visualization: Imported GSEA results into Cytoscape (v3.10+). Used EnrichmentMap to cluster pathways and AutoAnnotate (MCL clustering) to define thematic hubs.

---

## Result

All code and results are available on GitHub:
👉 [BCB420 Assignment 2 - GSE223077 Analysis](https://github.com/bcb420-2026/Jay_Du/A2_JayDu.Rmd)

The most critical takeaway from the enrichment map is the reciprocal relationship between structure and growth. While the ORA highlighted a massive suppression of "Structural Integrity" (Cell Adhesion, Actin Cytoskeleton), the GSEA revealed a simultaneous surge in "Replicative Machinery" (E2F targets, Ribosome Biogenesis).

My analysis suggests that ADGRG6 acts as a molecular "brake" or stabilizer. When knocked down, the iAT2 cells undergo a phenotypic shift: they lose their epithelial "niche" identity (evidenced by the blue down-regulated clusters in the map) and revert to a high-proliferative, metabolically expensive state (orange up-regulated clusters). This transition likely explains why these lungs are more injury-prone; the cells are prioritising division over the maintenance of the alveolar barrier.

---

## Conclusion

The loss of ADGRG6 fundamentally reconfigures the alveolar transcriptome by driving a phenotypic shift that prioritizes rapid cell-cycle proliferation and DNA replication at the direct expense of maintaining critical epithelial structural integrity and junctional stability.

---

## Next Step

Summarize my A1 and A2 into the final 7-minute presentation for Assignment 3.

---

## Thoughts on the Assignment

Overall, this assignment was a highly valuable experience that provided great hands-on familiarity with ORA and GSEA enrichment analysis workflows. While interpreting the biological pathways was very rewarding, navigating Cytoscape proved to be a significant challenge due to its steep learning curve and clunky interface. In particular, the tediousness of arranging networks—especially having to select nodes one by one without an intuitive region-selection tool—was frustrating, but the analytical skills gained ultimately made the effort worthwhile.


---

## Reference

Allaire, J. J., Y. Xie, J. McPherson, et al. 2023. R Markdown: Dynamic Documents for r. https://cran.r-project.org/package=rmarkdown.  

Ashburner, Michael, Catherine A Ball, Judith A Blake, et al. 2000. “Gene Ontology: Tool for the Unification of Biology.” Nature Genetics 25 (1): 25–29.  

Bader Lab. 2025. Bader Lab Gene Set Enrichment Database. https://download.baderlab.org/EM_Genesets/September_01_2025/Human/symbol/.  

Davis, Sean, and Paul S Meltzer. 2007. “GEOquery: A Bridge Between the Gene Expression Omnibus (GEO) and BioConductor.” Bioinformatics 23 (14): 1846–47.  

Durinck, Steffen, Paul T Spellman, Ewan Birney, and Wolfgang Huber. 2009. “Mapping Identifiers for the Integration of Genomic Datasets with the r/Bioconductor Package biomaRt.” Nature Protocols 4 (8): 1184–91.  

Gillespie, Marc, Bijay Jassal, Ralf Stephan, et al. 2022. “The Reactome Pathway Knowledgebase 2022.” Nucleic Acids Research 50 (D1): D687–92.  

Isserlin, Ruth. 2026d. “Lecture 10 - Recap and GSEA.” In Quercus. https://q.utoronto.ca/courses/415975/files/42294411?module_item_id=7609305.  

Isserlin, Ruth. 2026e. “Lecture 11 - Enrichment Map and Other Cytoscape Appsother Cytoscape Apps.” In Quercus. 
https://q.utoronto.ca/courses/415975/files/41111442?module_item_id=7359459.  

Isserlin, Ruth. 2026h. “Lecture 7 - Annotation Datasets.” In Quercus. https://q.utoronto.ca/courses/415975/files/41111476?module_item_id=7359420.  

Isserlin, Ruth. 2026i. “Lecture 7 - Intro to Pathway Analysis.” In Quercus. https://q.utoronto.ca/courses/415975/files/41111477?module_item_id=7359430.  

Kanehisa, Minoru, and Susumu Goto. 2000. “KEGG: Kyoto Encyclopedia of Genes and Genomes.” Nucleic Acids Research 28 (1): 27–30.  

Kolberg, Liis, Uku Raudvere, Ivan Kuzmin, Jaak Vilo, and Hedi Peterson. 2020. “Gprofiler2–an r Package for Gene List Functional Enrichment Analysis and Namespace Conversion Toolset.” F1000Research 9. https://doi.org/10.12688/f1000research.24956.2.  

Martens, Marvin, Ammar Ammar, Andra Riutta, et al. 2021. “WikiPathways: Connecting Communities.” Nucleic Acids Research 49 (D1): D613–21.  

Müller, Kirill, and Hadley Wickham. 2023. Tibble: Simple Data Frames. https://cran.r-project.org/package=tibble.  

Prakash, Vinay, Brandon B Carson, Justin S Feheley, et al. 2019. “Ribosome Biogenesis During Cell Cycle Arrest Fuels EMT in Development and Disease.” Nature Communications 10 (1): 2110. https://doi.org/10.1038/s41467-019-10100-8.  

Raby, Katherine L, Chrysanthi Michaeloudes, Jack Tonkin, Kian Fan Chung, and Pankaj K Bhavsar. 2023. “Mechanisms of Airway Epithelial Injury and Abnormal Repair in Asthma and COPD.” Frontiers in Immunology 14: 1201658. https://doi.org/10.3389/fimmu.2023.1201658.  

Reimand, Jüri, Ruth Isserlin, Veronique Voisin, et al. 2019. “Pathway Enrichment Analysis and Visualization of Omics Data Using g:profiler, GSEA, Cytoscape and EnrichmentMap.” Nature Protocols 14 (2): 482–517. https://doi.org/10.1038/s41596-018-0103-9.  

Robinson, Mark D, David J McCarthy, and Gordon K Smyth. 2010. “edgeR: A Bioconductor Package for Differential Expression Analysis of Digital Gene Expression Data.” Bioinformatics 26 (1): 139–40.  

Shannon, Paul, Andrew Markiel, Owen Ozier, et al. 2003. “Cytoscape: A Software Environment for Integrated Models of Biomolecular Interaction Networks.” Genome Research 13 (11): 2498–504. https://doi.org/10.1101/gr.1239303.  

Subramanian, Aravind, Pablo Tamayo, Vamsi K Mootha, et al. 2005. “Gene Set Enrichment Analysis: A Knowledge-Based Approach for Interpreting Genome-Wide Expression Profiles.” Proceedings of the National Academy of Sciences 102 (43): 15545–50. https://doi.org/10.1073/pnas.0506580102.  

Werder, Rhiannon B, Kayleigh A Berthiaume, Carly Merritt, et al. 2023. “The COPD GWAS Gene ADGRG6 Instructs Function and Injury Response in Human iPSC-Derived Type II Alveolar Epithelial Cells.” The American Journal of Human Genetics 110 (10): 1735–49. https://doi.org/10.1016/j.ajhg.2023.08.017.  

Wickham, Hadley. 2021. Ggplot2: Elegant Graphics for Data Analysis. https://cran.r-project.org/package=ggplot2.  

Wickham, Hadley, Romain François, Lionel Henry, and Kirill Müller. 2023. Dplyr: A Grammar of Data Manipulation. https://cran.r-project.org/package=dplyr.   

Wickham, Hadley, and Lionel Girlich. 2023. Tidyr: Tidy Messy Data. https://cran.r-project.org/package=tidyr.  
Xie, Yihui. 2023. Knitr: A General-Purpose Package for Dynamic Report Generation in r. https://cran.r-project.org/package=knitr.  