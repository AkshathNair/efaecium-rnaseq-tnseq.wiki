# RNA-seq Quality Control

## Tool
FastQC v0.12.1

## Input
- 6 raw paired-end RNA-seq samples (12 files total)
  - BHI condition: ERR1797972, ERR1797973, ERR1797974
  - Serum condition: ERR1797969, ERR1797970, ERR1797971
- 6 trimmed paired-end RNA-seq samples (12 files total)

## Why FastQC?
FastQC provides a quick quality overview of raw sequencing data before 
any analysis. It checks per-base quality scores, GC content, sequence 
length distribution, adapter contamination and duplicate levels. Running 
it both before and after trimming confirms that preprocessing improved 
the data quality.

## Command
```bash
fastqc *.fastq.gz --outdir results/qc/fastqc_raw --threads 2
fastqc trim_paired_*.fastq.gz --outdir results/qc/fastqc_trimmed --threads 2
```

## Data Description
| Feature | Details |
|---|---|
| Organism | Enterococcus faecium E745 |
| Sequencing type | Paired-end Illumina |
| Read length | 100 bp |
| Conditions | BHI rich media vs 50% human serum |
| Replicates | 3 biological replicates per condition |
| Total samples | 6 (12 FASTQ files) |

## Trimming
Reads were pre-trimmed by the course using Trimmomatic. 
The trimmed paired reads (trim_paired_*) were used for all 
downstream analyses. FastQC was run on both raw and trimmed 
reads to document quality improvement.

## What to look for in FastQC reports
- Per-base quality scores above Q28
- GC content ~50% (typical for E. faecium RNA-seq)
- Adapter content near zero after trimming
- >80% reads surviving trimming

## Results
FastQC reports generated for all 12 raw files and 12 trimmed files.
HTML reports available in results/qc/fastqc_raw/ and results/qc/fastqc_trimmed/

**OR**

- [MultiQC Summary Report (Open in Browser)](https://raw.githubusercontent.com/AkshathNair/efaecium-rnaseq-tnseq/refs/heads/main/results/qc/multiqc_report.html)

---

## Next Step
→ [[RNA-seq-Alignment]] with BWA v0.7.19 (bwa mem algorithm) SAMtools v1.22 (for sorting and indexing).