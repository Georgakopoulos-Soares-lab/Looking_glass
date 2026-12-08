# Looking_glass

Analysis notebooks for **Through the Genomic Looking-Glass: H-DNA, Microsatellites and Genome Architecture**.

| Notebook | What it is |
|---|---|
| `HDNA_Analysis_v2.ipynb` | The full H-DNA analysis notebook (sections 1–18), including the outlier, mixed-model, viral-host and animation sections. Reads every input from `HDNA_database/`. |
| `HDNA_Analysis.ipynb` | A trimmed version with only the parts used in the paper (described below). |

## Quick start (`HDNA_Analysis_v2.ipynb`)

1. Clone this repository.
2. Copy the `HDNA_database/` folder (shared separately, 3.5 GB) into the repository root, next to the notebook. Its `README.md` (also in git) lists every file and the section that reads it; check the copy with `md5sum -c MD5SUMS` from inside the folder.
3. Run the cells in order. The configuration cell finds `HDNA_database/` next to the notebook (or one folder up), so no path needs editing.

Section 2 writes the finalised quality-control verdict of every assembly to `HDNA_database/quality/assemblies_qc.tsv.gz` (and the analysed accessions to `analysed_accessions.txt`). Other notebooks can filter with it without re-doing the quality control:

```python
import polars as pl
qc = pl.read_csv("HDNA_database/quality/assemblies_qc.tsv.gz", separator="\t")
paper = qc.filter(pl.col("analysed"))["accession_id"]   # QC passed, dsDNA viruses only: the paper's 121,683 assemblies
```

Figures and tables are written to `HDNA_figures/` next to the notebook (ignored by git).

## `HDNA_Analysis.ipynb`

`HDNA_Analysis.ipynb` takes the H-DNA calls of 320,823 genome assemblies (55,437 species across the three domains of life and dsDNA viruses) and produces the H-DNA statistics and figures of the manuscript. It covers:

- H-DNA density across domains and phyla;
- enrichment against dinucleotide-preserving and STR-preserving shuffled controls;
- spacer length;
- rank-level enrichment;
- optimal growth temperature;
- viral genome types;
- STR coverage;
- arm length.

The H-DNA calls themselves come from HSeeker and the STRs from PERF. The extraction pipeline is not part of this repository.

### What the notebook produces

| Section | Content | Manuscript |
|---|---|---|
| 1 | Configuration: paths, thresholds, colours, shared helpers | – |
| 2 | Removal of low-quality assemblies (NCBI status, contamination > 5%, CheckV completeness < 90%) | Methods |
| 3 | Taxonomy, H-DNA tables and per-species confidence checks | – |
| 4 | H-DNA density by domain, genome size and gene count | Figure 2A–B, Supplementary Figure 1 |
| 5 | H-DNA density per phylum | Figure 2C, Supplementary Figure 2 |
| 6 | Observed genomes vs shuffled controls: enrichment index, deviation, paired densities, Cliff's δ and count-model rate ratios | Figure 3A, 3C–E, Supplementary Figure 4 |
| 7 | Enrichment by spacer length | Figure 3B, Supplementary Figure 3 |
| 8 | Enrichment at each taxonomic rank | Figure 4C |
| 9 | Phylum-level statistics: rate ratios, paired Hedges' g, ridge plots | Figure 4A–B, Supplementary Figure 5 |
| 10 | Optimal growth temperature (TEMPURA), per domain and within lineages (van Elteren test) | Figure 4D |
| 11 | Viral genome types (RNA, dsDNA, ssDNA) | Figure 3F |
| 12 | Share of H-DNA bases inside STRs, by repeat unit | Figure 5A |
| 13 | Enrichment by arm length | Figure 3G |
| 14 | Circular tree-of-life plot of H-DNA density | Figure 2A |

Some parts of the manuscript come from elsewhere and are **not** in this notebook:

- the within-family outlier analysis (MAD) and the TMECO analyses (Figures 6–7, Supplementary Figures 6–13);
- the schematic of Figure 1;
- the repetitiveness analysis of Figure 5B.

### Inputs

All paths are set in the configuration cell (section 1) or at the top of the section that reads them. Set `ROOT` to the project directory and run the notebook from its `notebooks/` folder; the relative paths (`../…`) resolve against it.

| Input | Used in |
|---|---|
| `HSEEKER/assembly_summary_with_tree.csv.gz`: NCBI assembly summary with the ncbitax2lin lineage of every assembly | all sections |
| `HDNA_minscore40/`: per-assembly H-DNA density tables (H-DNA score ≥ 40) for the observed genomes and the three shuffled controls (dinucleotide-preserving, STR-preserving 4×3 and 3×3) | sections 3–9, 13 |
| `quality_index_integrated.tsv.gz`: NCBI assembly report, NCBI CheckM, CheckM2 and CheckV per assembly (`QUALITY_INDEX`) | section 2 |
| `200617_TEMPURA.csv`: optimal growth temperatures (Sato et al. 2020) | section 10 |
| `VIRAL_METADATA.tsv`: NCBI Virus molecule type per viral assembly | section 11 |
| `hdna_perf_coverage.tsv`: H-DNA bases covered by PERF STRs, per assembly and repeat unit | section 12 |
| `HSEEKER/EXTRACTIONS_DENSITY_TRANSFER_10_12_2026/…/extractions_HDNA_density_merged.tsv.gz`: H-DNA density per assembly for the circular plot | section 14 |

## Environment

Python 3.13 with:

- `polars`, `pandas`, `numpy`, `scipy`, `statsmodels`, `scikit-learn`;
- `matplotlib`, `seaborn`, `colorcet`, `bokeh`, `statannotations`, `pycirclize`;
- `biopython`, `tqdm`.

Exporting the bokeh figures to SVG (`EXPORT_BOKEH_SVG`) also needs `selenium` with geckodriver. `PUSH_TO_SHEETS` (off by default) writes summary tables to a Google Sheet with `gspread` and a service account.

## Running

Run the cells in order. Figures are written as PDF/PNG (matplotlib) and SVG (bokeh) to the figure folders created in the configuration cell, and tables as CSV next to them.
