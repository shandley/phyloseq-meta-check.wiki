# Core Functions

This page describes the main functions in the `phylometacheck` package and how to use them.

## find_sample_mismatches()

Identifies exact matches and mismatches between sample names in a phyloseq object and metadata.

### Usage

```r
find_sample_mismatches(physeq, metadata, exact_match = FALSE)
```

### Arguments

- `physeq`: A phyloseq object
- `metadata`: A data frame containing metadata with samples as row names
- `exact_match`: If TRUE, only find exact matches/mismatches; if FALSE (default), include fuzzy matching results

### Return Value

A list containing:
- `exact_matches`: Sample names that match exactly
- `physeq_only`: Sample names only in the phyloseq object
- `meta_only`: Sample names only in the metadata
- `fuzzy_matches`: Potential fuzzy matches (if `exact_match = FALSE`)

### Example

```r
library(phyloseq)
data(GlobalPatterns)
meta <- data.frame(sample_data(GlobalPatterns))
rownames(meta)[1:3] <- paste0(rownames(meta)[1:3], "_modified")

# Find mismatches
mismatches <- find_sample_mismatches(GlobalPatterns, meta)

# Print results
cat("Exact matches:", length(mismatches$exact_matches), "\n")
cat("In phyloseq only:", length(mismatches$physeq_only), "\n")
cat("In metadata only:", length(mismatches$meta_only), "\n")
```

## suggest_name_fixes()

Suggests fixes for mismatched sample names based on fuzzy matching.

### Usage

```r
suggest_name_fixes(physeq, metadata, max_distance = 0.2, method = "jw")
```

### Arguments

- `physeq`: A phyloseq object
- `metadata`: A data frame containing metadata with samples as row names
- `max_distance`: Maximum string distance to consider for matches (0-1)
- `method`: String distance method to use (default: "jw" for Jaro-Winkler)

### Return Value

A data frame with suggested matches containing:
- `physeq_name`: Sample name in the phyloseq object
- `meta_name`: Potential matching sample name in the metadata
- `match_quality`: A score between 0 and 1 indicating the quality of the match
- `patterns`: The patterns of difference that were detected

### Example

```r
# Get suggestions
suggestions <- suggest_name_fixes(GlobalPatterns, meta)

# View top suggestions
head(suggestions)

# Filter for high-quality matches
good_matches <- suggestions[suggestions$match_quality > 0.8, ]
```

## apply_name_fixes()

Applies suggested name fixes to either a phyloseq object or metadata.

### Usage

```r
apply_name_fixes(fixes, physeq = NULL, metadata = NULL, target = c("physeq", "metadata"))
```

### Arguments

- `fixes`: A data frame of fixes, typically from `suggest_name_fixes()`
- `physeq`: A phyloseq object to rename samples in (if target="physeq")
- `metadata`: A data frame to rename samples in (if target="metadata")
- `target`: Whether to rename samples in "physeq" or "metadata"

### Return Value

Updated phyloseq object or metadata data frame with corrected names.

### Example

```r
# Apply fixes to metadata
fixed_meta <- apply_name_fixes(
  fixes = good_matches,
  metadata = meta,
  target = "metadata"
)

# Apply fixes to phyloseq
fixed_physeq <- apply_name_fixes(
  fixes = good_matches,
  physeq = GlobalPatterns,
  target = "physeq"
)
```

## plot_sample_matches()

Creates a visualization of sample name matches and mismatches.

### Usage

```r
plot_sample_matches(matches, suggestions = NULL)
```

### Arguments

- `matches`: Results from `find_sample_mismatches()`
- `suggestions`: Optional results from `suggest_name_fixes()`

### Return Value

A ggplot2 visualization.

### Example

```r
# Create a plot showing matches and suggestions
plot <- plot_sample_matches(mismatches, suggestions)
print(plot)

# Save the plot
ggsave("sample_matches.png", plot, width = 10, height = 7)
```

## render_report()

Generates an interactive HTML report for phyloseq and metadata sample name checking.

### Usage

```r
render_report(physeq, metadata, 
              output_file = "phylometacheck_report.html",
              output_dir = getwd(), ...)
```

### Arguments

- `physeq`: A phyloseq object
- `metadata`: A data frame containing metadata with samples as row names
- `output_file`: Output file name (default: "phylometacheck_report.html")
- `output_dir`: Directory to save the report
- `...`: Additional parameters passed to rmarkdown::render

### Return Value

Path to the generated HTML report.

### Example

```r
# Generate an interactive report
report_path <- render_report(
  physeq = GlobalPatterns,
  metadata = meta,
  output_file = "sample_name_check.html"
)

# Open the report in a browser
browseURL(report_path)
```

## use_template()

Creates a new R Markdown document based on the phyloseq-meta-check template.

### Usage

```r
use_template(file)
```

### Arguments

- `file`: Path where the new file will be created

### Return Value

Path to the created file (invisibly).

### Example

```r
# Create a new R Markdown document from the template
use_template("my_report.Rmd")

# Open it in RStudio
file.edit("my_report.Rmd")
```