# Quick Start Guide

This guide will walk you through the basic workflow of the `phylometacheck` package.

## Loading the Package

```r
library(phylometacheck)
library(phyloseq)  # For working with phyloseq objects
```

## Example Data

For demonstration, we'll use the GlobalPatterns dataset from the phyloseq package and introduce some sample name inconsistencies:

```r
# Load the data
data(GlobalPatterns)

# Extract metadata as a data frame
meta <- data.frame(sample_data(GlobalPatterns))

# Create some deliberate inconsistencies
rownames(meta)[1:3] <- paste0(rownames(meta)[1:3], "_modified")
```

## Basic Workflow

### 1. Find Mismatches

First, identify which sample names don't match between your phyloseq object and metadata:

```r
mismatches <- find_sample_mismatches(GlobalPatterns, meta)

# View the results
str(mismatches)
```

This returns a list with:
- `exact_matches`: Sample names that match exactly
- `physeq_only`: Sample names only in the phyloseq object
- `meta_only`: Sample names only in the metadata

### 2. Get Suggestions for Corrections

Use fuzzy matching to suggest potential corrections:

```r
suggestions <- suggest_name_fixes(GlobalPatterns, meta)

# View the suggestions
head(suggestions)
```

Each suggestion includes:
- `physeq_name`: Name in the phyloseq object
- `meta_name`: Name in the metadata
- `match_quality`: Score (0-1) indicating how good the match is
- `patterns`: The type of difference detected (case, underscore/dot, etc.)

### 3. Apply Corrections

Once you've reviewed the suggestions, apply the ones you want:

```r
# Filter for high-quality matches (optional)
good_matches <- suggestions[suggestions$match_quality > 0.8, ]

# Apply corrections to the metadata
fixed_meta <- apply_name_fixes(
  fixes = good_matches,
  metadata = meta,
  target = "metadata"
)

# Verify the corrections worked
fixed_mismatches <- find_sample_mismatches(GlobalPatterns, fixed_meta)
length(fixed_mismatches$exact_matches)  # Should be higher than before
```

### 4. Generate an Interactive Report

For a more user-friendly approach, generate an interactive HTML report:

```r
report_path <- render_report(
  physeq = GlobalPatterns,
  metadata = meta,
  output_file = "sample_name_check.html"
)

# Open the report in your browser
browseURL(report_path)
```

### 5. Save Corrected Data

```r
# Create an updated phyloseq object with the corrected metadata
updated_phyloseq <- phyloseq::merge_phyloseq(
  GlobalPatterns,
  sample_data(fixed_meta)
)

# Save to an RDS file
saveRDS(updated_phyloseq, "fixed_phyloseq.rds")
```

## Next Steps

For more detailed information about each function, check out the [Core Functions](Core-Functions) guide.