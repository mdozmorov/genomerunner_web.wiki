The database structure is organized to maximally simplify navigation and selection cell type-specific (categories of) regulatory datasets.

The [ENCODE data](http://hgdownload.cse.ucsc.edu/goldenPath/hg19/encodeDCC/) is organized using `[category]/([subcategory])/[tier]` schema.
- The **DNase**, **Histone**, **TFBS_cellspecific** categories contain corresponding cell type-specific regulatory data. The **TFBS_combined** category contains the non-cell type-specific [summary of binding of 161 transcription factors](https://genome.ucsc.edu/cgi-bin/hgTables?db=hg19&hgta_group=regulation&hgta_track=wgEncodeRegTfbsClusteredV3&hgta_table=wgEncodeRegTfbsClusteredV2&hgta_doSchema=describe+table+schema). The [**chromStates**](ENCODE chromStates) category contains cell type-specific chromatin states obtained using different methods.
- The `tier` system reflects [cell type specificity and quality](ENCODE cell types) of the data.

The [Roadmap Epigenomics data](http://egg2.wustl.edu/roadmap/web_portal/index.html) follows the `[category]/[cell/tissue type]` schema. The `cell/tissue type` system organizes data derived from [general anatomical categories](Roadmap cell types).