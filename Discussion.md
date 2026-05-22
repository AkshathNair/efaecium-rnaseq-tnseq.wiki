# Discussion and Biological Interpretation

**Project:** Genomic Analysis of *Enterococcus faecium* E745  
**Student:** Akshath Nair — Uppsala University 2026  

---

## Overview

This page discusses the biological significance of our results, 
compares findings with Zhang et al. (2017), and speculates on 
future directions and unanswered questions.

---

## 1. Purine Biosynthesis — The Central Finding

### What We Found
The most striking result of this project is the massive upregulation 
of the entire de novo purine biosynthesis operon (purC–purN) in serum, 
with log2 fold changes of 8–9 (270–670 fold increase). This was 
confirmed by three independent lines of evidence:

- **RNA-seq:** All pur genes significantly upregulated (DESeq2, padj < 0.05)
- **GO enrichment:** Purine biosynthesis terms top-enriched (clusterProfiler)
- **Tn-seq:** purH and purR_1 conditionally essential in serum

### Why This Makes Sense
Human serum contains virtually no free purines. Unlike BHI media — 
which contains yeast extract rich in nucleotides — serum forces bacteria 
to synthesise purines entirely from scratch via the 10-step de novo 
pathway. This explains why the entire operon is coordinately activated.

The duplication of purR (the repressor of the pur operon) in our 
assembly is particularly interesting. Having two copies of the 
transcriptional repressor may provide more nuanced regulation of 
purine biosynthesis — allowing finer tuning of the response to 
purine availability. This finding warrants further investigation.

### Comparison with Zhang et al. (2017)
Our findings are consistent with Zhang et al. (2017), who identified 
purine biosynthesis as a key fitness determinant. The original study 
also found pur operon upregulation in serum conditions, validating 
our reanalysis. The slightly different fold changes we observe likely 
reflect differences in alignment tools (BWA vs. the original pipeline) 
and reference genome used.

### Speculation
Could inhibiting PurH be a viable therapeutic strategy? PurH catalyses 
the last two steps of de novo purine synthesis. Importantly, human cells 
do have a PurH homolog, which complicates drug design. However, the 
bacterial enzyme has sufficient structural differences at the active site 
to potentially allow selective inhibition. GuaB (IMP dehydrogenase) may 
be a better target as it has been validated as an antibacterial drug 
target in other species (Cui et al., 2021).

---

## 2. Iron Acquisition — A Secondary But Consistent Signal

### What We Found
Two iron acquisition genes were upregulated in serum:
- **yfiY** — siderophore-binding lipoprotein (log2FC +3.82)
- **sbnD_2** — Staphyloferrin B transporter (log2FC +2.22)

The response is weaker than the purine biosynthesis signal (log2FC 
3–4 vs 8–9), suggesting iron limitation is real but not the dominant 
adaptive challenge.

### Why This Makes Sense
Human serum is iron-limited — transferrin sequesters ~99% of free iron 
to restrict bacterial growth as part of nutritional immunity (Skaar, 2010). 
However, E. faecium appears to respond more strongly to purine limitation 
than iron limitation, possibly because it has evolved multiple iron 
acquisition strategies over time, making it less sensitive to iron stress.

### Speculation
The presence of two staphyloferrin B transporter copies (sbnD_1 and 
sbnD_2) in our assembly suggests gene duplication may have enhanced 
iron acquisition capacity. Interestingly, staphyloferrin B is typically 
associated with Staphylococcus — its presence in E. faecium suggests 
horizontal gene transfer from staphylococcal co-residents in hospital 
environments, a fascinating evolutionary adaptation.

---

## 3. Metabolic Shutdown — Growth vs Survival Trade-off

### What We Found
The downregulation of translation machinery (GO:0006412), ribosomal 
proteins (ko03010), and fatty acid biosynthesis (ko00061) in serum 
indicates E. faecium dramatically reduces its growth rate when 
transitioning from BHI to serum.

### Why This Makes Sense
This is a classic bacterial stress response — the stringent response 
(triggered by nutrient limitation) reduces growth-associated processes 
to conserve energy for survival-critical functions. Rather than 
dividing rapidly as in BHI, E. faecium in serum redirects resources 
toward:
- Purine synthesis (essential metabolites)
- Nutrient transport (scavenging available resources)
- Stress defence (resisting host immune factors)

### Speculation
This growth-survival trade-off may actually contribute to treatment 
failure. Slowly growing bacteria are inherently more tolerant to 
many antibiotics (which target growth-related processes like cell 
wall synthesis and protein synthesis). VRE in serum may therefore 
be intrinsically more antibiotic tolerant than in lab media — a 
clinically important implication that deserves experimental testing.

---

