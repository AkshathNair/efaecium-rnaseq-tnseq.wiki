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
## Quality Assessment — FastQC and MultiQC Interpretation

### FastQC Interpretation (Raw Data)

FastQC analysis of the raw RNA-seq reads showed overall high sequencing quality across all samples. Per-base sequence quality scores were consistently above Q30 for most positions, indicating low sequencing error rates. 

The GC content distribution ranged between 40–45%, which is consistent with the expected genomic composition of *E. faecium*. Sequence length distribution was uniform at 100 bp, confirming consistent read generation across all samples.

Adapter content was detected in a subset of reads, as expected for raw Illumina data. Additionally, moderate levels of sequence duplication were observed. This is typical for RNA-seq experiments and reflects highly expressed transcripts rather than technical artifacts.

Overall, the raw data quality was good, but trimming was required to remove adapter contamination and low-quality bases.

---

### FastQC Interpretation (Trimmed Data)

After trimming, FastQC reports showed clear improvement in data quality:

- Adapter content was reduced to near-zero levels across all samples
- Per-base quality scores remained high (>Q30), with improved quality towards read ends
- Sequence length distribution remained consistent, indicating minimal loss of data
- GC content remained stable (~40–45%), confirming no bias introduced during trimming

A small number of reads still contained residual adapter sequences, likely due to very short insert sizes or incomplete trimming at read boundaries. However, this level of contamination is minimal and does not significantly impact downstream analyses.

Overall, trimming successfully improved data quality and produced high-quality reads suitable for alignment and differential expression analysis.

---

### MultiQC Interpretation (Aggregated Quality Assessment)

MultiQC was used to aggregate all FastQC reports into a single comprehensive summary, enabling comparison across all samples and conditions.

The MultiQC report confirmed consistent quality across all 6 RNA-seq samples:

- Per-base quality scores remained high (>Q30) across all samples
- No major differences were observed between BHI and Serum conditions, indicating uniform sequencing quality
- GC content distributions were consistent across all samples (~40–45%)
- Adapter contamination was effectively removed after trimming
- High duplication levels were observed across samples, which is expected in RNA-seq due to highly expressed genes

Importantly, no outlier samples were detected in any quality metric, indicating strong reproducibility across biological replicates.

---

### Overall Conclusion

The combined FastQC and MultiQC analyses demonstrate that the RNA-seq dataset is of high quality and suitable for downstream analysis. Trimming effectively removed adapter contamination while preserving read quality and sequence integrity. The consistency across all samples ensures reliable differential expression analysis using DESeq2.

Any minor residual adapter contamination or duplication observed is within expected limits for RNA-seq data and does not affect the validity of the results.

---

## Next Step
→ [[RNA-seq-Alignment]] with BWA v0.7.19 (bwa mem algorithm) SAMtools v1.22 (for sorting and indexing).