Besides volumes of regulatory/epigenomic data, there are many other datasets that may be useful to test specific biological questions. Such datasets may not fit within the systematic schema of GenomeRunner, and are handled separately (see [Makefile](https://github.com/mdozmorov/genome_runner/blob/shiny/db/Makefile))

We put several databases accessible through the checkboxes on the front page. Their description, and potential use, is shown in the table.

| Genome annotation category | Description                                                                                             | Experimental question: Are the SNPs of interest...                                            |
|----------------------------|---------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| coriellVariants            | Coriell Cell Line Copy Number Variants, split by cell types                                             | ... enriched in CNVs, and in which cell type?                                                 |
| CpG-xxx                    | [Model-based CpG islands](http://rafalab.jhsph.edu/CGI/)                                                | … enriched in CpG sites?                                                                      |
| dgvVariants                | Database of Genomic Variants: Structural Variation (CNV, Inversion, In/del), split by variant type      | ... enriched in CNVs, or other types of structural variations?                                |
| GERP-xxx                   | [Genomic Evolutionary Rate Profiling elements](http://mendel.stanford.edu/SidowLab/downloads/gerp/)     | ... enriched in evolutionary constrained regions?                                             |
| gwasCatalog                | NHGRI Catalog of Published Genome-Wide Association Studies, split by disease/trait types                | ... enriched in known disease-specific SNPs?                                                  |
| knownAlt                   | Alternative Splicing, Alternative Promoter and Similar Events in UCSC Genes, split by splicing type     | ... potentially disrupt a specific type of alternative spliced regions?                       |
| ncRNAs                     | C/D and H/ACA Box snoRNAs, scaRNAs, and microRNAs from snoRNABase and miRBase, split by ncRNA type      | ... associated with a class of non-coding elements?                                           |
| repeats                    | Repeating Elements by RepeatMasker, split by repeat class                                               | ... enriched in regions of low complexity, and in which type?                                 |
| super_enhancers            | Super-enhancers in the control of cell identity and disease. [Article](https://www.ncbi.nlm.nih.gov/pubmed/24119843)                           | ... enriched in cell type-specific super-enhancer regions?                                    |
| tfbsEncode                 | Transcription Factor ChIP-seq Clusters V3 (161 targets, 189 antibodies) from ENCODE, split by TFBS name | ... potentially disrupt a specific experimentally defined transcription factor binding site?  |
| tfbsConserved              | HMR Conserved Transcription Factor Binding Sites, split by TFBS name                                    | ... potentially disrupt a specific computationally defined transcription factor binding site? |
| UCNEs                      | UltraConserved Noncoding Elements from the [UCNE base](http://ccg.vital-it.ch/UCNEbase/)                | ... potentially disrupt ultra conserved elements | 
| VMRs                       | Variably Methylated Regions (VMRs) and CpG sites (CpGs) [Article](https://www.ncbi.nlm.nih.gov/pubmed/26888867) | ... potentially alter regions/CpGs variably methylated across normal tissues, hence, affecting cell/tissue identity? |


Please, request any other genome annotation data you'd like to have
