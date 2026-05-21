# Synteny Comparison

## Tool
MUMmer v4.0.1

## Reference Genome
Enterococcus faecium Aus0004 (GenBank: CP003351)

## Why Aus0004?
- Best annotated E. faecium genome on NCBI
- Same hospital-adapted CC17 lineage as E745
- Used as reference in original Zhang et al. (2017) study
- Allows validation of our assembly by comparison to known genome

## Commands
```bash
# Whole genome alignment
nucmer --prefix Efaecium_E745_vs_Aus0004 --threads 2 Aus0004.fna assembly.fasta

# Filter best alignments
delta-filter -r -q Efaecium_E745_vs_Aus0004.delta > filtered.delta

# Generate coordinates
show-coords -rcl filtered.delta > Efaecium_E745_vs_Aus0004.coords

# Generate dot plot
mummerplot --fat --layout --filter -R Aus0004.fna -Q assembly.fasta \
    --prefix Efaecium_E745_vs_Aus0004 --png filtered.delta
```

## Results
Dot plot generated: Efaecium_E745_vs_Aus0004.png


<img width="800" height="800" alt="synteny_plot" src="https://github.com/user-attachments/assets/4a26682b-6203-45f0-a558-3a00bdc85db6" />


## Dot Plot Interpretation
- Large diagonal purple lines — large collinear regions between E745 
  and Aus0004, confirming assembly correctness and close relationship
- Blue diagonal lines (inversions) — genomic rearrangements between 
  the two strains, expected for independently evolved clinical isolates
- Scattered dots — repeated regions and mobile elements, consistent 
  with the many IS transposases detected by Prokka
- Gaps — strain-specific regions representing genes acquired or lost 
  through horizontal gene transfer

## Conclusion
E745 and Aus0004 share a conserved core genome confirming our assembly 
is correct. The observed rearrangements reflect the genomic plasticity 
typical of hospital-adapted VRE strains.

## Next Step
→ [[RNA-seq-Quality-Control]] with FastQC v0.12.1 using raw paired-end RNA-seq samples and trimmed paired-end RNA-seq samples.