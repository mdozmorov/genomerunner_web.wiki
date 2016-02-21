The enrichment p-values may be calculated using three statistical tests: Chi-square test (default), Binomial test, and Monte Carlo simulations. All tests are two-tailed, i.e., we calculate statistically significant enrichments, or depletions. The Chi-square and Binomial tests are the most computationally efficient. The Monte Carlo simulations are highly computationally intensive.

It is highly recommended to use the Chi-square or Binomial tests. The enrichment p-values produced by any test are comparable. 

Given the large number of regulatory/epigenomic datasets, it is easy to clog the server by selecting all ~20K datasets for the enrichment analysis. Therefore, we currently impose limits on the number of sets of SNPs of interest (Step 1) and the number of regulatory/epigenomic datasets (Step 3).
- For the Chi-square and the Binomial tests:
    - No more than 50 sets of SNPs of interest (50 individual files)
    - No more than 1000 regulatory/epigenomic datasets
- For the Monte Carlo simulations:
    - No more than 5 sets of SNPs of interest (5 individual files)
    - No more than 200 regulatory/epigenomic datasets

The command line version of GenomeRunner does not have these restrictions. Please, be considerate when submitting your analyses.