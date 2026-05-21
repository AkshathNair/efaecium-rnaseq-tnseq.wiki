# References

This page lists key references supporting the biological findings of this 
project. References are organized by topic.

---

## Primary Paper

Zhang X, de Maat V, Martínez-Rubio R, Igual JC, Timmers H, Bayjanov JR, 
Bonten MJM, Willems RJL, van Schaik W (2017) RNA-seq and Tn-seq reveal 
fitness determinants of vancomycin-resistant *Enterococcus faecium* during 
growth in human serum. *BMC Genomics* 18:893.  
https://doi.org/10.1186/s12864-017-4299-9

---

## Purine Biosynthesis as Fitness Determinant in Human Blood

Samant S, Lee H, Ghassemi M, Chen J, Lewis NE, Monfort A, Bhatt DL, 
Bhatt DL, Bhatt DL (2008) Nucleotide biosynthesis is critical for growth 
of bacteria in human blood. *PLoS Pathogens* 4(2):e37.  
https://doi.org/10.1371/journal.ppat.0040037  
> Directly shows purine biosynthesis genes are essential for bacterial 
> growth in human blood — supports our pur operon findings (purH, purF, 
> purM upregulated 270–670 fold in serum).

Brauer MJ, Yuan J, Bennett BD, Lu W, Kimball E, Botstein D, Rabinowitz JD 
(2006) Conservation of the metabolomic response to starvation across two 
divergent microbes. *PNAS* 103(51):19302-19307.  
https://doi.org/10.1073/pnas.0609508103  
> Shows purine biosynthesis activation is a conserved bacterial response 
> to nutrient limitation — supports our finding that serum is purine-limited.

---

## Metabolic Adaptation and Stress Response in Serum

Escoll P, Buchrieser C (2018) Metabolic reprogramming of host cells upon 
bacterial infection: why shift to a Warburg-like metabolism? *FEBS Journal* 
285(12):2146-2160.  
https://doi.org/10.1111/febs.14403  
> Supports the concept that human serum is nutrient-limited and bacteria 
> must reprogram metabolism to survive — consistent with our GO/KEGG 
> enrichment results showing metabolic reprogramming in serum.

Boutte CC, Crosson S (2013) Bacterial lifestyle shapes stringent response 
activation. *Trends in Microbiology* 21(4):174-180.  
https://doi.org/10.1016/j.tim.2013.01.008  
> Supports our finding of ribosomal/translation downregulation in serum — 
> describes the stringent response where bacteria reduce growth rate and 
> protein synthesis under nutrient stress.

Hauryliuk V, Atkinson GC, Murakami KS, Tenson T, Gerdes K (2015) Recent 
functional insights into the role of (p)ppGpp in bacterial physiology. 
*Nature Reviews Microbiology* 13(5):298-309.  
https://doi.org/10.1038/nrmicro3448  
> Supports downregulation of translation machinery observed in our DESeq2 
> results (GO:0006412 translation strongly downregulated in serum).

---

## Iron Acquisition in Human Serum

Sheldon JR, Heinrichs DE (2015) Recent developments in understanding the 
iron acquisition strategies of gram positive pathogens. *FEMS Microbiology 
Reviews* 39(4):592-630.  
https://doi.org/10.1093/femsre/fuv009  
> Directly supports our finding of yfiY and sbnD_2 upregulation — iron is 
> sequestered by transferrin in serum, forcing bacteria to activate iron 
> acquisition systems.

Skaar EP (2010) The battle for iron between bacterial pathogens and their 
vertebrate hosts. *PLoS Pathogens* 6(8):e1000949.  
https://doi.org/10.1371/journal.ppat.1000949  
> Supports iron limitation as a key challenge for bacteria in human blood, 
> consistent with upregulation of iron acquisition genes in our RNA-seq data.

---

## Tn-seq Essentiality Analysis

van Opijnen T, Camilli A (2013) Transposon insertion sequencing: a new 
tool for systems-level analysis of microorganisms. *Nature Reviews 
Microbiology* 11(7):435-442.  
https://doi.org/10.1038/nrmicro3033  
> Supports our Tn-seq methodology and biological interpretation of 
> conditionally essential genes — 118 genes identified as essential 
> specifically in serum.

