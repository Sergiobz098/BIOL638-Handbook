# R Differential-Expression Basics

Differential-expression analysis compares gene expression between biological conditions.

## Transform Count Data

A log transformation reduces the effect of very large counts.

```r
log_counts <- log2(counts + 1)
```

Adding `1` prevents taking the logarithm of zero.

## Filter Low-Count Genes

Genes with very low counts provide little statistical information.

```r
keep_genes <- rowSums(counts >= 10) >= 2
filtered_counts <- counts[keep_genes, ]
```

This keeps genes with at least 10 reads in at least two samples.

## Calculate Group Averages

Suppose the first two columns are controls and the last two columns are treated samples.

```r
control_average <- rowMeans(log_counts[, 1:2])
treated_average <- rowMeans(log_counts[, 3:4])

log2_fold_change <- treated_average - control_average
```

A positive value means higher average expression in the treated group.

## Identify Strong Changes

Use conditions to select genes with larger expression differences.

```r
upregulated <- log2_fold_change > 1
downregulated <- log2_fold_change < -1

upregulated_genes <- rownames(log_counts)[upregulated]
downregulated_genes <- rownames(log_counts)[downregulated]
```

A log2 fold change greater than `1` corresponds to approximately a twofold increase.

## Simple Statistical Test

For a basic comparison, a t-test can be applied to one gene at a time.

```r
gene_values <- as.numeric(log_counts["GENE1", ])

control_values <- gene_values[1:2]
treated_values <- gene_values[3:4]

t.test(treated_values, control_values)
```

The p-value helps evaluate whether the group means differ more than expected by chance.

## Multiple-Testing Correction

When thousands of genes are tested, p-values should be adjusted for multiple comparisons.

```r
adjusted_pvalues <- p.adjust(p_values, method = "BH")
```

The Benjamini-Hochberg method controls the false discovery rate.

## Important Note

For real RNA-seq differential-expression analyses, specialized tools such as DESeq2 or edgeR are generally preferred because they model count distributions and biological variation more appropriately than performing separate t-tests on every gene.

## Bioinformatics Tip

Keep the count matrix, sample metadata, filtering criteria, and statistical thresholds documented so the analysis can be reproduced.
