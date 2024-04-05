# Keywords
GSEA, Benchmarking, Reproducibility

# Links
- [Paper Link](https://pubmed.ncbi.nlm.nih.gov/32026945/)
- [Code](http://bioconductor.org/packages/GSEABenchmarkeR)

# Highlights
Introduction of an extensible framework for the reproducible benchmarking of enrichment methods, leveraging a curated compendium of 75 expression datasets across 42 human diseases.
## Problems

## Past Methods and Issues
Previous assessments of enrichment methods were often ad-hoc, lacking rigorous benchmarks, especially in the context of RNA-seq data.

## Paper's Motivation
To establish a robust, reproducible benchmarking standard for GSEA methods that accommodates modern high-throughput gene expression data, including RNA-seq.

## Methods
The development of the GSEABenchmarkeR package, incorporating a wide range of datasets and enrichment methods, with the ability to assess these methods against precompiled relevance rankings for various diseases.
## Results
Identification of significant performance variability among methods, with insights into the suitability of different methods for RNA-seq data and the importance of considering gene set size and dataset characteristics in enrichment analysis.

# Takeaway
> It provides critical advancement towards a systematic, reproducible benchmarking of gene set enrichment analysis methods