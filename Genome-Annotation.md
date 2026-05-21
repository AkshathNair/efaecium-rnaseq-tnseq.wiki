# Genome Annotation

## Tool
Prokka v1.14.5

## Input
Flye assembly FASTA file

## Command
```bash
prokka \
    --outdir results/annotation/prokka_output \
    --prefix Efaecium_E745 \
    --genus Enterococcus \
    --species faecium \
    --strain E745 \
    --kingdom Bacteria \
    --cpus 2 \
    assembly.fasta
```

## Why Prokka?
Prokka performs rapid structural and functional annotation of prokaryotic 
genomes. It predicts CDSs using Prodigal, tRNAs using Aragorn, and assigns 
functional descriptions by searching against UniProt/SwissProt, HAMAP and 
AMR databases. Genus and species were specified to guide annotation.

## Results

| Feature | Count |
|---|---|
| Organism | Enterococcus faecium E745 |
| Contigs | 11 |
| Total bases | 3,142,598 bp |
| CDS | 3,034 |
| tRNA | 70 |
| tmRNA | 1 |

## Key Biological Findings
- **3,034 CDS** — consistent with expected E. faecium gene count
- **70 tRNAs + 1 tmRNA** — complete functional RNA complement
- **~42% hypothetical proteins** — typical for clinical isolates with 
  many mobile genetic element genes
- **purR duplicated (purR_1, purR_2)** — purine biosynthesis regulator 
  appears twice, directly relevant to hypothesis that purine metabolism 
  is important for serum survival
- **Multiple IS transposases detected** (ISEfa8, ISEf1, ISL3, IS256 
  families) — abundant mobile elements consistent with genomic plasticity 
  of hospital-adapted VRE strains
- **AMR genes detected** — antibiotic resistance genes found, consistent 
  with VRE phenotype

## Output Files
- Efaecium_E745.gff — gene coordinates (needed for RNA-seq counting)
- Efaecium_E745.faa — protein sequences (needed for eggNOG-mapper)
- Efaecium_E745.gbk — GenBank format
- Efaecium_E745.ffn — nucleotide sequences of genes

---

## Next Step
→ [[Synteny-Comparison]] with MUMmer v4.0.1 using Enterococcus faecium Aus0004 (GenBank: CP003351) as refrence genome.