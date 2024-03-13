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



## Problems Encountered

### Differential Gene Expression

#### Loading Dataset and Metadata
There is an extra column at the beginning of data frames while reading from the previous `.csv` files. It was later found out that row names are not interpreted correctly in `read.csv` function, and adding the parameter `row.names=1` solved the problem.

#### Creating MDS Plot
Encountered error `Error in DGEList.default(counts = as.matrix(norm_counts), group = group_names) : Negative counts not allowed`. It was because I was trying to create a DGEList object in the edgeR package due to the presence of negative values in my normalized count data. In edgeR, count data is expected to be non-negative integers, as raw counts of sequencing reads should not be negative. I then switched to use `limma` and solved the problem.

# Conclusions and Takeaways
- Check for reading function parameters before using.

- 

# Future Goals

- [X] 