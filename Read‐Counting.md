# Read Counting

**Tool:** HTSeq v2.1.2  
**Reference annotation:** Prokka v1.14.5 (Efaecium_E745_noFASTA.gff)  
**Date:** 2026-05-18  

---

## Overview
Sorted BAM files from BWA alignment were processed using HTSeq-count to 
quantify reads mapping to each annotated CDS in the E. faecium E745 genome. 
Read counts per gene form the input matrix for DESeq2 differential 
expression analysis.

---

## Parameters

| Parameter | Value | Reason |
|---|---|---|
| -f bam | BAM input format | Sorted BAM files from BWA |
| -r pos | Sorted by position | Required for paired-end BAM |
| -s no | Unstranded | Standard Illumina RNA-seq library |
| -t CDS | Feature type | Matches Prokka annotation |
| -i ID | Attribute ID | Prokka locus tag identifier |

---

## GFF Preprocessing
Prokka GFF files include the genome FASTA sequence after a `##FASTA` 
marker at line 3118, which causes HTSeq to fail. The FASTA section 
was removed before counting:

```bash
head -n 3117 Efaecium_E745.gff > Efaecium_E745_noFASTA.gff
```

---

## Count Statistics

| Sample | Genes Detected (>0 reads) | Assigned Reads | % of Total |
|---|---|---|---|
| BHI_rep1 | 2,907 | 11,541,367 | 41.9% |
| BHI_rep2 | 2,894 | 11,429,614 | 41.7% |
| BHI_rep3 | 2,895 | 10,382,579 | 41.8% |
| Serum_rep1 | 2,891 | 7,984,581 | 30.5% |
| Serum_rep2 | 2,890 | 9,167,252 | 31.2% |
| Serum_rep3 | 2,887 | 8,559,185 | 30.4% |

---

## HTSeq Summary Statistics

| Metric | BHI (avg) | Serum (avg) |
|---|---|---|
| `__no_feature` | ~815,000 | ~4,314,000 |
| `__ambiguous` | ~1,058,000 | ~620,000 |
| `__too_low_aQual` | ~129,000 | ~220,000 |
| `__not_aligned` | ~169,000 | ~208,000 |
| `__alignment_not_unique` | 0 | 0 |

---

## Important Observation
Serum samples show **~5x more `__no_feature` reads** than BHI samples 
(~4.3M vs ~815k). This means many reads mapped to the genome but did 
not overlap any annotated CDS. Possible explanations:

- **Antisense transcription** — common under stress conditions
- **Unannotated small RNAs (sRNAs)** — regulatory RNAs upregulated 
  during serum stress
- **Intergenic transcription** — real biological signal beyond 
  annotated genes

This observation is consistent with a broad transcriptional 
reprogramming under serum stress conditions and may warrant further 
investigation with sRNA prediction tools.

---

## Genome Coverage
~2,890 of 3,034 annotated CDS detected across all samples = **95.2% 
genome coverage** — excellent transcriptome coverage confirming 
high-quality RNA-seq data.

---

## Output Files
| File | Description |
|---|---|
| BHI_rep1_counts.txt | Per-gene read counts, BHI replicate 1 |
| BHI_rep2_counts.txt | Per-gene read counts, BHI replicate 2 |
| BHI_rep3_counts.txt | Per-gene read counts, BHI replicate 3 |
| Serum_rep1_counts.txt | Per-gene read counts, Serum replicate 1 |
| Serum_rep2_counts.txt | Per-gene read counts, Serum replicate 2 |
| Serum_rep3_counts.txt | Per-gene read counts, Serum replicate 3 |

---

## Next Step
→ [[Differential Expression Analysis]] with DESeq2

## References
Zhang et al. (2017) BMC Genomics 18:893  
Anders et al. (2015) HTSeq — Bioinformatics 31(2):166-169