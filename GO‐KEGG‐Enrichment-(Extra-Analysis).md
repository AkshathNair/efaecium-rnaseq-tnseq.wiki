# GO‐KEGG‐Enrichment (Extra Analysis)

**Tool:** clusterProfiler v4.18.4 (R/Bioconductor)  
**Annotation source:** eggNOG-mapper v2.1.13  
**Comparison:** Serum vs BHI — upregulated and downregulated gene sets  
**Date:** 2026-05-18  

---

## Overview

Gene Ontology (GO) and KEGG pathway enrichment analysis was performed on differentially expressed genes identified by DESeq2.

Functional annotation from eggNOG-mapper was used to map locus tags to:
- GO terms (GOs column)
- KEGG pathways (KEGG_Pathway column)

Enrichment was conducted using a hypergeometric test with Benjamini–Hochberg (BH) correction, using all expressed genes as background.

To avoid redundancy, KEGG pathway identifiers were standardized by converting `map` IDs to `ko` IDs and removing duplicates prior to analysis.

---

## Input Parameters

| Parameter | Value |
|---|---|
| Upregulated gene set | 1,187 genes (padj < 0.05, log2FC > 1) |
| Downregulated gene set | 1,167 genes (padj < 0.05, log2FC < -1) |
| Background universe | 2,874 expressed genes |
| GO annotation | eggNOG GOs column |
| KEGG annotation | eggNOG KEGG_Pathway column |
| p-value cutoff | 0.1 (BH-adjusted) |

---

## GO Enrichment — Upregulated in Serum

<img width="800" height="700" alt="GO_up" src="https://github.com/user-attachments/assets/e588ef73-deca-48bc-87c5-22d3d2a0685f" />


### Top enriched GO terms

| GO ID | Description | p.adjust |
|---|---|---|
| GO:0009260 | Ribonucleotide biosynthesis | <0.001 |
| GO:0009259 | Ribonucleotide metabolic process | <0.001 |
| GO:0046390 | Ribose phosphate biosynthesis | <0.001 |
| GO:0009156 | Ribonucleoside monophosphate biosynthesis | <0.001 |
| GO:0006189 | De novo purine nucleotide biosynthesis | <0.001 |
| GO:0006188 | Purine nucleotide biosynthesis | <0.001 |
| GO:0046040 | IMP metabolic process | <0.001 |

### Interpretation

Upregulated genes are strongly enriched for nucleotide and purine biosynthesis.

This supports activation of the pur operon observed in DESeq2 results. In serum, where purines are limited compared to BHI, *E. faecium* compensates by activating de novo nucleotide synthesis pathways.

---

## GO Enrichment — Downregulated in Serum

<img width="800" height="700" alt="GO_down" src="https://github.com/user-attachments/assets/c2c88216-4b9c-43fa-b0ef-c2e88686efac" />


### Top enriched GO terms

| GO ID | Description | p.adjust | GeneRatio |
|---|---|---|---|
| GO:1901566 | Organonitrogen compound biosynthesis | ~1e-10 | 0.40 |
| GO:0009059 | Macromolecule biosynthesis | ~1e-10 | 0.40 |
| GO:0010467 | Gene expression | ~1e-10 | 0.39 |
| GO:0006412 | Translation | ~1e-18 | 0.27 |
| GO:0043604 | Cellular macromolecule biosynthesis | ~1e-18 | 0.28 |
| GO:0043043 | Peptide biosynthesis | ~1e-18 | 0.28 |
| GO:0006518 | Peptide metabolic process | ~1e-18 | 0.25 |
| GO:0003723 | RNA binding | ~1e-12 | 0.24 |
| GO:0005829 | Cytosol | ~1e-12 | 0.24 |

### Interpretation

Downregulated genes are strongly enriched for translation and biosynthesis processes.

Key observations:
- Translation (GO:0006412) is suppressed, indicating reduced ribosomal activity  
- Macromolecule biosynthesis is reduced, indicating decreased growth  
- RNA-binding proteins (ribosomal components) are downregulated  

Approximately 40% of downregulated genes fall into these categories, indicating a global shift toward growth suppression.

---

## KEGG Enrichment — Upregulated in Serum

