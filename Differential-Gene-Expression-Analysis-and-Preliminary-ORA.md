## Objectives
* Perform differential gene expression analysis comparing the addition of VTP to control with and without the presence of TGF-β1.
* Perform threshold over-representation analysis (ORA) to identify enriched pathways in the differentially expressed genes.

## Time management
**Time estimated**:  hrs, **taken**:  hrs.

**Start date**: 2023-03-05, **End date** 2023-.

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


### Differential Gene Expression Analysis Comparing TGFβ1 and Control




### Over-representation Analysis

#### VTP vs Control under Normal Conditions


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



#### VTP vs Control under Profibrotic TGF-β1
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

### Knitting the document

```{bash}
docker run -v ${PWD}:/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/Jielin_Yang/A2_Jielin_Yang',output_file='/home/rstudio/projects/Jielin_Yang/A2_Jielin_Yang.html')" > processing_output_filename
```


## Conclusion



## Outlook



## References
Garoffolo G, Casaburo M, Amadeo F, et al. Reduction of cardiac fibrosis by interference with YAP-dependent transactivation. Circulation Research. 2022;131(3):239-257.

