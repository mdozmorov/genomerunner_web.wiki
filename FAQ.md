## Input data (Step 1)
### Are there any restrictions on the number of SNPs that can be analyzed?
You need to have at least 5 SNPs to run GenomeRunner analyses. There is no hard-coded upper limit, but we do not recommend analyzing more than 10,000 SNPs per set.
### Do you have a preference for data submission, whether to submit rsIDs or genomic coordinates?
No. Submitting rsIDs ensures they will be automatically mapped to the correct genomic coordinates of rsIDs in the background file (Step 2). As such, submitting rsIDs will less likely to generate warnings that some SNPs are not a part of the background. Submitting genomic coordinates requires tighter control that the genomic locations of SNPs they represent also exist in the background file.
### I got "WARNING XX out of YY ZZ.bed.gz SNPs are not a part of the background. P-value are unreliable." How bad is it?
The background is used to estimate regulatory associations with the help of [hypergeometric distribution](https://en.wikipedia.org/wiki/Hypergeometric_distribution#Application_and_example). Therefore, GenomeRunner requires all SNPs in a set to come from the background, to estimate the probability of them being enriched in a regulatory feature. If some SNPs are not a part of the background, the p-values will still be calculated but will be unreliable. Bottom line - it is generally safe to ignore this warning for the first estimation of potential enrichments, but do not use these p-values in publications.
### I submitted my files, but the run crashed!
Check if the data are [formatted correctly](https://github.com/mdozmorov/genomerunner_web/wiki/Input-data-format). Check if the file names do not contain special characters or extra dots. Check if the start coordinates are smaller than the end coordinates.
### Can I analyze genomic variants other than SNPs? E.g, InDels, copy number variations? Promoters of genes?
Yes. You need to provide genomic coordinates of the regions of interest, ensuring that the end coordinates is large than the start coordinates. You also need to provide genomic coordinates of all regions as a background. Note that presently GenomeRunner does not have an option to specify the % of overlap to count region-regulatory features associations - a region is considered to be associated with a regulatory feature if it overlaps it at least 1bp. This dictates how the p-values are calculated, and will be better modeled in future releases.

## Background (Step 2)
### Why do I need to pay attention to the background?
The genome structure is huge and not random. The locations of SNPs are influenced by a variety of factors, from replication time, sequence conservation, CpG context to the presence of DNAse hypersensitive sites. Therefore, to estimate whether the SNPs of interest are enriched in a regulatory feature, we need to estimate the SNPs-regulatory feature associations across the whole spectrum of known SNP locations, which we need to specify in the background. Using whole genome as a background will produce overly optimistic enriched associations.

## Database (Step 3)
### There are so many different categories.. Which ones do you recommend to use?
- Use ENCODE categories if you work with cancer phenotypes;
- Use Roadmap categories if you work with normal phenotypes;
- Select proper [ENCODE](https://github.com/mdozmorov/genomerunner_web/wiki/ENCODE-cell-types) or [Roadmap](https://github.com/mdozmorov/genomerunner_web/wiki/Roadmap-cell-types) cell/tissue types, if a focused cell type-specific analysis is needed;
- Only the ENCODE and Cistrome data contain transcription factor binding sites.

Generally, one would do several runs selecting:
- 'ENCODE/TFBS_clustered' category - to understand which transcription factor binding sites (non-cell type-specific) are enriched in the SNPs of interest;
- 'ENCODE/TFBS_cellspecific' category, or subcategories - to focus on cell type-specific transcription factor binding sites;
- 'ENCODE or Roadmap/chromStates' - to understand general regulatory context enriched in the SNPs of interest. Different [ENCODE](https://github.com/mdozmorov/genomerunner_web/wiki/ENCODE-chromStates)/[Roadmap](https://github.com/mdozmorov/genomerunner_web/wiki/Roadmap-chromStates) subcategories provide slightly different chromatin states obtained using different methods - start with any;
- 'ENCODE of Roadmap/Histone' - for advanced understanding of cell type-specific [histone modification marks](https://github.com/mdozmorov/genomerunner_web/wiki/Histone-marks)
### Can't I just select all data and start one big run?
You can, but it will likely clog the server, crash other runs and, if finished, will make the interpretation unwieldy. Therefore, we recommend to run several runs using categories of regulatory features.

## Misc
### Why did you hide the annotation analysis checkbox in the 'Advanced settings'? IMHO, it's the most useful analysis
There are tons of other SNP annotation tools, from [RegulomeDB](http://www.regulomedb.org/) to [Annovar](http://annovar.openbioinformatics.org/en/latest/). Therefore, we do not emphasize this analysis, and encourage the users to explore the value of other analyses
### GenomeRunner is slow!
Sorry, we don't have the [Titan](https://en.wikipedia.org/wiki/Titan_(supercomputer)) to run GenomeRunner. Please, split your run into smaller parts.
### There is a bug!
Please, let know at mikhail dot dozmorov at gmail dot com.