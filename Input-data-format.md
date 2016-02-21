GenomeRunner accepts SNPs data either as a list of rsIDs, or genomic coordinates in [BED format](https://www.genome.ucsc.edu/FAQ/FAQformat.html#format1). The data can be either copy-pasted (single SNP set analysis), or uploaded as separate files (multiple SNP sets analysis).

#### Note
* Do not use spaces, special characters and extra commas/dots in the file names (use [sqzspaces.sh](https://gist.github.com/mdozmorov/a356ba3e64b6791f9b3b), [sqzsinglequotes.sh](https://gist.github.com/mdozmorov/6c5849dbd206786a9b6e) to rename files _en masse_);
* Make the file names distinct (no duplicated file names).

Example of rsIDs (see [full example](https://gist.github.com/mdozmorov/be06343d12f7d331135b)):

    rs2205960
    rs7068839
    rs7069142
    rs1913517
    rs6537583
    rs12357548
    rs12355313
    rs4948496
    rs6479781
    rs10821949

#### Note
* Do not use IDs other than rsIDs.

Example of data in [BED format](https://www.genome.ucsc.edu/FAQ/FAQformat.html#format1), i.e., tab-separated chromosome, start and end coordinates, and, optionally, name, score and strand columns (see [full example](https://gist.github.com/mdozmorov/5f96c3b425acd1097c5b)):

    chr1	173191474	173191475	rs2205960
    chr10	50110014	50110015	rs7068839
    chr10	50110231	50110232	rs7069142
    chr10	50119053	50119054	rs1913517
    chr10	50120706	50120707	rs6537583
    chr10	63803471	63803472	rs12357548
    chr10	63805375	63805376	rs12355313
    chr10	63805616	63805617	rs4948496
    chr10	63805734	63805735	rs6479781
    chr10	63811677	63811678	rs10821949

#### Note
* Ensure end coordinates equal to start coordinates + 1 (use [sqzchromosomes.sh](https://gist.github.com/mdozmorov/7e29663bd2e603c53319) to amend);
* Avoid non-standard chromosome names, i.e., 'chr6_xyz_hapX', 'chr1_gl000xyz_random', 'chrUn_gl000xyz' (use [sqzchromosomes.sh](https://gist.github.com/mdozmorov/7e29663bd2e603c53319) to remove them);
* Do not include header or comment lines.

To get more individual disease- or trait-specific sets of SNPs, explore [https://github.com/mdozmorov/gwas2bed](https://github.com/mdozmorov/gwas2bed) git repository. See BED file example [systemic_lupus_erythematosus.bed](https://github.com/mdozmorov/gwas2bed/blob/master/gwasCatalog/bed/more15/systemic_lupus_erythematosus.bed).