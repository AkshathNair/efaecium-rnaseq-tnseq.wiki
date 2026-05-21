# Assembly Evaluation

## Tool
QUAST v5.3.0

## Input
Flye assembly FASTA file

## Command
```bash
quast.py assembly.fasta \
    --output-dir results/assembly/quast_evaluation \
    --threads 2 \
    --min-contig 500
```

## Why QUAST?
QUAST calculates standard assembly quality metrics including contig 
statistics, N50, GC content and identifies potential misassemblies. 
It was run without a reference genome at this stage — synteny comparison 
with Aus0004 serves as reference-based evaluation.

## Results

| Metric | Value |
|---|---|
| Number of contigs | 11 |
| Total length | 3,142,598 bp |
| Largest contig | 1,415,035 bp |
| N50 | 1,362,975 bp |
| N90 | 202,266 bp |
| L50 | 2 |
| GC content | 37.82% |
| N's per 100 kbp | 0.00 |

## Interpretation
- GC content of 37.82% matches the expected range for E. faecium (~37-38%), 
  confirming the assembly belongs to the correct organism
- Complete absence of N's indicates no scaffolding gaps — hallmark of 
  high-quality long-read assembly
- N90 of 202 kb means 90% of genome covered by just 3 contigs — 
  excellent continuity
- No warnings produced by QUAST — clean assembly

---

## Next Step
→ [[Genome Annotation]] with Prokka v1.14.5 using Flye assembly FASTA file