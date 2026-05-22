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

| Step | Tool | Status | Date of completion
|---|---|---|---|
| [[Genome Assembly]] | Flye v2.9.6 | ✅ Complete | 2026-04-16 |
| [[Assembly Evaluation]] | QUAST v5.3.0 | ✅ Complete | 2026-04-18 |
| [[Genome Annotation]] | Prokka v1.14.5 | ✅ Complete | 2026-04-18 |
| [[Synteny-Comparison]] | MUMmer v4.0.1 | ✅ Complete | 2026-04-28 |
| [[RNA-seq-Quality-Control]] | FastQC v0.12.1 | ✅ Complete | 2026-05-10 |
| [[RNA-seq-Alignment]] | BWA v0.7.19 | ✅ Complete | 2026-05-11 |
| [[Read-Counting]] | HTSeq v2.1.2 | ✅ Complete | 2026-05-11 |
| [[Differential-Expression]] | DESeq2 | ✅ Complete | 2026-05-18 |

## Extra Analyses — For Grade 5

| Step | Tool | Status | Date of completion
|---|---|---|---|
| [[Functional-Annotation]] | eggNOG-mapper v2.1.13 | ✅ Complete | 2026-04-28 |
| [[Tn-seq-Essentiality-Analysis]] | BWA + R scripts | ✅ Complete | 2026-05-18 |
| [[GO‐KEGG‐Enrichment (Extra Analysis)]] | clusterProfiler | ✅ Complete | 2026-05-18 |
| [[RNA-seq-Tn-seq-Overlap]] | R | ✅ Complete | 2026-05-20 |

---

## Key Results So Far

### Genome Assembly
- Total length: 3,142,598 bp (~3.1 Mb) — matches expected E. faecium size
- 11 contigs, N50 = 1,362,975 bp, mean coverage 140x
- GC content: 37.82% — confirms correct organism
- Full details: [[Genome Assembly]] and [[Assembly Evaluation]]

### Genome Annotation
- 3,034 CDS predicted
- purR duplicated — supports purine biosynthesis hypothesis
- Multiple IS transposases — typical hospital-adapted VRE
- AMR genes detected — consistent with VRE phenotype
- Full details: [[Genome Annotation]]

### Functional Annotation (eggNOG-mapper)
- 2,914 proteins processed
- 993 proteins with GO terms
- 1,633 proteins with KEGG pathways
- Full details: [[Functional-Annotation]]

### Synteny vs Aus0004
- Large collinear regions confirm assembly correctness
- Genomic inversions detected — expected between clinical strains
- Strain-specific regions identified
- Full details: [[Synteny-Comparison]]

### RNA-seq Quality Control
- All 24 samples (12 raw + 12 trimmed) passed quality thresholds
- Mean Phred scores consistently >30 across all samples
- GC content 40–45%, consistent with E. faecium
- Trimming successfully removed adapter contamination
- Full details: [[RNA-seq-Quality-Control]]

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

### Tn-seq Essentiality Analysis
- 9 samples aligned (BHI, Serum, HSerum — 3 replicates each)
- 100% mapping rate across all samples
- 1,050 informative genes identified
- **118 genes conditionally essential in serum**
- Key essential genes: purH, purR_1, rpoN1, ftsW_1, vanX, carB/A
- Full details: [[Tn-seq-Essentiality-Analysis]]

### RNA-seq + Tn-seq Overlap
- **51 genes both upregulated AND conditionally essential in serum**
- purH confirmed as both upregulated (log2FC +8.31) and essential
- guaB, carB, carA also in overlap — purine/pyrimidine biosynthesis
- Strong drug target candidates identified
- Full details: [[RNA-seq-Tn-seq-Overlap]]

---

## Integrated Interpretation

The combined analyses reveal a consistent adaptation strategy:

| Response | Evidence | Biological Meaning |
|---|---|---|
| Increased purine biosynthesis | DESeq2 + GO/KEGG + Tn-seq | Serum is purine-limited |
| Increased transport systems | KEGG enrichment | Nutrient scavenging |
| Increased metabolic adaptation | KEGG pathways | Environmental flexibility |
| Decreased translation | GO + KEGG | Reduced growth rate |
| Decreased lipid synthesis | KEGG | Reduced cell division |
| purH essential in serum | RNA-seq + Tn-seq overlap | Strong drug target candidate |

---

## Hypothesis Assessment
✅ **Fully Supported** — The entire de novo purine biosynthesis operon 
(purC–purN) is massively upregulated in serum (270–670 fold, RNA-seq) 
AND conditionally essential (Tn-seq). purH is confirmed by both methods 
as the strongest drug target candidate. Iron acquisition genes (yfiY, 
sbnD_2) are also upregulated, further supporting the hypothesis.

---

## Potential Drug Targets

| Gene | Product | RNA-seq | Tn-seq | Priority |
|---|---|---|---|---|
| purH | Bifunctional purine biosynthesis protein | ↑ +8.31 | Essential | ⭐⭐⭐ |
| guaB | IMP dehydrogenase | ↑ +6.0 | Essential | ⭐⭐⭐ |
| carB | Carbamoyl-phosphate synthase large chain | ↑ +2.1 | Essential | ⭐⭐ |
| rpoN1 | RNA polymerase sigma-54 factor | ↑ +2.8 | Essential | ⭐⭐ |
| vanX | D-alanyl-D-alanine dipeptidase | ↑ +1.2 | Essential | ⭐⭐ |

---

## References

Zhang et al. (2017) BMC Genomics 18:893         
Samant et al. (2008) PLoS Pathogens 4(2):e37             
Skaar EP (2010) PLoS Pathogens 6(8):e1000949                   
Cui et al. (2021) European Journal of Medicinal Chemistry 224:113720               
Sheldon & Heinrichs (2015) FEMS Microbiology Reviews 39(4):592-630                   
Cain et al. (2020) Nature Reviews Genetics 21(9):526-540                 