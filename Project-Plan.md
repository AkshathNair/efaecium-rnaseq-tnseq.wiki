# Genomic Analysis of *Enterococcus faecium* in Human Serum: Genome Assembly, RNA-seq, and Tn-seq Pipeline

> **Course:** Genome Analysis — Master's Project
> **Paper:** Zhang et al. (2017) — Paper I
> **Environment:** UPPMAX (Pelle cluster, Linux)
> **Project ID:** uppmax2026-1-61
> **Status:** In Progress — Week 3 (Genome Assembly phase)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Objectives](#2-objectives)
3. [Data Description](#3-data-description)
4. [Pipeline Overview](#4-pipeline-overview)
5. [Tools and Software](#5-tools-and-software)
6. [Folder Structure](#6-folder-structure)
7. [Timeline (Aligned to Course Deadlines)](#7-timeline-aligned-to-course-deadlines)
8. [Checkpoints](#8-checkpoints)
9. [Advanced Analyses](#9-advanced-analyses)
10. [Expected Results and Biological Interpretation](#10-expected-results-and-biological-interpretation)
11. [Reproducibility and GitHub Strategy](#11-reproducibility-and-github-strategy)
12. [Limitations](#12-limitations)
13. [References](#13-references)

---

## 1. Project Overview

### Background

*Enterococcus faecium* is a Gram-positive bacterium that normally lives harmlessly in the human gut. However, it is increasingly recognised as a dangerous opportunistic pathogen, especially in hospital settings. It can cause bloodstream infections (bacteremia) that are very difficult to treat because many clinical strains are resistant to vancomycin; these strains are referred to as VRE (Vancomycin-Resistant *Enterococcus*) (Zhang et al., 2017).

When *E. faecium* enters the bloodstream, it encounters human blood serum — a very different environment from the nutrient-rich laboratory growth media normally used. Serum is poor in certain nutrients, contains antimicrobial proteins, and presents conditions the bacteria must actively adapt to in order to survive and cause infection (Zhang et al., 2017).

Understanding which genes the bacterium turns on or off when it faces serum, and which genes are essential for surviving in serum, gives us clues about what makes this pathogen so dangerous. This knowledge can also point toward potential drug targets (Zhang et al., 2017).

### Why This Study Matters

- Hospital-acquired infections by VRE strains are a major public health concern, with rising mortality rates (Zhang et al., 2017)
- Very few effective antibiotics remain for treating these infections
- The growth and survival mechanisms of *E. faecium* in the bloodstream have not been fully characterised
- Identifying serum-specific essential genes can guide the design of new targeted therapies

### Approach

This project re-analyses the data from Zhang et al. (2017) and follows the full analysis pipeline required by the course for Paper I:

- **Genome assembly** — *de novo* assembly of the *E. faecium* genome using PacBio long reads, followed by evaluation and annotation. This is the mandatory starting point.
- **RNA-seq** — measures which genes are actively transcribed in serum vs. rich media, revealing the bacterium's transcriptional response to the bloodstream environment.
- **Tn-seq (Transposon sequencing)** — identifies genes essential for growth in each condition by tracking depletion of transposon insertions over time. This is an extra (advanced) analysis performed after completing all mandatory steps.

Together, these approaches create a layered picture: genome assembly provides the reference, RNA-seq shows what changes transcriptionally, and Tn-seq shows what is truly required for survival.

---

## 2. Objectives

### 2a. Mandatory Objectives (Required by Course — Paper I)

The following analyses are **required** to pass the course (grade 3) and must be completed before the May 22nd deadline:

**Genome Assembly and Annotation**
- *De novo* genome assembly using PacBio long reads (Flye or Canu)
- Assembly evaluation (QUAST, MUMmerplot)
- QUAST → assembly quality
- MUMmer → synteny/comparison
- Structural and functional annotation (Prokka, eggNOG-mapper)
- Synteny comparison with a closely related genome (MUMmerplot / ACT)

**RNA-seq Analysis**
- Read quality control (FastQC, MultiQC) — before and after trimming
- Read trimming and preprocessing (Trimmomatic)
- RNA-seq read alignment against the assembled genome (BWA)
- Read counting (HTSeq or featureCounts)
- Differential expression analysis between rich medium and heat-inactivated serum (DESeq2)
- Visualisation: PCA plot, volcano plot, heatmap (ggplot2, pheatmap)

### 2b. Extra / Advanced Objectives (For Grade 4–5)

These analyses go beyond the basic pipeline and require completion of all mandatory steps first:

- **Tn-seq essentiality analysis** — identify genes essential for growth in human serum based on Tn-seq data
- **Functional enrichment analysis** — GO term and KEGG pathway enrichment on differentially expressed genes (DEGs) using clusterProfiler
- **RNA-seq + Tn-seq overlap analysis** — compare DEGs with conditionally essential genes to identify the highest-priority candidates
- **Purine/metabolic pathway analysis** — focused investigation of purine biosynthesis genes in both datasets
- **Plasmid identification** — detect plasmids in the assembled genome
- **Antibiotic resistance evaluation** — assess resistance gene content

### 2c. Research Questions

- Which genes are differentially expressed when *E. faecium* grows in human serum compared to rich media?
- Which genes are essential for survival specifically in serum conditions?
- Do differentially expressed genes overlap with conditionally essential genes?
- Which biological pathways are critical for serum adaptation?

### 2d. Hypothesis

It is hypothesised that:
- Genes involved in nutrient acquisition (particularly iron acquisition and purine biosynthesis) will be upregulated in serum, as serum limits these resources
- These same genes will also be conditionally essential in serum, making them strong candidates for virulence determinants and drug targets

---

### Summary of Mandatory Workflow

| Step | Input | Tool | Output | Time |
|------|------|------|--------|------|
| Genome Assembly | PacBio FASTQ | Flye | Assembly FASTA | 2–3 h |
| Assembly Evaluation | FASTA | QUAST, MUMmer | Stats, plots | <30 min |
| Annotation | FASTA | Prokka | GFF, FAA | <5 min |
| Synteny | FASTA + reference | MUMmer | Dot plot | <10 min |
| QC | RNA FASTQ | FastQC, MultiQC | Reports | 10–20 min/sample |
| Trimming | FASTQ | Trimmomatic | Trimmed FASTQ | ~50 min/sample |
| Alignment | FASTQ + genome | BWA | BAM | ~30 min/sample |
| Counting | BAM + GFF | featureCounts | Count matrix | ~30 min |
| DE Analysis | Counts | DESeq2 | DEG table | ~20 min |

---

## 3. Data Description

### 3.1 Genomic Data (for Assembly)

| Feature | Details |
|---|---|
| Organism | *Enterococcus faecium* E745 (clinical isolate) |
| Sequencing technology | PacBio long reads |
| Data source | NCBI SRA (accession from Zhang et al., 2017) |
| Expected genome size | ~2.7–3.0 Mb (including plasmids) |
| Purpose | *De novo* genome assembly as the project reference |

> **Note:** The course provides trimmed read files on UPPMAX at `/proj/uppmax2026-1-61/Genome_Analysis/Zhang_2017/DNA_folder/`. Do **not** copy these — use symbolic links.

---

### 3.2 RNA-seq Data

| Feature | Details |
|---|---|
| Organism | *Enterococcus faecium* E745 |
| Sequencing type | Paired-end short reads (Illumina) |
| Read length | ~75 bp |
| Conditions | 1) Growth in rich media (BHI broth), 2) Growth in 50% heat-inactivated human serum |
| Replicates | 3 biological replicates per condition (6 samples total) |
| Data source | NCBI SRA (accession from Zhang et al., 2017) |
| Expected output | List of DEGs with log2FC and adjusted p-values |

**What RNA-seq tells us:** Which genes are turned on (upregulated) or off (downregulated) when *E. faecium* grows in serum. These represent active transcriptional adaptation responses (Zhang et al., 2017; Love et al., 2014).

---

### 3.3 Tn-seq Data (Extra Analysis)

| Feature | Details |
|---|---|
| Library | Saturating transposon mutant library |
| Transposon type | Mariner-based (Himar1) |
| Conditions | Rich media vs. human serum (multiple passages) |
| Sequencing | Single-end reads; the transposon-genome junction is sequenced |
| Expected output | Genes where insertions are depleted in serum = conditionally essential genes |

**What Tn-seq tells us:** Genes where transposon insertions disappear under serum selection are genes the bacterium cannot survive without in that condition (van Opijnen and Camilli, 2013).

**This analysis will only be performed after completing all mandatory genome assembly and RNA-seq analyses.**

---

### 3.4 Reference for Synteny Comparison

For synteny comparison, the well-annotated *E. faecium* Aus0004 genome (GenBank: CP003351) will be used as a reference comparator (Zhang et al., 2017). This allows evaluation of structural conservation between the assembled E745 genome and a known clinical isolate.

---

## 4. Pipeline Overview

**The project follows a hierarchical workflow where genome assembly and annotation are performed first to generate a reference genome, which is then used for RNA-seq analysis, followed by optional Tn-seq analysis.**

### 4.1 Full Analysis Workflow (Mandatory + Extra)

The complete pipeline follows the order required by the course for Paper I:

```
PacBio reads (FASTQ)
        │
        ▼
[1] GENOME ASSEMBLY
    Tool: Flye or Canu
    Output: Assembly FASTA
        │
        ▼
[2] ASSEMBLY EVALUATION
    Tools: QUAST, MUMmerplot
    Output: Assembly statistics, dot-plot vs. Aus0004
        │
        ▼
[3] STRUCTURAL + FUNCTIONAL ANNOTATION
    Tools: Prokka, eggNOG-mapper
    Output: GFF3 annotation, functional assignments
        │
        ▼
[4] SYNTENY COMPARISON
    Tool: MUMmerplot / ACT + BLAST
    Output: Synteny dot-plot vs. Aus0004
        │
        ▼
[5] RNA-seq QC
    Tools: FastQC, MultiQC (raw + post-trim)
    Output: HTML QC reports
        │
        ▼
[6] READ TRIMMING
    Tool: Trimmomatic
    Output: Trimmed FASTQ files
        │
        ▼
[7] RNA-seq ALIGNMENT
    Tool: BWA (bwa mem)
    Reference: Assembled genome + Prokka annotation
    Output: SAM → sorted BAM
        │
        ▼
[8] BAM PROCESSING
    Tool: SAMtools
    Output: Sorted, indexed BAM files
        │
        ▼
[9] READ COUNTING
    Tool: HTSeq or featureCounts
    Output: Gene count matrix
        │
        ▼
[10] DIFFERENTIAL EXPRESSION ANALYSIS
     Tool: DESeq2 (R)
     Output: DEG table (log2FC, padj), PCA, volcano, heatmap

              ── EXTRA ANALYSES (after all above) ──
        │
        ▼
[11] Tn-seq ALIGNMENT + ESSENTIALITY
     Tool: BWA, custom R scripts
        │
        ▼
[12] FUNCTIONAL ENRICHMENT
     Tool: clusterProfiler (GO, KEGG)
        │
        ▼
[13] RNA-seq + Tn-seq OVERLAP
     Custom R analysis
```

---

### 4.2 Key Workflow Notes

- **Steps 1–4** (genome assembly through synteny) are the **immediate priority** and are overdue per the course checkpoint schedule. These must be completed before RNA-seq steps can proceed meaningfully.
- Steps 5–10 follow once the assembled and annotated genome is available to use as the alignment reference.
- Steps 11–13 are extra analyses for a higher grade.

---

## 5. Tools and Software

### Quality Control and Preprocessing

**FastQC** assesses raw read quality, providing per-base quality scores, GC content, sequence length distribution, and adapter contamination flags. Run before and after trimming.

**MultiQC** aggregates FastQC reports across all samples into a single interactive HTML report, making it easy to compare quality metrics across all replicates simultaneously.

**Trimmomatic** removes adapter sequences and low-quality bases from Illumina reads. The trimming order matters: adapter removal should precede quality trimming. Run as `trimmomatic PE` (no need to specify the `.jar` path on UPPMAX).

### Genome Assembly

**Flye** is a *de novo* assembler for long reads (PacBio and Nanopore), suitable for small bacterial genomes. It is the recommended tool for this project given PacBio data availability.

**Canu** is an alternative *de novo* WGS assembler designed for long reads. Requires 4 cores; use `maxThreads=4` and `useGrid=false`. If using Canu below v2.0, add `stopOnReadQuality=false`.

### Assembly Evaluation

**QUAST** evaluates assembly quality by computing N50, total length, number of contigs, and other metrics. It can optionally use a reference genome for comparison.

**MUMmerplot** generates dot-plot alignments comparing two genome sequences, useful for synteny visualisation between the assembled genome and *E. faecium* Aus0004. Use `-R` and `-Q` flags when comparing multi-contig assemblies.

### Annotation

**Prokka** performs rapid structural and functional annotation of prokaryotic genomes. It predicts CDSs, rRNAs, tRNAs, and assigns functional descriptions. Run time is under 5 minutes for a bacterial genome.

**eggNOG-mapper** performs functional annotation of predicted proteins using orthology-based assignment. Required before GO/KEGG enrichment. Use HMM search mode (not Diamond) on the online server to avoid a known bug with best-hit retrieval.

### RNA-seq Alignment

**BWA (bwa mem)** maps short Illumina reads against the assembled bacterial genome. It is the appropriate aligner for bacterial RNA-seq because *E. faecium* has no introns — splice-aware aligners (STAR, hisat2) are not needed here. Pipe SAMtools commands directly to avoid large intermediate SAM files:

```bash
bwa mem -t 2 genome.fa reads_R1.fastq.gz reads_R2.fastq.gz | \
    samtools sort -o sample.sorted.bam
samtools index sample.sorted.bam
```

### Read Counting

**HTSeq** counts reads mapped to each gene feature. Slower than featureCounts but easier to load into DESeq2. BAM files must be position-sorted. Remove nucleotide sequences from the GFF before using. For paired-end reads, expect 2–7 hours per sample.

**featureCounts** (part of the Subread package) is faster but requires more setup when loading into DESeq2. Load module `subread` on UPPMAX (there is no standalone featureCounts module).

### Differential Expression Analysis

**DESeq2** applies a negative binomial model to count data to identify differentially expressed genes with robust fold-change estimates and multiple-testing-corrected p-values (Love et al., 2014). Run in R; results are filtered at padj < 0.05 and |log2FC| > 1.

### Tn-seq Analysis (Extra)

**BWA** is also used for Tn-seq alignment. The transposon junction sequence must be trimmed before alignment. Custom R scripts are then used to identify insertion sites and quantify depletion across conditions (van Opijnen and Camilli, 2013).

### Functional Enrichment (Extra)

**clusterProfiler** performs GO and KEGG enrichment analysis on DEG lists. GO annotations from eggNOG-mapper are used as input (Yu et al., 2012).

---

### Loading Modules on UPPMAX (Pelle Cluster)

> **Important:** The Pelle cluster uses a new module system. Modules no longer require `module load bioinfo-tools` first. Use `module spider <name>` to find correct module names and versions.

```bash
# Check available versions before loading
module spider fastqc
module spider trimmomatic
module spider bwa
module spider samtools

# Load modules (verify exact version strings with module spider)
module load FastQC/0.11.9
module load MultiQC/1.12
module load Trimmomatic/0.39
module load bwa/0.7.18-GCC-13.3.0        # verify with: module spider bwa
module load SAMtools/1.21-GCC-13.3.0     # verify with: module spider samtools
module load Subread/2.0.6-GCC-13.3.0    # featureCounts is part of Subread
module load Flye/2.9.5-GCC-13.3.0       # for genome assembly

# For Prokka annotation
module load Prokka/1.14.6-GCC-13.3.0

# For R (DESeq2, clusterProfiler)
module load R/4.4.1-GCC-13.3.0          # verify version with module spider R

# Record all software versions for reproducibility
module list >> logs/software_versions.txt
```

> **Tip:** Save all module load commands in a `load_modules.sh` script and source it at the start of each session: `source load_modules.sh`

---

## 6. Folder Structure

The project is split between the UPPMAX home directory (scripts, results, small files) and the project nobackup directory (large data files). The home directory limit is 32 GB.

### Home Directory (`/home/<username>/efaecium_project/`)

```
efaecium_project/
│
├── README.md                     # Project description and how to reproduce
├── load_modules.sh               # Module loading script for UPPMAX (Pelle)
├── NOTES.md                      # Lab notebook: observations, issues, decisions
│
├── data/
│   ├── raw/                      # Symbolic links to raw data on project dir
│   │   ├── pacbio/
│   │   │   └── pacbio_reads.fastq.gz -> /proj/.../DNA_folder/...
│   │   ├── rnaseq/
│   │   │   ├── serum_rep1_R1.fastq.gz -> /proj/.../RNA_folder/...
│   │   │   ├── serum_rep1_R2.fastq.gz -> /proj/.../RNA_folder/...
│   │   │   ├── media_rep1_R1.fastq.gz -> /proj/.../RNA_folder/...
│   │   │   └── ...
│   │   └── tnseq/
│   │       └── tnseq_serum_rep1.fastq.gz -> /proj/.../tnseq_folder/...
│   │
│   ├── trimmed/
│   │   └── rnaseq/               # Trimmed RNA-seq reads (stored in nobackup)
│   │
│   ├── metadata/
│   │   └── sample_information.csv  # One row per sample, columns: SRA_ID, condition, replicate
│   │
│   └── reference/
│       ├── Aus0004_reference.fa    # Aus0004 genome for synteny (small, keep in home)
│       └── Aus0004_reference.gff
│
├── results/
│   ├── assembly/
│   │   ├── flye_assembly/
│   │   │   └── assembly.fasta      # Final assembled genome
│   │   └── quast_evaluation/
│   │       └── report.html
│   │
│   ├── annotation/
│   │   ├── prokka_output/
│   │   │   ├── Efaecium_E745.gff
│   │   │   ├── Efaecium_E745.faa   # Protein sequences for eggNOG-mapper
│   │   │   └── Efaecium_E745.gbk
│   │   └── eggnog_output/
│   │       └── annotations.tsv
│   │
│   ├── synteny/
│   │   └── mummer_plot.png
│   │
│   ├── qc/
│   │   ├── fastqc_raw/
│   │   ├── fastqc_trimmed/
│   │   └── multiqc_report.html
│   │
│   ├── alignment/
│   │   └── rnaseq/                 # BAM files stored in nobackup; symlinks here
│   │       ├── serum_rep1.sorted.bam -> /proj/.../bam_files/...
│   │       └── ...
│   │
│   ├── counts/
│   │   └── gene_counts.txt         # Count matrix (small — keep in home/GitHub)
│   │
│   ├── deseq2/
│   │   ├── DEG_results_serum_vs_media.csv
│   │   ├── volcano_plot.pdf
│   │   ├── heatmap.pdf
│   │   └── PCA_plot.pdf
│   │
│   ├── tnseq/                      # Extra analysis
│   │   └── essential_genes_serum.csv
│   │
│   └── advanced/                   # Extra analysis
│       ├── GO_enrichment.csv
│       ├── KEGG_enrichment.csv
│       ├── rnaseq_tnseq_overlap.csv
│       └── network_plot.pdf
│
├── scripts/
│   ├── 01_qc_raw.sh
│   ├── 02_trim.sh
│   ├── 03_qc_trimmed.sh
│   ├── 04_genome_assembly.sh
│   ├── 05_assembly_evaluation.sh
│   ├── 06_annotation_prokka.sh
│   ├── 07_synteny_mummer.sh
│   ├── 08_align_rnaseq.sh
│   ├── 09_count_reads.sh
│   ├── 10_deseq2.R
│   ├── 11_tnseq_analysis.R         # Extra
│   ├── 12_enrichment.R             # Extra
│   └── 13_overlap_analysis.R       # Extra
│
└── logs/
    ├── software_versions.txt
    ├── trim_serum_rep1.log
    ├── assembly_flye.log
    ├── bwa_serum_rep1.log
    └── ...
```

### Project Nobackup Directory (Large Files)

```
/proj/uppmax2026-1-61/nobackup/work/<username>/efaecium_project/
│
├── trimmed_fastq/         # Trimmed RNA-seq reads (~1–4 GB each)
├── bam_files/             # Sorted BAM files (~1–10 GB each)
└── intermediate/          # Temporary files (can be deleted after use)
```

### Creating Symbolic Links to Raw Data

```bash
# Navigate to the raw data directories
cd /home/<username>/efaecium_project/data/raw/pacbio/

# Create symbolic links to INDIVIDUAL files (not folders!)
ln -s /proj/uppmax2026-1-61/Genome_Analysis/Zhang_2017/DNA_folder/SRRxxxxxx.fastq.gz pacbio_reads.fastq.gz

# Verify they are soft links
ll -a
# Should show: SRRxxxxxx.fastq.gz -> /proj/.../SRRxxxxxx.fastq.gz
```

### File Size Reference

| File Type | Approximate Size | Storage Location |
|---|---|---|
| PacBio FASTQ (.fastq.gz) | 1–5 GB | UPPMAX project (symlink) |
| RNA-seq FASTQ raw | 1–5 GB per file | UPPMAX project (symlink) |
| Trimmed FASTQ | ~60–80% of raw | UPPMAX nobackup |
| BAM files | 1–10 GB per sample | UPPMAX nobackup |
| Assembly FASTA | ~3 MB | Home directory + GitHub |
| GFF annotation | ~1 MB | Home directory + GitHub |
| Count matrix (.txt) | KB–MB | Home directory + GitHub |
| DEG results (.csv) | KB–MB | Home directory + GitHub |
| Plots (.pdf) | KB–MB | Home directory + GitHub |
| Scripts (.sh/.R) | KB | Home directory + GitHub |

---

## 7. Timeline (Aligned to Course Deadlines)

The course checkpoint schedule (from the Student Manual, Appendix III) sets the required pace for Paper I (Prokaryotes column). The timeline below is restructured to match these official deadlines.

> **UPPMAX Constraints:**
> - Maximum **2 CPU cores per job**
> - Home storage limit: **32 GB**
> - Large files must be stored in `/proj/.../nobackup/work/`
> - Jobs cancelled automatically when allocated time expires
> - Use `uquota -u <username>` regularly to monitor storage usage

---

### Phase 1 — Project Setup and QC (March 27 – April 10)
**Course deadlines: March 27 (compulsory seminar), April 8 (GitHub/Biology), April 10 (Project Plan)**

- Read and understand Zhang et al. (2017) in full
- Set up GitHub repository with README and wiki structure
- Create UPPMAX directory structure and symbolic links to raw data
- Download metadata from NCBI SRA (`SraRunTable.txt`)
- Create `sample_information.csv` metadata table
- Run FastQC on raw reads (DNA and RNA)
- Run MultiQC to aggregate QC reports
- **Checkpoint:** QC reports generated; data understood

**Compute:** 1–2 cores, ~10 min per sample for FastQC

---

### Phase 2 — Genome Assembly (April 15–16)
**Course deadlines: April 15 (Genome Assembly), April 16 (Compulsory — Genome Assembly)**

> ⚠️ **This phase is the current priority.** Reservation code: `uppmax2026-1-61_2` (April 15), `uppmax2026-1-61_3` (April 16)

- Trim PacBio reads if necessary (check QC output)
- Run *de novo* genome assembly using **Flye** with PacBio reads
- Alternatively, try **Canu** (requires 4 cores and `maxThreads=4`)
- Check assembly output: number of contigs, total length, N50
- **Checkpoint:** Assembly FASTA produced; basic stats inspected

**Compute:** 2 cores (max allowed); Flye ~2–3 h; Canu ~2.5 h

Example Flye command:
```bash
#!/bin/bash -l
#SBATCH -A uppmax2026-1-61
#SBATCH -p pelle
#SBATCH -c 2
#SBATCH -t 04:00:00
#SBATCH -J flye_assembly

module load Flye/2.9.5-GCC-13.3.0

flye --pacbio-raw data/raw/pacbio/pacbio_reads.fastq.gz \
     --out-dir results/assembly/flye_assembly/ \
     --genome-size 3m \
     --threads 2
```

---

### Phase 3 — Assembly Evaluation (April 21)
**Course deadline: April 21 (Assembly Evaluation)**
**Reservation code: `uppmax2026-1-61_4`**

- Run **QUAST** to evaluate assembly statistics (N50, number of contigs, total length)
- Run **MUMmerplot** to compare assembled genome against *E. faecium* Aus0004 (synteny dot-plot)
- Interpret: Is the assembly close to the expected ~2.7–3.0 Mb? Is the dot-plot largely collinear?
- **Checkpoint:** QUAST report reviewed; synteny dot-plot generated

**Compute:** 1 core, <15 min for QUAST; <5 min for MUMmerplot

---

### Phase 4 — Annotation (April 28 — Compulsory)
**Course deadline: April 28 (Compulsory Annotation)**
**Reservation code: `uppmax2026-1-61_6`**

- Run **Prokka** on the assembled genome to predict genes and assign functions
- Export protein sequences (`.faa`) for eggNOG-mapper
- Submit to **eggNOG-mapper** online (use HMM mode) to get GO annotations
- **Checkpoint:** GFF annotation file generated; functional annotations retrieved

**Compute:** Prokka <5 min (1 core); eggNOG-mapper ~13 h (2 cores) or use online server

---

### Phase 5 — Comparative Genomics / Synteny (May 5)
**Course deadline: May 5 (Comparative Genomics)**
**Reservation code: `uppmax2026-1-61_7`**

- Run **BLAST** to compare assembled genome against Aus0004 (nucleotide level)
- Visualise synteny using **ACT** (Artemis Comparison Tool) — run locally
- Identify any large rearrangements, insertions, or deletions relative to Aus0004
- **Checkpoint:** Synteny visualisation completed

---

### Phase 6 — RNA-seq Trimming (May 8)
**Course deadline: May 8 (RNA Trimming)**
**Reservation code: `uppmax2026-1-61_8`**

- Run **Trimmomatic** (paired-end mode) on all 6 RNA-seq samples
- Run post-trim **FastQC** and **MultiQC** to confirm adapter removal
- Store trimmed reads in nobackup directory
- **Checkpoint:** >80% reads surviving trimming; adapter content near zero

**Compute:** 2 cores, ~50 min per sample; run as batch jobs overnight if needed

---

### Phase 7 — RNA-seq Alignment and Counting (May 11–13)
**Course deadlines: May 11 (Compulsory RNA Mapping), May 13 (Read Counting)**
**Reservation codes: `uppmax2026-1-61_9` (May 11), `uppmax2026-1-61_10` (May 13)**

- Index assembled genome with BWA: `bwa index assembly.fasta`
- Align all 6 RNA-seq samples with **BWA (bwa mem)** — pipe directly to SAMtools sort
- Run **HTSeq** or **featureCounts** with Prokka GFF to generate the count matrix
- **Checkpoint:** Alignment rate >85% per sample; count matrix has ~2,500–3,000 rows

**Compute:** 2 cores; BWA ~30 min per sample (paired-end); HTSeq ~2–7 h per sample (paired-end)

---

### Phase 8 — Differential Expression Analysis (May 19 — Compulsory)
**Course deadline: May 19 (Compulsory DE Analysis)**
**Reservation code: `uppmax2026-1-61_11`**

- Run **DESeq2** in R with count matrix; serum vs. BHI (3 replicates each)
- Generate PCA plot, volcano plot, MA plot, and heatmap
- Filter DEGs: padj < 0.05, |log2FC| > 1
- **Checkpoint:** PCA shows separation between conditions; hundreds of DEGs identified

**Compute:** 1–2 cores, ~10–30 min

---

### Phase 9 — GitHub Wiki and Presentation Preparation (May 22–26)
**Course deadlines: May 22 (Wiki), May 26 (Presentations)**
**Reservation code: `uppmax2026-1-61_12`**

- Complete and finalise GitHub wiki with all results and biological interpretations
- Upload slides to Studium by 12:00 on May 25
- Prepare 10-minute presentation

> **Note:** If time permits, Tn-seq and enrichment analyses (extra) can be completed between May 19–22.

---

### Estimated Resource Usage

| Resource | Estimate |
|---|---|
| Max cores per job | 2 (UPPMAX Pelle limit) |
| Total compute time (mandatory) | ~30–60 hours (sequential) |
| Storage required (total) | ~20–40 GB |
| Home directory usage | <10 GB (scripts, results, references) |
| Nobackup usage | ~20–35 GB (FASTQs, BAMs) |

---

## 8. Checkpoints

Verify output at each step before proceeding. Early error detection saves significant time.

### After FastQC / MultiQC (Raw Reads)
- Per-base quality scores mostly above Q28
- Adapter content is flagged (expected before trimming)
- GC content ~37% (consistent with *E. faecium*)
- All samples show similar overall quality
- **Red flag:** Very low read counts in one sample → possible library preparation failure

### After Trimmomatic
- Adapter content drops to near zero in post-trim FastQC
- Average read length slightly decreased (normal)
- >80% of reads survive trimming (check log files)
- Per-base quality improved especially at 3′ end

### After Genome Assembly (Flye/Canu)
- Total assembly length ~2.7–3.0 Mb
- N50 should be high (ideally one or very few contigs for a bacterial genome with PacBio)
- Number of contigs should be low (PacBio long reads typically give near-complete assemblies)
- **Red flag:** Assembly much larger or smaller than expected → check input data

### After QUAST Evaluation
- Total length close to expected genome size
- N50 statistics make sense relative to read length
- Inspect MUMmerplot for overall collinearity with Aus0004
- **Red flag:** Large gaps or inversions relative to reference → investigate before proceeding

### After Prokka Annotation
- Expected ~2,500–3,000 CDSs for *E. faecium*
- rRNA and tRNA genes detected
- Check that GFF contains no embedded nucleotide sequences (remove if present — required for HTSeq/featureCounts)

### After BWA Alignment (RNA-seq)
- Expect **>85% overall alignment rate** per sample for a bacterial genome
- Check BAM files are non-empty and index `.bai` files exist: `ls -lh results/alignment/rnaseq/`
- **Red flag:** <50% alignment rate → check whether the correct reference genome was used

### After HTSeq / featureCounts
- Total assigned reads >70% of total reads
- Count matrix should have ~2,500–3,000 rows (one per annotated gene)
- Inspect: `head -5 results/counts/gene_counts.txt`
- Verify column names match sample names

### After DESeq2
- PCA shows clear separation between serum and media conditions
- Replicates of the same condition cluster together
- Expect 200–800 DEGs at padj < 0.05, |log2FC| > 1
- MA plot shows symmetric spread around zero for unchanged genes
- **Red flag:** Samples clustering incorrectly on PCA → check metadata table column order

### After Tn-seq Analysis (Extra)
- Both conditions show genome-wide insertion coverage
- Some genes have zero insertions in both conditions (universally essential)
- Conditionally essential genes in serum should be enriched for metabolic functions

---

## 9. Advanced Analyses

These extra analyses are performed only after completing all mandatory steps. They provide deeper biological interpretation and are required for a grade of 5.

---

### 9.1 Functional Enrichment Analysis (GO and KEGG)

Using the DEG list from DESeq2, GO and KEGG pathway enrichment analysis will identify which biological processes are overrepresented among upregulated genes in serum. GO annotations generated by eggNOG-mapper will be used as the annotation database. The `clusterProfiler` R package will be used to run both analyses (Yu et al., 2012).

This will answer: which cellular systems (e.g., nucleotide biosynthesis, iron acquisition, stress response) are most activated in serum?

---

### 9.2 RNA-seq and Tn-seq Overlap Analysis

The most biologically meaningful candidates are genes that are both differentially expressed (RNA-seq) AND conditionally essential in serum (Tn-seq). These genes are actively regulated AND required for survival — making them the strongest drug target candidates. A Venn diagram and ranked table will be generated for these overlap genes.

---

### 9.3 Pathway-Focused Analysis (Purine Metabolism)

Zhang et al. (2017) previously reported that purine biosynthesis is critical for *E. faecium* survival in serum. Genes such as *purA*, *purD*, *purH*, and *purL* will be specifically extracted from both the RNA-seq and Tn-seq results to verify whether they are both upregulated and conditionally essential, providing a direct test of this published finding.

---

### 9.4 Antibiotic Resistance Assessment (Extra)

Resistance genes can be identified from the assembled and annotated genome using the annotation output from Prokka and eggNOG-mapper. Any known VRE-associated resistance determinants (e.g., *vanA*, *vanB* clusters) will be reported.

---

### Summary of Analysis Layers

| Analysis | Type | Answers |
|---|---|---|
| Genome assembly + annotation | Mandatory | What genes does this strain encode? |
| Synteny vs. Aus0004 | Mandatory | How similar is this strain structurally? |
| RNA-seq DE analysis | Mandatory | What changes transcriptionally in serum? |
| Tn-seq essentiality | Extra | What is required for survival in serum? |
| GO/KEGG enrichment | Extra | What biological processes are activated? |
| RNA-seq + Tn-seq overlap | Extra | Which genes are critical candidates? |
| Purine pathway focus | Extra | Does published biology hold in this data? |

---

## 10. Expected Results and Biological Interpretation

### Genome Assembly Results

| Metric | Expected Value |
|---|---|
| Total assembly size | ~2.7–3.0 Mb |
| Number of contigs | Low (PacBio typically produces near-complete assemblies) |
| N50 | High (ideally close to genome size) |
| Annotated CDSs | ~2,500–3,000 genes |

### RNA-seq Results

**Expected DEGs:** 200–800 genes, depending on stringency threshold applied.

| Observation | Biological Interpretation |
|---|---|
| Iron acquisition genes upregulated in serum | Serum contains iron-binding proteins (transferrin, lactoferrin) that restrict free iron; bacteria upregulate siderophore systems and iron transporters in response |
| Purine biosynthesis genes (*pur* operon) upregulated in serum | Serum is purine-limiting; the bacterium must synthesise purines *de novo* rather than scavenging them from the environment |
| Ribosomal and translation-related genes downregulated | Slower growth rate in serum reduces demand for protein synthesis machinery |
| Stress response genes upregulated | Serum presents osmotic and immune stresses that trigger general stress responses |
| Cell wall modification genes upregulated | May help bacteria resist complement and antimicrobial peptides present in serum |

### Tn-seq Results (Extra)

| Finding | Interpretation |
|---|---|
| *pur* operon genes essential in serum | Confirms purine biosynthesis is not complementable from serum — bacteria must synthesise purines independently |
| Specific nutrient transporters essential | Certain amino acids or cofactors are absent from serum and must be actively imported |
| Stress response genes essential in serum | The bacterium requires active stress defenses to survive serum antimicrobials |
| Genes essential in BHI but not serum | Likely involved in utilising rich-media-specific nutrients; serve as negative controls |

### Overlap Interpretation

Genes present in both RNA-seq (upregulated) and Tn-seq (conditionally essential in serum) are the **highest-priority biological candidates**. A gene that is actively upregulated AND required for survival is:
- Directly involved in serum adaptation
- A strong drug target candidate (inhibiting it would specifically impair growth in blood)
- Worth experimental follow-up (e.g., targeted gene deletion)

---

## 11. Reproducibility and GitHub Strategy

### Repository Structure

```
GitHub Repository: efaecium-genome-rnaseq-tnseq
│
├── README.md              ← How to reproduce the analysis end-to-end
├── Wiki/                  ← Project plan, methods, results, interpretations
├── scripts/               ← All shell and R scripts, numbered in order
├── results/               ← Figures, tables, summary CSVs (no BAM/FASTQ)
└── data/
    ├── reference/         ← Aus0004 reference (small)
    └── metadata/
        └── sample_information.csv
```

### What NOT to push to GitHub

- Raw FASTQ files (>1 GB each — remain on UPPMAX)
- BAM alignment files (remain on UPPMAX nobackup)
- Intermediate large files

Document in the README where these files are located on UPPMAX.

### README Template

```markdown
# E. faecium Genome Analysis: Assembly, RNA-seq, and Tn-seq

## Paper
Zhang et al. (2017) BMC Genomics 18:893. DOI: 10.1186/s12864-017-4264-7

## Requirements
- UPPMAX account with access to Pelle cluster (project: uppmax2026-1-61)
- Modules: FastQC, Trimmomatic, Flye/Canu, BWA, SAMtools, Subread, Prokka
- R 4.4+ with DESeq2, clusterProfiler, ggplot2, pheatmap

## How to Run
1. Clone: `git clone https://github.com/yourusername/efaecium-genome-rnaseq-tnseq`
2. Create symbolic links to raw data (see data/README.md)
3. Run scripts in order: `bash scripts/01_qc_raw.sh` ... `Rscript scripts/10_deseq2.R`

## Data Availability
- Raw sequencing data: NCBI SRA (accession numbers in metadata/sample_information.csv)
- Reference genome (Aus0004): NCBI GCA_000250945.1 (GenBank: CP003351)
- UPPMAX data path: /proj/uppmax2026-1-61/Genome_Analysis/Zhang_2017/
```

### Git Workflow

```bash
# First-time setup
git clone https://github.com/yourusername/efaecium-genome-rnaseq-tnseq.git
cd efaecium-genome-rnaseq-tnseq/
git config --global credential.helper store   # save PAT after first use

# After each analysis step — commit with meaningful messages
git add scripts/04_genome_assembly.sh results/assembly/quast_evaluation/
git commit -m "Add Flye assembly script and QUAST evaluation results"
git push origin main

# Pull at the start of each session if working from different computers
git pull origin main
```

**Good commit messages:**
- `"Add Prokka annotation script and GFF output"`
- `"Complete DESeq2 analysis: 347 DEGs identified at padj<0.05"`

**Avoid:**
- `"update"`, `"changes"`, `"fixed stuff"`

### Documentation Tips

- Add comments to every script block explaining what each section does
- Keep `NOTES.md` as a running lab notebook with observations (e.g., "serum_rep2 had 72% alignment — lower than others, possible degradation")
- Use `set -e` at the top of all bash scripts so they stop on errors rather than silently continuing
- Log software versions: `module list >> logs/software_versions.txt`
- Commit after every major completed step, not just at the end of sessions

---

## 12. Limitations

- RNA-seq measures transcript abundance but does not directly reflect protein levels or activity
- The assembled genome may contain mis-assemblies, particularly in repeat regions; manual curation may be needed
- Tn-seq resolution is limited by transposon insertion density and library coverage — genes with few insertions may be incorrectly classified
- *In vitro* serum conditions (50% heat-inactivated serum) do not fully replicate the complexity of *in vivo* bloodstream infections
- The 2-core UPPMAX constraint requires sequential processing and significantly extends total runtime
- eggNOG-mapper functional annotations are based on orthology and may miss strain-specific gene functions
- Some essential genes may not be detected in Tn-seq due to polar effects of transposon insertions on downstream genes in operons

---

## 13. References

1. Zhang, X., de Maat, V., Guzmán Prieto, A.M., Prajsnar, T.K., Bayjanov, J.R., de Been, M., Rogers, M.R.C., Bonten, M.J.M., Mesnage, S., Willems, R.J.L. and van Schaik, W., 2017. RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant *Enterococcus faecium* during growth in human serum. *BMC Genomics*, 18, p.893. https://doi.org/10.1186/s12864-017-4264-7

2. Love, M.I., Huber, W. and Anders, S., 2014. Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. *Genome Biology*, 15(12), p.550. https://doi.org/10.1186/s13059-014-0550-8

3. van Opijnen, T. and Camilli, A., 2013. Transposon insertion sequencing: a new tool for systems-level analysis of microorganisms. *Nature Reviews Microbiology*, 11(7), pp.435–442. https://doi.org/10.1038/nrmicro3033

4. Yu, G., Wang, L.G., Han, Y. and He, Q.Y., 2012. clusterProfiler: an R package for comparing biological themes among gene clusters. *OMICS: A Journal of Integrative Biology*, 16(5), pp.284–287. https://doi.org/10.1089/omi.2011.0118

5. Liao, Y., Smyth, G.K. and Shi, W., 2014. featureCounts: an efficient general purpose program for assigning sequence reads to genomic features. *Bioinformatics*, 30(7), pp.923–930. https://doi.org/10.1093/bioinformatics/btt656

6. Seemann, T., 2014. Prokka: rapid prokaryotic genome annotation. *Bioinformatics*, 30(14), pp.2068–2069. https://doi.org/10.1093/bioinformatics/btu153

7. Cantalapiedra, C.P., Hernández-Plaza, A., Letunic, I., Bork, P. and Huerta-Cepas, J., 2021. eggNOG-mapper v2: functional annotation, orthology assignments, and domain prediction at the metagenomic scale. *Molecular Biology and Evolution*, 38(12), pp.5825–5829. https://doi.org/10.1093/molbev/msab293

8. Kolmogorov, M., Yuan, J., Lin, Y. and Pevzner, P.A., 2019. Assembly of long, error-prone reads using repeat graphs. *Nature Biotechnology*, 37(5), pp.540–546. https://doi.org/10.1038/s41587-019-0072-8

9. Li, H. and Durbin, R., 2009. Fast and accurate short read alignment with Burrows-Wheeler Aligner. *Bioinformatics*, 25(14), pp.1754–1760. https://doi.org/10.1093/bioinformatics/btp324

10. Gurevich, A., Saveliev, V., Vyahhi, N. and Tesler, G., 2013. QUAST: quality assessment tool for genome assemblies. *Bioinformatics*, 29(8), pp.1072–1075. https://doi.org/10.1093/bioinformatics/btt086

---

*Last updated: April 2026 | Author: Akshath Nair | Course: Genome Analysis, Uppsala University*
