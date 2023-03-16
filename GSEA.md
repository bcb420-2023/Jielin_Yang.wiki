## Objectives
* Perform GSEA on a ranked gene list

## Time management
**Time estimated**: 1h, **taken**: 1h.

**Start date**: 2023-03-16, **End date**: 2023-03-16.

***

## Procedure and Results

### Software Download
> The EnrichmentMap docker image cannot be run on the computer. Instead, the GSEA software was downloaded from the [GSEA website](https://www.gsea-msigdb.org/gsea/index.jsp), along
> with Cytoscape, and the EnrichmentMap pipeline collection.

### GSEA Analysis

#### Data
The data used for GSEA is ranked list of gene, which is available at [https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk).

#### Annotation data
The geneset annotation data was downloaded from the [Bader Lab geneset collections](http://download.baderlab.org/EM_Genesets/), where we used the `Human_GOBP_AllPathways_no_GO_iea_March_02_2023_symbol.gmt` file.

#### Parameters
The parameters used for the GSEA analysis are:
- `rnk` : the ranked [list of genes](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
- No Collapse
- gmt: the [geneset annotation file](http://download.baderlab.org/EM_Genesets/Human_GOBP_AllPathways_no_GO_iea_March_02_2023_symbol.gmt)
- Number of permutations: 500
- Max size: 200
- Min size: 15


### Results

1. Explain the reasons for using each of the above parameters.
   
   - The use of the geneset annotation file of `Human_GOBP_AllPathways_no_GO_iea_March_02_2023_symbol.gmt` ensures the latest usage of the geneset annotation, which is updated regularly. It also includes GO Biological Process terms, and does not include the ones inferred from electronic annotation. Hence, we have set of updated, high quality genesets to use for our analysis.
   - Maximum geneset of 200 ensures that the genesets are not too large, so therefore we are able to retrieve specific pathways that are not a simple vague description of the funciton of a huge amount of genes. The minimum geneset of 15 ensures that the genesets are not too small, so that it is a pathway of genes that reflect some common processes and function. These pathways should be biologically relevant, and not just a few genes that are related to a specific process.
   - Geneset permutation: This is because we are using a preranked gene list and we do not want to lose the ranking of the genes when GSEA permutates the genes.

2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype?
   
    - The top gene set returned for the Mesenchymal subtype is `HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDBHALLMARK%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION`.
    - The top gene set returned for the Immunoreactive subtype is `HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDBHALLMARK%HALLMARK_INTERFERON_ALPHA_RESPONSE`.

- For the Top geneset enriched in Mesenchymal subtype:
    
    1. What is its pvalue, ES, NES and FDR associated with it.

        - p-value: 0.000
        - ES: 0.87
        - NES: 2.59
        - FDR: 0.000

    2. How many genes in its leading edge?
    
        - There are 147 genes in the leading edge.

    3. What is the top gene associated with this geneset.
        
        - The top gene associated with this geneset is `FBN1`.

- For the Top geneset enriched in Immunoreactive subtype:
    
    1. What is its pvalue, ES, NES and FDR associated with it.

        - p-value: 0.000
        - ES: -0.86	
        - NES: -2.91
        - FDR: 0.000

    2. How many genes in its leading edge?
    
        - There are 79 genes in the leading edge.

    3. What is the top gene associated with this geneset.
        
        - The top gene associated with this geneset is `PROCR`.

## Conclusion

GSEA can compute the enrichment of genesets using a precompiled list of genes, each with an associated rank. This result is more interesting as it does not exclude any genes based on an arbitrarily chosen rank, but even more importantly,
this allows the discovery of minor pathways could potentially be masked by the large pathways when using threshold based methods. In addition, the change of the threshold used for the size of the genesets are also important, as the choice can also significantly affect the results. So it is important to set a threshold that allows us to obtain genesets/pathways that aid understanding of the biological processes.

## References
Isserlin R. (2020) EnrichmentMap Protocol. https://baderlab.github.io/Cytoscape_workflows/EnrichmentMapPipeline/Protocol2_createEM.html#1_Materials