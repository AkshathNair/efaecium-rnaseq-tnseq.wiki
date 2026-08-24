# RNA-seq Quality Control

## Tool
FastQC v0.12.1, Trimmomatic v0.39 (Java-17), MultiQC v1.28

## Input
- 6 raw paired-end RNA-seq samples (12 files total)
  - BHI condition: ERR1797972, ERR1797973, ERR1797974
  - Serum condition: ERR1797969, ERR1797970, ERR1797971
- 6 trimmed paired-end RNA-seq samples (12 files total), trimmed as described below

## Why FastQC?
FastQC provides a quick quality overview of raw sequencing data before
any analysis. It checks per-base quality scores, GC content, sequence
length distribution, adapter contamination and duplicate levels. Running
it both before and after trimming confirms that preprocessing improved
the data quality.

## Trimming

Reads were trimmed using **Trimmomatic v0.39** with the TruSeq3-PE adapter
set, run as an SLURM batch job on UPPMAX Pelle (`uppmax2026-1-61`, 2 cores).

```bash
#!/bin/bash -l
#SBATCH -A uppmax2026-1-61
#SBATCH -p pelle
#SBATCH -c 2
#SBATCH -t 38:00:00
#SBATCH -J trimmomatic

module load Trimmomatic/0.39-Java-17

RAW_BHI=/proj/uppmax2026-1-61/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/raw
RAW_SERUM=/proj/uppmax2026-1-61/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/raw
OUTDIR=/home/akshath/efaecium_project/data/trimmed/rnaseq/trimmomatic
ADAPTERS=/sw/arch/eb/software/Trimmomatic/0.39-Java-17/adapters/TruSeq3-PE.fa

trimmomatic PE -threads 2 \
    $RAW_BHI/ERR1797972_1.fastq.gz $RAW_BHI/ERR1797972_2.fastq.gz \
    $OUTDIR/BHI/BHI_rep1_R1_paired.fastq.gz $OUTDIR/BHI/BHI_rep1_R1_unpaired.fastq.gz \
    $OUTDIR/BHI/BHI_rep1_R2_paired.fastq.gz $OUTDIR/BHI/BHI_rep1_R2_unpaired.fastq.gz \
    ILLUMINACLIP:$ADAPTERS:2:30:10 \
    LEADING:3 TRAILING:3 \
    SLIDINGWINDOW:4:15 \
    MINLEN:36
# ...repeated for all 3 BHI and 3 Serum replicates
```

**Parameters used:**

| Parameter | Value | Purpose |
|---|---|---|
| ILLUMINACLIP | 2:30:10 | Remove TruSeq3-PE adapter sequences |
| LEADING | 3 | Trim leading bases with quality < 3 |
| TRAILING | 3 | Trim trailing bases with quality < 3 |
| SLIDINGWINDOW | 4:15 | Trim once average quality in a 4-base window drops below 15 |
| MINLEN | 36 | Discard reads shorter than 36 bp after trimming |

