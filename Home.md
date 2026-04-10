Welcome to the efaecium-rnaseq-tnseq wiki!
#  Genomic Analysis of *Enterococcus faecium* in Human Serum

> **Course:** Genome Analysis — Master's Project  
> **Environment:** UPPMAX (Rackham/Pelle, Linux)  
> **Focus:** RNA-seq + Tn-seq integration  

---

## Project Overview

This project investigates how *Enterococcus faecium*, a clinically important opportunistic pathogen, adapts to growth in human serum.

When entering the bloodstream, *E. faecium* encounters a nutrient-limited and hostile environment. To survive, it must reprogram gene expression and rely on specific essential genes.

To study this, two complementary genomics approaches are used:

- **RNA-seq** → identifies genes that change expression in serum  
- **Tn-seq** → identifies genes required for survival in serum  

Together, these methods provide both **functional** and **essentiality-based** insights into bacterial adaptation.

---

## Objectives

### Core Objectives
- Identify differentially expressed genes (DEGs) in serum vs. rich media  
- Identify conditionally essential genes using Tn-seq  
- Compare expression and essentiality profiles  

### Advanced Objectives (Grade 5)
- Functional enrichment analysis (GO & KEGG)  
- RNA-seq + Tn-seq overlap analysis  
- Pathway-focused analysis (purine metabolism)  
- Gene co-expression and network analysis  

---

## Biological Questions

- Which genes are activated or repressed in serum?  
- Which genes are essential for survival in serum conditions?  
- Do expression changes correlate with gene essentiality?  
- Which biological pathways drive adaptation to serum?  

---

##  Hypothesis

Genes involved in **nucleotide biosynthesis, iron acquisition, and metabolic adaptation** are expected to be both:

- Upregulated in serum  
- Essential for survival  

This would indicate their critical role in bloodstream infection and potential as drug targets.

---

## Project Workflow

### RNA-seq Pipeline
<img width="800" height="2000" alt="Formal RNA-seq Workflow in Vector Style" src="https://github.com/user-attachments/assets/ba15b46b-4cd3-42a9-8336-fe91e56b97f2" />




### Tn-seq Pipeline

<img width="800" height="2000" alt="Formal RNA-seq Workflow in Vector Style (1)" src="https://github.com/user-attachments/assets/2634f05a-6f27-4cc3-b3ee-bc530422c4ae" />



---

## Tools and Technologies

- **QC & Preprocessing:** FastQC, MultiQC, Trimmomatic  
- **Alignment:** HISAT2 (RNA-seq), Bowtie2 (Tn-seq), SAMtools  
- **Quantification & Analysis:** featureCounts, DESeq2  
- **Advanced Analysis:** clusterProfiler, igraph, STRING  

All analyses are performed on the **UPPMAX high-performance computing cluster**.

---

## Expected Outcomes

- Identification of serum-responsive genes  
- Discovery of conditionally essential genes  
- Detection of key metabolic pathways (e.g., purine biosynthesis)  
- Identification of candidate virulence factors and drug targets  

---

##  Project Structure

- `data/` → raw, trimmed, reference genome  
- `scripts/` → analysis pipelines (bash + R)  
- `results/` → QC, DEGs, essential genes, figures  
- `advanced/` → enrichment, overlap, network analysis  

---

##  Navigation

 Explore the full project:

- Project Plan  
- Data Description  
- Pipeline Details  
- Advanced Analyses  
- Reproducibility  

---

## References

Key references:

- Zhang et al., 2017  
- van Opijnen & Camilli, 2013  
- Love et al., 2014  

(Full reference list available in the References section)

---

*Author: Akshath Nair*  
*Status: In Progress*