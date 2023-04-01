## Objectives
* Perform non-threshold-based Gene Set Enrichment Analysis (GSEA) based on the differential gene expression analysis results from Assignment 2.
* Using network analysis, identify the most important genes and pathways in antifibrosis treatments.

## Time management
**Time estimated**: 12 hrs, **taken**:  hrs.

**Start date**: 2023-03-29, **End date** 2023-04-.

***

## Resources
This journal page documents the progress of assignment 3 on an ongoing basis.
The process is documented in the following journal pages and the R Notebook:

- [Journal](https://github.com/bcb420-2023/Jielin_Yang/wiki/Gene-Set-Enrichment-and-Network-Analysis)
- [R Notebook](https://github.com/bcb420-2023/Jielin_Yang/blob/main/A3_Jielin_Yang.Rmd)


Previously, we have completed two additional stages of the analysis, which are linked as follows:

### Dataset Cleaning and Identifier Mapping

- [Journal](https://github.com/bcb420-2023/Jielin_Yang/wiki/Dataset-Cleaning-and-Identifier-Mapping)
- [Report](https://github.com/bcb420-2023/Jielin_Yang/blob/main/Dataset%20selection%20and%20initial%20processing/Assignment_1_Data_cleaning_and_identifier_mapping.html)

### Differential Gene Expression Analysis and Preliminary ORA

- [Journal](https://github.com/bcb420-2023/Jielin_Yang/wiki/Differential-Gene-Expression-Analysis-and-Preliminary-ORA)
- [Report](https://github.com/bcb420-2023/Jielin_Yang/blob/main/A2_Jielin_Yang.html)


### Software and Packages
- RStudio and base environment under docker image `risserlin/bcb420-base-image` (see [here](https://hub.docker.com/r/risserlin/bcb420-base-image))
- Additional required packages have been checked into the R Notebook for successful compilation.

Additionally, we require the GSEA software and the Cytoscape software (with EnrichmentMap pipeline) to perform gene set enrichment analysis and network analysis.

## Procedure and Results

### Gene Set Enrichment Analysis

The aim of the study is to evaluate the effect of VTP treatment on the expression of genes related to cardiac fibrosis. We have previously performed threshold over representation analysis on two sets of comparisons, i.e., VTP vs control and VTP + TGF-β vs control + TGF-β. Here, we will perform GSEA on the same two sets of comparisons.

> GSEA was performed manually on the Windows platform using the GSEA software. The GSEA software can be downloaded [here](https://www.gsea-msigdb.org/gsea/index.jsp). While there are methods available to integrate GSEA into R, running R in docker via Windows Subsystem for Linux (WSL) does not seem to be able to connect GSEA to R. Hence, we have decided to perform GSEA manually.

#### VTP vs control

The following illustrate the specific parameters used for GSEA:

- **Software:** GSEA 4.3.2
- **Ranked gene list:** vtp_ctrl.rnk, available [here](https://github.com/bcb420-2023/Jielin_Yang/blob/main/Data/vtp_ctrl.rnk)
- **Gene set library:** Human_GOBP_AllPathways_no_GO_iea_March_02_2023_symbol.gmt, available [here](http://download.baderlab.org/EM_Genesets/March_02_2023/Human/symbol/)
- **Analysis type:** GSEAPreranked
- **Permutation type:** gene set (which is now default for GSEAPreranked)
- **Number of permutations:** 1000
- **Max size:** 200
- **Min size:** 15

> Error: when we import the GSEA results, which are a series of tsv files that contains the gene sets as well as the enrichment scores and p-values associated with then, R cannot successfully import the data. It reports that certain lines has the incorrect number of columns. However, the TSV file itself is correct, which means that it is likely an encoding issue with certain white space characters in the file. This problem is resolved when we used the following argument `read.table(fill = TRUE)`, but it results in multiple lines having filling of data and misalignment of multiple columns. Hence, we used Microsoft Excel to parse the file into a data frame, and convert it into a csv file. Changing the delimiter to a comma allowed us to resolve the issue. R can then successfully import the data.



#### VTP + TGF-β vs control + TGF-β

The following illustrate the specific parameters used for GSEA:

- **Ranked gene list:** vtp_tgf.rnk, available [here](https://github.com/bcb420-2023/Jielin_Yang/blob/main/Data/vtp_tgf.rnk)
- **Gene set library:** Human_GOBP_AllPathways_no_GO_iea_March_02_2023_symbol.gmt, available [here](http://download.baderlab.org/EM_Genesets/March_02_2023/Human/symbol/)
- **Analysis type:** GSEAPreranked
- **Permutation type:** gene set (which is now default for GSEAPreranked)
- **Number of permutations:** 1000
- **Max size:** 200
- **Min size:** 15








## Conclusion




## Outlook




## References
Garoffolo G, Casaburo M, Amadeo F, et al. Reduction of cardiac fibrosis by interference with YAP-dependent transactivation. Circulation Research. 2022;131(3):239-257.


