## Input data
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

## Database
### There are so many different categories.. Which ones do you recommend to use?