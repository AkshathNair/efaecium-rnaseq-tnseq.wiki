# Genomic Analysis of Enterococcus faecium E745
## Paper: Zhang et al. 2017 — BMC Genomics 18:893
**Student:** Akshath Nair  
**Course:** Genome Analysis, Uppsala University 2026  
**UPPMAX Project:** uppmax2026-1-61  

---

## Project Overview
This project re-analyses data from Zhang et al. (2017) which investigated 
fitness determinants of vancomycin-resistant Enterococcus faecium (VRE) 
during growth in human serum. The study uses RNA-seq and Tn-seq to identify 
genes important for survival in the bloodstream.

## Biological Question
Which genes allow E. faecium to survive and grow in human blood serum, 
and can we identify potential drug targets?

## Data
- PacBio long reads (6 subread files, 2 SMRT cells) — for genome assembly
- Illumina paired-end RNA-seq (100 bp) — 3 replicates BHI media + 3 replicates serum
- Tn-seq single-end reads — BHI, Serum, Heat-inactivated Serum conditions

## Analysis Steps
1. [Genome Assembly](Genome-Assembly) — Flye (done)
2. [Assembly Evaluation](Assembly-Evaluation) — QUAST (done)
3. [Genome Annotation](Genome-Annotation) — Prokka (done)
4. Synteny Comparison — MUMmer (pending)
5. RNA-seq QC and Trimming — FastQC, Trimmomatic (pending)
6. RNA-seq Alignment — BWA (pending)
7. Read Counting — HTSeq (pending)
8. Differential Expression — DESeq2 (pending)