# Grade 4 - Questions and Answers

**Course:** Genome Analysis, Uppsala University 2026
**Student:** Akshath Nair
**Paper:** Zhang et al. 2017 — BMC Genomics 18:893

---

## Reads Quality Control

### 1. How is the quality of your data?

The raw RNA-seq data is of high quality. FastQC analysis of all 24 samples
(12 raw + 12 trimmed) showed mean Phred scores consistently above 30 across
all base positions, indicating less than 0.1% error rate per base. GC content
was 40–45% across all samples, consistent with the expected E. faecium genome
composition. Per sequence quality scores showed the majority of reads peaking
at Phred >35, confirming excellent sequencing quality.

### 2. What can generate the "fails" in FastQC? Can these cause problems?

The following flags were observed:

**Per Base Sequence Content (9 warnings):**
Caused by random hexamer priming bias during RNA-seq library preparation.
The first 10–15 bases show uneven nucleotide composition. This is a known
artefact of RNA-seq and does not cause problems in downstream alignment or
differential expression analysis.

**Sequence Duplication Levels (flagged):**
Duplication rates of 75–83% were observed. In bacterial RNA-seq, high
duplication is expected due to the small genome size and highly expressed
housekeeping genes. This does not indicate a quality problem.

**Overrepresented Sequences (12 samples flagged):**
Some sequences appear frequently, likely representing highly expressed genes
or residual rRNA. These could slightly inflate counts for specific genes but
do not significantly affect genome-wide differential expression analysis.

**Adapter Content (12 raw samples flagged):**
Illumina adapter sequences were detected starting around 50–60 bp in raw
reads, peaking at 37–45% of reads late in the read. This was resolved by
trimming (dropping to ~1.5–3%) and confirmed via post-trim FastQC/MultiQC.

---

## Reads Preprocessing

### 3. How many reads have been discarded after trimming?

Comparing raw and trimmed read counts from the MultiQC report:

| Sample | Raw Reads | Trimmed Reads | Discarded |
|---|---|---|---|
| ERR1797969 | 25.9M | 13.2M | ~12.7M (51%) |
| ERR1797970 | 26.6M | 14.8M | ~11.8M (44%) |
| ERR1797971 | 27.6M | 14.2M | ~13.4M (49%) |
| ERR1797972 | 27.1M | 13.9M | ~13.2M (49%) |
| ERR1797973 | 24.0M | 13.8M | ~10.2M (42%) |
| ERR1797974 | 23.2M | 12.5M | ~10.7M (46%) |

Approximately 42–51% of read pairs were discarded or failed to survive as
properly paired per sample.

### 4. How can this affect your future analyses and results?

Discarding low-quality reads improves the reliability of downstream analyses.
Retaining poor-quality reads could lead to misalignments, incorrect variant
calls, and inflated or deflated gene expression counts. However, losing
~42–51% of reads reduces sequencing depth, which could reduce statistical
power in differential expression analysis — particularly for lowly expressed
genes. In our case, the remaining 12–15M read pairs per sample are still
sufficient for robust differential expression analysis in a bacterial genome
of ~3,034 genes, and subsequent alignment confirmed >98% mapping rates on the
surviving reads.

### 5. How is the quality of your data after trimming?

After trimming, all samples showed improved quality metrics. Mean per-base
quality rose from ~35–36 to ~36.7–36.9 (Phred), with the clearest improvement
at the read ends (Q~31–32 → Q~34.1–34.2 at position 100). GC content dropped
slightly (1–2%) to 40–43%, consistent with adapter removal. The per-base
sequence content flag persisted at the first few bases (hexamer bias,
unavoidable) but adapter content dropped from 37–45% to ~1.5–3%. All trimmed
samples are suitable for alignment and downstream analysis.

### 6. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?

Trimming was performed using Trimmomatic v0.39 with the TruSeq3-PE adapter
set, run as an SLURM batch job on UPPMAX Pelle. Parameters used:
- **ILLUMINACLIP:2:30:10** — removes Illumina adapter sequences (seed
  mismatches:2, palindrome clip threshold:30, simple clip threshold:10)
- **LEADING:3** — removes leading bases with quality below 3
- **TRAILING:3** — removes trailing bases with quality below 3
- **SLIDINGWINDOW:4:15** — scans with a 4-base window, cuts when average
  quality drops below 15
- **MINLEN:36** — discards reads shorter than 36 bp

A sliding window quality of 15 was chosen as a standard balance between
removing low-quality regions while retaining sufficient read length for
reliable alignment. This is consistent with widely used Trimmomatic defaults
for Illumina paired-end RNA-seq.

---

## Genome Assembly

### 7. What information can you get from the plots and reports given by the assembler?

Flye generates assembly graphs and log files providing:
- Total assembly length (3,142,598 bp)
- Number of contigs (11)
- Mean read coverage (140x)
- Contig lengths and connectivity
- Assembly graph showing how contigs connect — useful for identifying
  potential misassemblies or circular elements (plasmids)

### 8. What intermediate steps generate informative output about the assembly?

