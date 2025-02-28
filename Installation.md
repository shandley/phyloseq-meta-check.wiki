# Installation

## Requirements

Before installing `phylometacheck`, ensure you have the following:

* R version 3.5.0 or higher
* [phyloseq](https://joey711.github.io/phyloseq/) package
* [devtools](https://devtools.r-lib.org/) for installation from GitHub

## Dependencies

The package has several dependencies that will be automatically installed:

* **Core dependencies**: dplyr, stringdist, phyloseq, ggplot2
* **For reports**: rmarkdown, DT, shiny, htmltools
* **Optional**: patchwork (for enhanced visualizations)

## Installing from GitHub

The easiest way to install `phylometacheck` is directly from GitHub:

```r
# Install devtools if you don't have it
if (!requireNamespace("devtools", quietly = TRUE)) {
  install.packages("devtools")
}

# Install the package from GitHub
devtools::install_github("ScottHandley/phylometacheck")
```

## Installing from Source

If you have downloaded the source code:

```r
# Navigate to the directory containing the package
# Replace path/to/package with the actual path
devtools::install("path/to/phylometacheck")
```

## Verifying Installation

To verify that the package is installed correctly:

```r
library(phylometacheck)

# Check if core functions are available
if (exists("find_sample_mismatches") && 
    exists("suggest_name_fixes") && 
    exists("render_report")) {
  cat("phylometacheck successfully installed!\n")
} else {
  cat("There might be an issue with the installation.\n")
}
```

## Next Steps

Once installed, check out the [Quick Start Guide](Quick-Start-Guide) to begin using the package with your data.