Full script: [`trimmomatic.sh`](https://github.com/AkshathNair/efaecium-rnaseq-tnseq/blob/main/scripts/02_trim_rnaseq.sh)

## Command (FastQC)
```bash
fastqc *_1.fastq.gz *_2.fastq.gz --outdir results/qc/fastqc_raw --threads 2
fastqc *_paired.fastq.gz --outdir results/qc/fastqc_trimmed --threads 2
multiqc results/qc/fastqc_raw results/qc/fastqc_trimmed -o results/qc/multiqc_before_after_final
```

## Data Description
| Feature | Details |
|---|---|
| Organism | Enterococcus faecium E745 |
| Sequencing type | Paired-end Illumina |
| Read length | 100 bp (raw); ~99.2–99.8 bp average post-trimming |
| Conditions | BHI rich media vs 50% human serum |
| Replicates | 3 biological replicates per condition |
| Total samples | 6 (12 FASTQ files) |

## Results

FastQC reports generated for all 12 raw files and 12 trimmed (paired) files.
Aggregated with MultiQC.

- [MultiQC Summary Report (Open in Browser)](https://github.com/AkshathNair/efaecium-rnaseq-tnseq/blob/main/results/qc/multiqc_before_after_final/multiqc_report.html)

---
## Quality Assessment — FastQC and MultiQC Interpretation

### FastQC Interpretation (Raw Data)

FastQC analysis of the raw RNA-seq reads showed generally high per-base
sequencing quality, but substantial adapter contamination. Illumina
Universal Adapter content rose sharply across the read, peaking at
**37–45%** of reads late in the read (position 90–100bp) across all six
samples. Mean per-base quality was 35–36 (Phred), with a modest decline
toward the read ends (Q~31–32 at position 100).

GC content ranged 40–45%, consistent with the expected genomic composition
of *E. faecium*. Sequence length was uniform at 100 bp, as expected for
untrimmed Illumina reads. Duplication levels were high (75–83%), typical
for RNA-seq due to highly expressed transcripts rather than a technical
artifact.

Overall, raw data quality was acceptable at the base level, but the high
adapter content clearly indicated that trimming was necessary before
alignment.

---

### FastQC Interpretation (Trimmed Data)

After trimming, FastQC reports showed clear, quantifiable improvement:

- **Adapter content dropped from 37–45% to ~1.5–3%** across all samples —
  the clearest sign trimming worked as intended
- **Per-base quality improved**, particularly at the read ends, where
  mean quality rose from ~31–32 to ~34.1–34.2 (Phred) at position 100
- **Read length** remained close to full-length (mean ~99.2–99.8 bp,
  median still 100 bp), showing trimming removed adapter/low-quality
  bases without aggressively shortening reads
- **GC content** remained stable (~40–43%), confirming no compositional
  bias was introduced by trimming
- **Duplication levels** remained similarly high post-trimming (as
  expected — this reflects biological transcript abundance, not a
  trimming artifact)

One point worth flagging honestly: **read pair retention after trimming
was ~51–58%** (e.g. sample ERR1797969: 25.9M raw read pairs → 13.2M
surviving as properly paired). This is a substantial loss relative to
the informal ">80% surviving" benchmark often cited for trimming, and
likely reflects the extent of adapter read-through in this dataset
combined with the SLIDINGWINDOW:4:15 quality cutoff. It does not affect
the validity of the surviving paired reads used downstream, but is noted
here as a limitation of the trimming step.

---

### MultiQC Interpretation (Aggregated Quality Assessment)

MultiQC aggregated all FastQC reports (raw and trimmed) into a single
comparative summary across all six RNA-seq samples and both conditions.

- Adapter contamination was consistently and substantially reduced after
  trimming across all samples, with no outliers
- Per-base quality was consistently higher post-trimming, especially at
  read ends
- No major systematic differences were observed between BHI and Serum
  conditions in QC metrics, indicating uniform sequencing/trimming
  behavior across conditions
- GC content and duplication metrics were stable between raw and
  trimmed data, as expected
- Read pair retention (~51–58%) was consistent across all six samples,
  suggesting the loss reflects a general property of this dataset/adapter
  combination rather than a problem specific to one sample

No outlier samples were detected in any QC metric, supporting good
reproducibility across biological replicates.

---

### Overall Conclusion

Trimmomatic effectively removed adapter contamination (37–45% → ~2%) and
improved per-base quality at read ends, while preserving read length and
sequence composition. Read pair retention (~51–58%) was lower than an
idealized >80% benchmark, which is noted as a limitation but does not
undermine the quality of the reads retained for downstream analysis.
The trimmed, paired reads were used for all subsequent alignment and
differential expression steps.

---

## Next Step
→ [[RNA-seq-Alignment]] with BWA v0.7.19 (bwa mem algorithm) SAMtools v1.22 (for sorting and indexing).