- **Overlap graph construction** — shows read connections and potential repeat regions
- **Repeat resolution** — Flye reports how repetitive regions were handled
- **Polishing steps** — each iteration reports improvement in consensus accuracy
- **Coverage calculation** — per-contig coverage helps identify contamination
  or plasmids (unusually high/low coverage)
- **QUAST evaluation** — provides N50, misassemblies, and comparison to
  reference genome

### 9. How many contigs do you expect? How many do you obtain?

E. faecium E745 is known to have one main chromosome (~2.8 Mb) and several
plasmids. We obtained **11 contigs** with a total length of 3,142,598 bp and
N50 of 1,362,975 bp. This is consistent with the published genome — one large
contig representing the main chromosome and smaller contigs representing
plasmids or unresolved repeat regions.

### 10. Do you expect the same result between different assemblers?

No. Different assemblers use different algorithms optimized for different data
types. For PacBio long reads, Flye and Canu are common choices:

| Feature | Flye | Canu |
|---|---|---|
| Algorithm | Repeat graphs | Overlap-layout-consensus |
| Contiguity | Generally higher | May be more fragmented |
| Speed | Faster | Slower |
| Repeat handling | Repeat graph approach | OLC approach |

Flye tends to produce more contiguous assemblies from PacBio data, but Canu
may handle certain repeat structures differently. Both are valid for this
dataset.

### 11. What are k-mers? What are the problems and benefits of choosing small or large k-mers?

K-mers are subsequences of length k derived from sequencing reads, used to
build De Bruijn graphs in short-read assemblers.

| K-mer size | Benefits | Problems |
|---|---|---|
| Small (e.g. 21) | Better sensitivity for low coverage, handles errors well | Cannot resolve repeats longer than k, more false overlaps |
| Large (e.g. 127) | Better repeat resolution, more specific overlaps | Requires high coverage, sensitive to errors |

Note: Flye uses repeat graphs rather than k-mers, making it better suited
for long reads with higher error rates.

### 12. Some assemblers include a read-correction step. What is this doing?

Read correction identifies and fixes sequencing errors in raw reads before
assembly. It works by finding overlapping reads and using consensus to correct
errors at each position. This is particularly important for PacBio reads which
have ~10–15% raw error rate. Corrected reads produce more accurate overlaps
and assemblies. Flye performs iterative polishing after assembly rather than
pre-correction, using the reads to improve the consensus sequence.

---

## Assembly Evaluation

### 13. How does your assembly compare with the reference? What caused the differences?

QUAST comparison with the reference genome (Aus0004) showed:
- Large collinear regions confirming overall assembly correctness
- Genomic inversions detected between our assembly and Aus0004
- Strain-specific regions present in E745 but not Aus0004

Differences are expected because E745 and Aus0004 are different clinical
strains. Genomic inversions are common in E. faecium due to IS transposon
activity. Strain-specific regions likely represent mobile genetic elements,
plasmids, and unique resistance genes.

### 14. Do you think your assembly is better/worse than the public one?

Our assembly (11 contigs, N50 = 1,362,975 bp, 140x coverage) is high quality.
The high coverage and use of PacBio long reads produces a reliable assembly.
However, the published Aus0004 is a finished reference genome with 0 gaps,
making it technically more complete. Our assembly may have unresolved repeat
regions preventing complete chromosomal reconstruction into a single contig.
For RNA-seq alignment and gene expression analysis, our assembly is more than
sufficient.

---

## Annotation

### 15. What types of features are detected? Would you trust some over others?

Prokka detects:
- **CDS** — protein-coding genes (Prodigal)
- **rRNA** — ribosomal RNA genes (Barrnap)
- **tRNA** — transfer RNA genes (Aragorn)
- **tmRNA** — transfer-messenger RNA
- **Repeat regions** — IS transposons

Trust ranking:
- **Most trusted:** rRNA and tRNA — highly conserved, very accurate prediction
- **Highly trusted:** CDS with database matches — supported by homology evidence
- **Less trusted:** Hypothetical proteins — predicted by gene finding alone
- **Least trusted:** Small ORFs (<100 aa) — higher false positive rate

### 16. How can you evaluate the quality of the functional annotation?

- Compare number of annotated genes to published genome
- Check percentage of hypothetical proteins (lower = better)
- Use eggNOG-mapper to add functional categories and check coverage
- BUSCO analysis to assess completeness of conserved genes
- Compare COG category distribution to related organisms
- Manually verify key genes of interest (pur operon, vancomycin resistance)

### 17. How many features are detected? Do you detect the same as the authors?

Our Prokka annotation detected **3,034 CDS**, consistent with the published
E745 genome which reports ~3,000 genes. Additional features include rRNA
operons and tRNA genes typical for E. faecium. Slight differences from the
published annotation are due to different annotation pipelines and versions.

### 18. How many genes are annotated as hypothetical protein? Why? How would you tackle it?

Approximately 30–40% of genes are annotated as hypothetical proteins — genes
predicted by Prodigal but with no homology to known proteins. This occurs because:
- E. faecium has many strain-specific genes with no characterized homologs
- Many bacterial genes remain uncharacterized globally
- Database coverage is incomplete for Enterococcaceae

