**Date:** February 8th, 2026  
**Duration:** 2 hours

---

## Objectives  

To establish the computational infrastructure for BCB420, including GitHub repository synchronization and a containerized R/Bioconductor environment via Docker.

---

## Procedure  

- GitHub Configuration: Initialized a personal repository within the bcb420-2026 organization and linked it to the main Student Wiki.
- Environment Virtualization: Downloaded the bcb420-base-image and extended it with a custom Dockerfile to include DESeq2, pheatmap, and enrichplot.
- Verification: Built a container and executed an RNotebook to simulate a random $100 \times 10$ expression matrix, assigning conditions and calculating $logFC$ to verify the statistical pipeline's integrity.

---

## Result

[Dockerfile and RNotebook](https://github.com/bcb420-2026/Jay_Du/tree/main/Homework_Docker)  

Container is fully operational with all required Bioconductor dependencies for downstream differential expression analysis.

Built a custom Docker image from `bcb420-base-image` with DESeq2, pheatmap, and enrichplot; created a container and ran an RNotebook that simulates a random matrix with labeled conditions and computes gene fold changes.  

---

## Next Step

Prepared to enjoy the course!

---

## References

Docker Inc. 2026. “Docker Desktop and Engine Platform.” https://www.docker.com/.  
Isserlin, Ruth. 2026. “bcb420-base-image.” Docker Hub. https://hub.docker.com/repository/docker/risserlin/bcb420-base-image.




