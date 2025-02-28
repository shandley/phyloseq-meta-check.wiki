# phylometacheck Wiki

Welcome to the `phylometacheck` package wiki! This tool helps microbiome researchers identify and resolve sample name discrepancies between phyloseq objects and metadata files.

## Contents

* [Installation](Installation)
* [Quick Start Guide](Quick-Start-Guide)
* [Core Functions](Core-Functions)
* [Interactive Reports](Interactive-Reports)
* [Workflow Examples](Workflow-Examples)
* [Troubleshooting](Troubleshooting)

## Overview

Working with microbiome data often involves combining data from multiple sources. The `phylometacheck` package provides tools to help ensure sample names are consistent across phyloseq objects and metadata files, making merging these datasets easier and more reliable.

Using fuzzy matching algorithms, the package can identify potential matches between differently named samples and suggest corrections. The package offers both programmatic functions for use in R scripts and interactive HTML reports for easier visualization and decision making.

## Key Features

* Identify exact matches and mismatches between sample names
* Apply fuzzy matching to find similar names
* Generate interactive HTML reports
* Visualize sample name relationships
* Apply corrections to either phyloseq objects or metadata
* Export correction code for reproducibility

## Getting Started

See the [Installation](Installation) guide to get started, then check out the [Quick Start Guide](Quick-Start-Guide) for basic usage examples.