# Genome Assembly

## Tool
Flye v2.9.6

## Input
6 PacBio raw subread files from 2 SMRT cells:
- m131023_233432_42174_c100519312550000001823081209281335_s1_X0.1-3.subreads.fastq.gz
- m131024_200535_42174_c100563672550000001823084212221342_s1_p0.1-3.subreads.fastq.gz

## Command
```bash
flye --pacbio-raw *.subreads.fastq.gz \
     --out-dir results/assembly/flye_assembly/ \
     --genome-size 3m \
     --threads 2
```

## Why Flye?
Flye is a de novo assembler designed for long noisy reads from PacBio 
and Nanopore technologies. It builds a repeat graph to handle repetitive 
regions and performs internal read filtering — no separate trimming needed 
for PacBio raw reads. The expected genome size of E. faecium (~3 Mb) was 
specified with --genome-size 3m.

## Results

| Metric | Value |
|---|---|
| Total assembly length | 3,142,598 bp (~3.1 Mb) |
| Number of contigs | 11 |
| N50 | 1,362,975 bp |
| L50 | 2 |
| Largest contig | 1,415,035 bp |
| Mean coverage | 140x |

## Interpretation
The assembly produced 11 contigs totalling ~3.1 Mb, consistent with the 
expected genome size of E. faecium. The high N50 of ~1.36 Mb means only 
2 contigs are needed to cover 50% of the genome, reflecting excellent 
continuity typical of PacBio long-read assemblies. The two largest contigs 
(~1.41 Mb and ~1.36 Mb) likely represent the main chromosome, while smaller 
contigs likely represent plasmids. Mean coverage of 140x provides high 
confidence in assembly accuracy.

---
## Next Step
→ [[Assembly Evaluation]] with QUAST v5.3.0 using Flye assembly FASTA file