## 4. Vancomycin Resistance in the Bloodstream

### What We Found
**vanX** (D-Ala-D-Ala dipeptidase — part of the vancomycin resistance 
operon) was found to be:
- Upregulated in serum (RNA-seq, log2FC +1.2)
- Conditionally essential in serum (Tn-seq)

### Why This Is Significant
vanX cleaves the D-Ala-D-Ala terminus of peptidoglycan precursors, 
which is required for the VanA resistance mechanism. Its essentiality 
in serum (but presumably not in BHI, which lacks vancomycin) suggests 
the vancomycin resistance machinery may be constitutively required 
for some aspect of serum survival beyond just antibiotic resistance — 
perhaps cell wall structure or maintenance under serum conditions.

### Speculation
This raises an intriguing question: is vancomycin resistance in 
E. faecium partially selected for by bloodstream conditions 
independent of antibiotic pressure? If the van operon provides 
fitness benefits in serum beyond resistance, this could explain 
the persistence of VRE in hospital environments even without 
direct vancomycin selection. This hypothesis could be tested by 
comparing fitness of VanA+ and VanA- isogenic strains in serum.

---

## 5. Tn-seq Coverage Limitations and Interpretation Caveats

### Coverage Issue
Our Tn-seq analysis covered only ~25% of the genome (insertions 
detected in ~750/3,034 genes per condition). This is lower than 
ideal for essentiality analysis — comprehensive Tn-seq typically 
requires >50% coverage. Possible reasons:

- **Sequencing depth:** Each sample had only 100–165k reads — very 
  low for genome-wide coverage
- **Library saturation:** The transposon library may not have been 
  saturating — not all genes received insertions
- **Selection pressure:** Some insertions may have been lost 
  during library construction or passaging

### Impact on Results
Due to low coverage, we could not use standard zero-insertion 
essentiality calling reliably. Instead, we used a depletion-based 
approach comparing insertion frequencies between conditions. This 
is a valid but more conservative approach — it identifies genes 
with strong depletion signals but may miss weakly essential genes.

### Speculation
The 118 conditionally essential genes and 51 RNA-seq/Tn-seq overlap 
genes we identified represent a conservative estimate of serum 
fitness determinants. With deeper sequencing (1-5M reads per sample), 
the number of identified essential genes would likely increase 
substantially, potentially revealing additional drug target candidates.

---

## 6. rpoN1 — An Unexpected Top Hit

### What We Found
rpoN1 (RNA polymerase sigma-54 factor, FGLBJAKE_02786) was the most 
strongly depleted gene in our Tn-seq analysis (log2FC -10.68, BHI 
insertions = 164). It was also upregulated in RNA-seq (log2FC +2.8).

### Why This Is Interesting
Sigma-54 (RpoN) controls transcription of genes involved in nitrogen 
metabolism, motility, and stress responses in many bacteria. Its 
essentiality in serum suggests it may serve as a master regulator 
of the serum adaptation response — controlling transcription of 
many downstream target genes required for survival.

### Speculation
If rpoN1 is a master regulator of serum adaptation, targeting 
sigma-54 itself could theoretically disrupt multiple serum 
survival pathways simultaneously — a potentially more robust 
therapeutic strategy than targeting individual metabolic enzymes. 
However, sigma factors are notoriously difficult to target with 
small molecules due to their protein-protein interaction mechanism.

---

## 7. Comparison with Published Results

| Finding | Zhang et al. 2017 | Our Analysis | Agreement |
|---|---|---|---|
| Pur operon upregulation | ✅ Yes | ✅ Yes (log2FC 8–9) | ✅ Strong |
| Iron acquisition upregulation | ✅ Yes | ✅ Yes (yfiY, sbnD_2) | ✅ Confirmed |
| Ribosomal downregulation | ✅ Yes | ✅ Yes | ✅ Confirmed |
| Tn-seq essentiality of pur genes | ✅ Yes | ✅ Yes (purH, purR_1) | ✅ Confirmed |
| Peptide transport upregulation | ✅ Yes | ✅ Yes (dppE, oppB) | ✅ Confirmed |

Overall our reanalysis strongly reproduces the key findings of 
Zhang et al. (2017), with the pur operon being the dominant 
transcriptional response to serum conditions.

### Key Differences
- We used BHI vs. active serum rather than BHI vs. heat-inactivated 
  serum as specified in the course manual — this comparison difference 
  should be confirmed with the TA
- Our Tn-seq coverage was lower than the original study due to 
  subsampled read files provided for the course

---

## 8. Potential Drug Targets — Assessment

Based on our combined RNA-seq and Tn-seq evidence:

| Gene | Evidence | Drug Target Feasibility |
|---|---|---|
| purH | RNA↑ + Tn essential | Moderate — human homolog exists but differs structurally |
| guaB | RNA↑ + Tn essential | High — validated target in other bacteria (Cui et al. 2021) |
| carB | RNA↑ + Tn essential | High — no direct human equivalent with same function |
| rpoN1 | RNA↑ + Tn essential | Low — difficult to target sigma factors |
| vanX | RNA↑ + Tn essential | High — VRE-specific, no human homolog |

---

## 9. Future Directions

If this were a real research project, the logical next steps would be:

1. **Deeper Tn-seq sequencing** — 5–10M reads per sample for 
   comprehensive essentiality mapping
2. **Targeted gene deletion** — construct purH, guaB, and vanX 
   deletion mutants and test fitness in serum and in a mouse 
   bacteremia model
3. **Inhibitor screening** — test known PurH and GuaB inhibitors 
   for antibacterial activity against VRE in serum conditions
4. **sRNA investigation** — the higher `__no_feature` reads in 
   serum samples suggest possible sRNA upregulation; RNA-seq 
   with sRNA-enriched libraries could identify regulatory RNAs
5. **In vivo validation** — test whether pur operon mutants are 
   attenuated in a zebrafish or mouse model of E. faecium bacteremia
6. **Comparative genomics** — examine whether purR duplication is 
   present in other clinical VRE strains and correlates with 
   virulence potential

---

## Limitations

While this project successfully reproduces key findings from Zhang et al. (2017) and provides biologically consistent results, several limitations should be considered when interpreting the data.

### 1. Tn-seq Coverage

The Tn-seq dataset used in this analysis had relatively low sequencing depth (~100–165k reads per sample), resulting in limited genome coverage (~25–35% of genes with insertions).

- This is below the typical requirement (>50–70%) for robust essentiality analysis  
- Some genes may appear essential simply due to lack of insertions rather than true biological necessity  
- As a result, the number of identified essential genes is likely an underestimate  

---

### 2. Simplified Essentiality Definition

Essential genes were defined as those with zero insertions across all replicates.

- This is a strict but simplistic criterion  
- It does not account for:
  - gene length bias  
  - insertion site bias  
  - local sequencing depth variation  

More advanced tools (e.g., TRANSIT, ESSENTIALS) use statistical models to correct for these factors.

---

### 3. RNA-seq Comparison Design

The analysis compares BHI vs active serum conditions, whereas the course manual specifies heat-inactivated serum (HSerum).

- RNA-seq data for HSerum was not available in the provided dataset  
- This may introduce differences compared to the original experimental design  
- The biological interpretation remains valid but should be confirmed with the course instructor  

---

### 4. Annotation Limitations

Functional annotation relies on eggNOG-mapper predictions.

- Not all genes are annotated (partial coverage)  
- Some annotations may be incorrect or too general  
- KEGG pathway assignments are inferred and may not reflect exact biological pathways in *E. faecium*  

---

### 5. KEGG and GO Enrichment Bias

Enrichment analysis depends on the quality and completeness of annotations.

- Missing annotations reduce statistical power  
- Broad GO terms may dominate results  
- Some pathways may appear enriched due to annotation bias rather than true biological significance  

---

### 6. Lack of Experimental Validation

All findings in this project are computational.

- No gene knockouts or functional assays were performed  
- Essentiality and differential expression are inferred from sequencing data  
- Experimental validation (e.g., gene deletion or in vivo models) would be required to confirm results  

---

### 7. Data Subsampling

The datasets provided for this course appear to be subsampled versions of the original study.

- Reduced read depth affects sensitivity  
- Some weak signals may be missed  
- Quantitative differences compared to Zhang et al. (2017) are expected  

---

### 8. Interpretation Assumptions

Biological interpretations (e.g., drug target potential, virulence roles) are based on:

- observed expression changes  
- essentiality patterns  
- literature comparisons  

These interpretations are plausible but remain hypothetical without experimental validation.

---

## Summary

Despite these limitations, the analysis consistently identifies purine biosynthesis, nutrient acquisition, and growth suppression as key components of *E. faecium* adaptation to serum conditions. The convergence of RNA-seq, enrichment, and Tn-seq results strengthens confidence in the overall biological conclusions.

## References

Zhang et al. (2017) BMC Genomics 18:893  
Samant et al. (2008) PLoS Pathogens 4(2):e37  
Skaar EP (2010) PLoS Pathogens 6(8):e1000949  
Cui et al. (2021) European Journal of Medicinal Chemistry 224:113720  
Sheldon & Heinrichs (2015) FEMS Microbiology Reviews 39(4):592-630  
Cain et al. (2020) Nature Reviews Genetics 21(9):526-540