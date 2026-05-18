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

## Analysis Steps — Mandatory

| Step | Tool | Status |
|---|---|---|
| [Genome Assembly](Genome-Assembly) | Flye v2.9.6 | ✅ Complete |
| [Assembly Evaluation](Assembly-Evaluation) | QUAST v5.3.0 | ✅ Complete |
| [Genome Annotation](Genome-Annotation) | Prokka v1.14.5 | ✅ Complete |
| [Synteny Comparison](Synteny-Comparison) | MUMmer v4.0.1 | ✅ Complete |
| [RNA-seq Quality Control](RNA-seq-Quality-Control) | FastQC v0.12.1 | ✅ Complete |
| [RNA-seq Alignment](RNA-seq-Alignment) | BWA v0.7.19 | ✅ Complete |
| Read Counting | HTSeq v2.1.2 | ⏳ Pending alignment |
| Differential Expression | DESeq2 | ⏳ Upcoming |

## Extra Analyses — For Grade 5

| Step | Tool | Status |
|---|---|---|
| https://github.com/AkshathNair/efaecium-rnaseq-tnseq/wiki/Functional-Annotation-%E2%80%90-eggNOG#functional-annotation--eggnog-mapper| eggNOG-mapper v2.1.13 | ✅ Complete |
| Tn-seq Essentiality Analysis | BWA + R scripts | ⏳ Upcoming |
| GO/KEGG Enrichment | clusterProfiler | ⏳ Upcoming |
| RNA-seq + Tn-seq Overlap | R | ⏳ Upcoming |

## Key Results So Far

### Genome Assembly
- Total length: 3,142,598 bp (~3.1 Mb) — matches expected E. faecium size
- 11 contigs, N50 = 1,362,975 bp, mean coverage 140x
- GC content: 37.82% — confirms correct organism

### Annotation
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

### RNA-seq Alignment
- All 6 samples achieved >98% mapping rate
- Properly paired reads >96% across all samples
- Full details: [[RNA-seq-Alignment]]

## References
Zhang et al. (2017) BMC Genomics 18:893