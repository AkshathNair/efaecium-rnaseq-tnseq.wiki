# Tn-seq Essentiality Analysis

**Tool:** BWA v0.7.19 + HTSeq v2.1.2 + R  
**Conditions:** BHI, Serum, Heat-inactivated Serum (3 replicates each)  
**Date:** 2026-05-18  

---

## Overview
Transposon sequencing (Tn-seq) identifies genes required for bacterial 
survival under specific conditions. Regions with no transposon insertions 
indicate genes where disruption is lethal — these are conditionally 
essential genes. This analysis identifies genes essential specifically 
in human serum, making them candidate virulence determinants and 
drug targets.

---

## Data
| Condition | Samples | ENA Accessions |
|---|---|---|
| BHI (lab media) | 3 replicates | ERR1801012, ERR1801013, ERR1801014 |
| Serum | 3 replicates | ERR1801006, ERR1801007, ERR1801008 |
| Heat-inactivated Serum | 3 replicates | ERR1801009, ERR1801010, ERR1801011 |

All files were pre-trimmed. Single-end reads aligned to assembled 
E. faecium E745 genome using BWA v0.7.19.

---

## Alignment Statistics

| Sample | Mapped Reads | Mapping Rate |
|---|---|---|
| BHI_rep1 | 142,883 | 100% |
| BHI_rep2 | 124,846 | 100% |
| BHI_rep3 | 116,297 | 100% |
| Serum_rep1 | 123,843 | 100% |
| Serum_rep2 | 113,742 | 100% |
| Serum_rep3 | 101,662 | 100% |
| HSerum_rep1 | 149,839 | 100% |
| HSerum_rep2 | 68,535 | 100% |
| HSerum_rep3 | 164,184 | 100% |

All samples achieved 100% mapping rate. Note: HSerum_rep2 has lower 
read depth (68k vs ~150k) but was retained for analysis.

---

## Genome Coverage

| Condition | Genes with insertions | % Genome covered |
|---|---|---|
| BHI | 741 / 3,034 | 24.4% |
| Serum | 795 / 3,034 | 26.2% |
| HSerum | 783 / 3,034 | 25.8% |

Coverage is low (~25%) due to limited sequencing depth. Standard 
zero-insertion essentiality calling was therefore adjusted to a 
depletion-based approach comparing insertion levels between conditions.

---

## Methods — Essentiality Calling

Due to low genome coverage, a **depletion-based approach** was used:

- **Informative genes:** genes with insertions in at least one condition (n=1,050)
- **Conditionally essential in Serum:** genes with mean BHI insertions >2 
  AND zero serum insertions across all replicates
- **Conditionally essential in BHI:** genes with mean Serum insertions >2 
  AND zero BHI insertions

---

## Results Summary

<img width="800" height="700" alt="essentiality_summary" src="https://github.com/user-attachments/assets/c5c51b4b-4af8-465d-a80f-c623aed61090" />

| Category | Count |
|---|---|
| Informative genes | 1,050 |
| Conditionally essential in Serum | 118 |
| Conditionally essential in BHI | 155 |

---

## Insertion Distribution

<img width="800" height="700" alt="insertion_scatter" src="https://github.com/user-attachments/assets/00a9d2c4-ba1f-444f-88a8-cbb4db729aac" />
<img width="800" height="700" alt="insertion_scatter" src="https://github.com/user-attachments/assets/00a9d2c4-ba1f-444f-88a8-cbb4db729aac" />




Red dots (bottom of plot) show genes with strong BHI insertions but 
zero serum insertions — these are conditionally essential in serum. 
Blue dots (left of plot) show the reverse pattern.

<img width="800" height="700" alt="insertion_log2FC" src="https://github.com/user-attachments/assets/ce69742c-ea29-4676-a8ce-99076d693e54" />
<img width="800" height="700" alt="insertion_log2FC" src="https://github.com/user-attachments/assets/ce69742c-ea29-4676-a8ce-99076d693e54" />


The bimodal distribution confirms clear separation between depleted 
genes (log2FC < -5) and genes present in both conditions (log2FC ~0).

---

## Top Conditionally Essential Genes in Serum

| Gene | Product | BHI insertions | log2FC |
|---|---|---|---|
| rpoN1 | RNA polymerase sigma-54 factor | 164 | -10.68 |
| ftsW_1 | Peptidoglycan glycosyltransferase FtsW | 82 | -9.68 |
| mfd | Transcription-repair-coupling factor | 68 | -9.42 |
| purH | Bifunctional purine biosynthesis protein | 26 | -8.03 |
| purR_1 | Pur operon repressor | 22 | -7.79 |
| carB | Carbamoyl-phosphate synthase large chain | 36 | -8.48 |
| carA | Carbamoyl-phosphate synthase small chain | 9 | -6.45 |
| guaB | IMP dehydrogenase | 6 | -5.93 |
| vanX | D-alanyl-D-alanine dipeptidase | 4 | -5.23 |
| ltaS1_1 | Lipoteichoic acid synthase | 27 | -8.10 |
| metN2 | Methionine import ATP-binding protein | 9 | -6.45 |
| zosA | Zinc-transporting ATPase | 4 | -5.23 |

---

## Key Biological Findings

### Purine Biosynthesis is Conditionally Essential
**purH** and **purR_1** are conditionally essential in serum, 
confirming that the pur operon is not only upregulated (RNA-seq) 
but also required for survival in serum. This strongly supports 
the project hypothesis.

### Cell Division and Cell Wall
**ftsW_1** (peptidoglycan synthesis) and **ltaS1_1** (lipoteichoic 
acid synthesis) are essential in serum, suggesting cell wall 
remodelling is required for serum survival.

### Transcriptional Regulation
**rpoN1** (sigma-54 factor) is the most strongly depleted gene, 
suggesting alternative sigma factor-mediated transcription is 
critical in serum.

### Vancomycin Resistance
**vanX** (D-Ala-D-Ala dipeptidase — part of vancomycin resistance 
operon) is conditionally essential in serum, suggesting VRE 
resistance machinery contributes to serum fitness.

Scientific evidence for above could be found in 
- [[Literature-Support]]

---

## Output Files
| File | Description |
|---|---|
| tnseq_essentiality.csv | Full essentiality results for all genes |
| serum_depleted_genes.csv | 118 conditionally essential genes in serum |
| serum_depleted_annotated.csv | Annotated serum-depleted genes |
| insertion_scatter.png | BHI vs Serum insertion scatter plot |
| insertion_log2FC.png | Log2FC insertion distribution |
| essentiality_summary.png | Summary bar chart |

---

## Next Step

- [[GO‐KEGG‐Enrichment (Extra Analysis)]] with clusterProfiler  
- [[Tn-seq-Essentiality-Analysis]]
- [[RNA-seq-Tn-seq-Overlap]]

---

## Also go through 

- [[Grade-4-Questions]]
- [[Grade-5-Questions]]
- [[Literature-Support]]
- [[Discussion]]

---
## References
Zhang et al. (2017) BMC Genomics 18:893