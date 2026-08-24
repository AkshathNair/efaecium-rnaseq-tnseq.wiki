# Differential Expression Analysis

**Tool:** DESeq2 (R/Bioconductor)
**Comparison:** Serum vs BHI (3 replicates each)
**Date:** 2026-08-24 (rerun on own Trimmomatic retrim + realignment + recount)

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
| Upregulated in Serum (padj<0.05, log2FC>1) | 616 | 21.4% |
| Downregulated in Serum (padj<0.05, log2FC<-1) | 605 | 21.0% |
| Total significant DEGs | 1,221 | 42.5% |

Approximately 42.5% of tested genes are differentially expressed between
BHI and Serum, reflecting a substantial transcriptional response to the
profound difference between nutrient-rich BHI media and human serum as
growth environments.

---

## Sample Quality — PCA

![PCA plot](https://github.com/AkshathNair/efaecium-rnaseq-tnseq/blob/main/results/deseq2/PCA_plot.png)

PC1 explains **100% of variance** and perfectly separates BHI (red) from
Serum (teal) samples; PC2 explains ~0%, consistent with the transcriptional
difference between conditions being the dominant — effectively sole —
axis of variation in this dataset. Serum replicates cluster very tightly;
BHI replicates cluster together on the same side with slightly more
spread, but remain clearly separated from all Serum samples. This
confirms high reproducibility and experimental quality.

---

## Volcano Plot

![Volcano plot](https://github.com/AkshathNair/efaecium-rnaseq-tnseq/blob/main/results/deseq2/volcano_plot.png)

The volcano plot shows a strong, symmetric bimodal pattern of up- and
downregulated genes, reflecting broad transcriptional reprogramming
between conditions. The most strongly upregulated genes in serum form a
tight cluster of very high significance and fold change — the purine
biosynthesis operon (see Key Finding 1).

---

## Key Finding 1 — Purine Biosynthesis Operon

The most strongly upregulated genes in serum are the **entire de novo
purine biosynthesis operon (purC–purN)**, confirmed against the Prokka
and eggNOG-mapper annotations:

| Locus Tag | Gene | Product | Log2FC | Fold Change | padj |
|---|---|---|---|---|---|
| FGLBJAKE_00716 | purS | PFGAM synthase subunit PurS | +9.34 | ~650x | 3.2e-307 |
| FGLBJAKE_00717 | purQ | PFGAM synthase subunit PurQ | +9.15 | ~575x | 1.5e-72 |
| FGLBJAKE_00715 | purC | Phosphoribosylaminoimidazole-succinocarboxamide synthase | +8.98 | ~505x | 2.1e-115 |
| FGLBJAKE_00718 | purL | PFGAM synthase subunit PurL | +8.90 | ~480x | 3.7e-99 |
| FGLBJAKE_00719 | purF | Amidophosphoribosyltransferase | +8.77 | ~435x | 1.0e-160 |
| FGLBJAKE_00720 | purM | Phosphoribosylformylglycinamidine cyclo-ligase | +8.38 | ~335x | 2.4e-250 |
| FGLBJAKE_00722 | purH | Bifunctional purine biosynthesis protein PurH | +8.30 | ~315x | 3.8e-169 |
| FGLBJAKE_00723 | purD | Phosphoribosylamine–glycine ligase | +8.27 | ~310x | 2.3e-192 |
| FGLBJAKE_00721 | purN | Phosphoribosylglycinamide formyltransferase | +8.05 | ~265x | ~0 |

**Interpretation:** Human serum is purine-limited. E. faecium must
activate the entire de novo purine biosynthesis pathway to survive and
grow in the bloodstream. This directly supports the project hypothesis.
This result is essentially unchanged from the pre-correction analysis
(same 9 genes, same magnitude range), confirming it is a robust
biological signal independent of the exact trimming parameters used.

---

## Key Finding 2 — Iron Acquisition

| Locus Tag | Gene | Product | Log2FC | padj |
|---|---|---|---|---|
| FGLBJAKE_01200 | yfiY | Putative siderophore-binding lipoprotein YfiY | +3.82 | ~0 |
| FGLBJAKE_02209 | sbnD_2 | Staphyloferrin B transporter | +2.21 | 5.9e-86 |

Iron acquisition genes are upregulated in serum, consistent with the
iron-limited nature of human serum (transferrin sequesters free iron).
The response is real and statistically robust, though less dramatic in
magnitude than purine biosynthesis.

---

## Key Finding 3 — Stress Response & Nutrient Scavenging

| Locus Tag | Gene | Product | Log2FC | padj |
|---|---|---|---|---|
| FGLBJAKE_00989 | gspA_2 | General stress protein A | +7.34 | ~0 |
| FGLBJAKE_02593 | dppE | Dipeptide-binding protein DppE | +7.31 | ~0 |
| FGLBJAKE_00988 | gspA_1 | General stress protein A | +7.00 | ~0 |
| FGLBJAKE_02595 | oppB | Oligopeptide transport permease OppB | +6.98 | ~0 |
| FGLBJAKE_02596 | dppC | Dipeptide transport permease DppC | +6.37 | ~0 |

E. faecium activates stress response proteins and peptide/amino acid
transporters to scavenge nutrients from serum proteins.

---

## Key Finding 4 — Downregulated Genes: Fatty Acid Biosynthesis & Sugar Metabolism

| Locus Tag | Gene | Product | Log2FC |
|---|---|---|---|
| FGLBJAKE_01103 | lacC_2 | Tagatose-6-phosphate kinase | -6.03 |
| FGLBJAKE_00469 | acpA | Acyl carrier protein | -5.71 |
| FGLBJAKE_00470 | fabD | Malonyl CoA-acyl carrier protein transacylase | -5.65 |
| FGLBJAKE_01102 | fruA_1 | PTS fructose-specific EIIABC component | -5.50 |
| FGLBJAKE_00471 | fabG_1 | 3-oxoacyl-[ACP] reductase FabG | -5.50 |
| FGLBJAKE_02147 | lacS | Lactose permease | -5.42 |
| FGLBJAKE_01104 | glcR | HTH-type transcriptional repressor GlcR | -5.41 |
| FGLBJAKE_00474 | fabZ_1 | 3-hydroxyacyl-[ACP] dehydratase FabZ | -5.36 |
| FGLBJAKE_00472 | fabF | 3-oxoacyl-[ACP] synthase 2 | -5.25 |
| FGLBJAKE_00473 | accB | Biotin carboxyl carrier protein (acetyl-CoA carboxylase) | -5.23 |
| FGLBJAKE_00475 | cfiB | 2-oxoglutarate carboxylase small subunit | -5.22 |
| FGLBJAKE_00477 | accA | Acetyl-CoA carboxylase carboxyl transferase α | -4.88 |
| FGLBJAKE_00476 | accD | Acetyl-CoA carboxylase carboxyl transferase β | -4.87 |

E. faecium coordinately shuts down two major pathways when transitioning
from BHI to serum: (1) the fatty acid/acetyl-CoA carboxylase biosynthesis
pathway (fabD, fabG, fabZ, fabF, accA/B/D, cfiB, acpA) — consistent with
reduced membrane biosynthesis under slower growth in serum, and (2) sugar
transport/catabolism genes (lacC, lacS, fruA, glcR) — consistent with the
absence of fermentable sugars in human serum compared to BHI's rich
carbohydrate content.

---

## Heatmap — Top 50 DEGs

![Heatmap of top 50 DEGs](https://github.com/AkshathNair/efaecium-rnaseq-tnseq/blob/main/results/deseq2/heatmap_top50.png)

Clear separation of BHI and Serum samples across the top 50 differentially
expressed genes confirms the reproducibility and strength of the
transcriptional response. Serum replicates and BHI replicates each
cluster together with consistent directionality across nearly all
shown genes.

---

## Biological Interpretation

Growth in human serum triggers a coordinated transcriptional response:

1. **Activate** de novo purine biosynthesis — the strongest signal in
   the dataset (purC–purN, 265–650x upregulated); serum is purine-limited
2. **Activate** peptide/amino acid transporters (dppE, dppC, oppB) —
   scavenge nutrients from serum proteins
3. **Activate** stress response genes (gspA_1/gspA_2) — adapt to the
   host environment
4. **Activate** iron acquisition (yfiY, sbnD_2) — serum iron is
   sequestered by transferrin
5. **Repress** fatty acid and acetyl-CoA carboxylase biosynthesis
   (fabD/fabG/fabZ/fabF, accA/B/D, cfiB, acpA) — reduced membrane
   synthesis at the slower growth rate in serum
6. **Repress** sugar transport and catabolism (lacC, lacS, fruA, glcR) —
   no fermentable sugars available in serum

This metabolic switch is consistent with Zhang et al. (2017) and strongly
supports the hypothesis that **purine biosynthesis is a key fitness
determinant for E. faecium survival in human blood**. Every finding in
this analysis — magnitude, direction, and gene identity — is essentially
unchanged from the pre-correction analysis, confirming these results
reflect genuine biological signal rather than an artifact of the exact
trimming parameters used.

Scientific evidence for above could be found in
- [[Literature-Support]]

---

## Output Files
| File | Description |
|---|---|
| DESeq2_Serum_vs_BHI_all.csv | Full results for all 2,874 genes |
| DESeq2_Serum_vs_BHI_significant.csv | 1,221 significant DEGs |
| volcano_plot.png | Volcano plot, Serum vs BHI |
| heatmap_top50.png | Heatmap of top 50 DEGs |
| PCA_plot.png | PCA plot of all 6 samples |

Full script: [`12_deseq2_new.R`](https://github.com/AkshathNair/efaecium-rnaseq-tnseq/blob/main/scripts/12_deseq2_new.R)

---

## Extra Analysis Steps

- [[GO‐KEGG‐Enrichment (Extra Analysis)]] with clusterProfiler
- [[Tn-seq-Essentiality-Analysis]]
- [[RNA-seq-Tn-seq-Overlap]]

## References
Zhang et al. (2017) BMC Genomics 18:893