# Overview
Given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes(mesenchymal genes have positive scores, immunoreactive have negative scores), perform a GSEA pre-ranked analysis using the following parameters:

- [mesenchymal vs immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
- genesets from the [baderlab geneset](https://download.baderlab.org/EM_Genesets/current_release/Human/symbol/) collection from March 1, 2024, containing GO biological process, no IEA and pathways, and no PFOCR
- maximum geneset size of 200
- minimum geneset size of 15
- gene set permutation

## Objective

- [X] Read and learn to run GSEA from [this tutorial](https://baderlab.github.io/CBW_Pathways_2023/gsea-lab.html).
- [X] Perform GSEA pre-ranked analysis using the required parameters.
- [X] Document my progress as an entry in Wiki.

## Time Commitment

| Estimated| Actual |
| -------- | ------- |
| 45 mins  | 1 hour|

# Content

## Download GSEA
I downloaded GSEA software from its [website](https://www.gsea-msigdb.org/gsea/downloads.jsp), since I am using a Macbook, I downloaded the `GSEA v4.3.3 Mac App`.
<img width="1035" alt="Screenshot 2024-03-21 at 00 04 01" src="https://github.com/bcb420-2024/Yunyi_Cheng/assets/55462866/2952840c-a6e1-495d-a9cc-a98fdfe2a292">

## Download Required Files for Analysis

- [The mesenchymal vs immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk): As per assignment instructions.
- [Genesets from Bader Lab](https://download.baderlab.org/EM_Genesets/current_release/Human/symbol/): This is based on the recent announcement from Prof. Isserlin. I used file `Human_GOBP_AllPathways_noPFOCR_no_GO_ies_March_01_2024.gmt` for analysis
<img width="857" alt="Screenshot 2024-03-21 at 01 29 45" src="https://github.com/bcb420-2024/Yunyi_Cheng/assets/55462866/ea1bb0fe-e63b-4cf3-b776-a1fed0bfd80c">

## Load Files and Configure Parameters
I loaded the required files downloaded from the previous part and configured the parameters as per assignment instructions.

<img width="912" alt="Screenshot 2024-03-21 at 01 04 51" src="https://github.com/bcb420-2024/Yunyi_Cheng/assets/55462866/a89d6549-1dd1-4c37-8c80-f502dc5e20cf">

## Run GSEA
Then I clicked on the `run` button, waited for a while and got my report.

<img width="264" alt="Screenshot 2024-03-21 at 00 48 48" src="https://github.com/bcb420-2024/Yunyi_Cheng/assets/55462866/64526cb9-7ca8-422c-a694-3f3db8b83a4a">


## Answers to the Questions

1. Explain the reasons for using each of the above parameters.
    - `Number of permutations = 100`: This is the number of times the gene sets will be randomized to create a null distribution to calculate the FDR.
    - `Collapse/Remap to gene symbols = No_collapse`: Our rank file already contains the gene symbols so we don’t need GSEA to try and convert probe names to gene symbols again.
    - `Max size = 200`: It is 500 by default, but we want to exclude some of the larger sets in the result, thus focusing on more specific (maybe more biologically relevant) sets, reducing computational complexity, and increasing the possibility of detecting true positive associations.
    - `Min size = 15`: It is 15 by default. Tiny gene sets might lead to overfitting (statistical significance is driven by a few genes that may not be representative) or might not represent a coherent biological pathway/process. By setting the minimum size, we focus on biologically meaningful pathways, avoid overfitting, and thus increase the reliability of our result.

2. What is the top gene set returned for the Mesenchymal subtype? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:
    - What is its p-value, ES, NES and FDR associated with it?
    - How many genes are in its leading edge?
    - What is the top gene associated with this geneset?

I created a table that contains answers to the above questions for better visualization.

|    | Mesenchymal   |  Immunoreactive  |
|----|----|----|
| Top Gene Set | HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDBHALLMARK%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION | HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDBHALLMARK%HALLMARK_INTERFERON_ALPHA_RESPONSE |
| p-value | 0.0 | 0.0 |
| ES | 0.8653797 | -0.8557666 |
| NES | 2.548277 | -2.847032 |
| FDR | 0.0 | 0.0 |
| #Genes in Leading Edge  | 146 | 79 |
| Top Gene  | [FBN1](https://ensembl.org/Search/Results?q=FBN1) | [PROCR](https://ensembl.org/Search/Results?q=PROCR) |


# References
- Mootha, V.K., Lindgren, C.M., Eriksson, K.F. et al. PGC-1α-responsive genes involved in oxidative phosphorylation are coordinately downregulated in human diabetes. Nat. Genet. 34, 267–273 (2003). [https://doi.org/10.1038/ng1180](https://www.nature.com/articles/ng1180)

- Subramanian, A., Tamayo, P., Mootha, V.K., et al. Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. Proc. Natl. Acad. Sci. USA 102, 15545–15550 (2005). [https://doi.org/10.1073/pnas.0506580102](https://www.pnas.org/doi/10.1073/pnas.0506580102)

# Future Goals

- [X] Get started on Assignment 3