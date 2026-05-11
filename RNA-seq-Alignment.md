# RNA-seq Alignment

**Tool:** BWA v0.7.19  
**Reference:** E. faecium E745 assembled genome (Flye v2.9.6)  
**Date:** 2026-05-11  

---

## Overview
Trimmed paired-end RNA-seq reads (6 samples: 3 BHI replicates + 3 Serum replicates) were aligned to the assembled E. faecium E745 genome using BWA v0.7.19. BAM files were sorted and indexed using SAMtools.

---

## Alignment Statistics

| Sample | Total Reads | Mapped Reads | Mapping Rate | Properly Paired |
|---|---|---|---|---|
| BHI_rep1 | 27,538,797 | 27,176,247 | 98.68% | 96.84% |
| BHI_rep2 | 27,419,158 | 27,076,341 | 98.75% | 96.92% |
| BHI_rep3 | 24,850,127 | 24,535,819 | 98.74% | 96.92% |
| Serum_rep1 | 26,174,690 | 25,769,578 | 98.45% | 96.24% |
| Serum_rep2 | 29,425,743 | 29,001,662 | 98.56% | 96.42% |
| Serum_rep3 | 28,114,706 | 27,689,498 | 98.49% | 96.57% |

---

## Interpretation

- All samples exceeded **98% mapping rate** — excellent alignment quality
- Properly paired reads consistently **>96%** across all samples
- Read depth is consistent between conditions (24–29M reads per sample)
- No outlier samples detected — all replicates suitable for downstream analysis
- Slightly higher supplementary alignments in Serum samples (33–40k vs 22–25k in BHI) — likely reflects increased genomic rearrangement activity under serum stress, but well within acceptable range

---

## Commands Used

```bash
# Alignment
bwa mem -t 8 genome.fa read1.fastq.gz read2.fastq.gz > sample.sam

# Sort and index
samtools view -bS sample.sam | samtools sort -o sample.sorted.bam
samtools index sample.sorted.bam

# QC
samtools flagstat sample.sorted.bam > flagstat_sample.txt
```

---

## Output Files
| File | Location |
|---|---|
| Sorted BAM files | `/home/akshath/efaecium_project/results/alignment/rnaseq/bam_files/` |
| Flagstat reports | `/home/akshath/efaecium_project/results/alignment/rnaseq/` |

---

## Next Step
→ [[Read-Counting]] with HTSeq v2.1.2 using Prokka GFF annotation