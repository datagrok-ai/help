---
title: "Proteomics"
sidebar_position: 4
keywords:
  - proteomics
  - mass spectrometry
  - label-free quantification
  - MaxQuant
  - Spectronaut
  - FragPipe
  - differential expression
  - volcano plot
  - limma
  - DEqMS
  - enrichment analysis
---

The Proteomics package takes a label-free quantitative proteomics study from search-engine output
to a result a biologist can act on: which proteins changed, which pathways they point to, and what
each protein is. It works with DDA (MaxQuant, FragPipe) and DIA (Spectronaut) data. All statistics
run in the browser, and the package needs no credentials.

The package starts where the search engine stops. It reads the protein table that MaxQuant,
FragPipe, or Spectronaut produces, not raw instrument files.

## What you can do

If you generate the data, you can:

* Remove technical bias between samples and handle missing values, so fold changes reflect biology
  rather than loading or detection artifacts.
* Get a ranked, FDR-controlled list of changed proteins from statistics built for small,
  high-dimensional proteomics experiments.
* Catch a weak replicate, a mislabeled sample, or instrument drift with per-run QC and statistical
  process control (SPC) charts.
* Share the finished analysis as a read-only snapshot. A later re-analysis supersedes it instead of
  overwriting it.

If you review a shared analysis, you can:

* See which proteins go up or down between conditions, and how strongly, on an interactive
  volcano plot.
* Reduce hundreds of changed proteins to the processes and pathways that are over-represented
  (GO, KEGG, Reactome, WikiPathways). Selecting a pathway highlights its proteins on the volcano.
* Click a protein to see its name, gene, function, and subcellular location from UniProt.
* Filter, select, and explore the snapshot yourself, without the raw files or another round trip
  to the analyst.

## Importing data

To import a file, on the **Top Menu**, select **Proteomics** > **Import** and choose the format.
The import menu is available with no table open.

* **Spectronaut Candidates...**: Spectronaut's differential expression export. Fold changes and
  q-values are already computed, so the table opens ready for the volcano plot. A file with several
  comparisons gets a **Comparison** filter.
* **Spectronaut Report...**: a protein-group report with one intensity per sample. Long-form
  exports are pivoted to a protein-by-sample table.
* **MaxQuant...**: `proteinGroups.txt`. Contaminants and reverse hits are removed.
* **FragPipe...**: `combined_protein.tsv`. Contaminants are removed.
* **Generic Matrix...**: any CSV or TSV with one row per protein. You map the columns in a dialog.

On import, the package converts intensities to log2 unless they already are, and recognizes the
protein ID, gene, intensity, fold change, and p-value columns. When the log2 detection is wrong,
use **Proteomics** > **Analyze** > **Set Log2 Scale...** to correct it.

:::note

There is no dedicated DIA-NN importer. Import DIA-NN output with **Generic Matrix...**.

:::

## Analyzing data

After import, the **Proteomics** menu on the table's ribbon holds the analysis steps. Run them in
order: each step requires the previous one, and the menu disables a step until it can run. Steps
that need per-sample intensities are disabled on a Spectronaut Candidates table.

1. **Annotate Experiment...**: assign the intensity columns to two named groups, such as Control
   and Treatment. The organism is detected from the data, and you can change it here.
1. **Analyze** > **Normalize...**: choose **Median Centering**, **Quantile**, or **VSN**. When the
   data comes from a Spectronaut Report, which is already normalized, the dialog warns you.
1. **Analyze** > **Impute Missing Values...**: choose **MinProb**, **kNN**, **Zero**, **Mean**, or
   **Median**. **Min valid values per group** drops proteins with too few measurements.
1. **Analyze** > **Differential Expression...**: choose the method (**limma**, **DEqMS**, or
   **Spectronaut t-test**), the FDR method, and the thresholds. The step adds the `log2FC`,
   `p-value`, `adj.p-value`, and `significant` columns.
1. **Analyze** > **Enrichment Analysis...**: choose the organism and the sources (GO, KEGG,
   Reactome, WikiPathways). The results open in a separate table.

Use **DEqMS** when the table has a peptide count column: it uses the count to estimate each
protein's variance more accurately. Use **Spectronaut t-test** to match the numbers of a colleague
who works in Spectronaut.

### Comparing all conditions

A Spectronaut Report often has more than two conditions. **Analyze** > **Compare All
Conditions...** runs the Spectronaut t-test on every pair of conditions, or on every condition
against the one you set in **Reference condition**. The result opens like an imported Candidates
file: one volcano with a **Comparison** filter.

### Significance metric

The volcano plot, enrichment, and export use the adjusted p-value by default. To use the raw
p-value instead, select **Analyze** > **Significance Metric...**.

## Visualizing results

The **Visualize** menu adds these views:

* **Volcano Plot...**: log2 fold change against significance, with threshold lines. You can color
  points by significance or by UniProt subcellular location, label the top proteins, and set the
  axis limits. A counter in the corner shows how many proteins are visible in each category.
* **Heatmap...**: a clustered heatmap of the top differentially expressed proteins.
* **PCA**: samples on the first principal components, in a separate view.
* **QC Dashboard**: an MA plot, coefficients of variation, a sample correlation plot, missing
  values by sample, and an intensity trend.
* **SPC Dashboard...**: control charts of median intensity, missing values, replicate correlation,
  and protein count across runs of an instrument, with flagged rule violations.
* **Enrichment Charts**: a dot plot and a bar chart of the top terms, split by direction.
* **Rank–Abundance** and **Abundance Correlation**: the dynamic range of abundances, and how
  samples correlate.

When the volcano and the enrichment results are both open, selecting terms in the enrichment table
highlights their member proteins on the volcano.

To see a protein's UniProt entry, click its protein ID. The **Context Panel** shows the protein
name, gene, organism, function, GO terms, and links to KEGG, Reactome, and InterPro.

## Sharing an analysis

To share the analysis with a reviewer, select **Share** > **Share Analysis for Review...**, choose
the **Project** and the team in **Share with team**, and click **OK**. The reviewers get a
read-only project with the table, the volcano plot, and the enrichment charts. Your table isn't
changed. Sharing again under the same project publishes a new version that supersedes the previous
one.

An administrator sets the projects to choose from in the Proteomics package settings. Until the
list has a project, the dialog can't share.

## How it works

* **Normalization**: median centering aligns sample medians. Quantile normalization makes the
  intensity distributions identical. VSN (variance-stabilizing normalization) fits a
  transformation that makes the variance independent of the intensity. When VSN can't fit, for
  example with very few proteins, the package uses quantile normalization instead.
* **Imputation**: MinProb draws from a normal distribution shifted below the detection limit, the
  approach used by Perseus. kNN takes the values of the most similar proteins.
* **Differential expression**: limma is an empirical Bayes moderated t-test. DEqMS extends limma
  with a prior variance that follows the protein's peptide count. Both are validated against the R
  packages. The Spectronaut t-test is a Welch t-test on linear intensities with Storey q-values,
  the method of Spectronaut's Candidates report.
* **Multiple testing**: the adjusted p-value uses Benjamini–Hochberg or Storey q-values.
* **Enrichment**: over-representation analysis through [g:Profiler](https://biit.cs.ut.ee/gprofiler/)
  for nine model organisms. The smart pathway filter drops generic GO biological process terms,
  such as "transport", once a more specific term is kept, and keeps the top terms of each source.
* **Annotation**: protein metadata comes from the [UniProt](https://www.uniprot.org/) REST API.
