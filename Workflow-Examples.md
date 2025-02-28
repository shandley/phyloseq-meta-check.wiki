# Workflow Examples

Here are some common workflows for using the `phylometacheck` package in your microbiome research.

## Basic Workflow: Interactive Report

The simplest way to check and fix sample name discrepancies is to generate an interactive report:

```r
library(phylometacheck)
library(phyloseq)

# Load your data
physeq <- readRDS("my_phyloseq_object.rds")
metadata <- read.csv("my_metadata.csv", row.names = 1)

# Generate an interactive report
report_path <- render_report(
  physeq = physeq,
  metadata = metadata,
  output_file = "sample_name_check.html"
)

# Open the report in your browser
browseURL(report_path)
```

From the report, you can:
1. Review mismatches and suggested fixes
2. Copy the provided code to apply corrections
3. Save the corrected data

## Programmatic Workflow: Apply High-Confidence Fixes Automatically

To automatically apply high-confidence fixes (useful for batch processing):

```r
library(phylometacheck)
library(phyloseq)
library(dplyr)

# Load your data
physeq <- readRDS("my_phyloseq_object.rds")
metadata <- read.csv("my_metadata.csv", row.names = 1)

# Get suggestions
suggestions <- suggest_name_fixes(physeq, metadata)

# Apply only high-confidence fixes (quality > 0.9)
high_confidence <- suggestions %>% 
  filter(match_quality > 0.9)

# Apply fixes to metadata
fixed_metadata <- apply_name_fixes(
  fixes = high_confidence,
  metadata = metadata,
  target = "metadata"
)

# Create a new phyloseq object with fixed metadata
updated_physeq <- phyloseq::merge_phyloseq(
  physeq,
  sample_data(fixed_metadata)
)

# Save the results
saveRDS(updated_physeq, "fixed_phyloseq.rds")
write.csv(fixed_metadata, "fixed_metadata.csv")
```

## Pipeline Integration: Checking Multiple Datasets

For checking multiple datasets and generating summary reports:

```r
library(phylometacheck)
library(phyloseq)
library(purrr)

# Define list of datasets to check
datasets <- list(
  dataset1 = list(
    physeq = readRDS("dataset1/phyloseq.rds"),
    metadata = read.csv("dataset1/metadata.csv", row.names = 1)
  ),
  dataset2 = list(
    physeq = readRDS("dataset2/phyloseq.rds"),
    metadata = read.csv("dataset2/metadata.csv", row.names = 1)
  ),
  dataset3 = list(
    physeq = readRDS("dataset3/phyloseq.rds"),
    metadata = read.csv("dataset3/metadata.csv", row.names = 1)
  )
)

# Function to check a dataset and return results
check_dataset <- function(dataset, name) {
  mismatches <- find_sample_mismatches(dataset$physeq, dataset$metadata)
  suggestions <- suggest_name_fixes(dataset$physeq, dataset$metadata)
  
  # Generate report
  report_path <- render_report(
    physeq = dataset$physeq,
    metadata = dataset$metadata,
    output_file = paste0(name, "_report.html"),
    output_dir = "reports"
  )
  
  # Return summary
  return(list(
    name = name,
    exact_matches = length(mismatches$exact_matches),
    physeq_only = length(mismatches$physeq_only),
    meta_only = length(mismatches$meta_only),
    suggestions = nrow(suggestions),
    report_path = report_path
  ))
}

# Process all datasets
results <- imap(datasets, check_dataset)

# Create summary table
summary_df <- bind_rows(results)
print(summary_df)
write.csv(summary_df, "dataset_summary.csv", row.names = FALSE)
```

## Advanced Workflow: Custom Matching Rules

For cases where you need more control over the matching process:

```r
library(phylometacheck)
library(phyloseq)
library(stringdist)

# Load your data
physeq <- readRDS("my_phyloseq_object.rds")
metadata <- read.csv("my_metadata.csv", row.names = 1)

# Get sample names
physeq_samples <- sample_names(physeq)
meta_samples <- rownames(metadata)

# Find mismatches
exact_matches <- intersect(physeq_samples, meta_samples)
physeq_only <- setdiff(physeq_samples, meta_samples)
meta_only <- setdiff(meta_samples, physeq_samples)

# Create your own custom matching using custom rules
# For example, match if removing all special characters makes them identical
clean_name <- function(x) gsub("[^[:alnum:]]", "", x)

physeq_clean <- clean_name(physeq_only)
meta_clean <- clean_name(meta_only)

# Find matches based on cleaned names
custom_matches <- data.frame(
  physeq_name = character(0),
  meta_name = character(0),
  match_quality = numeric(0),
  stringsAsFactors = FALSE
)

for (i in seq_along(physeq_only)) {
  for (j in seq_along(meta_only)) {
    if (physeq_clean[i] == meta_clean[j]) {
      # Found a match after cleaning
      custom_matches <- rbind(custom_matches, data.frame(
        physeq_name = physeq_only[i],
        meta_name = meta_only[j],
        match_quality = 1.0,  # Perfect match after cleaning
        stringsAsFactors = FALSE
      ))
    }
  }
}

# Apply your custom matches
if (nrow(custom_matches) > 0) {
  fixed_metadata <- apply_name_fixes(
    fixes = custom_matches,
    metadata = metadata,
    target = "metadata"
  )
  
  # Check if fixes worked
  fixed_mismatches <- find_sample_mismatches(physeq, fixed_metadata)
  cat("Before:", length(exact_matches), "exact matches\n")
  cat("After:", length(fixed_mismatches$exact_matches), "exact matches\n")
  
  # Save fixed data
  saveRDS(fixed_metadata, "custom_fixed_metadata.rds")
}
```