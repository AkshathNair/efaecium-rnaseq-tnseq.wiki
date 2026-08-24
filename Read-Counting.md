# Read Counting
**Tool:** HTSeq v2.1.2
**Reference annotation:** Prokka v1.14.5 (Efaecium_E745_noFASTA.gff)
**Date:** 2026-08-24 (rerun on realigned BAMs following own Trimmomatic retrim)

---
## Overview
Sorted BAM files from BWA alignment (realigned on our own Trimmomatic
output — see [[RNA-seq-Alignment]]) were processed using HTSeq-count to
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
| BHI_rep1 | 2,907 | 11,653,945 | 83.8% |
| BHI_rep2 | 2,896 | 11,537,896 | 83.4% |
| BHI_rep3 | 2,895 | 10,487,787 | 83.6% |
| Serum_rep1 | 2,894 | 8,059,020 | 61.0% |
| Serum_rep2 | 2,890 | 9,252,910 | 62.3% |
| Serum_rep3 | 2,888 | 8,639,376 | 60.8% |

---
## HTSeq Summary Statistics
| Metric | BHI (avg) | Serum (avg) |
|---|---|---|
| `__no_feature` | ~823,857 | ~4,364,515 |
| `__ambiguous` | ~1,068,746 | ~626,295 |
| `__too_low_aQual` | ~131,103 | ~223,541 |
| `__not_aligned` | ~173,941 | ~213,899 |
| `__alignment_not_unique` | 0 | 0 |

---
## Important Observation
Serum samples show **~83% vs ~61% assigned-read rate** compared to BHI —
a clear and consistent gap across all three replicates in each condition.
Correspondingly, Serum samples show **~5x more `__no_feature` reads** than
BHI samples (~4.36M vs ~824k). This means a substantially larger fraction
of Serum reads mapped to the genome but did not overlap any annotated CDS.
Possible explanations:
- **Antisense transcription** — common under stress conditions
- **Unannotated small RNAs (sRNAs)** — regulatory RNAs upregulated
  during serum stress
- **Intergenic transcription** — real biological signal beyond
  annotated genes

This pattern held consistently before and after the trimming correction,
suggesting it reflects a genuine biological signal in the Serum condition
rather than a technical artifact of read quality or trimming stringency.
It is consistent with broad transcriptional reprogramming under serum
stress and may warrant further investigation with sRNA prediction tools.

---
## Genome Coverage
2,888–2,907 of 3,034 annotated CDS detected per sample (~95.2–95.8%
coverage) — excellent transcriptome coverage confirming high-quality
RNA-seq data across both conditions.

---
## Commands Used
```bash
module load HTSeq/2.1.2-gfbf-2024a

htseq-count \
    -f bam \
    -r pos \
    -s no \
    -t CDS \
    -i ID \
    ${SAMPLE}.sorted.bam \
    Efaecium_E745_noFASTA.gff > ${SAMPLE}_counts.txt
```
Full script: [`11_count_reads.sh`](https://github.com/AkshathNair/efaecium-rnaseq-tnseq/blob/main/scripts/11_count_reads.sh)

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
→ [[Differential-Expression]] with DESeq2

## References
Zhang et al. (2017) BMC Genomics 18:893
Anders et al. (2015) HTSeq — Bioinformatics 31(2):166-169