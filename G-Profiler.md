## Objectives
* Using G-Profiler to identify pathways and functions (ontology) enriched in a list of genes

## Time management
**Time estimated**: 1h, **taken**: 1h.

**Start date**: 2023-02-26, **End date**: 2023-02-26.

***

## Procedure and Results

### Querying the G-Profiler for the list of genes

 - **List of genes:** [here](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt#L1)
 - **Site of query:** [G-Profiler](https://biit.cs.ut.ee/gprofiler/gost)
 - **Data sources:** Reactome, Go biologoical process, and Wiki pathways
 - **Multiple hypothesis testing:** Benjamini hochberg correction

Some gene names are found to be associated with multiple Ensembl gene IDs. We selected the genes that
have the most GO annotations.

### Results

1. What is the top term returned in each data source?

    - GO biological process: Immune system process, GO:0002376
    - Reactome: Immune System, R-HSA-168256
    - WikiPathways: Alloqraft rejection, WP2328

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

    - **Immune system process, GO:0002376:** there are a total of 2041 genes associated with this term, with 220 out of the 334 genes in the query belong to this geneset.
    - **Immune System, R-HSA-168256:** there are a total of 26783 genes associated with this term, with 290 out of the 430 genes in the query belong to this geneset.
    - **Alloqraft rejection, WP2328:** there are a total of 88 genes associated with this term, with 32 out of the 291 genes in the query belong to this geneset.


3. How many genes from our query are found in the above genesets?
   
   - **Immune system process, GO:0002376:** 220 out of the 334 genes in the query belong to this geneset.
    - **Immune System, R-HSA-168256:** 290 out of the 430 genes in the query belong to this geneset.
    - **Alloqraft rejection, WP2328:** 32 out of the 291 genes in the query belong to this geneset.

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
   
   - By limiting the size of the returned genesets to 5 to 200, the top hit of the results for GO: biological processes and Reactome has changed to `antigen processing and presentation` and `Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell`, respectively. The term size for the original WikiPathways term belong to the term size constraint, so the results remain the same.
   

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

    - This is most likely associated with the immunoreactive subtype of ovarian cancer. This is because that the geneset is most significantly associated with the high-level ontology regarding the immune systems, and more specifically, it is functionally enriched in leukocytes proliferations, T cell activation etc., which suggests that the genes are associated with the immune system. A similar pathway is also enriched in Reactome and Wiki pathway, further supporting that this geneset is associated with the immunoreactive subtype of ovarian cancer.


6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?
   
   - Without constraining the term size to be 5-200, TFEC is found annotated in several GO: biological processes terms, including "response to stimulus", "response to stress", "cellular response to stimulus", and "positive regulation of biological process". These terms are rather high on the defined hierarchy of the ontology, so it is likely that TFEC is associated with multiple processes involving cellular responses. However, it is not detailedly annotated in the lower levels of the ontology, so at this point, the function of the gene is not specific.



## References
Raudvere U, Kolberg L, Kuzmin I, et al. g:Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update). Nucleic Acids Res. 2019;47(W1):W191-W198. doi:10.1093/nar/gkz369

Hu Y, Taylor-Harding B, Raz Y, et al. Are Epithelial Ovarian Cancers of the Mesenchymal Subtype Actually Intraperitoneal Metastases to the Ovary?. Front Cell Dev Biol. 2020;8:647. Published 2020 Jul 17. doi:10.3389/fcell.2020.00647