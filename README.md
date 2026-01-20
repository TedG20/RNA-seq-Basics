# RNA-seq Mini Pipeline: From Raw Data to Biological Insight

## Overview
This project demonstrates a simplified, end-to-end RNA-seq analysis workflow using a small publicly available dataset from the Gene Expression Omnibus (GEO). The aim is not computational scale, but conceptual clarity — showing how RNA-seq data moves from raw sequencing reads to interpretable biological results.

The pipeline is intentionally lightweight and beginner-friendly, while preserving the core logic of a real RNA-seq analysis.

---

## Dataset
- **Source:** NCBI Gene Expression Omnibus (GEO)
- **Data type:** RNA-seq
- **Input files:** Lightweight / cleaned FASTQ files (or derived count matrix)
- **Organism:** As provided in the GEO record
- **Why this dataset?**  
  Small size, public availability, and suitability for demonstrating RNA-seq fundamentals without heavy compute requirements.

---

## Repository Structure

rna-seq-mini/
│── raw_data/ # FASTQ files or extracted count data
│── scripts/ # Analysis notebook or scripts
│── results/ # Normalized counts and DE results
│── figures/ # Plots and visual outputs
│── README.md


This structure reflects standard bioinformatics project organization and emphasizes clarity and reproducibility.

---

## Workflow Summary
1. Load RNA-seq data (FASTQ or count matrix)
2. (Conceptual) read alignment to a reference genome
3. Generate or load gene-level count data
4. Normalize expression counts
5. Perform differential expression analysis
6. Visualize results using a volcano plot

Each step is explained with comments and markdown notes to guide readers through the logic of RNA-seq analysis.

---

## Tools & Concepts Demonstrated
- RNA-seq data formats (FASTQ, count matrices)
- Read alignment concepts (e.g. STAR / HISAT2 / Salmon)
- Count normalization
- Differential expression analysis
- Data visualization (volcano plots)
- Reproducible project structuring

---

## Results
- Normalized gene expression matrix
- Differential expression results table
- Volcano plot highlighting significantly regulated genes

All outputs are saved in the `results/` and `figures/` directories.

---

## Why This Project Matters
This project serves as a learning-focused RNA-seq pipeline that demonstrates understanding of:
- RNA-seq workflow logic
- Key analytical decisions
- Clear documentation and reproducibility

It is designed as a portfolio piece for entry-level bioinformatics, data science, or computational biology roles.

---

## Future Extensions
- Full alignment using a reference genome
- Functional enrichment analysis (GO / pathway analysis)
- Integration with clinical or phenotype metadata
- Scaling to larger datasets

---

## Author
**Odiwuor Teddy Gor**  
BSc. Molecular & Cellular Biology  
Aspiring Bioinformatics Scientist
