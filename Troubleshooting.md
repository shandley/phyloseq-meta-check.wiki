# Troubleshooting

This page contains solutions to common issues you might encounter when using the `phylometacheck` package.

## Installation Issues

### Missing Dependencies

If you encounter errors about missing packages:

```
Error: package 'stringdist' not found
```

Install the required dependencies manually:

```r
install.packages(c("stringdist", "dplyr", "ggplot2", "rmarkdown", "DT", "shiny", "htmltools"))
```

For Bioconductor packages like phyloseq:

```r
if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")
BiocManager::install("phyloseq")
```

### Development Tools Missing

If you see errors related to compilation or development tools:

```
No compiler found. Install Rtools and try again.
```

You need to install Rtools (Windows) or command-line development tools (macOS/Linux):

- Windows: Download and install [Rtools](https://cran.r-project.org/bin/windows/Rtools/)
- macOS: Install Xcode Command Line Tools: `xcode-select --install`
- Linux: Install development packages (e.g., `build-essential` on Ubuntu)

## Runtime Errors

### Error: 'is.phyloseq' is not an exported object from 'namespace:phyloseq'

This error can occur when trying to check if an object is a phyloseq object:

```
Error: 'is.phyloseq' is not an exported object from 'namespace:phyloseq'
```

**Solution**: Update to the latest version of `phylometacheck` as this issue has been fixed. If you're still experiencing it, use `inherits(x, "phyloseq")` instead of `is.phyloseq(x)`.

### Cannot Render Report

If you encounter errors when trying to generate the HTML report:

```
Error in render_report(...): could not find function "render_report"
```

**Solution**: Make sure you're using the correct function name. It might be `create_phylometacheck_report()` in some versions of the package.

If you see errors related to pandoc:

```
Error: pandoc document conversion failed with error 127
```

**Solution**: Ensure that pandoc is installed. It comes with RStudio, but if you're using R from the command line, you might need to install it separately.

## Data-Related Issues

### No Fuzzy Matches Found

If the package doesn't find any fuzzy matches between your datasets:

**Solutions**:
1. Increase the `max_distance` parameter in `suggest_name_fixes()`:
   ```r
   suggestions <- suggest_name_fixes(physeq, metadata, max_distance = 0.5)
   ```

2. Try a different string distance method:
   ```r
   suggestions <- suggest_name_fixes(physeq, metadata, method = "lv")  # Levenshtein
   ```

3. Verify your data has sample names as expected:
   ```r
   head(sample_names(physeq))
   head(rownames(metadata))
   ```

### Error in phyloseq::sample_names

```
Error in phyloseq::sample_names(physeq) : not a phyloseq object
```

**Solution**: Verify that your phyloseq object is valid:

```r
class(physeq)  # Should include "phyloseq"
```

If it's not a phyloseq object, you need to create one:

```r
otu_table <- otu_table(your_otu_matrix, taxa_are_rows = TRUE)
physeq <- phyloseq(otu_table)
```

### Metadata Rownames Issues

If your metadata doesn't have proper row names:

```
Error: metadata must be a data frame with row names
```

**Solution**: Set row names from a sample ID column:

```r
# If you have a SampleID column that should be row names
rownames(metadata) <- metadata$SampleID
metadata$SampleID <- NULL  # Optionally remove the column
```

## Other Issues

### Interactive Report Doesn't Open Automatically

If `browseURL()` doesn't open your report:

**Solution**: Manually open the HTML file. The report path is returned by the `render_report()` function:

```r
report_path <- render_report(physeq, metadata)
cat("Report saved to:", report_path, "\n")
# Open the file manually in your web browser
```

### Memory Issues with Large Datasets

If you run into memory issues with large datasets:

**Solutions**:
1. Use more efficient exact matching rather than fuzzy matching:
   ```r
   mismatches <- find_sample_mismatches(physeq, metadata, exact_match = TRUE)
   ```

2. Process subsets of your data:
   ```r
   # Process 100 samples at a time
   sample_chunks <- split(sample_names(physeq), ceiling(seq_along(sample_names(physeq))/100))
   
   for (chunk in sample_chunks) {
     # Create a subset of the phyloseq object
     chunk_physeq <- prune_samples(chunk, physeq)
     # Process this chunk
     chunk_mismatches <- find_sample_mismatches(chunk_physeq, metadata)
     # ... process results ...
   }
   ```

## Getting Help

If you encounter issues not covered here:

1. Check the function documentation with `?function_name`
2. Submit an issue on the [GitHub repository](https://github.com/ScottHandley/phylometacheck/issues)
3. Look for similar issues in the phyloseq documentation