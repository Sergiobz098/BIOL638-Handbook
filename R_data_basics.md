# R Data Basics

R is commonly used for statistical analysis and visualization in bioinformatics.

## Creating Vectors

A vector stores multiple values of the same general type.

```r
sample_names <- c("control_1", "control_2", "treated_1", "treated_2")
read_counts <- c(1200, 1350, 2100, 1980)
```

## Basic Calculations

R can calculate summary statistics from numeric vectors.

```r
mean(read_counts)
median(read_counts)
min(read_counts)
max(read_counts)
```

## Creating a Data Frame

A data frame stores data in rows and columns.

```r
sample_info <- data.frame(
  sample = sample_names,
  condition = c("control", "control", "treated", "treated"),
  reads = read_counts
)

sample_info
```

## Selecting Columns and Rows

Use `$` to select a column.

```r
sample_info$condition
sample_info$reads
```

Use row and column positions to select specific data.

```r
sample_info[1, ]
sample_info[, 2]
sample_info[1:2, 1:2]
```

## Filtering Data

Logical conditions can be used to select rows.

```r
treated_samples <- sample_info[sample_info$condition == "treated", ]
treated_samples
```

## Reading a Tab-Delimited File

Use `read.delim()` to import a tab-delimited text file.

```r
counts <- read.delim(
  "gene_counts.txt",
  header = TRUE,
  row.names = 1,
  check.names = FALSE
)

head(counts)
```

## Useful Tips

- Use `<-` to assign values in R.
- Use `head()` to inspect the first rows of a data frame.
- Use `str()` to inspect the structure of an object.
- Use `summary()` to view basic summaries.
- Check column names with `colnames()`.
- Keep sample metadata organized and consistent with the count matrix.
