# RNA-seq Alignment
**Tool:** BWA v0.7.19
**Reference:** E. faecium E745 assembled genome (Flye v2.9.6)
**Date:** 2026-08-24 (realigned on own Trimmomatic re-run; see [[RNA-seq-Quality-Control]])

---
## Overview
Trimmed paired-end RNA-seq reads (6 samples: 3 BHI replicates + 3 Serum replicates), trimmed using our own Trimmomatic run, were aligned to the assembled E. faecium E745 genome using BWA v0.7.19. BAM files were sorted and indexed using SAMtools v1.22.

---
## Alignment Statistics
| Sample | Total Reads | Mapped Reads | Mapping Rate | Properly Paired |
|---|---|---|---|---|
| BHI_rep1 | 27,793,380 | 27,419,818 | 98.66% | 96.81% |
| BHI_rep2 | 27,663,500 | 27,311,223 | 98.73% | 96.89% |
| BHI_rep3 | 25,088,254 | 24,764,438 | 98.71% | 96.89% |
| Serum_rep1 | 26,412,206 | 25,995,350 | 98.42% | 96.20% |
| Serum_rep2 | 29,687,228 | 29,251,143 | 98.53% | 96.39% |
| Serum_rep3 | 28,372,676 | 27,934,048 | 98.45% | 96.53% |

---
## Interpretation
- All samples exceeded **98% mapping rate** — excellent alignment quality against the assembled genome
- Properly paired reads consistently **>96%** across all samples
- Mapping quality was unaffected by the retrimming step: despite losing ~42–49% of raw read pairs during trimming (see [[RNA-seq-Quality-Control]]), the reads that survived aligned just as well as the earlier pre-retrim alignment, confirming that trimming removed low-quality/adapter-contaminated reads without degrading the quality of what remained
- No outlier samples detected — all replicates suitable for downstream analysis
- Read depth remained consistent between conditions (25–30M primary reads per sample)

---
## Commands Used
```bash
module load BWA/0.7.19-GCCcore-13.3.0
module load SAMtools/1.22-GCC-13.3.0

# Alignment, sort, and index (2 cores, per UPPMAX Pelle limits)
bwa mem -t 2 assembly.fasta \
    ${ACC}_1_paired.fq.gz ${ACC}_2_paired.fq.gz | \
    samtools sort -@ 2 -o ${SAMPLE}.sorted.bam
samtools index ${SAMPLE}.sorted.bam

# QC
samtools flagstat ${SAMPLE}.sorted.bam > flagstat_${SAMPLE}.txt
```
Full script: [`10_align_rnaseq_new.sh`](https://github.com/AkshathNair/efaecium-rnaseq-tnseq/blob/main/scripts/10_align_rnaseq_new.sh)

---
## Output Files
| File | Location |
|---|---|
| Sorted BAM files | `/home/akshath/efaecium_project/results/alignment/rnaseq/bam_files/` |
| Flagstat reports | `/home/akshath/efaecium_project/results/alignment/rnaseq/` |

> **Note:** BAM files are currently stored in the home directory rather than `/proj/.../nobackup/` because the shared `uppmax2026-1-61` project storage is over its 1000 GiB quota (reported to TA/UPPMAX support). Files will be relocated to nobackup once space is available.

---
## Next Step
→ [[Read-Counting]] with HTSeq v2.1.2 using Prokka GFF annotation