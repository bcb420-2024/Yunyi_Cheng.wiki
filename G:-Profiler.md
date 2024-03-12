# Overview
Use this list of genes: [genelist](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) as the query set and run a [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) enrichment analysis with the following parameters:

Data sources : Reactome, Go biologoical process, and Wiki pathways
Multiple hypothesis testing: Benjamini hochberg

## Objective

- [X] Perform the analysis.
- [X] Document progress in my wiki.

## Time Commitment

| Estimated| Actual |
| -------- | ------- |
| 45 mins  | 1 hour|

# Content
## Set Parameters
After visiting the tutorial on how to run a g:Profiler query, I set the parameters as follows:

<img width="559" alt="Screenshot 2024-03-11 at 18 34 43" src="https://github.com/bcb420-2024/Yunyi_Cheng/assets/55462866/8df398a0-d44e-4d5c-a058-91daddd2deea">

<img width="548" alt="Screenshot 2024-03-11 at 18 35 01" src="https://github.com/bcb420-2024/Yunyi_Cheng/assets/55462866/d61b6c29-8a05-4d2a-b695-d33f2f12a34e">

## Solve for Ambiguous Genes
There are multiple ambiguous genes, I corrected them manually and rerun the query.

## Overall Result
<img width="1120" alt="Screenshot 2024-03-11 at 19 33 22" src="https://github.com/bcb420-2024/Yunyi_Cheng/assets/55462866/415823bd-a059-4d81-b810-1fab5f6263cb">

## Answers to the Questions
1. What is the top term returned in each data source?
    - GO: immune system process
    - REAC: Immune System
    - WP: Allograft rejection

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)
    - GO immune system process: 2776
    - REAC Immune System: 2052
    - WP Allograft rejection: 88

3. How many genes from our query are found in the above genesets?
    - GO immune system process: 290
    - REAC Immune System: 222
    - WP Allograft rejection: 32

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

The result has changed, with the top terms returned in each data source as follows.

    - GO: antigen processing and presentation
    - REAC: Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell
    - WP: Allograft rejection

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

After reading the [paper](https://doi.org/10.1186/s43046-022-00104-9), The article mentions that the four molecular subtypes are immunoreactive, differentiated, proliferative, and mesenchymal. This list most likely represents the immunoreactive subtype, since most of the top query results suggest that the most genes are related to the immune system.

6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?

# References
- Khashaba, M., Fawzy, M., Abdel-Aziz, A. et al. Subtyping of high grade serous ovarian carcinoma: histopathological and immunohistochemical approach. J Egypt Natl Canc Inst 34, 6 (2022). https://doi.org/10.1186/s43046-022-00104-9

# Future Goals

- [X] Explore how to use this tool in A2 if applicable.