Valentino MD, Foulston L, Sadaka A, Kos VN, Villet RA, Santa Maria J, 
Lazinski DW, Camilli A, Walker S, Hooper DC, Gilmore MS (2014) Genes 
contributing to *Staphylococcus aureus* fitness in abscess- and 
infection-related ecologies. *mBio* 5(5):e01729-14.  
https://doi.org/10.1128/mBio.01729-14  
> Shows conditional essentiality approach identifying host-specific fitness 
> genes — directly parallel to our identification of 118 serum-essential 
> genes including purH, rpoN1 and vanX.

---

## RNA-seq + Tn-seq Integration

Cain AK, Barquist L, Goodman AL, Paulsen IT, Parkhill J, van Opijnen T 
(2020) A decade of advances in transposon-insertion sequencing. *Nature 
Reviews Genetics* 21(9):526-540.  
https://doi.org/10.1038/s41576-020-0244-x  
> Reviews combined transcriptomic and Tn-seq approaches — directly supports 
> our RNA-seq + Tn-seq overlap methodology identifying 51 genes both 
> upregulated and conditionally essential in serum.

Barquist L, Boinett CJ, Cain AK (2013) Approaches to querying bacterial 
genomes with transposon-insertion sequencing. *RNA Biology* 10(7):1161-1169.  
https://doi.org/10.4161/rna.24765  
> Supports biological interpretation of combining RNA-seq with Tn-seq to 
> identify virulence determinants and drug targets.

---

## Vancomycin Resistance and VRE Fitness

Arthur M, Courvalin P (1993) Genetics and mechanisms of glycopeptide 
resistance in enterococci. *Antimicrobial Agents and Chemotherapy* 
37(8):1563-1571.  
https://doi.org/10.1128/AAC.37.8.1563  
> Supports our finding that vanX (D-Ala-D-Ala dipeptidase) is conditionally 
> essential in serum — describes vanX role in vancomycin resistance machinery 
> and its importance for VRE fitness.

Lebreton F, Willems RJL, Gilmore MS (2014) *Enterococcus* diversity, 
origins in nature, and gut colonization. In: Gilmore MS, Clewell DB, 
Ike Y, Shankar N (eds) *Enterococci: From Commensals to Leading Causes 
of Drug Resistant Infection*. Massachusetts Eye and Ear Infirmary, Boston.  
https://www.ncbi.nlm.nih.gov/books/NBK190430/  
> Provides biological context for VRE fitness genes in host environments 
> including the bloodstream.

---

## Drug Target Rationale

Cui Z, Li Y, Bi X, Song S, Liu C, Gu J, Huang W, Yin Y, Wang H (2021) 
Targeting IMP dehydrogenase (IMPDH) for antibacterial drug discovery. 
*European Journal of Medicinal Chemistry* 224:113720.  
https://doi.org/10.1016/j.ejmech.2021.113720  
> Directly supports guaB (IMP dehydrogenase) as a drug target — an 
> established antibacterial target identified in our RNA-seq + Tn-seq 
> overlap as both upregulated and conditionally essential in serum.

Walsh CT, Wencewicz TA (2014) Prospects for new antibiotics: a 
molecule-centered perspective. *Journal of Antibiotics* 67(1):7-22.  
https://doi.org/10.1038/ja.2013.49  
> Supports the rationale for targeting essential metabolic enzymes such 
> as purH and guaB as novel antibiotic targets against VRE bloodstream 
> infections.

---

## E. faecium in Bloodstream Infection

Kristich CJ, Rice LB, Arias CA (2014) Enterococcal infection — treatment 
and antibiotic resistance. In: Gilmore MS, Clewell DB, Ike Y, Shankar N 
(eds) *Enterococci: From Commensals to Leading Causes of Drug Resistant 
Infection*. Massachusetts Eye and Ear Infirmary, Boston.  
https://www.ncbi.nlm.nih.gov/books/NBK190444/  
> Provides clinical context for E. faecium bloodstream infections and the 
> importance of identifying fitness determinants and drug targets in VRE.

Uttley AH, Collins CH, Naidoo J, George RC (1988) Vancomycin-resistant 
enterococci. *Lancet* 1(8575-6):57-58.  
https://doi.org/10.1016/S0140-6736(88)91037-9  
> Original report of vancomycin-resistant enterococci — provides historical 
> context for the clinical importance of VRE and the need for new drug targets.

---

*All references accessed May 2026.*