To tackle this:
- Use eggNOG-mapper with broader databases (we annotated 2,914/3,034 proteins)
- BLAST against UniProt/SwissProt
- HMM-based searches (Pfam, TIGRFAM) for domain identification
- Structural prediction (AlphaFold) for function inference
- Synteny analysis — conserved genomic position relative to characterized homologs

---

## Mapping

### 19. What percentage of reads map back to your contigs? Why?

All 6 RNA-seq samples achieved **>98% mapping rate** (98.42–98.73%). This
is excellent and indicates:
- Our assembly is high quality and representative of the sequenced strain
- RNA-seq reads originate from the correct organism with no contamination
- The assembled genome covers essentially all transcribed regions

The remaining ~1.3–1.6% unmapped reads likely represent residual rRNA,
degradation products, or reads spanning assembly gaps. Mapping quality was
consistent before and after the retrimming correction, confirming that the
reads surviving trimming remain high quality.

### 20. What do you interpret from read coverage differences across the genome?

Coverage differences reflect gene expression levels. Highly expressed genes
have more reads mapping to them. In our data, the pur operon shows dramatically
higher coverage in serum samples (log2FC 8–9), while ribosomal genes show high
coverage in BHI. Regions with consistently very low coverage may represent
assembly errors, AT-rich regions, or non-expressed genes.

### 21. Do you see big differences between replicates?

No significant differences between replicates were observed. The PCA plot
shows all 3 BHI replicates clustering tightly together and all 3 Serum
replicates clustering tightly together, with PC1 (100% variance) completely
separating the two conditions. Mapping rates were also consistent within
conditions (BHI: 98.66–98.73%; Serum: 98.42–98.53%), confirming high
reproducibility.

---

## Read Counting

### 22. What is the distribution of counts per gene? Are most genes expressed? How many counts indicate expression?

The distribution is right-skewed — many genes have low counts and a subset
have very high counts. Key observations:
- The large majority of the ~3,034 annotated CDS have at least 1 count — most
  genes are expressed
- Genes with <10 counts are filtered in DESeq2 as unreliable
- Typically ≥10 counts is considered minimum for reliable expression detection
- The pur operon genes have extremely high counts in serum (thousands of reads)

*(Note: HTSeq counts are being regenerated on the realigned BAMs following
the retrimming correction — exact assigned-read percentages and genome
coverage figures for this run will be added here once `11_count_reads.sh`
completes.)*

---

## Expression Analyses

### 23. If your expression results differ from the published article, why could it be?

Potential reasons:
- We used our own assembled genome; authors may have used a different reference
- Different alignment tools (we used BWA; authors may have used different tools)
- Different statistical thresholds or normalization approaches
- Different annotation versions affecting gene boundaries
- The authors compared BHI vs heat-inactivated serum; we compared BHI vs
  serum — this could affect which genes appear differentially expressed
- Batch effects or differences in library preparation

### 24. How do the different samples and replicates cluster together?

The PCA plot shows perfect separation between conditions. PC1 explains 100%
of the variance and completely separates BHI (left) from Serum (right). All
3 BHI replicates cluster tightly together and all 3 Serum replicates cluster
tightly together. This indicates excellent experimental reproducibility and a
very strong transcriptional difference between the two conditions.

*(Note: this section reflects the pre-retrim DESeq2 run. Will be re-verified
once DESeq2 is rerun on the new count matrix — the PCA separation pattern is
expected to hold given the consistent alignment quality.)*

### 25. How did you sort your differential expression results? Why?

Results were sorted by adjusted p-value (padj) in ascending order — most
statistically significant genes first. This prioritizes genes with the
strongest statistical evidence for differential expression, accounting for
multiple testing correction (Benjamini-Hochberg FDR). Sorting by padj rather
than raw p-value or fold change alone is standard practice as it controls the
false discovery rate at 5%.

### 26. Do you need a normalization step? What would you normalize against? Does DESeq2 do it?

Yes, normalization is essential. Raw read counts are affected by:
- Sequencing depth (different total reads per sample)
- Gene length (longer genes capture more reads)
- Library composition differences

DESeq2 automatically performs normalization using the **median of ratios
method** — it calculates size factors for each sample based on the geometric
mean of all genes, then divides each count by its sample's size factor. This
accounts for sequencing depth differences. DESeq2 does NOT normalize for gene
length because for differential expression testing between samples, gene length
cancels out.

### 27. What would you do to increase the statistical power of your expression analysis?

- **Increase biological replicates** — we have 3 per condition; 4–5 would
  increase power significantly
- **Increase sequencing depth** — more reads improves detection of lowly
  expressed genes
- **Reduce technical variation** — consistent library preparation protocols
- **Pre-filter low-count genes** — we filtered genes with <10 total counts
  to reduce noise (DESeq2 does this automatically)
- **Use paired experimental design** — if samples have pairing structure,
  include in DESeq2 design formula
- **Independent filtering** — DESeq2 automatically removes very low count
  genes from multiple testing, improving power for remaining genes

---

*Answers based on analysis of E. faecium E745 RNA-seq data, Uppsala
University Genome Analysis course 2026.*