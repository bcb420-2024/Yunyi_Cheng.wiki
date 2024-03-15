# Overview
Take the normalized expression data created in Assignment #1 and rank my genes according to differential expression. Once my list is ranked, perform thresholded over-representation analysis to highlight dominant themes in my top set of genes. As before, hand in an R Notebook.

## Objective

- [X] Differential Gene Expression
- [X] Thresholded over-representation analysis
- [X] Interpretation
- [X] Document my progress as a new entry in the journal.

## Time Commitment

| Estimated| Actual |
| -------- | ------- |
| 10 hour  | 12 hour 15 mins|

# Content
## Work Not Documented in Notebook

- Redo normalization from cleaned (but not normalized) data from A1 due to unwanted negative counts.
- Try different heatmap plotting such as `pheatmap`, `ComplexHeatmap`.
- Write an automated script to generate `.bib` references for packages used.
- Read papers to support my findings.


## Problems Encountered

### Differential Gene Expression

#### Loading Dataset and Metadata
There is an extra column at the beginning of data frames while reading from the previous `.csv` files. It was later found out that row names are not interpreted correctly in `read.csv` function, and adding the parameter `row.names=1` solved the problem.

#### Creating MDS Plot
Encountered error `Error in DGEList.default(counts = as.matrix(norm_counts), group = group_names) : Negative counts not allowed`. It was because I was trying to create a DGEList object in the edgeR package due to the presence of negative values in my normalized count data. In edgeR, count data is expected to be non-negative integers, as raw counts of sequencing reads should not be negative. The presence of negative values due to log transformation persisted in the following tasks, so I got the cleaned counts from A1 and normalized them without log transformation.

#### P-value calculation
<img width="556" alt="Screenshot 2024-03-13 at 23 43 42" src="https://github.com/bcb420-2024/Yunyi_Cheng/assets/55462866/d18777db-2e45-4bf9-b81c-041c96ac07d7">

- All statistics are the same for all genes when calculating output hits. It was found out that I did not set up the design matrix and reference correctly.

- I also got `Warning: Zero sample variances detected, have been offset away from zero` due to genes not expressed in any of the samples.

<img width="612" alt="Screenshot 2024-03-15 at 00 06 57" src="https://github.com/bcb420-2024/Yunyi_Cheng/assets/55462866/e5cd0d1c-eb43-4bdc-bc53-40f01b4d53fb">

- Initially, only one gene passed FDR correction, and that's because my design matrix has flaws.

#### Volcano Plotting

- Got `Error in topTable$adj.P.Val : object of type 'closure' is not subsettable`, this is because I was passing a incorrect result object to the plotting function.

#### Heatmap Plotting
- Got`Error in Heatmap(top_genes, name = "expression", show_row_names = FALSE,  : 
  argument 7 matches multiple formal arguments`. This is because metadata did not contain row names that correspond to the sample names in norm_counts, I set the row names of metadata to be column names in norm_counts.

# Conclusions and Takeaways
- Check for reading function parameters before using.

- Choose normalization methods wisely as different methods will have different outcomes, and some are unwanted.

- Start early to accommodate for personal urgency.

# Future Goals

- [X] Review lectures and do some reading assignments.