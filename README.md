# PM2.5 Exposure: Gene Expression and DNA Methylation Analysis

This repository contains the analysis for a computational biology project examining molecular changes associated with fine particulate matter (PM2.5) exposure and lung cancer. The main notebook compares public gene expression and DNA methylation datasets, identifies differentially expressed genes and methylated CpG sites, and examines overlap at the RefSeq transcript level.

**Main notebook:** [Final Project.ipynb](Final%20Project.ipynb)

## Research Question

Which genes show altered expression and/or DNA methylation in PM2.5 exposure or lung cancer contexts, and do the significant expression and methylation features share overlapping RefSeq transcripts?

## Analysis Overview

### 1. Differential gene expression

The notebook analyzes GEO dataset [GSE158954](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE158954).

- Three control samples: `GSM4816385`, `GSM4816386`, `GSM4816387`
- Three PM2.5-exposed samples: `GSM4816388`, `GSM4816389`, `GSM4816390`
- Missing values are removed and expression values are converted to numeric values.
- Welch's unequal-variance t-test is run independently for each probe.
- Probes with `PValue < 0.05` are considered significant.
- A volcano plot visualizes mean expression difference against `-log10(p-value)`.

The notebook reports **4,152 significantly differentially expressed genes/probes** based on the unadjusted 0.05 threshold.

### 2. Differential DNA methylation

The notebook analyzes GEO dataset [GSE75008](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE75008).

- Lung cancer and normal lung samples are identified from the GEO sample metadata.
- Welch's unequal-variance t-test is run independently for each CpG probe.
- CpG sites with `PValue < 0.05` are considered significant.
- Change in methylation is calculated as:

  ```text
  tumor mean methylation - normal lung mean methylation
  ```

- A volcano plot displays methylation change against `-log10(p-value)`.

The notebook reports **292,289 significant CpG sites** based on the unadjusted 0.05 threshold.

### 3. Platform annotation and RefSeq overlap

The analysis maps Affymetrix GPL570 probe IDs to RefSeq transcript IDs and Illumina HumanMethylation450 CpG IDs to RefSeq transcript IDs.

- GPL570 manifest: `GPL570-55999.csv`
- Illumina 450K manifest: `humanmethylation450_15017482_v1-2.csv`
- Semicolon-separated transcript annotations are split and exploded into individual RefSeq IDs.
- Significant expression probes and methylation CpG sites are then intersected by RefSeq transcript ID.

The notebook reports **602 overlapping RefSeq IDs**.

## Generated Outputs

The notebook creates:

| Output | Description |
|---|---|
| `differential_expression_results.csv` | Expression probe, mean difference, p-value, and significance flag |
| `differential_methylation_results.csv` | CpG site, p-value, methylation difference, and significance flag |
| `volcano_plot_gene_expression.png` | Volcano plot for differential gene expression |
| `volcano_plot_methylation.png` | Volcano plot for differential DNA methylation |

## Repository Structure

```text
.
├── Final Project.ipynb
├── GPL570-55999.csv
├── humanmethylation450_15017482_v1-2.csv
├── Air Quality/
├── DNA Methylation Data/
└── Gene Expression Data/
```

The exact expected filenames for the GEO series matrices are:

```text
Gene Expression Data/GSE158954_series_matrix.txt
DNA Methylation Data/GSE75008_series_matrix.txt
GPL570-55999.csv
humanmethylation450_15017482_v1-2.csv
```

## Requirements

The analysis uses:

- Python 3
- Jupyter Notebook
- pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn

Install the dependencies with:

```bash
pip install pandas numpy scipy matplotlib seaborn jupyter
```

## Running the Notebook

1. Clone or download this repository.
2. Install the required Python packages.
3. Ensure the expected GEO data and platform manifest files are in the repository.
4. Start Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open `Final Project.ipynb` and run the cells from top to bottom.

## Important Interpretation Notes

- The significance threshold used in the notebook is `p < 0.05` **without a multiple-testing correction**.
- With thousands of genes and hundreds of thousands of CpG sites, unadjusted testing is likely to produce many false positives.
- Results should be reported with adjusted p-values, such as Benjamini-Hochberg false-discovery rate values, for a more rigorous analysis.
- The methylation dataset compares lung tumor tissue with normal lung tissue; it is not necessarily a direct PM2.5 exposure experiment.
- The gene expression dataset and methylation dataset do not contain the same samples or study design, so the RefSeq overlap is a cross-dataset annotation-level comparison rather than a matched longitudinal analysis.
- The small gene-expression sample size and lack of covariate adjustment limit causal interpretation.

## Data Sources

- [GEO GSE158954](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE158954) — gene expression in PM2.5 exposure samples
- [GEO GSE75008](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE75008) — lung cancer versus normal lung DNA methylation
- [Affymetrix GPL570](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GPL570) — expression probe annotation
- HumanMethylation450 manifest — CpG-to-gene annotation
