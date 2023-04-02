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
 
Interestingly, the GSEA results for VTP vs control and VTP + TGF-β vs control + TGF-β are very similar. The similarity comes in the sense of the top enriched gene sets, the general order of the enriched gene sets, and the number of gene sets that are significantly enriched. This is likely due to the fact that the two sets of comparisons are very similar, and the only difference is the addition of TGF-β in the second set of comparisons. Therefore, the ranking from of the genes in the two sets of comparisons rather parallel. Since GSEA operates directly on the ranking of the genes without using the significance level of the differential expression analysis, it is expected that it is a lot more sensitive than ORA we have previously performed.

The following table shows the table of results for the enriched gene sets in the down-regulated genes:

| Term                                                                   | Size | ES        | NES       | NOM p-val | FDR q-val | Max Rank |
| ---------------------------------------------------------------------- | ---- | --------- | --------- | --------- | --------- | -------- |
| BETA1 INTEGRIN CELL SURFACE INTERACTIONS                               | 57   | \-0.7336  | \-2.57102 | 0         | 0         | 1538     |
| PID_INTEGRIN1_PATHWAY                                                  | 42   | \-0.74992 | \-2.53438 | 0         | 0         | 1241     |
| NON-INTEGRIN MEMBRANE-ECM INTERACTIONS                                 | 39   | \-0.76731 | \-2.48985 | 0         | 0         | 1142     |
| HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION                             | 145  | \-0.60435 | \-2.48929 | 0         | 0         | 2032     |
| COLLAGEN BIOSYNTHESIS AND MODIFYING ENZYMES                            | 50   | \-0.71775 | \-2.4871  | 0         | 0         | 2295     |
| ECM PROTEOGLYCANS                                                      | 36   | \-0.77228 | \-2.48509 | 0         | 0         | 1574     |
| COLLAGEN FORMATION                                                     | 66   | \-0.68458 | \-2.44806 | 0         | 0         | 2295     |
| BETA3 INTEGRIN CELL SURFACE INTERACTIONS                               | 37   | \-0.75668 | \-2.43864 | 0         | 0         | 1241     |
| POST-TRANSLATIONAL PROTEIN PHOSPHORYLATION                             | 69   | \-0.66043 | \-2.42836 | 0         | 0         | 1553     |
| EXTRACELLULAR MATRIX ORGANIZATION                                      | 123  | \-0.59439 | \-2.38904 | 0         | 0         | 2295     |
| EXTERNAL ENCAPSULATING STRUCTURE ORGANIZATION                          | 124  | \-0.59613 | \-2.37032 | 0         | 0         | 2214     |
| LAMININ INTERACTIONS                                                   | 21   | \-0.83222 | \-2.36968 | 0         | 0         | 850      |
| GLYCOPROTEIN BIOSYNTHETIC PROCESS                                      | 186  | \-0.55799 | \-2.36725 | 0         | 0         | 1931     |
| INTEGRIN CELL SURFACE INTERACTIONS                                     | 46   | \-0.69118 | \-2.35582 | 0         | 0         | 2364     |
| EXTRACELLULAR STRUCTURE ORGANIZATION                                   | 123  | \-0.59439 | \-2.34847 | 0         | 0         | 2295     |
| ELASTIC FIBRE FORMATION                                                | 35   | \-0.74717 | \-2.34602 | 0         | 0         | 1677     |
| REGULATION OF IGF ACTIVITY BY IGFBP                                    | 76   | \-0.62527 | \-2.30256 | 0         | 0         | 1553     |
| PID_INTEGRIN3_PATHWAY                                                  | 30   | \-0.74304 | \-2.29274 | 0         | 0         | 1241     |
| REGULATION OF EXTRACELLULAR MATRIX ORGANIZATION                        | 43   | \-0.69913 | \-2.2841  | 0         | 0         | 917      |
| MIRNA TARGETS IN ECM AND MEMBRANE RECEPTORS                            | 15   | \-0.86667 | \-2.28224 | 0         | 0         | 1531     |
| COLLAGEN CHAIN TRIMERIZATION                                           | 29   | \-0.74648 | \-2.28144 | 0         | 0         | 2295     |
| POSITIVE REGULATION OF PATHWAY-RESTRICTED SMAD PROTEIN PHOSPHORYLATION | 31   | \-0.74035 | \-2.26782 | 0         | 0         | 1703     |
| ASSEMBLY OF COLLAGEN FIBRILS AND OTHER MULTIMERIC STRUCTURES           | 42   | \-0.68625 | \-2.2589  | 0         | 0         | 2295     |
| PROTEOGLYCAN METABOLIC PROCESS                                         | 47   | \-0.6591  | \-2.25633 | 0         | 0         | 1350     |
| CELL ADHESION MEDIATED BY INTEGRIN                                     | 21   | \-0.79009 | \-2.25139 | 0         | 0         | 1175     |
| IMPORT INTO CELL                                                       | 85   | \-0.5988  | \-2.23937 | 0         | 5.45E-05  | 2555     |
| PROTEIN GLYCOSYLATION                                                  | 146  | \-0.53746 | \-2.22627 | 0         | 5.25E-05  | 1931     |
| TYPE I COLLAGEN SYNTHESIS IN THE CONTEXT OF OSTEOGENESIS IMPERFECTA    | 24   | \-0.75376 | \-2.20925 | 0         | 1.01E-04  | 1585     |
| IMPORT ACROSS PLASMA MEMBRANE                                          | 70   | \-0.60472 | \-2.2068  | 0         | 9.79E-05  | 2555     |
| MUCOPOLYSACCHARIDE METABOLIC PROCESS                                   | 46   | \-0.65356 | \-2.18917 | 0         | 2.82E-04  | 2804     |

