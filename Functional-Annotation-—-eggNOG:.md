# Functional Annotation — eggNOG-mapper

## Tool
eggNOG-mapper v2.1.13

## Input
Prokka predicted protein sequences (Efaecium_E745.faa)
3,034 proteins total

## Command
```bash
emapper.py \
    -i Efaecium_E745.faa \
    --itype proteins \
    -o Efaecium_E745_eggnog \
    -m hmmer \
    -d Enterococcaceae \
    --data_dir /sw/data/eggNOG_data/5.0.0/rackham \
    --go_evidence all \
    --target_orthologs all \
    --cpu 2
```

## Why eggNOG-mapper?
Prokka assigns basic functional descriptions but eggNOG-mapper provides 
deeper functional annotation using orthology-based assignment. It assigns:
- GO terms (Gene Ontology) — biological process, molecular function, 
  cellular component
- KEGG pathways — metabolic and signalling pathway membership
- COG categories — broad functional categories

We used HMMER mode with the Enterococcaceae-specific database for more 
accurate orthology assignments compared to the general Bacteria database.

## Results

| Metric | Value |
|---|---|
| Total proteins processed | 2,914 |
| Proteins with GO terms | 993 (34%) |
| Proteins with KEGG pathways | 1,633 (56%) |
| Runtime | ~13 minutes |

## Interpretation
- 96% of Prokka-predicted proteins were processed by eggNOG-mapper
- 993 proteins received GO term annotations — these will be used for 
  GO enrichment analysis on differentially expressed genes (DESeq2)
- 1,633 proteins received KEGG pathway annotations — these will be used 
  for KEGG pathway enrichment to identify metabolic pathways active in serum
- The Enterococcaceae-specific database ensures annotations are transferred 
  from the closest available orthologs, improving accuracy

## Output Files
- Efaecium_E745_eggnog.emapper.annotations — main annotation file
- Efaecium_E745_eggnog.emapper.hits — HMMER search hits
- Efaecium_E745_eggnog.emapper.seed_orthologs — seed ortholog assignments