# Overview


## Objective

- [X] 
- [X] 
- [X] 
- [X] Document my progress as a new entry in the journal.

## Time Commitment

| Estimated| Actual |
| -------- | ------- |
| 10 hour  | 11 hour 15 mins|

# Content
## Work Not Documented in Notebook

- Tried running Cytoscape in R Notebook and failed, thus switched to using Cytoscape desktop application.
- 
- 
- 


## Problems Encountered

### Non-thresholded Gene set Enrichment Analysis

#### Run GSEA in R

- Got error 
`Error in write.table(fgsea_results, file = "fgsea_results.txt", sep = "\t",  : 
  unimplemented type 'list' in 'EncodeElement'` when trying to save the result. It was because `fgsea_results` contains list elements which cannot be written to the table. Resolved when converting lists in `leadingEdge` column to a single string and then save as `.csv` file.

- When trying to interpret the result, I was initially confused about what conditions were correlated with positive or negative NES since I have four conditions: male/female and PD/control. I revisited the design matrix in A2, combined with the gene ranking schemes I implemented in A3, and I came to the conclusions that:

    - Genes with smaller p-values (more statistically significant) have higher ranks because the negative logarithm of a small p-value is a large positive number.
    - The sign of the logFC is preserved, meaning that genes upregulated in Parkinson's disease (positive logFC) are given positive ranks, and genes downregulated in Parkinson's disease (negative logFC) are given negative ranks.
    - NES > 0: Pathways enriched at the top of ranked list (positive NES) are those associated with genes upregulated in Parkinson's disease compared to control, considering both males and females. This is because the top of the list will be populated with genes that have both a high statistical significance (low p-values) and a positive logFC, indicating higher expression in PD.
    - NES < 0: Conversely, pathways with a negative NES are enriched among genes downregulated in Parkinson's disease compared to control. These are genes that, while also statistically significant, have a negative logFC, indicating lower expression in PD.

### Visualize Geneset Enrichment Analysis in Cytoscape

#### Running Cytoscape in Notebook
- I first tried to use package `RCy3` which allows for controlling Cytoscape from within R. I got many errors, including but not limited to `Oh no! I can't find Cytoscape. RCy3 can not continue! Please check that Cytoscape is running, CyREST is installed and your base.url parameter is correct.` and `Error in cyrestGET("version", base.url = base.url) : 
  object 'res' not found`. I tried troubleshooting the issues, but the issues persist, so I assume that it could be because I am using Docker. Then I switched to desktop Cytoscape and it worked fine.

#### Creating Enrichment Map
<img width="554" alt="Screenshot 2024-04-03 at 16 26 21" src="https://github.com/bcb420-2024/Yunyi_Cheng/assets/55462866/2ddf9cb9-3ecc-4307-a326-df40a294b948">

- I kept getting this error, and I checked the types of values in the files passed to Cytoscape but they are no unwanted strings. At last, I realized there was a problem while reformatting the column `Rank at Max`, resulting in an unwanted datatype.

<img width="554" alt="Screenshot 2024-04-03 at 17 17 24" src="https://github.com/bcb420-2024/Yunyi_Cheng/assets/55462866/f7ca95a5-7af4-4061-933c-6d5f4b522c59">

- I got this error while initializing the enrichment map for the first time. It was because the filters are set too stringent. I relaxed them a bit and the problem was solved.

# Conclusions and Takeaways
- Be careful of the data manipulation methods. They will create unwanted data types unexpectedly.

# Future Goals

- [X] Complete paper reading assignments.