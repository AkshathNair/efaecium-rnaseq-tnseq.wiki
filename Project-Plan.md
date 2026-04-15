# Genomic Analysis of *Enterococcus faecium* in Human Serum: RNA-seq and Tn-seq Pipeline

> **Course:** Genome Analysis — Master's Project  
> **Environment:** UPPMAX (Rackham/Pelle, Linux)  
> **Status:**  In Progress


## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Objectives](#2-objectives)
3. [Data Description](#3-data-description)
4. [Pipeline Overview](#4-pipeline-overview)
5. [Tools and Software](#5-tools-and-software)
6. [Folder Structure](#6-folder-structure)
7. [Timeline](#7-timeline)
8. [Checkpoints](#8-checkpoints)
9. [Advanced Analyses ](#9-advanced-analyses)
10. [Expected Results and Biological Interpretation](#10-expected-results-and-biological-interpretation)
11. [Reproducibility and GitHub Strategy](#11-reproducibility-and-github-strategy)
12. [Limitations](#12-limitations)
13. [References](#13-references)

---

## 1. Project Overview

### Background

*Enterococcus faecium* is a Gram-positive bacterium that normally lives harmlessly in the human gut. However, it is increasingly recognized as a dangerous opportunistic pathogen, especially in hospital settings. It can cause bloodstream infections (bacteremia) that are very difficult to treat because many clinical strains are resistant to vancomycin; these strains are referred to as VRE (Vancomycin-Resistant Enterococcus) (Zhang et al., 2017).

When *E. faecium* enters the bloodstream, it encounters human blood serum, which is a very different environment from the nutrient-rich lab growth media we normally use. Serum is poor in certain nutrients, contains antimicrobial proteins, and presents conditions the bacteria must actively adapt to in order to survive and cause infection (Zhang et al., 2017).

Understanding which genes the bacterium turns on or off when it faces serum and which genes are essential for surviving in serum gives us clues about what makes this pathogen so dangerous. This knowledge can also point us toward potential drug targets (Zhang et al., 2017).

### Why This Study Matters

- Hospital-acquired infections by VRE strains are a major public health concern, with rising mortality rates (Zhang et al., 2017)  
- Very few effective antibiotics remain for treating these infections  
- We lack a complete understanding of what makes *E. faecium* survive in the human bloodstream  
- Identifying serum-specific essential genes can help design new therapies  

### Approach

This project primarily focuses on RNA-seq analysis (mandatory), with Tn-seq as an optional extension (Zhang et al., 2017):

- **RNA-seq** - measures which genes are actively transcribed (expressed) in serum vs. rich media. This tells us what the bacterium "chooses" to do differently in each environment.  

- **Tn-seq (Transposon sequencing)** - uses a library of random transposon insertion mutants to identify which genes are essential for growth in each condition. Insertions in essential genes will disappear from the population over time (van Opijnen and Camilli, 2013).  

Together, these approaches create a powerful picture: RNA-seq shows what changes, and Tn-seq shows what is truly necessary.

---

## 2. Objectives

### 2a. Mandatory Objectives (Basic Analysis)

- Perform quality control on RNA-seq reads
- Trim adapter sequences
- Align RNA-seq reads using BWA-MEM
- Count reads per gene
- Perform differential expression analysis (DESeq2)
- Generate summary plots (PCA, volcano, heatmap)

**These steps constitute the mandatory analyses**

### 2b. Advanced Objectives

These go beyond the basic pipeline and demonstrate deeper biological understanding:

- **Functional enrichment analysis** - perform GO term and KEGG pathway enrichment on DEGs to understand what biological processes change in serum
- **RNA-seq + Tn-seq overlap analysis** - compare genes that are both differentially expressed AND identified as conditionally essential; these candidates are the most biologically interesting
- **Purine/metabolic pathway analysis** - investigate whether purine biosynthesis or nucleotide metabolism genes appear in both datasets (previously linked to *E. faecium* virulence)
- **Gene co-expression / network analysis** - use STRING database or `igraph` in R to visualize functional networks among top DEGs
- **Upstream regulatory analysis** - investigate whether shared regulatory motifs (promoter sequences) can be found among co-regulated genes in serum

## 2c. Research Questions and Hypotheses

This project aims to answer the following biological questions:

- Which genes are differentially expressed when *E. faecium* grows in human serum compared to rich media?
- Which genes are essential for survival in serum conditions?
- Do differentially expressed genes overlap with conditionally essential genes?
- Which biological pathways are critical for adaptation to serum?

## 2d. Detailed Analysis Plan (Mandatory Analyses)

This section describes each mandatory analysis step including input data, tools used, expected output, and computational requirements.

---

### Step 1: Quality Control

- **Input:** Raw FASTQ files (RNA-seq)
- **Tool:** FastQC, MultiQC
- **Output:** HTML QC reports
- **Purpose:** Assess read quality, GC content, adapter contamination
- **Compute:** 1–2 cores, ~10–20 min/sample

---

### Step 2: Read Trimming

- **Input:** Raw FASTQ files
- **Tool:** Trimmomatic
- **Output:** Trimmed FASTQ files
- **Purpose:** Remove adapters and low-quality bases
- **Compute:** 2 cores, ~30–60 min/sample

---

### Step 3: Genome Indexing

- **Input:** Reference genome (FASTA)
- **Tool:** BWA
- **Output:** Indexed genome files
- **Purpose:** Prepare genome for alignment
- **Compute:** 1–2 cores, ~10–20 min

---

### Step 4: RNA-seq Alignment

- **Input:** Trimmed FASTQ + indexed genome
- **Tool:** BWA-MEM
- **Output:** SAM/BAM files
- **Purpose:** Map reads to reference genome
- **Compute:** 2 cores, ~2–4 hours/sample

---

### Step 5: BAM Processing

- **Input:** SAM files
- **Tool:** SAMtools
- **Output:** Sorted and indexed BAM files
- **Purpose:** Prepare alignments for counting
- **Compute:** 1–2 cores, ~15–30 min/sample

---

### Step 6: Read Counting

- **Input:** BAM files + GFF annotation
- **Tool:** featureCounts
- **Output:** Gene count matrix
- **Purpose:** Quantify reads per gene
- **Compute:** 1–2 cores, ~20–40 min

---

### Step 7: Differential Expression Analysis

- **Input:** Count matrix
- **Tool:** DESeq2 (R)
- **Output:** DEG table (log2FC, p-adjusted)
- **Purpose:** Identify genes differentially expressed in serum vs media
- **Compute:** 1 core, ~10–30 min

---

### Step 8: Visualization

- **Input:** DESeq2 results
- **Tool:** ggplot2 / pheatmap
- **Output:** PCA plot, volcano plot, heatmap
- **Purpose:** Visual interpretation of results
- **Compute:** minimal

---

### Hypothesis

It is hypothesized that:
- Genes involved in nutrient acquisition (e.g., iron and purine metabolism) will be upregulated in serum
- These same genes will also be essential for survival, indicating their role in virulence

---

| Step | Input | Tool | Output | Estimated Time |
|------|------|------|--------|----------------|
| QC | FASTQ | FastQC, MultiQC | HTML reports | 10–20 min/sample |
| Trimming | FASTQ | Trimmomatic | Trimmed FASTQ | 30–60 min/sample |
| Indexing | Genome FASTA | BWA | Index files | 10–20 min |
| Alignment | FASTQ + genome | BWA-MEM | BAM files | 2–4 h/sample |
| Processing | BAM | SAMtools | Sorted BAM | 15–30 min |
| Counting | BAM + GFF | featureCounts | Count matrix | 20–40 min |
| DE Analysis | Counts | DESeq2 | DEG table | 10–30 min |
| Visualization | DEG results | ggplot2 | Plots | minimal |

---
## 3. Data Description

### 3.1 RNA-seq Data

| Feature | Details |
|---|---|
| Organism | *Enterococcus faecium* (clinical isolate, e.g., Aus0004 or E745) |
| Sequencing type | Paired-end or single-end short reads (Illumina) |
| Read length | ~75–150 bp |
| Conditions | 1) Growth in rich media (BHI broth), 2) Growth in 50% human serum |
| Replicates | Minimum 3 biological replicates per condition |
| Expected output | List of differentially expressed genes with log2FC and adjusted p-values |

**What RNA-seq tells us:** Which genes are turned on more (upregulated) or turned off (downregulated) when *E. faecium* grows in serum. These are likely adaptation responses (Zhang et al., 2017). RNA-seq is widely used to study genome-wide transcriptional changes under different conditions (Love et al., 2014).

---

### 3.2 Tn-seq Data (Optional / Advanced)

| Feature | Details |
|---|---|
| Library | Saturating transposon mutant library (every non-essential gene hit at least once) |
| Transposon type | Typically mariner-based (e.g., Himar1) |
| Conditions | Grown in rich media vs. grown in human serum over multiple passages |
| Sequencing | Single-end reads; the transposon junction is sequenced |
| Expected output | List of genes where insertions are depleted in serum (= essential in serum) |

**What Tn-seq tells us:** Genes where insertions disappear under selection in serum are genes the bacterium cannot survive without in that condition. These are condition-specific essential genes (van Opijnen and Camilli, 2013).

**This analysis will only be performed after completing all mandatory RNA-seq analyses.**

---

### 3.3 Reference Genome

*E. faecium* Aus0004 genome (GenBank: CP003351) is a well-annotated clinical isolate commonly used as a reference (Zhang et al., 2017).

Files needed:
- Genome FASTA (`.fa`)
- Gene annotation (`.gff3` or `.gtf`)

---

## 4. Pipeline Overview

### 4.1 RNA-seq Pipeline

<img width="300" height="1500" alt="RNA_SEQ" src="https://github.com/user-attachments/assets/f92c61df-9cbe-4ecd-a83e-bf89b28f9576" />

**The RNA-seq workflow represents the mandatory analyses required for the project, including quality control, read processing, alignment, quantification, and differential expression analysis.**

---

### 4.2 Tn-seq Pipeline

<img width="300" height="1500" alt="Blank diagram (1)" src="https://github.com/user-attachments/assets/cdefd699-bad9-4738-b068-8c665cdf3f74" />

**The Tn-seq workflow represents an optional advanced analysis and will only be performed after completing all mandatory RNA-seq steps.**

---

## 5. Tools and Software


This project uses a combination of established bioinformatics tools to process, analyze, and interpret RNA-seq and Tn-seq data. Each tool is selected based on its suitability for bacterial genome analysis and compatibility with the UPPMAX computing environment.

### Quality Control and Preprocessing

- **FastQC** is used to assess the quality of raw sequencing reads. It provides metrics such as per-base quality scores, GC content, and adapter contamination. This step ensures that the data is suitable for downstream analysis.

- **MultiQC** aggregates FastQC reports across all samples into a single summary, making it easier to compare quality across replicates.

- **Trimmomatic** is used to remove adapter sequences and low-quality bases. This improves alignment accuracy and reduces noise in downstream analyses.

### Alignment

- **BWA-MEM** is used for RNA-seq alignment, providing fast and memory-efficient mapping of sequencing reads to the reference genome.

- **Bowtie2** is used for Tn-seq data because it efficiently aligns short reads and does not require splice-aware alignment.

- **SAMtools** is used to process alignment files (sorting, indexing, filtering), which is essential for efficient downstream analysis.

### Quantification and Differential Expression

- **featureCounts** assigns reads to genomic features and generates a count matrix required for expression analysis (Liao et al., 2014).

- **DESeq2** is used to identify differentially expressed genes. It applies a negative binomial statistical model to account for biological variability and provides robust estimates of fold change and statistical significance (Love et al., 2014).

### Tn-seq Analysis

- Bowtie2-aligned reads are used to identify transposon insertion sites.
- Custom R scripts are used to determine gene essentiality based on insertion depletion patterns.

### Functional and Advanced Analysis

- **clusterProfiler** is used for GO and KEGG enrichment analysis to identify enriched biological processes and pathways (Yu et al., 2012).

- **igraph / STRING database** are used to construct gene co-expression and protein interaction networks, allowing identification of functional modules.

### Computing Environment

All analyses are performed on the **UPPMAX cluster**, which provides:
- High-performance computing resources
- Batch job scheduling
- Module-based software management

This ensures reproducibility, scalability, and efficient handling of large sequencing datasets.

### Loading Modules on UPPMAX

```bash
# Load required modules on Rackham/Snowy
module load bioinfo-tools
module load FastQC/0.11.9
module load MultiQC/1.12
module load trimmomatic/0.39
module load bwa
module load bowtie2/2.4.2
module load samtools/1.14
module load subread/2.0.3   # featureCounts is part of Subread

# For R packages (DESeq2, clusterProfiler), use R module
module load R/4.1.1
module load R_packages/4.1.1
```

> **Tip:** Save module loads in a script called `load_modules.sh` so you don't have to remember them each session.

---

## 6. Folder Structure

A clean, logical folder structure is essential for reproducibility. Here is the layout used in this project:

```
efaecium_project/
│
├── README.md                  # Short project description and how to run
├── load_modules.sh            # Module loading script for UPPMAX
│
├── data/
│   ├── raw/
│   │   ├── rnaseq/
│   │   │   ├── serum_rep1_R1.fastq.gz
│   │   │   ├── serum_rep1_R2.fastq.gz
│   │   │   ├── media_rep1_R1.fastq.gz
│   │   │   └── ...
│   │   └── tnseq/
│   │       ├── serum_tnseq_rep1.fastq.gz
│   │       └── ...
│   │
│   ├── trimmed/
│   │   ├── rnaseq/
│   │   └── tnseq/
│   │
│   └── reference/
│       ├── Efaecium_Aus0004.fa
│       ├── Efaecium_Aus0004.gff
│       └── BWA-MEM_index/
│
├── results/
│   ├── qc/
│   │   ├── fastqc_raw/
│   │   ├── fastqc_trimmed/
│   │   └── multiqc_report.html
│   │
│   ├── alignment/
│   │   ├── rnaseq/
│   │   │   ├── serum_rep1.bam
│   │   │   └── ...
│   │   └── tnseq/
│   │
│   ├── counts/
│   │   └── gene_counts.txt
│   │
│   ├── deseq2/
│   │   ├── DEG_results_serum_vs_media.csv
│   │   ├── volcano_plot.pdf
│   │   ├── heatmap.pdf
│   │   └── PCA_plot.pdf
│   │
│   ├── tnseq/
│   │   └── essential_genes_serum.csv
│   │
│   └── advanced/
│       ├── GO_enrichment.csv
│       ├── KEGG_enrichment.csv
│       ├── rnaseq_tnseq_overlap.csv
│       └── network_plot.pdf
│
├── scripts/
│   ├── 01_qc.sh
│   ├── 02_trim.sh
│   ├── 03_align_rnaseq.sh
│   ├── 04_align_tnseq.sh
│   ├── 05_count.sh
│   ├── 06_deseq2.R
│   ├── 07_tnseq_analysis.R
│   ├── 08_enrichment.R
│   └── 09_overlap_analysis.R
│
└── logs/
    ├── trim_log_serum_rep1.txt
    ├── BWA-MEM_log_serum_rep1.txt
    └── ...
```

### UPPMAX Storage Strategy

Large files are NOT stored in the home directory. Instead:

```
/proj/uppmax2026-1-61/nobackup/work/efaecium_project/
│
├── raw_fastq/          # FASTQ files (very large)
├── trimmed_fastq/      # trimmed reads
├── bam_files/          # alignment files (largest)
└── intermediate/       # temporary files
```

---
### File Size Classification

| File Type | Size | Storage Location |
|----------|------|----------------|
| FASTQ (.fastq.gz) | 1–5 GB per file | UPPMAX project |
| BAM files | 1–10 GB per sample | UPPMAX project |
| Trimmed FASTQ | ~50–80% of raw | UPPMAX project |
| Count matrix | KB–MB | GitHub |
| CSV results | KB–MB | GitHub |
| Plots (PDF) | KB–MB | GitHub |
| Scripts (.sh/.R) | KB | GitHub |

---
### Use of Symbolic Links

To avoid duplication and save space, symbolic links will be used:

```bash
ln -s /proj/uppmax2026-1-61/nobackup/work/efaecium_project/raw_fastq data/raw
```

---


## 7. Timeline 

This project is structured over approximately six weeks, following a logical progression from data preprocessing to biological interpretation. All analyses are performed on UPPMAX under course constraints.

**! UPPMAX Constraints:**
- Maximum **2 CPU cores per job**
- Home storage limit: **32 GB**
- Large files stored in project directory (/proj/.../nobackup/work/)
- Jobs must specify time; exceeding time will terminate the job

---

### Week 1: Project Setup and Data Exploration
- Download RNA-seq and Tn-seq datasets
- Organize directory and metadata
- Perform FastQC and MultiQC

**Compute usage:**
- Cores: 1–2  
- Time: ~10–20 min per sample  

**Goal:** Ensure data quality and organization  
**Checkpoint:** QC reports generated  

---

### Week 2: Read Preprocessing and Indexing
- Trim reads using Trimmomatic
- Post-trim QC
- Build genome indices

**Compute usage:**
- Cores: 2 (max allowed)  
- Time: ~30–60 min per sample  
- Index building: ~30–60 min (one-time)  

**Goal:** Prepare clean reads  
**Bottleneck:** Trimming multiple samples sequentially  

---

### Week 3: Alignment and Quantification
- RNA-seq alignment (BWA-MEM)
- Tn-seq alignment (Bowtie2)
- SAMtools processing
- featureCounts

**Compute usage:**
- Cores: 2  
- BWA-MEM: ~2–4 hours per sample  
- Bowtie2: ~1–2 hours per sample  
- SAMtools: ~15–30 min per sample  
- featureCounts: ~20–40 min total  

**Goal:** Generate mapped reads and count matrix  
**Checkpoint:** Alignment rate >80%  

---

### Week 4: Differential Expression Analysis
- DESeq2 analysis
- PCA, heatmaps, volcano plots

**Compute usage:**
- Cores: 1–2  
- Time: ~10–30 min  

**Goal:** Identify DEGs  

---

### Week 5: Tn-seq Essentiality Analysis
- Identify insertion sites
- Determine essential genes

**Compute usage:**
- Cores: 1–2  
- Time: ~30–60 min  

**Goal:** Identify serum-essential genes  

---

### Week 6: Advanced Analysis and Interpretation
- GO/KEGG enrichment
- RNA-seq + Tn-seq overlap
- Network analysis

**Compute usage:**
- Cores: 1–2  
- Time: ~10–40 min  

**Goal:** Biological interpretation  

---

### Final Phase: Documentation and Presentation
- Update GitHub wiki
- Prepare presentation

**Compute usage:** Minimal  

---

### Estimated Resource Usage

| Resource | Estimate |
|--------|--------|
| Max cores used | 2 (UPPMAX limit) |
| Total compute time | ~50–100 hours (sequential runs) |
| Storage required | ~20–40 GB |

---

### Key Bottlenecks
- RNA-seq alignment (longest step)
- Sequential processing due to 2-core limit
- Storage management (FASTQ + BAM files)

---

### Workflow Strategy

1. Quality control  
2. Preprocessing  
3. Alignment  
4. Quantification  
5. Statistical analysis  
6. Biological interpretation  

Each step is validated before proceeding to ensure accuracy and efficient HPC usage.

---

## 8. Checkpoints

After each major step, verify the output before moving on. Mistakes caught early save a lot of time.

### After QC (FastQC / MultiQC)
- Per-base quality scores are mostly above Q28
- Adapter content is flagged if present (expected before trimming)
- GC content is ~37% (consistent with *E. faecium*)
- All samples show similar overall quality
- **Red flag:** Very low read counts in one sample → possible library preparation failure

### After Trimming
- Adapter content drops to near zero in post-trim FastQC
- Average read length has decreased slightly (normal)
- >80% of reads survive trimming (check Trimmomatic log files)
- Per-base quality is improved, especially at 3' end

### After Alignment (BWA-MEM / Bowtie2)
- RNA-seq: Expect **>85% overall alignment rate** for a bacterial genome
- Tn-seq: Often 70–90% depending on how well transposon sequence was trimmed
- Check with: `cat logs/*_BWA-MEM.log`
- Check BAM size (non-zero) and index file exists: `ls -lh results/alignment/rnaseq/`
- **Red flag:** <50% alignment rate → check if you're using the right reference

### After featureCounts
- Total assigned reads should be >70% of total reads
- Run: `head -2 results/counts/gene_counts.txt` to verify columns are correct
- The count matrix should have ~2,500–3,000 rows (genes) for *E. faecium*

### After DESeq2
- PCA should show clear separation between serum and media samples
- Replicates of the same condition should cluster together on PCA
- Expect hundreds to a few thousand DEGs depending on stringency (padj < 0.05, |log2FC| > 1)
- MA plot should show a cloud of points with a roughly even spread and the fitted line near zero

### After Tn-seq Analysis
- Both conditions should have good genome-wide insertion coverage (check histogram)
- Some genes will have zero insertions in both conditions (likely essential in any condition)
- Conditionally essential genes in serum should be enriched for metabolic or stress response functions

---

## 9. Advanced Analyses 

These analyses go beyond the basic pipeline. Instead of only generating results, these steps focus on interpreting the biological meaning of the data and identifying key mechanisms that allow *E. faecium* to survive in human serum.

---

### 9.1 Functional Enrichment Analysis (GO & KEGG)

In this analysis, I will take the list of significantly differentially expressed genes (DEGs) and determine which biological processes and pathways are overrepresented.

The goal is to move from a simple list of genes to a higher-level understanding of what cellular functions are changing in serum conditions.

GO annotations will be generated using eggNOG-mapper prior to enrichment analysis.

Specifically, I will:
- Separate genes that are upregulated in serum
- Perform Gene Ontology (GO) and KEGG pathway enrichment analysis
- Identify biological processes such as metabolism, stress response, or transport systems that are significantly enriched

This will help answer:
- Which biological systems are most important for survival in serum?
- Are pathways like nucleotide biosynthesis or amino acid metabolism activated?

---

### 9.2 RNA-seq and Tn-seq Overlap Analysis

This is one of the most important analyses in the project.

Here, I will compare:
- Genes that are differentially expressed (RNA-seq)
- Genes that are essential for survival in serum (Tn-seq)

The goal is to identify genes that appear in both datasets.

These overlapping genes are particularly important because:
- They are actively regulated (RNA-seq)
- They are required for survival (Tn-seq)

This means they are strong candidates for:
- Serum adaptation mechanisms
- Potential drug targets

This analysis will help narrow down the most biologically relevant genes from large datasets.

---

### 9.3 Pathway-Focused Analysis (Purine Metabolism)

Previous studies have suggested that purine biosynthesis plays a key role in *E. faecium* survival in serum (Zhang et al., 2017).

In this step, I will specifically investigate genes involved in purine and nucleotide metabolism.

I will:
- Extract genes related to purine biosynthesis (e.g., purA, purD, purH, etc.)
- Check their expression levels in RNA-seq results
- Compare with Tn-seq essentiality data

The goal is to determine whether:
- These genes are upregulated in serum
- These genes are also essential for survival

If both are true, this would strongly support the idea that purine limitation is a key challenge in serum and that these pathways are critical for bacterial adaptation.

---

### 9.4 Gene Co-expression / Network Analysis

In this analysis, I will study how genes behave together rather than individually.

Using the top differentially expressed genes, I will:
- Calculate correlations between gene expression profiles
- Identify groups of genes that are co-expressed
- Visualize these relationships as a network

Genes that are highly correlated are often:
- Part of the same pathway
- Co-regulated by the same transcription factors
- Functionally related

This analysis will help reveal:
- Functional gene modules
- Coordinated biological responses to serum conditions

Additionally, I may use external databases such as STRING to validate and visualize known protein-protein interactions.

---

### Summary of Advanced Analyses

Together, these analyses provide multiple layers of insight:

- Functional enrichment → What processes are important  
- Overlap analysis → Which genes are critical  
- Pathway focus → Which mechanisms drive survival  
- Network analysis → How genes work together  

These steps ensure that the project goes beyond basic data processing and demonstrates deeper biological interpretation.

---

## 10. Expected Results and Biological Interpretation

### RNA-seq Results

**Expected number of DEGs:** Likely 200–800 genes depending on the strain and growth conditions (serum is a very different environment from BHI broth).

| Observation | Biological Meaning |
|---|---|
| Iron acquisition genes upregulated in serum | Serum contains iron-binding proteins (transferrin, lactoferrin) that limit free iron; bacteria respond by upregulating siderophore or iron transport systems |
| Purine biosynthesis upregulated in serum | Serum is purine-limiting; bacteria must make their own purines from scratch |
| Ribosomal/translation genes downregulated | Slower growth in serum means less demand for protein synthesis machinery |
| Stress response genes (heat shock, osmotic) upregulated | Serum conditions trigger general stress responses |
| Cell wall/capsule genes upregulated | May help bacteria evade immune components in serum |

### Tn-seq Results

**Expected outcome:** A set of genes where insertions are depleted after growth in serum relative to rich media. These are your **conditionally essential genes**.

| Finding | Interpretation |
|---|---|
| Purine biosynthesis genes essential in serum | Confirms bacteria cannot scavenge purines from serum and must synthesize them |
| Specific nutrient transporters essential in serum | Certain amino acids or cofactors are absent from serum and must be actively acquired |
| Stress response genes essential in serum | Bacteria need these to survive the antimicrobial components of serum |
| Genes essential in media but not serum | These may be involved in utilizing rich media-specific nutrients — interesting negative controls |

### Overlap Interpretation

Genes appearing in both RNA-seq and Tn-seq are the **highest-priority candidates**. A gene that is upregulated AND essential in serum is likely:
- Actively being used to respond to serum conditions
- A potential drug target (inhibiting it would specifically impair growth in blood)
- Worth follow-up experimental validation (e.g., targeted deletion mutants)

---

## 11. Reproducibility and GitHub Strategy

Reproducibility is not just about having the code — it is about making sure someone else (or future you after six months) can run the entire analysis and get the same results.

### Repository Structure on GitHub

Everything in the `efaecium_project/` folder is tracked on GitHub **except** the raw data files (these go to a separate archive because they are too large for GitHub).

```
GitHub Repository: efaecium-rnaseq-tnseq
├── README.md          ← How to run the whole project
├── Wiki/              ← This document lives here
├── scripts/           ← All shell scripts and R scripts
├── results/           ← Figures and summary tables only (not BAM files)
└── data/reference/    ← Reference genome files
```

### What NOT to push to GitHub
- Raw FASTQ files (>1 GB each — store on UPPMAX or submit to SRA)
- BAM alignment files (also very large)
- Intermediate large files

Instead, document where these files are stored and how to download them.

### README Template

Your `README.md` should include:

```markdown
# E. faecium RNA-seq and Tn-seq Analysis

## Requirements
- UPPMAX account with access to Rackham
- Modules: FastQC, Trimmomatic, BWA-MEM, Bowtie2, SAMtools, Subread
- R 4.1+ with DESeq2, clusterProfiler, ggplot2, pheatmap

## How to Run
1. Clone this repo: `git clone https://github.com/yourusername/efaecium-rnaseq-tnseq`
2. Place raw FASTQ files in `data/raw/`
3. Run scripts in order: `bash scripts/01_qc.sh`, `bash scripts/02_trim.sh`, etc.
4. For DESeq2: `Rscript scripts/06_deseq2.R`

## Data Availability
Raw sequencing data: [link to NCBI SRA or UPPMAX path]
Reference genome: NCBI GCA_000250945.1
```

### Git Workflow

```bash
# First time setup
git init
git remote add origin https://github.com/yourusername/efaecium-rnaseq-tnseq.git

# After each major step, commit your progress
git add scripts/02_trim.sh logs/ results/qc/
git commit -m "Add trimming script and post-trim QC results"
git push origin main

# Use meaningful commit messages:
# **Correct** - "Add DESeq2 script with volcano and heatmap"
# **Wrong** "update"
```

### Documentation Tips
- Add comments to every script explaining what each section does
- Keep a `NOTES.md` or lab notebook file with observations (e.g., "serum_rep2 had low alignment, possible degradation")
- Use `set -e` at the top of bash scripts to make them stop on errors rather than silently continuing
- Record software versions: `BWA-MEM --version >> logs/software_versions.txt`

---
## 12. Limitations

While this study provides important insights, there are some limitations:

- RNA-seq measures transcript levels but does not directly reflect protein activity  
- Tn-seq resolution depends on transposon insertion density and library coverage  
- In vitro serum conditions may not fully replicate in vivo host environments  
- Some essential genes may not be detected due to technical biases  

These limitations should be considered when interpreting the results.

---
## 13. References


1. Zhang, X., et al., 2017. RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. *BMC Genomics*, 18, p.893.

2. Love, M.I., Huber, W. and Anders, S., 2014. Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. *Genome Biology*, 15(12), p.550.

3. van Opijnen, T. and Camilli, A., 2013. Transposon insertion sequencing: a new tool for systems-level analysis of microorganisms. *Nature Reviews Microbiology*, 11(7), pp.435–442.

4. Yu, G., Wang, L.G., Han, Y. and He, Q.Y., 2012. clusterProfiler: an R package for comparing biological themes among gene clusters. *OMICS: A Journal of Integrative Biology*, 16(5), pp.284–287.

5. Kim, D., Paggi, J.M., Park, C., Bennett, C. and Salzberg, S.L., 2019. Graph-based genome alignment and genotyping with HISAT2 and HISAT-genotype. *Nature Biotechnology*, 37(8), pp.907–915.

6. Liao, Y., Smyth, G.K. and Shi, W., 2014. featureCounts: an efficient general purpose program for assigning sequence reads to genomic features. *Bioinformatics*, 30(7), pp.923–930.

---

*Last updated: Project Week 1 | Author: Akshath Nair*
   