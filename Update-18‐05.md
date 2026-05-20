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

## Hypothesis
Genes involved in nutrient acquisition (particularly iron acquisition and 
purine biosynthesis) will be upregulated in serum and also conditionally 
essential, making them strong candidates for virulence determinants and 
drug targets.

## Data
- PacBio long reads (6 subread files, 2 SMRT cells) — for genome assembly
- Illumina paired-end RNA-seq (100 bp) — 3 replicates BHI media + 
  3 replicates serum
- Tn-seq single-end reads — BHI, Serum, Heat-inactivated Serum conditions

---

## Analysis Steps — Mandatory

| Step | Tool | Status |
|---|---|---|
| [[Genome Assembly]] | Flye v2.9.6 | ✅ Complete |
| [[Assembly Evaluation]] | QUAST v5.3.0 | ✅ Complete |
| [[Genome Annotation]] | Prokka v1.14.5 | ✅ Complete |
| [[Synteny-Comparison]] | MUMmer v4.0.1 | ✅ Complete |
| [[RNA-seq-Quality-Control]] | FastQC v0.12.1 | ✅ Complete |
| [[RNA-seq-Alignment]] | BWA v0.7.19 | ✅ Complete |
| [[Read-Counting]] | HTSeq v2.1.2 | ✅ Complete |
| [[Differential-Expression]] | DESeq2 | ✅ Complete |

## Extra Analyses — For Grade 5

| Step | Tool | Status |
|---|---|---|
| [[Functional-Annotation]] | eggNOG-mapper v2.1.13 | ✅ Complete |
| [[Tn-seq-Essentiality-Analysis]] | BWA + R scripts | ⏳ Upcoming |
| [[GO‐KEGG‐Enrichment (Extra Analysis)]] | clusterProfiler | ✅ Complete  |
| [[RNA-seq-Tn-seq-Overlap]] | R | ⏳ Upcoming |

---

## Key Results So Far

### Genome Assembly
- Total length: 3,142,598 bp (~3.1 Mb) — matches expected E. faecium size
- 11 contigs, N50 = 1,362,975 bp, mean coverage 140x
- GC content: 37.82% — confirms correct organism

### Genome Annotation
- 3,034 CDS predicted
- purR duplicated — supports purine biosynthesis hypothesis
- Multiple IS transposases — typical hospital-adapted VRE
- AMR genes detected — consistent with VRE phenotype

### Functional Annotation (eggNOG-mapper)
- 2,914 proteins processed
- 993 proteins with GO terms
- 1,633 proteins with KEGG pathways

### Synteny vs Aus0004
- Large collinear regions confirm assembly correctness
- Genomic inversions detected — expected between clinical strains
- Strain-specific regions identified

### RNA-seq Quality Control
- All 24 samples (12 raw + 12 trimmed) passed quality thresholds
- Mean Phred scores consistently >30 across all samples
- GC content 40–45%, consistent with E. faecium
- Trimming successfully removed adapter contamination

### RNA-seq Alignment
- All 6 samples achieved >98% mapping rate
- Properly paired reads >96% across all samples
- Full details: [[RNA-seq-Alignment]]

### Read Counting (HTSeq)
- 2,890/3,034 annotated CDS detected (95.2% genome coverage)
- Consistent read counts across all replicates
- Higher intergenic transcription in serum — possible sRNA activity
- Full details: [[Read-Counting]]

### Differential Expression (DESeq2)
- 1,222 significant DEGs (padj < 0.05, |log2FC| > 1)
- 1,187 upregulated in serum, 1,167 downregulated
- **Entire pur operon massively upregulated (log2FC 8–9)**
- Iron acquisition genes upregulated (yfiY, sbnD_2)
- Sugar/lipid metabolism downregulated in serum
- Full details: [[Differential-Expression]]


### GO/KEGG Enrichment Analysis

Functional enrichment analysis provides system-level interpretation of the RNA-seq results.

Key observations:

#### Upregulated in Serum
- Purine biosynthesis and nucleotide metabolism (GO terms)  
- ABC transporters and transport systems (KEGG)  
- Increased metabolic flexibility  

#### Downregulated in Serum
- Translation and ribosomal activity  
- Macromolecule biosynthesis  
- Fatty acid metabolism  

#### Biological Interpretation

These results indicate a clear physiological shift:

- Reduced growth and protein synthesis  
- Increased nutrient scavenging  
- Activation of biosynthetic pathways for survival  

Full details: [[GO‐KEGG‐Enrichment (Extra Analysis)]]

---

## Integrated Interpretation

The combined analyses reveal a consistent adaptation strategy:

| Response | Evidence | Biological Meaning |
|---|---|---|
| Increased purine biosynthesis | DESeq2 + GO/KEGG | Serum is purine-limited |
| Increased transport systems | KEGG enrichment | Nutrient scavenging |
| Increased metabolic adaptation | KEGG pathways | Environmental flexibility |
| Decreased translation | GO + KEGG | Reduced growth rate |
| Decreased lipid synthesis | KEGG | Reduced cell division |

---

## Hypothesis Assessment
✅ **Supported** — The entire de novo purine biosynthesis operon (purC–purN) 
is the most strongly upregulated gene cluster in serum (270–670 fold increase), 
confirming that purine acquisition is a key fitness determinant for 
E. faecium in human blood. Iron acquisition genes (yfiY, sbnD_2) are also 
upregulated, further supporting the hypothesis.

---

## References
Zhang et al. (2017) BMC Genomics 18:893