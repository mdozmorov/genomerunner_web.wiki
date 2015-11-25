As genome research historically focuses on regions encoding for genes, one of the most pertinent questions is - "Are my SNPs enriched in genes? What class of genes?". Answering this question may help to better understand how SNPs may affect genomic information encoding for a specific class of genes.

[BioMart](http://www.ensembl.org/biomart/martview/) provides genomic coordinates of 29 classes of genes and transcripts, ranging from "protein coding" genes to more specific classes, e.g., non-coding "snoRNA" (see [What do the different biotypes in Ensembl mean?](http://www.ensembl.org/Help/Faq?id=468)). Enrichment of SNPs in one or several classes may suggest the regulatory burden of SNPs alters expression of genes/transcripts from these classes.

| Classes of gene          | Count |
|--------------------------|-------|
| protein_coding           | 22191 |
| pseudogene               | 14027 |
| lincRNA                  | 7273  |
| antisense                | 5342  |
| miRNA                    | 3162  |
| misc_RNA                 | 2033  |
| snRNA                    | 1983  |
| snoRNA                   | 1494  |
| rRNA                     | 766   |
| sense_intronic           | 753   |
| processed_transcript     | 585   |
| sense_overlapping        | 202   |
| IG_V_pseudogene          | 187   |
| IG_V_gene                | 138   |
| TR_V_gene                | 97    |
| TR_J_gene                | 74    |
| polymorphic_pseudogene   | 45    |
| IG_D_gene                | 37    |
| TR_V_pseudogene          | 27    |
| Mt_tRNA                  | 22    |
| 3prime_overlapping_ncrna | 21    |
| IG_J_gene                | 18    |
| IG_C_gene                | 16    |
| IG_C_pseudogene          | 9     |
| TR_C_gene                | 5     |
| TR_J_pseudogene          | 4     |
| IG_J_pseudogene          | 3     |
| TR_D_gene                | 3     |
| Mt_rRNA                  | 2     |

Extraction of genomic coordinates for class-specific genes was done with the help of [annotables](https://github.com/stephenturner/annotables) package, and the (grch37_to_bed.R)[https://github.com/mdozmorov/annotables/blob/master/R/grch37_to_BED.R] script.

Note this analysis is different from simple annotation of each SNP by overlapping genes, for which there are multiple tools available, e.g., [Annovar](http://annovar.openbioinformatics.org/en/latest/).