Many of the enriched terms are also consistent with the ORA result in the absence of VTP.

### Network Analysis

The network analysis was performed solely on the GSEA result showing the enriched terms for the effect of VTP without the presence of TGFB1. This is because the two GSEA results are very similar and performing network analysis on both will not provide more insights into the mechanism of VTP.

Network analysis was performed manually using Cytoscape 3.9.1 with the EnrichmentMap pipeline. 

> Again, we performed network analysis manually instead of using the `RCy3` package because the R is running inside the Docker container and the Cytoscape is running on the host machine. The `RCy3` package is not able to connect to the Cytoscape running on the host machine. It is possible to run R outside of Docker and connect to the Cytoscape, but we have also encountered the problems described later due to syntax. Thus, we decided to perform the network analysis manually.

#### Network Construction

We used the EnrichmentMap app in Cytoscape to scan the folder of GSEA results to generate the network. The folder scanned is `./Data/VTPControlPreranked`

The other parameters have been automatically parsed and are listed as follows:

- **Analysis Type:** GSEA
- **Enrichments Pos:** gsea_report_for_na_pos_1680148985575.tsv
- **Enrichments Neg:** gsea_report_for_na_neg_1680148985575.tsv
- **GMT:** Human_GOBP_AllPathways_no_GO_iea_March_02_2023_symbol.gmt
- **Ranks:** ranked_gene_list_na_pos_versus_na_neg_1680148985575.tsv (This is the same as the rank file we previously generated for running GSEA)
- **Expression:** vtp_ctrl.rnk

For expression used in the network analysis, are not interested in knowing the absolute expression level of the genes, but rather the relative expression level of the genes. Therefore, we used the rank file generated from the `vtp_ctrl.rnk` file, which shows the rank of the genes corresponding to the up- or down-regulation of the genes.

For classes, we do not specify this value. Additionally, we define `na_pos` as `VTP` group and `na_neg` as `Control` group.

For the tuning parameters of the network, we use the following values:

- **Filter genes by expression:** True, this allows us to exclude genes that are not expressed in our dataset.
- **FDR q-value cutoff:** 0.05. While in the GSEA analysis we consider a gene set to be significantly enriched if the FDR q-value is less than 0.25, this is rather a high threshold for false positives. Therefore, we use a relatively more stringent threshold of 0.05 for the network analysis. At this threshold, there are 248 gene sets that are significantly enriched. Using this threshold allows us to build a robust network but at the same time having sufficient number of gene sets (nodes) to extract common themes from the pathways.
- **Network connectivity cutoff:** 0.375. Here we use a combination of Jaccard and Overlap statistic to build the first snapshot of the network.

We tried the following command to build the network from R:

```{r message = FALSE, tidy=TRUE, warning=FALSE, eval=FALSE}
# Define parameters for EnrichmentMap network construction

# Thresholds for gene set nodes
pval_threshold <- 1
qval_threshold <- 0.05
# Thresholds for edges
cutoff <- 0.375   # default for combined similarity score with Jaccard + Overlap
metric <- "COMBINED"
# Network parameters
network_name <- "VTP_ctrl_network"
gsea_result <- "./Data/VTPControl/edb/"
gsea_result_file <- file.path(gsea_result, "results.edb")
gsea_rank_file <- file.path(gsea_result, "vtp_ctrl.rnk")
```

```{r message = FALSE, tidy=TRUE, warning=FALSE, eval=FALSE}
# Build the command for network construction
cmd <- paste('enrichmentmap build analysisType="gsea"',
             'gmtFile=', gsea_gmt,
             'pvalue=', pval_threshold,
             'qvalue=', qval_threshold,
             'similarityCutoff=', cutoff,
             'coefficients=', metric,
             'ranksDataset1=', gsea_rank_file,
             'enrichmentDataset1=', gsea_result_file,
             'filterByExpressions=true',
             'expressionDataset1=', gsea_rank_file,
             sep = " ")
```
```{r message = FALSE, tidy=TRUE, warning=FALSE, eval=FALSE}
# Run the command
Cyto_response <- RCy3::commandsGET(cmd)
```