<img width="800" height="700" alt="KEGG_up" src="https://github.com/user-attachments/assets/1bfef7ff-d343-4013-825c-84edf66b1b70" />


### Top enriched KEGG pathways

| KEGG ID | Pathway | p.adjust |
|---|---|---|
| ko02060 | ABC transporters | <0.001 |
| ko02010 | Transport systems | <0.001 |
| ko00230 | Purine metabolism | <0.001 |
| ko01120 | Microbial metabolism in diverse environments | <0.001 |

### Interpretation

Upregulated KEGG pathways highlight adaptive metabolic and transport responses:

- ABC transporters (ko02060) indicate increased nutrient uptake  
- Transport systems (ko02010) reflect activation of membrane transport  
- Purine metabolism (ko00230) is consistent with GO enrichment  
- General metabolic pathways (ko01120) indicate metabolic flexibility  

These changes reflect a nutrient scavenging strategy in serum.

---

## KEGG Enrichment — Downregulated in Serum

<img width="800" height="700" alt="KEGG_down" src="https://github.com/user-attachments/assets/e6305eff-c1df-4949-a74b-33a3bd38cf75" />


### Top enriched KEGG pathways

| KEGG ID | Pathway | p.adjust |
|---|---|---|
| ko03010 | Ribosome | <0.001 |
| ko01130 | Biosynthesis of secondary metabolites | <0.001 |
| ko00061 | Fatty acid biosynthesis | <0.001 |
| ko01212 | Fatty acid metabolism | <0.001 |

### Interpretation

Downregulated KEGG pathways confirm suppression of growth-related processes:

- Ribosome (ko03010) indicates reduced protein synthesis  
- Fatty acid biosynthesis (ko00061) indicates reduced membrane production  
- Metabolic pathways indicate decreased anabolic activity  

These changes reflect a transition to a low-growth physiological state.

---

## Integrated Biological Interpretation

### Serum Adaptation Strategy of *E. faecium* E745

| Response | Evidence | Biological Meaning |
|---|---|---|
| Increased purine biosynthesis | GO:0006189, ko00230 | Serum is purine-limited |
| Increased ABC transporters | ko02060 | Nutrient scavenging |
| Increased metabolic flexibility | ko01120 | Adaptation to host environment |
| Decreased translation | GO:0006412, ko03010 | Reduced growth rate |
| Decreased fatty acid synthesis | ko00061 | Reduced cell division |
| Decreased biosynthesis | GO:0009059 | Energy conservation |

Scientific evidence for above could be found in 
- [[Literature-Support]]

### Final Conclusion

In serum, *E. faecium* exhibits a shift from growth to survival.

Downregulation of ribosomal and biosynthetic pathways indicates reduced cellular proliferation, while upregulation of transport and metabolic pathways reflects adaptive nutrient acquisition and metabolic reprogramming.

This represents a well-characterized bacterial stress-response strategy under nutrient-limited host conditions.

---

## Limitations

- Functional annotation relies on eggNOG-mapper and may not cover all genes  
- Some pathways may be underrepresented due to incomplete annotation  
- Enrichment depends on annotation quality and gene set size  

---

## Output Files

| File | Description |
|---|---|
| GO_up.csv | GO enrichment — upregulated genes |
| GO_down.csv | GO enrichment — downregulated genes |
| KEGG_up.csv | KEGG enrichment — upregulated genes |
| KEGG_down.csv | KEGG enrichment — downregulated genes |
| GO_up.png | GO dotplot — upregulated |
| GO_down.png | GO dotplot — downregulated |
| KEGG_up.png | KEGG dotplot — upregulated |
| KEGG_down.png | KEGG dotplot — downregulated |

---

## Extra Analysis Steps

- [[GO‐KEGG‐Enrichment (Extra Analysis)]] with clusterProfiler  
- [[Tn-seq-Essentiality-Analysis]]
- [[RNA-seq-Tn-seq-Overlap]]

---

---

## Also go through 

- [[Grade-4-Questions]]
- [[Grade-5-Questions]]
- [[Literature-Support]]
- [[Discussion]]

---

## References

Zhang et al. (2017) BMC Genomics 18:893  
Yu et al. (2024) clusterProfiler. The Innovation 5(6):100722  