# Interactive Reports

The `phylometacheck` package provides powerful interactive HTML reports to help you visualize and fix sample name discrepancies.

## Generating a Report

You can generate an interactive report using the `render_report()` function:

```r
library(phylometacheck)
library(phyloseq)

# Load example data
data(GlobalPatterns)
meta <- data.frame(sample_data(GlobalPatterns))

# Create some mismatches for demonstration
rownames(meta)[1:3] <- paste0(rownames(meta)[1:3], "_modified")

# Generate the report
report_path <- render_report(
  physeq = GlobalPatterns,
  metadata = meta,
  output_file = "sample_name_check.html"
)

# Open the report in your browser
browseURL(report_path)
```

## Report Sections

The interactive report includes several sections:

### Executive Summary

A high-level overview of the match quality between your phyloseq and metadata samples, including:
- Overall assessment (PERFECT, GOOD, PARTIAL, or POOR match)
- Percentage of exact matches
- Count of samples unique to each dataset
- Number of high-confidence suggestions available

### Data Summary

Basic statistics about your datasets:
- Number of taxa and samples in the phyloseq object
- Number of samples and variables in the metadata
- Counts of exact matches, phyloseq-only samples, and metadata-only samples

### Sample Name Analysis

Detailed listings of:
- Exact matches between datasets
- Samples only found in the phyloseq object
- Samples only found in the metadata

### Fuzzy Matching Suggestions

A sortable, searchable table of suggested name corrections, including:
- Sample names from both datasets
- Match quality scores (color-coded)
- Patterns of difference detected (case, underscore/dot, etc.)

### Interactive Name Correction

In fully implemented reports, this section provides:
- Interactive selection of name pairs to correct
- Options to choose which dataset to modify
- Ability to apply and preview changes

### Visualization

Graphical representations of:
- Distribution of exact matches vs. mismatches
- Heatmap of suggested matches with quality scores

### Code for Applying Corrections

Example R code that you can copy and adapt to apply the suggested corrections to your datasets.

## Creating a Custom Report

You can also create a new R Markdown document from the template and customize it:

```r
# Create a new R Markdown document from the template
rmarkdown::draft("my_custom_report.Rmd", 
                 template = "phyloseq-meta-check", 
                 package = "phylometacheck")

# Edit the file
file.edit("my_custom_report.Rmd")
```

This allows you to modify the report to fit your specific needs, such as:
- Adding your own analyses
- Customizing visualizations
- Integrating with other aspects of your workflow

## Report Customization

When generating a report, you can customize it with additional rmarkdown parameters:

```r
render_report(
  physeq = GlobalPatterns,
  metadata = meta,
  output_file = "custom_report.html",
  title = "My Custom Sample Name Report",
  theme = "flatly",  # Bootstrap theme
  toc_float = FALSE  # Disable floating TOC
)
```