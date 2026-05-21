# Differential Expression Analysis

**Tool:** DESeq2 (R/Bioconductor)  
**Comparison:** Serum vs BHI (3 replicates each)  
**Date:** 2026-05-18  

---

## Overview
RNA-seq read counts from HTSeq were analysed using DESeq2 to identify 
genes differentially expressed between growth in human serum and BHI 
laboratory media. This comparison models the transcriptional adaptation 
of E. faecium E745 to the human bloodstream environment.

---

## Input
| Parameter | Value |
|---|---|
| Count files | 6 samples (BHI_rep1-3, Serum_rep1-3) |
| Genes tested | 3,034 annotated CDS |
| After low-count filtering (≥10) | 2,874 genes |
| Design formula | ~condition |
| Reference level | BHI |

---

## Results Summary

| Category | Count | Percentage |
|---|---|---|
| Total genes tested | 2,874 | 100% |
| Upregulated in Serum (padj<0.05, log2FC>1) | 1,187 | 41% |
| Downregulated in Serum (padj<0.05, log2FC<1) | 1,167 | 41% |
| Total significant DEGs | 1,222 | 43% |
| Outliers | 0 | 0% |

The massive transcriptional response (82% of genes differentially expressed) 
reflects the profound difference between nutrient-rich BHI media and 
human serum as growth environments.

---

## Sample Quality — PCA

<img width="800" height="700" alt="PCA_fixed" src="https://github.com/user-attachments/assets/1fbbe7a1-ae59-42f7-b49e-39ab8e9d8cf8" />


PC1 explains **100% of variance** and perfectly separates BHI (blue) from 
Serum (red) samples. Replicates cluster tightly within each condition, 
confirming high reproducibility and experimental quality.

---

## Volcano Plot

<img width="800" height="700" alt="volcano_pur_labeled" src="https://github.com/user-attachments/assets/fee1431b-ecaa-48d0-a36c-a3baccc5beba" />


The pur operon genes (purA–purN) are highlighted as the most strongly 
upregulated genes in serum, with log2 fold changes of 8–9 
(~270–670 fold increase). The symmetric distribution of up and 
downregulated genes reflects a broad transcriptional reprogramming.

---

## Key Finding 1 — Purine Biosynthesis Operon

The most strongly upregulated genes in serum are the **entire de novo 
purine biosynthesis operon (purC–purN)**:

| Gene | Product | Log2FC | Fold Change |
|---|---|---|---|
| purS | PFGAMS subunit PurS | +9.37 | ~670x |
| purQ | PFGAMS subunit PurQ | +9.16 | ~575x |
| purC | Phosphoribosylaminoimidazole synthase | +8.99 | ~510x |
| purL | PFGAMS subunit PurL | +8.91 | ~480x |
| purF | Amidophosphoribosyltransferase | +8.78 | ~435x |
| purM | Cyclo-ligase | +8.39 | ~335x |
| purH | Bifunctional purine biosynthesis protein | +8.31 | ~320x |
| purD | Phosphoribosylamine-glycine ligase | +8.27 | ~310x |
| purN | Phosphoribosylglycinamide formyltransferase | +8.08 | ~270x |
| purE | Ribonucleotide mutase | +5.64 | ~50x |
| purB | Adenylosuccinate lyase | +3.73 | ~13x |
| purK | Ribonucleotide synthase | +3.47 | ~11x |
| purA | Adenylosuccinate synthetase | +1.69 | ~3x |

**Interpretation:** Human serum is purine-limited. E. faecium must activate 
the entire de novo purine biosynthesis pathway to survive and grow in 
the bloodstream. This directly supports the project hypothesis.

Note: **purR is duplicated** in this genome (purR_1 at FGLBJAKE_00077 and 
purR_2 at FGLBJAKE_01685) — consistent with the assembly finding and 
suggesting complex regulation of purine biosynthesis.

<img width="800" height="700" alt="heatmap_pur_operon" src="https://github.com/user-attachments/assets/b6ccff85-89dc-42ca-9843-eead6f809b60" />


---

## Key Finding 2 — Iron Acquisition

| Gene | Product | Log2FC | padj |
|---|---|---|---|
| yfiY | Siderophore-binding lipoprotein | +3.82 | <0.001 |
| sbnD_2 | Staphyloferrin B transporter | +2.22 | <0.001 |

Iron acquisition genes are upregulated in serum, consistent with the 
iron-limited nature of human serum (transferrin sequesters free iron). 
However, the response is less dramatic than purine biosynthesis.

---

## Key Finding 3 — Stress Response & Nutrient Scavenging

Other highly upregulated genes include:

| Gene | Product | Log2FC |
|---|---|---|
| gspA_1/gspA_2 | General stress protein A | +7.0–7.4 |
| dppE | Dipeptide-binding protein | +7.3 |
| oppB | Oligopeptide transport permease | +6.4 |
| dppC | Dipeptide transport permease | +6.4 |

E. faecium activates stress response proteins and peptide/amino acid 
transporters to scavenge nutrients from serum proteins.

---

## Key Finding 4 — Downregulated Genes

| Gene | Product | Log2FC | Interpretation |
|---|---|---|---|
| fabD, fabG, fabZ, acpA | Fatty acid synthesis | -5 to -6 | Less membrane synthesis |
| fruA, lacS, glcR | Sugar transport/metabolism | -4 to -5 | No sugars in serum |
| lacC | Tagatose-6-phosphate kinase | -5.4 | BHI carbohydrate metabolism off |

E. faecium shuts down BHI-specific carbohydrate and lipid metabolism 
when transitioning to serum growth.

---

## Heatmap — Top 50 DEGs

<img width="800" height="1000" alt="heatmap_top50" src="https://github.com/user-attachments/assets/288fde05-9d06-4083-8ff9-2a1a3fe47463" />


Clear separation of BHI and Serum samples across the top 50 differentially 
expressed genes confirms the reproducibility and strength of the 
transcriptional response.

---

## Biological Interpretation

Growth in human serum triggers a coordinated transcriptional response:

1. **Activate** de novo purine biosynthesis (serum is purine-limited)
2. **Activate** peptide/amino acid transporters (scavenge nutrients from serum proteins)
3. **Activate** stress response genes (adapt to host environment)
4. **Activate** iron acquisition (serum iron is sequestered by transferrin)
5. **Repress** sugar metabolism (no sugars available in serum)
6. **Repress** fatty acid synthesis (reduced growth rate in serum)

This metabolic switch is consistent with Zhang et al. (2017) and strongly 
supports the hypothesis that **purine biosynthesis is a key fitness 
determinant for E. faecium survival in human blood**.

Scientific evidence for above could be found in 
- [[Literature-Support]]


---

## Output Files
| File | Description |
|---|---|
| DESeq2_Serum_vs_BHI_all.csv | Full results for all 2,874 genes |
| DESeq2_Serum_vs_BHI_significant.csv | 1,222 significant DEGs |
| volcano_pur_labeled.png | Volcano plot with pur genes labeled |
| heatmap_pur_operon.png | Heatmap of pur operon expression |
| heatmap_top50.png | Heatmap of top 50 DEGs |
| PCA_fixed.png | PCA plot of all 6 samples |

---

## Extra Analysis Steps

- [[GO‐KEGG‐Enrichment (Extra Analysis)]] with clusterProfiler  
- [[Tn-seq-Essentiality-Analysis]]
- [[RNA-seq-Tn-seq-Overlap]]

## References
Zhang et al. (2017) BMC Genomics 18:893