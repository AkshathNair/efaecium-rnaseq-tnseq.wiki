# Genomic Analysis of *Enterococcus faecium* in Human Serum

> **Course:** Genome Analysis — Master's Project  
> **Paper:** Zhang et al. (2017) — Paper I  
> **Environment:** UPPMAX (Pelle cluster, Linux)  
> **Project ID:** uppmax2026-1-61  

---

## Project Overview

This project investigates how *Enterococcus faecium*, a clinically important opportunistic pathogen, adapts to growth in human serum.

To achieve this, the project follows a **complete genome analysis pipeline**, starting from raw sequencing data and progressing through genome reconstruction, transcriptomic analysis, and functional interpretation.

The study integrates:

- **Genome assembly (PacBio)** → builds the reference genome  
- **Genome annotation & synteny** → identifies genes and compares genome structure  
- **RNA-seq analysis** → identifies genes differentially expressed in serum  
- **Tn-seq analysis (optional)** → identifies genes essential for survival  

Together, these provide a **multi-layered understanding of bacterial adaptation** in bloodstream conditions.

---

## Workflow Overview

The project follows a strict hierarchical workflow:
```
Genome Assembly → Assembly Evaluation → Annotation → Synteny
↓
Reference Genome
↓
RNA-seq Analysis
↓
Differential Expression (DEGs)
↓
(Optional) Tn-seq Analysis

```

👉 **Output of each step is used as input for the next step**, ensuring a fully connected and reproducible pipeline.

---

## Objectives

### Mandatory (Grade 3)
- Genome assembly using PacBio reads  
- Assembly evaluation (QUAST, MUMmer)  
- Structural and functional annotation (Prokka, eggNOG)  
- Synteny comparison with reference genome  
- RNA-seq QC, trimming, alignment using :contentReference[oaicite:0]{index=0}  
- Read counting and differential expression analysis (DESeq2)  

### Advanced (Grade 4–5)
- Tn-seq essentiality analysis  
- Functional enrichment (GO & KEGG)  
- RNA-seq + Tn-seq integration  
- Pathway-focused analysis (purine metabolism)  

---

## Biological Questions

- Which genes are differentially expressed in serum?  
- Which genes are essential for survival in serum?  
- Do expression and essentiality overlap?  
- Which biological pathways drive adaptation?  

---

## Tools and Technologies

- **Genome Analysis:** Flye, QUAST, Prokka, MUMmer  
- **RNA-seq:** FastQC, Trimmomatic, :contentReference[oaicite:1]{index=1}, SAMtools  
- **Analysis:** featureCounts, DESeq2  
- **Advanced:** clusterProfiler, igraph, STRING  

All analyses are performed on the **UPPMAX HPC cluster**.

---

## Expected Outcomes

- High-quality assembled genome (~2.7–3.0 Mb)  
- Identification of 200–800 differentially expressed genes  
- Discovery of serum-specific essential genes  
- Identification of key pathways (e.g., purine biosynthesis)  
- Candidate virulence factors and drug targets  

---

## Navigation

- Project Plan  
- Data Description  
- Pipeline Details  
- Results and Interpretation  
- Advanced Analyses  

---

## References

- Zhang et al., 2017  
- Love et al., 2014  
- van Opijnen & Camilli, 2013  

---

*Author: Akshath Nair*  
*Status: In Progress*