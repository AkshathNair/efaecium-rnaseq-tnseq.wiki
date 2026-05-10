# RNA-seq Alignment

## Tool
BWA v0.7.19 (bwa mem algorithm)
SAMtools v1.22 (for sorting and indexing)

## Why BWA for bacterial RNA-seq?
BWA mem is appropriate for bacterial RNA-seq because:
- Enterococcus faecium has NO introns — no splice-aware aligner needed
- STAR and HISAT2 are designed for eukaryotic RNA-seq with splicing
- BWA mem is fast, memory-efficient and handles paired-end reads well
- Recommended by the course for bacterial genome alignment

## Input
- Reference: Flye assembled genome (assembly.fasta) — BWA indexed
- Reads: Trimmed paired-end reads (trim_paired_*_pass_1/2.fastq.gz)
  - 3 BHI replicates (ERR1797972, ERR1797973, ERR1797974)
  - 3 Serum replicates (ERR1797969, ERR1797970, ERR1797971)

## Step 1 — Genome Indexing
```bash
bwa index assembly.fasta
```
Produces 5 index files (.amb, .ann, .bwt, .pac, .sa)
Completed in under 1 second for the 3.1 Mb bacterial genome.

## Step 2 — Alignment + Sorting
```bash
bwa mem -t 2 assembly.fasta \
    trim_paired_R1.fastq.gz \
    trim_paired_R2.fastq.gz | \
    samtools sort -@ 2 -o sample.sorted.bam
samtools index sample.sorted.bam
```

Reads are piped directly from BWA into SAMtools sort to avoid 
large intermediate SAM files — important for storage management.

## Output
6 sorted BAM files stored in nobackup directory:
- BHI_rep1.sorted.bam
- BHI_rep2.sorted.bam
- BHI_rep3.sorted.bam
- Serum_rep1.sorted.bam
- Serum_rep2.sorted.bam
- Serum_rep3.sorted.bam

BAM files stored in: /proj/uppmax2026-1-61/nobackup/work/akshath/

## Expected Results
- Alignment rate >85% per sample for bacterial genome
- BAM files ~1-5 GB each
- All samples should show similar alignment rates

## Status
Job 5304807 submitted — running overnight
Results will be checked tomorrow before read counting step.