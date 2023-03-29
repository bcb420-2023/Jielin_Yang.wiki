## Objectives
* Perform differential gene expression analysis comparing the addition of VTP to control with and without the presence of TGF-β1.
* Perform threshold over-representation analysis (ORA) to identify enriched pathways in the differentially expressed genes.

## Time management
**Time estimated**: 12 hrs, **taken**: 12 hrs.

**Start date**: 2023-03-05, **End date** 2023-03-13.

***

## Resources
This journal page documents the progress of assignment 2 in the ongoing basis.
The process is documented in the following journal pages and the R Notebook:

### Dataset Selection:
Journal page:
[3.3 Assignment 2 - Differential Gene Expression Analysis and Preliminary ORA](https://github.com/bcb420-2023/Jielin_Yang/wiki/Differential-Gene-Expression-Analysis-and-Preliminary-ORA)

R Notebook:
[A2_Jielin_Yang.Rmd](https://github.com/bcb420-2023/Jielin_Yang/blob/main/A2_Jielin_Yang.Rmd)


### Dataset Cleaning and Identifier Mapping

The current work is a subsequent work following the initial dataset cleaning and identifier mapping, which has created a data matrix
with filtered gene expression data and genes identified with HGNC symbols. The progress of the previous work can be found:

- [Journal](https://github.com/bcb420-2023/Jielin_Yang/wiki/Dataset-Cleaning-and-Identifier-Mapping)
- [Report](https://github.com/bcb420-2023/Jielin_Yang/blob/main/Dataset%20selection%20and%20initial%20processing/Assignment_1_Data_cleaning_and_identifier_mapping.html)

### Differential Gene Expression Analysis and Preliminary ORA

The current journal page documents progress consistent with assignment 2: Differential Gene Expression Analysis and Preliminary ORA, where
the R notebook is linked as follows.

### Software and Packages
- RStudio and base environment under docker image `risserlin/bcb420-base-image` (see [here](https://hub.docker.com/r/risserlin/bcb420-base-image))

## Procedure and Results

### Data import

In assignment 1, we have performed data filtering and normalization from the raw counts. In addition, we have also exported the processed data
into a csv file that can be imported for the current assignment. However, in the last assignment, we use the following code to export the data:

```{r}
# Use edgeR to convert the DGEList object to a matrix of normalized counts
expr_norm_matrix <- edgeR::as.matrix.DGEList(expr_dge)

# Save the normalized data as a csv file
write.csv(expr_norm_matrix, file = "./Data/expr_norm_counts.csv", row.names = TRUE)
```

Using the code above, we are converting the DGEList object to a matrix of normalized counts. However, the DGElist object stores the raw counts as
a dataframe and the normalization factor as a separate vector. Since we employed the Trimmed Mean of M values (TMM) as the normalization method,
it performs normalization on the library size, instead of the counts itself. Therefore, the data exported from the DGEList object is filtered
counts. This have been verified by the following code:

```{r}
> raw <- read.csv("./Data/raw_counts_filtered_translated.csv", header = TRUE, row.names = 1)
> any(raw != counts)
[1] FALSE
```

Instead, the use of raw counts, instead of counts per million (CPM) values calculated based on the normalized library size, in turn provide higher
flexibility for downstream analysis. This is also important as differential gene expression analysis using the `edgeR` package requires the
use of a DGEList object, rather than a matrix of CPM values. Therefore, we imported the raw counts data from the csv file exported in assignment 1, using which we created a DGEList object object and calculate the normalization factor as well as dispersion.

### Heatmap for all genes

#### Color palette

We created a heatmap for all genes in the dataset to explore expression patterns across the samples. Since there are 24 samples in total, the
use of annotation bar is important for clear visualization of the clustering of the map. We decided to use the heatmap in conjunction with
the MDS plot to assess variable that likely contributes to the variation between samples. Therefore, we used the annotation bar to indicate
treatment conditions of each sample and the original cardiosphere-derived primitive cardiac stromal cells (cSt-Cs) cultures used for each of the
treatment. 

To create the annotation bar, a set of distinct colors need to be defined for each group. We used the `hcl` functions to select the palette 
and define a subset of distinct colors with a defined number. 

```{r}
> hcl.pals()
  [1] "Pastel 1"      "Dark 2"        "Dark 3"        "Set 2"         "Set 3"         "Warm"          "Cold"         
  [8] "Harmonic"      "Dynamic"       "Grays"         "Light Grays"   "Blues 2"       "Blues 3"       "Purples 2"    
 [15] "Purples 3"     "Reds 2"        "Reds 3"        "Greens 2"      "Greens 3"      "Oslo"          "Purple-Blue"  
 [22] "Red-Purple"    "Red-Blue"      "Purple-Orange" "Purple-Yellow" "Blue-Yellow"   "Green-Yellow"  "Red-Yellow"   
 [29] "Heat"          "Heat 2"        "Terrain"       "Terrain 2"     "Viridis"       "Plasma"        "Inferno"      
 [36] "Rocket"        "Mako"          "Dark Mint"     "Mint"          "BluGrn"        "Teal"          "TealGrn"      
 [43] "Emrld"         "BluYl"         "ag_GrnYl"      "Peach"         "PinkYl"        "Burg"          "BurgYl"       
 [50] "RedOr"         "OrYel"         "Purp"          "PurpOr"        "Sunset"        "Magenta"       "SunsetDark"   
 [57] "ag_Sunset"     "BrwnYl"        "YlOrRd"        "YlOrBr"        "OrRd"          "Oranges"       "YlGn"         
 [64] "YlGnBu"        "Reds"          "RdPu"          "PuRd"          "Purples"       "PuBuGn"        "PuBu"         
 [71] "Greens"        "BuGn"          "GnBu"          "BuPu"          "Blues"         "Lajolla"       "Turku"        
 [78] "Hawaii"        "Batlow"        "Blue-Red"      "Blue-Red 2"    "Blue-Red 3"    "Red-Green"     "Purple-Green" 
 [85] "Purple-Brown"  "Green-Brown"   "Blue-Yellow 2" "Blue-Yellow 3" "Green-Orange"  "Cyan-Magenta"  "Tropic"       
 [92] "Broc"          "Cork"          "Vik"           "Berlin"        "Lisbon"        "Tofino"        "ArmyRose"     
 [99] "Earth"         "Fall"          "Geyser"        "TealRose"      "Temps"         "PuOr"          "RdBu"         
[106] "RdGy"          "PiYG"          "PRGn"          "BrBG"          "RdYlBu"        "RdYlGn"        "Spectral"     
[113] "Zissou 1"      "Cividis"       "Roma"
```

From those palettes that are already defined in base R, we used the `viridis` and the `set3` palettes to define the colors for the annotation bar.

#### Annotation bar

 > Problem: the first creation using the annotation defined in the above way does not correctly label the samples in the heatmap.

Upon further investigation, we found that the problem is due to the fact that we used the following lines to define the annotation:

```{r}
# Treatment Conditions
treatments <- unique(sample_matrix$treatment)

# Define 4 colours for the 4 treatment conditions
treatment_col <- hcl.colors(4, palette = "viridis")
names(treatment_col) <- treatments

# Culture Replicates
cultures <- unique(sample_matrix$culture)

# Define 6 colours for the 6 culture replicates
culture_col <- hcl.colors(6, palette = "set3")
names(culture_col) <- cultures

# Create an annotation dataframe
anno_df <- data.frame(treatment = sample_matrix$treatment,
                      culture = sample_matrix$culture)
anno_col <- list(treatment = treatment_col, culture = culture_col)

# Create the heatmap annotation
hmap_anno <- ComplexHeatmap::HeatmapAnnotation(
                    df = anno_df,
                    col = anno_col)
```

However, the order in which the samples are listed in `sample_matrix` is defined originally by the dataset itself, whereas the heatmap uses the
`heatmap_matrix` that has a different order of samples. This is because that the heatmap is scaled, during which taking the transpose of the data
re-ordered the samples in the `heatmap_matrix` by an alphabetical order of the sample names. After correcting the order of the samples in the
`sample_matrix`, the annotation bar was correctly labeled.

```{r}
sample_matrix_sorted <- sample_matrix[colnames(heatmap_matrix),]
```

#### K-means clustering

K-means clustering allows us to group the genes into a number of
defined clusters that share a similar expression pattern. We expected that choosing a correct number of clusters, we would be able to observe a clear distinction in the expression between
treatment conditions within a cluster, and each cluster would
define a subset of genes that are likely to be involved in a
specific biological process.

We first chose a cluster with k = 2. The following is the heatmap.

![kmeans_2](https://github.com/bcb420-2023/Jielin_Yang/raw/main/images/heatmap_all.png)

While the heatmap shows a clear distinction between the left most
samples in the second cluster, the top cluster still seems to be 
heterogeneous. Increasing the number of clusters may allow better
clustering of genes into groups that are more homogeneous. Therefore, we finally chose k = 4, which provides a clustering of genes that are more homogeneous.

### Differential Gene Expression Analysis

#### Model building

The selection of variables is an important step in building a correct and
effective model. We used the `model.matrix` function to build the model,
but one aspect of this function is that it takes the entire expression
name into the model itself. Therefore, if using the following code

```{r}
model <- model.matrix(~0 + sample_matrix$treatment + sample_matrix$culture)
```

The name for each column in the model matrix consists of `sample_matrix$treatment<something>` and `sample_matrix$culture<something>`, which are not valid variable names in R. However, making the contrast using the `limma` package requires that these names are valid variable names. Therefore, it is important to factor out the conditions into a variable before building the model.

```{r}
# Extract the factors for the model
treatments <- sample_matrix$treatment
cultures <- sample_matrix$culture

# Create the model
model_treat_cul <- model.matrix(~0 + treatments + cultures)
rownames(model_treat_cul) <- rownames(sample_matrix)
```

#### Comparing VTP to Control

The first comparison we need to make to understand the antifibrotic effect
of VTP under the normal conditions, which simulates the situation in
which there is no additional profibrotic stimulus except mechanical
strains. We have establied the following contrast

```{r}
                    Contrasts
Levels               treatmentsVTP - treatmentsCTRL
  treatmentsCTRL                                 -1
  treatmentsTGFb                                  0
  treatmentsTGFb_VTP                              0
  treatmentsVTP                                   1
  culturesM77                                     0
  culturesM78                                     0
  culturesM81                                     0
  culturesM89                                     0
  culturesM99                                     0
```

Based on the MDS plot and the heatmap, we have observed a mix of clustering
between samples of different conditions. Therefore, we do not expect a very
high amount of genes to be differentially expressed. Additionally, since we are focusing on fibrosis, which is a single phenotype, we would expect that
the number of genes that are differentially expressed are moderate. 

This is validated by the results of differential gene expression, in which we also tested on a threshold p-value of 0.01 to reduce the false discovery rate.

For unadjusted p-values, here is the number of genes that pass the threshold:

```{r}
> sum(results_vtp_ctrl$PValue < 0.01)
[1] 1766
```

But after adjusting for multiple testing, the number of genes that pass the threshold is reduced to:

```{r}
sum(results_vtp_ctrl$FDR < 0.01)
[1] 70
```

Which is too low considering that VTP inhibits the YAP/TAZ complex, which is
involved in many biological processes. Therefore, we set the threshold to 0.05.

#### Comparing VTP to Control under TGFb

Only a few genes are differentially expressed between VTP and Control once TGFb is added. This is shown in the following volcano plot.

![volcano_vtp_tgf](https://github.com/bcb420-2023/Jielin_Yang/raw/main/images/volcano_vtp_tgf.png)


### Over-representation Analysis

The common workflow of performing over-representation analysis in DAVID is as follows:

1. Upload the list of genes that are differentially expressed, the list of genes is a text file with one gene name per line
2. Select official gene symbols as the identifier type, with Homo sapiens as the species
3. Add the gene list to the analysis
4. Choose Functional Annotation chart as the output format, and select the following categories:
    - GO: Biological Process - Direct
    - Reactome Pathways
5. Options to include FDR and Fisher's exact test

#### VTP vs Control under Normal Conditions

A set threshold using FDR < 0.05 was first used to extract a list of genes that are differentially expressed between VTP and Control without the addition of TFGb. A total of 1040 genes are determined to be differentially expressed, including 605 upregulated genes and 435 downregulated genes. 

```{r}
# Extract a gene list with thresholded FDR < 0.05
write.table(rownames(deg_vtp_ctrl),
            file = "./Data/deg_vtp_ctrl_FDR.txt", quote = FALSE, 
            row.names = FALSE, col.names = FALSE)

# Extract a gene list with thresholded FDR < 0.05 for up-regulated genes
write.table(rownames(deg_vtp_ctrl[deg_vtp_ctrl$logFC > 0, ]),
            file = "./Data/deg_vtp_ctrl_FDR_upreg.txt", quote = FALSE, 
            row.names = FALSE, col.names = FALSE)

# Extract a gene list with thresholded FDR < 0.05 for down-regulated genes
write.table(rownames(deg_vtp_ctrl[deg_vtp_ctrl$logFC < 0, ]),
            file = "./Data/deg_vtp_ctrl_FDR_downreg.txt", quote = FALSE, 
            row.names = FALSE, col.names = FALSE)
```

This generates 209 enriched genesets for all differentially expressed genes, 64 for upregulated only, and 335 downregulated only. The top genesets are similar to those found when the threshold also includes a fold change > 2, but there are many more smaller genesets that do not seem to be highly biologically relevant, especially for the upregulated genes. 

| Category            | Term                                                                              | Count | %        | PValue                 | Genes                                                                                                               | List Total | Pop Hits | Pop Total | Fold Enrichment | Bonferroni            | Benjamini             | FDR                  |
|---------------------|-----------------------------------------------------------------------------------|-------|----------|-----------------------|---------------------------------------------------------------------------------------------------------------------|------------|----------|-----------|----------------|-----------------------|-----------------------|----------------------|
| REACTOME_PATHWAY    | R-HSA-3000171~Non-integrin membrane-ECM interactions                               | 18    | 1.7578125 | 2.6066609029714166E-8 | ITGB1, LAMA2, LAMB2, LAMA4, ITGB3, SDC2, COL11A1, TNC, FN1, CASK, LAMB1, LAMC1, COL3A1, COL4A4, COL5A2, COL4A5, ITGAV, DDR2 | 644        | 59       | 10946     | 5.185493209811559  | 3.803045982475606E-5   | 3.805724918338268E-5   | 3.761411682987754E-5  |
| REACTOME_PATHWAY    | R-HSA-1474244~Extracellular matrix organization                                   | 42    | 4.1015625 | 3.2958401414733537E-7 | FBN2, ITGB1, APP, LAMA2, LAMA4, COL11A1, ITGB3, SDC2, COL12A1, TNC, ICAM3, PLOD2, LAMC1, NID1, NID2, FBLN5, HAPLN1, SCUBE3, MMP24, CTSK, ITGAV, JAM2, ITGA4, LAMB2, ITGA1, FN1, ADAM10, CASK, LAMB1, COL3A1, VCAN, P4HA1, P4HA2, COL4A4, MFAP3, COL5A2, COL4A5, COL6A3, ADAM9, CD47, FBN1, DDR2 | 644        | 300      | 10946     | 2.3795652173913044 | 4.807475597897737E-4   | 2.4059633032755482E-4  | 2.3779486620730247E-4 |
| REACTOME_PATHWAY    | R-HSA-3000157~Laminin interactions                                               | 12    | 1.171875 | 5.163299437037539E-7  | ITGB1, LAMA2, LAMB2, COL4A4, LAMA4, ITGA1, COL4A5, ITGAV, LAMB1, LAMC1, NID1, NID2                                  | 644        | 30       | 10946     | 6.798757763975155  | 7.530419038472846E-4   | 2.5128057260249357E-4  | 2.483547029215056E-4 |
| GOTERM_BP_DIRECT    | GO:0007155~cell adhesion                                                        | 54    | 5.2734375 | 1.0474131846904647E-6





#### VTP vs Control under Profibrotic TGF-β1

We further compared the effect of VTP under the presence of TGF-β1, which is a profibrotic cytokine. There are only 14 differentially expressed genes between VTP and Control under TGF-β1, including 3 upregulated genes and 11 downregulated genes. Here,
the threshold is set to FDR < 0.05 only, without any limit on fold change. 

We performed ORA as the same way as above.

```{r}
# Extract a gene list with thresholded FDR < 0.05
write.table(rownames(deg_vtp_tgf),
            file = "./Data/deg_vtp_tgf_FDR.txt", quote = FALSE, 
            row.names = FALSE, col.names = FALSE)

# Extract a gene list with thresholded FDR < 0.05 for up-regulated genes
write.table(rownames(deg_vtp_tgf[deg_vtp_tgf$logFC > 0, ]),
            file = "./Data/deg_vtp_tgf_FDR_upreg.txt", quote = FALSE, 
            row.names = FALSE, col.names = FALSE)

# Extract a gene list with thresholded FDR < 0.05 for down-regulated genes
write.table(rownames(deg_vtp_tgf[deg_vtp_tgf$logFC < 0, ]),
            file = "./Data/deg_vtp_tgf_FDR_downreg.txt", quote = FALSE, 
            row.names = FALSE, col.names = FALSE)
```

A total of 16 genesets were found enriched when all genes are used for ORA, but non of them passes multiple testing correction. Additionally, no genesets were found enriched when only upregulated genes are selected.

| Category           | Term                                                                     | Count | %                 | PValue                | Genes                 | List Total | Pop Hits | Pop Total | Fold Enrichment | Bonferroni         | Benjamini          | FDR                |
|--------------------|--------------------------------------------------------------------------|-------|-------------------|----------------------|-----------------------|------------|----------|-----------|----------------|--------------------|--------------------|--------------------|
| REACTOME_PATHWAY   | R-HSA-8978868~Fatty acid metabolism                                      | 3     | 21.428571428571427 | 0.00868683122206489  | SCD, CYP1A1, FADS1     | 10         | 177      | 10946     | 18.552542372881355 | 0.42786827605806144 | 0.5288112417133697  | 0.5288112417133697  |
| GOTERM_BP_DIRECT   | GO:0006636~unsaturated fatty acid biosynthetic process                   | 2     | 14.285714285714285 | 0.009273504313973342 | SCD, FADS1             | 13         | 15       | 19333     | 198.28717948717951 | 0.7928960195545625  | 0.6914381897084402  | 0.6914381897084402  |
| GOTERM_BP_DIRECT   | GO:0033189~response to vitamin A                                          | 2     | 14.285714285714285 | 0.01234711053050786  | CYP1A1, FADS1          | 13         | 20       | 19333     | 148.71538461538464 | 0.877500806241858   | 0.6914381897084402  | 0.6914381897084402  |
| GOTERM_BP_DIRECT   | GO:0042759~long-chain fatty acid biosynthetic process                     | 2     | 14.285714285714285 | 0.01234711053050786  | CYP1A1, FADS1          | 13         | 20       | 19333     | 148.71538461538464 | 0.877500806241858   | 0.6914381897084402  | 0.6914381897084402  |
| REACTOME_PATHWAY   | R-HSA-9619665~EGR2 and SOX10-mediated initiation of Schwann cell myelination | 2     | 14.285714285714285 | 0.022796192417304236 | DRP2, LAMA2            | 10         | 28       | 10946     | 78.18571428571428  | 0.7714139981716356  | 0.5288112417133697  | 0.5288112417133697  |
| REACTOME_PATHWAY   | R-HSA-8874081~MET activates PTK2 signaling                                 | 2     | 14.285714285714285 | 0.024406672694463213 | LAMA2, COL11A1         | 10         | 30       | 10946     | 72.97333333333333  | 0.7943140820056507  | 0.5288112417133697  | 0.528811241


### Knitting the document

```{bash}
docker run -v ${PWD}:/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/Jielin_Yang/A2_Jielin_Yang',output_file='/home/rstudio/projects/Jielin_Yang/A2_Jielin_Yang.html')" > processing_output_filename
```


## Conclusion

Both differential gene expression analysis and the subsequent threshold overrepresentation analysis suggest that the use of VTP can inhibit the YAP/TAZ complex and generates an anti-fibrotic phenotype on the target cell. However, such effect is limited only to the cell under straining conditions, or in other words, what the cell can experience during cardiac overload. However, the effect of VTP on preventing cardiac fibrosis is not observable when a potent profibrotic cytokine is present.


## Outlook

Further work should emphasize the network of the enriched genesets in the context of VTP treatment. A set of downregulated genes should be focused, and in particular how many of those pathways that are related to cardiac development, ECM remodeling, and cell adhesion, are clusterd for better understanding of the gene netowrk.


## References
Garoffolo G, Casaburo M, Amadeo F, et al. Reduction of cardiac fibrosis by interference with YAP-dependent transactivation. Circulation Research. 2022;131(3):239-257.

Porter KE, Turner NA. Cardiac fibroblasts: At the heart of myocardial remodeling. Pharmacology & therapeutics. 2009;123(2):255-278.

Tallquist MD, Molkentin JD. Redefining the identity of cardiac fibroblasts. Nature Reviews Cardiology. 2017;14(8):484-491.

Elosegui-Artola A, Andreu I, Beedle AE, et al. Force triggers YAP nuclear entry by regulating transport across nuclear pores. Cell. 2017;171(6):1397-1410.

Panciera T, Azzolin L, Cordenonsi M, Piccolo S. Mechanobiology of YAP and TAZ in physiology and disease. Nature reviews Molecular cell biology. 2017;18(12):758-770.

Brusatin G, Panciera T, Gandin A, Citron A, Piccolo S. Biomaterials and engineered microenvironments to control YAP/TAZ-dependent cell behaviour. Nature materials. 2018;17(12):1063-1075.

Saadat S, Noureddini M, Mahjoubin-Tehran M, et al. Pivotal role of TGF-β
/smad signaling in cardiac fibrosis: Non-coding RNAs as effectual players. Frontiers in cardiovascular medicine. 2021;7:588347.

Durinck S, Spellman PT, Birney E, Huber W. Mapping identifiers for the integration of genomic datasets with the r/bioconductor package biomaRt. Nature protocols. 2009;4(8):1184-1191.

Robinson MD, McCarthy DJ, Smyth GK. edgeR: A bioconductor package for differential expression analysis of digital gene expression data. bioinformatics. 2010;26(1):139-140.

Walker EJ, Heydet D, Veldre T, Ghildyal R. Transcriptomic changes during TGF-β
-mediated differentiation of airway fibroblasts to myofibroblasts. Scientific reports. 2019;9(1):20377.

Gu Z, Eils R, Schlesner M. Complex heatmaps reveal patterns and correlations in multidimensional genomic data. Bioinformatics. 2016;32(18):2847-2849.

Gu Z, Gu L, Eils R, Schlesner M, Brors B. Circlize implements and enhances circular visualization in r. Bioinformatics. 2014;30(19):2811-2812.

Sharko J, Grinstein GG, Marx KA, et al. Heat map visualizations allow comparison of multiple clustering results and evaluation of dataset quality: Application to microarray data. In: 2007 11th International Conference Information Visualization (IV’07). IEEE; 2007:521-526.

Lun AT, Chen Y, Smyth GK. It’s DE-licious: A recipe for differential expression analyses of RNA-seq experiments using quasi-likelihood methods in edgeR. Statistical genomics: methods and protocols. Published online 2016:391-416.

McCarthy DJ, Chen Y, Smyth GK. Differential expression analysis of multifactor RNA-seq experiments with respect to biological variation. Nucleic acids research. 2012;40(10):4288-4297.

Ritchie ME, Phipson B, Wu D, et al. Limma powers differential expression analyses for RNA-sequencing and microarray studies. Nucleic acids research. 2015;43(7):e47-e47.

Ahmed A, Syed JN, Chi L, et al. KDM8 epigenetically controls cardiac metabolism to prevent initiation of dilated cardiomyopathy. Nature Cardiovascular Research. Published online 2023:1-18.

Korthauer K, Kimes PK, Duvallet C, et al. A practical guide to methods controlling false discoveries in computational biology. Genome biology. 2019;20(1):1-21.

Moore-Morris T, Guimarães-Camboa N, Banerjee I, et al. Resident fibroblast lineages mediate pressure overload–induced cardiac fibrosis. The Journal of clinical investigation. 2014;124(7):2921-2934.

Nwogu JI, Geenen D, Bean M, Brenner MC, Huang X, Buttrick PM. Inhibition of collagen synthesis with prolyl 4-hydroxylase inhibitor improves left ventricular function and alters the pattern of left ventricular dilatation after myocardial infarction. Circulation. 2001;104(18):2216-2221.

Pizzagalli MD, Bensimon A, Superti-Furga G. A guide to plasma membrane solute carrier proteins. The FEBS journal. 2021;288(9):2784-2835.

Totaro A, Panciera T, Piccolo S. YAP/TAZ upstream signals and downstream responses. Nature cell biology. 2018;20(8):888-899.

Reimand J, Isserlin R, Voisin V, et al. Pathway enrichment analysis and visualization of omics data using g: Profiler, GSEA, cytoscape and EnrichmentMap. Nature protocols. 2019;14(2):482-517.

Huang DW, Sherman BT, Lempicki RA. Systematic and integrative analysis of large gene lists using DAVID bioinformatics resources. Nature protocols. 2009;4(1):44-57.

Ashburner M, Ball CA, Blake JA, et al. Gene ontology: Tool for the unification of biology. Nature genetics. 2000;25(1):25-29.

Vastrik I, D’Eustachio P, Schmidt E, et al. Reactome: A knowledge base of biologic pathways and processes. Genome biology. 2007;8:1-13.

Bowers SL, Meng Q, Molkentin JD. Fibroblasts orchestrate cellular crosstalk in the heart through the ECM. Nature Cardiovascular Research. 2022;1(4):312-321.

Xin M, Kim Y, Sutherland LB, et al. Regulation of insulin-like growth factor signaling by yap governs cardiomyocyte proliferation and embryonic heart size. Science signaling. 2011;4(196):ra70-ra70.

Aashaq S, Batool A, Mir SA, Beigh MA, Andrabi KI, Shah ZA. TGF-β
 signaling: A recap of SMAD-independent and SMAD-dependent pathways. Journal of Cellular Physiology. 2022;237(1):59-85.

