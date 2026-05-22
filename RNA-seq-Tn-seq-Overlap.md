# RNA-seq and Tn-seq Overlap Analysis

**Tool:** R (custom analysis)  
**Date:** 2026-05-18  

---

## Overview
Integration of RNA-seq differential expression and Tn-seq essentiality 
data identifies genes that are both **transcriptionally upregulated** 
and **conditionally essential** in human serum. These dual-evidence 
genes are the strongest candidates for virulence determinants and 
drug targets in E. faecium bloodstream infection.

---

## Approach

| Dataset | Criteria | Genes |
|---|---|---|
| RNA-seq (DESeq2) | padj < 0.05, log2FC > 1 (upregulated in serum) | 1,187 |
| Tn-seq | BHI insertions >2, zero serum insertions | 118 |
| **Overlap** | Present in both lists | **51** |

---

## Overlap Plot

<img width="800" height="700" alt="rnaseq_tnseq_overlap" src="https://github.com/user-attachments/assets/75eb4294-ad28-4a3a-b316-f679df02a526" />


Each point represents a gene that is both upregulated in serum 
(positive x-axis) or differentially expressed (negative = 
downregulated) AND conditionally essential in serum (all points 
have negative y-axis = depleted insertions in serum). Point size 
reflects the number of BHI insertions — larger = higher confidence.

---

## Key Overlap Genes

### Purine Biosynthesis — Hypothesis Confirmed
| Gene | Product | RNA log2FC | Tn-seq log2FC |
|---|---|---|---|
| purH | Bifunctional purine biosynthesis protein | +8.31 | -8.03 |
| purR_1 | Pur operon repressor | — | -7.79 |
| guaB | IMP dehydrogenase | +6.0 | -5.93 |
| carB | Carbamoyl-phosphate synthase large chain | +2.1 | -8.48 |
| carA | Carbamoyl-phosphate synthase small chain | +1.8 | -6.45 |

**purH is both massively upregulated (270-fold) AND conditionally 
essential in serum** — the strongest evidence that purine biosynthesis 
is a key fitness determinant for E. faecium in human blood.

### Transport Systems
| Gene | Product | RNA log2FC | Tn-seq log2FC |
|---|---|---|---|
| manX_6 | PTS mannose-specific EIIAB component | +8.9 | -9.40 |
| thiT | Thiamine transporter | +2.3 | -7.65 |
| ribX | Riboflavin transport permease | +3.1 | -8.04 |
| metN2 | Methionine import ATP-binding protein | +1.8 | -6.45 |
| tcyP | L-cystine uptake protein | +2.1 | -7.70 |

### Transcriptional Regulation
| Gene | Product | RNA log2FC | Tn-seq log2FC |
|---|---|---|---|
| rpoN1 | RNA polymerase sigma-54 factor | +2.8 | -10.68 |
| licT_3 | Transcription antiterminator LicT | +2.9 | -9.58 |

### Antimicrobial Resistance
| Gene | Product | RNA log2FC | Tn-seq log2FC |
|---|---|---|---|
| vanX | D-alanyl-D-alanine dipeptidase | +1.2 | -5.23 |
| eat(A) | ABC-F ribosomal protection protein | +1.5 | -5.57 |

---

## Biological Interpretation

The 51 overlap genes represent the **core serum survival gene set** 
of E. faecium E745 — genes that the bacterium actively upregulates 
AND cannot survive without in human serum.

Scientific evidence for above could be found in 
- [[Literature-Support]]

### Key Pathways Represented
1. **Purine biosynthesis** — upregulated and essential (purH, guaB, carB/A)
2. **Nutrient transport** — import of vitamins, amino acids, sugars
3. **Transcriptional reprogramming** — sigma factors and antiterminators
4. **Vancomycin resistance machinery** — VRE fitness in host environment

### Hypothesis Assessment
✅ **Hypothesis fully supported:**
The purine biosynthesis pathway is both transcriptionally upregulated 
(270-670 fold, RNA-seq) AND conditionally essential (Tn-seq) in human 
serum. This dual evidence makes purine biosynthesis enzymes, 
particularly PurH and GuaB, strong candidates for novel drug targets 
against VRE bloodstream infections.

### Comparison with Zhang et al. (2017)
These findings are consistent with Zhang et al. (2017), who identified 
purine biosynthesis and nutrient acquisition as key fitness determinants 
for E. faecium in human serum using similar Tn-seq approaches.

---

## Potential Drug Targets

| Gene | Product | Evidence | Drug Target Rationale |
|---|---|---|---|
| purH | Bifunctional purine biosynthesis | RNA↑ + Tn-seq essential | No human homolog with same function |
| guaB | IMP dehydrogenase | RNA↑ + Tn-seq essential | Known antibiotic target |
| carB | Carbamoyl-phosphate synthase | RNA↑ + Tn-seq essential | Essential metabolic enzyme |
| rpoN1 | Sigma-54 factor | Tn-seq essential | Transcriptional master regulator |
| vanX | D-Ala-D-Ala dipeptidase | RNA↑ + Tn-seq essential | VRE-specific resistance gene |

---

## Output Files
| File | Description |
|---|---|
| rnaseq_tnseq_overlap.csv | 51 overlap genes with full data |
| rnaseq_tnseq_overlap.png | Scatter plot of overlap genes |

---

## Extra Analysis Steps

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