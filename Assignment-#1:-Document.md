# Overview
Develop my code in an R Notebook to clean and analyze dataset which is of interest to me.

## Objective

- [X] Download the data.
- [X] Assess.
- [X] Map.
- [X] Clean.
- [X] Normalization.
- [X] Interpretation.
- [X] Document my progress as a new entry in the journal.

## Time Commitment

| Estimated| Actual |
| -------- | ------- |
| 10 hour  | 12 hour 15 mins|

# Content
## Work Not Documented in Notebook

- I searched for a citation styling file so that my references are in Nature format.
- I explored other citation packages like `grateful` but decided to switch back to not using citation package since `grateful` generates an additional `.bib` file.
- I explored multiple ways for plotting including use of `graphics`, `ggplot2`, and plotting functions in `edgeR`. I mixed and matched these functionalities while plotting my graphs.

## Problems Encountered

### Download Data
I tried to use the beta function as per Prof. Isserlin's instruction, but my dataset was not available for this novel technique, I had to switch back to get the data the old way.

### Map to HUGO

- When I mapped the dataset to HUGO, there are empty HUGO symbols which resulted error, I managed to check and remove them.

### Metadata

- The metadata was in complex format and the original raw data does not include either GSM numbers or conditions. I wrote functions to extract metadata information from GEO and then store them in `metadataDf`, and then I renamed the columns so that it contains group information, patient information, as well as GSM numbers for further lookup. All of these require manipulation of regex.

- While merging metadata with count data, the data frame was changed into incorrect format, and I realized it was because I didn't check whether the metadata was df and that resulted in incorrect operations. I added code for checking and converting metadata to df and the problem was solved.

### Normalization
- First I need to convert the counts to DEG object, but then I found out that DEG does not automatically convert group information, which resulted in plain graph without distinction for groups. I then manually add the group information to DEG and problem was solved.

# Conclusions and Takeaways
- Regex is very, very, important.

- Remember to check data type before any manipulation.

# Future Goals

- [X] Explore the dataset more and play with it.