However, we obtain the following error: `Error: can't find argument 'enrichmentDataset1`. We are not sure why this error occurs since we followed the syntax listed by the authors of EnrichmentMap [here](https://baderlab.github.io/Cytoscape_workflows/EnrichmentMapPipeline/Protocol2_createEM.html#28_Create_an_Enrichment_map). Therefore, we manually build the network using the EnrichmentMap app in Cytoscape.

#### Network Clarification

Upon creation of the initial network, we have noticed that there are many gene sets nodes that are not connected with the others, and many gene sets nodes tend to be less related to fibrosis. Therefore, we increased the limit of q value cutoff to 0.01 as suggested by the authors of EnrichmentMap [here](https://www.nature.com/articles/s41596-018-0103-9). 

We used a Prefused Force Directed Layout to visualize the network based on similarity coefficient. The network is shown below separately for up- and down-regulated pathways.

Upregualted network:

![](https://github.com/bcb420-2023/Jielin_Yang/raw/main/images/upreg_networkl.png)

Downregulated network:

![](https://github.com/bcb420-2023/Jielin_Yang/raw/main/images/downreg_networkl.png)

Manual adjustment of the network was performed to reduce the overlap of the nodes and to make the network more readable. The final network is shown below.

#### Defining the major biological themes

Based on the topology defined earlier, we can identify the major biological themes in the network. To this end, we used the `AutoAnnotate` plugin in Cytoscape to defined the clusters of the network and annotate semantic terms to the clusters. Here, we used the default parameters for the `AutoAnnotate` plugin, expect we allow the program to automatically layout the clusters to reduce overlap.

The clusters are shown below.

![](https://github.com/bcb420-2023/Jielin_Yang/raw/main/images/all.png)

#### Collapse theme network

To better visualize the relationship between the themes, we collapsed the network based on the clusters defined earlier. Again, we use the `AutoAnnotate` plugin to collapse the network. This done by selecting `Collapse All` in the `AutoAnnotate` menu under the control panel.

The following are the parameters used to annotate the collapsed network:

- Layout: CoSE (Compound Spring Embedder)
- Color: phenotype (red: upregulated, blue: downregulated)
- Size: Number of gene sets in the cluster

![](https://github.com/bcb420-2023/Jielin_Yang/raw/main/images/collapsed.png)

# Dark Matter

## Genes with no Annotation

The following is a list of genes that are significantly upregulated in the VTP group but have no annotation any database.

```
SPRYD3
ERV3-1
PALMD
C7orf50
C19orf48
AL354740
RMRP
REX1BD
PAQR4
PTRH1
SMIM29
PPDPF
EML2-AS1
FAM43A
AC009133
VWA5B2
ASMTL
LINC01605
C9orf16
PRADC1
C9orf116
SPATA2L
MROH1
LENG9
SCAND1
RAB11B-AS1
TMA7
C8orf31
C12orf43
WDR13
C1orf35
C4orf48
ADCK5
AC090877
MARCHF10
SNX21
FAM98C
RPS6KL1
LRRC2
C12orf10
PSMG4
SLC9A3R2
SCRN2
AC073611
ZNF511
R3HCC1
INAFM1
ZNF428
SMIM10L1
DNTTIP1
AC055839
R3HDM4
ATXN7L1
C6orf47
EVA1B
TGFBR3L
TRIM52-AS1
HEMK1
EFCAB11
YDJC
DANCR
GPANK1
PLEKHM1P1
BCYRN1
FAM174C
C11orf68
SPRYD7
FAM149A
COMTD1
MYEOV
CYHR1
PMS2P1
EVA1C
SLIRP
AC080112
C16orf58
CCDC159
TMEM160
C12orf45
HDDC3
AC008124
SPAG7
SMIM4
WDR25
```
We tried to perform another ORA on these genes, while including GO terms with IEA evidence. However, we did not find any significant GO terms. The following is the result of the ORA.

![](https://github.com/bcb420-2023/Jielin_Yang/raw/main/images/ORA_upreg_no_anno.png)

Similarly, we have obtained the list of genes that are significantly downregulated in the VTP group but have no annotation any database.

```
ARL10
WFDC21P
PCNX1
RNF145
FAM234B
SUSD1
GPR180
FGFR1OP
TXNDC16
ATRN
TMEM159
TMEM168
KIAA1109
TMEM184C
CARMN
TMEM68
LINC02210
RFTN2
CLDND1
MIR210HG
TMEM245
MFSD14B
NXPE3
NEMP2
TMEM181
AC005670
CLHC1
PABPC4L
PINK1-AS
PHTF1
SLC35E1
FNDC1
LINC01503
ANKRD37
LMLN
KCTD9
TMEM260
LRRC42
```

Again, the ORA for downregulated genes with no annotation did not yield any significant terms. The following is the result of the ORA.

![](https://github.com/bcb420-2023/Jielin_Yang/raw/main/images/ORA_downreg_no_anno.png)


## Conclusion




## Outlook




## References
Garoffolo G, Casaburo M, Amadeo F, et al. Reduction of cardiac fibrosis by interference with YAP-dependent transactivation. Circulation Research. 2022;131(3):239-257.


