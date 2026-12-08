# HDNA_database

Every input of `HDNA_Analysis_v2.ipynb`, in one folder. Copy this folder next to the notebook (the root of the
Looking_glass repository), or one folder above it, and the notebook finds it (`DB` in the configuration cell).

The data files are not in git (3.5 GB, mostly the PERF coverage table); only this README is. Check a copy with
`md5sum -c MD5SUMS` from inside the folder (Linux, or macOS with coreutils). The two `quality/` files that section 2
writes are not in `MD5SUMS`, because they are rewritten on every run.

| Path | Content | Read in (v2 section) |
|---|---|---|
| `taxonomy/assembly_summary_with_tree.csv.gz` | NCBI assembly summary with the ncbitax2lin lineage of every assembly (`TREE_FILE`) | everywhere |
| `quality/quality_index_integrated.tsv.gz` | NCBI assembly report, NCBI CheckM, our CheckM2 and CheckV, one row per genome (`QUALITY_INDEX`) | 2 |
| `quality/assemblies_qc.tsv.gz` | **Finalised QC verdict** of every database assembly (`QC_TABLE`); written by section 2 | written in 2 |
| `quality/analysed_accessions.txt` | Accessions of the paper's analysed set (QC passed, dsDNA viruses only), one per line; written by section 2 | written in 2 |
| `hdna_minscore40/` | H-DNA density, arm-length bins and empty-genome lists (H-DNA score ≥ 40) for the observed genomes and the three shuffled controls (dinucleotide, STR-preserving 4×3 and 3×3); own `MD5SUMS` and `SOURCES.txt` (`HDNA_DIR`) | 2–12, 17 |
| `hseeker_density/<run>/extractions_HDNA_density_merged.tsv.gz` | Unfiltered HSeeker density per assembly: observed (`..._10_08_2026_hotfix`), dinucleotide shuffle, STR-preserving shuffle (`HSEEKER_DENSITY_DIR`) | 18 (tree of life, animations) |
| `str_coverage/hdna_perf_coverage.tsv` | H-DNA bases covered by PERF STRs, per assembly and repeat unit | 16 |
| `temperature/200617_TEMPURA.csv` | Optimal growth temperatures (TEMPURA; Sato et al. 2020) | 13, 18 |
| `viruses/VIRAL_METADATA.tsv` | NCBI Virus molecule type and host per viral assembly | 14 |
| `viruses/viruses.txt` | NCBI Viral Genomes table (host column) | 15 |
| `outliers/hdna_outlier_genomes/` | Outlier and control accession lists, their info tables and TMECO counts (`OUTLIER_DIR`); rewritten only when `WRITE_DOWNLOAD_LISTS = True` | 11 |
| `outliers/mad_vs_resid_species.csv` | Per-species MAD and Cook's distance table | 12 |
| `outliers/pseudomonas_citronellolis_nicosulfuronedens_MR_loci.tsv.gz` | H-DNA loci of *Pseudomonas citronellolis* and *Pseudomonas nicosulfuronedens* | 11.10 |

## Filtering in other notebooks

`quality/assemblies_qc.tsv.gz` has one row per assembly of the database (331,670), with its taxonomy and:

| Column | Meaning |
|---|---|
| `removed` | `true` when a quality rule removes the assembly (NCBI suppressed/atypical; prokaryote contamination > 5%; viral CheckV completeness < 90% or CheckV contamination > 5%) |
| `reason` | the first rule that applies |
| `contamination_used`, `contamination_source` | the contamination value that was used and where it came from (NCBI CheckM or CheckM2) |
| `in_quality_index` | the assembly has a row in the quality index (assemblies without one are kept) |
| `in_analysis_set` | `false` only for viruses outside the dsDNA phyla or ≤ 5 kb |
| `analysed` | `not removed and in_analysis_set`: the 121,538 assemblies of the paper |

```python
import polars as pl
qc = pl.read_csv("HDNA_database/quality/assemblies_qc.tsv.gz", separator="\t")
keep = qc.filter(~pl.col("removed"))["accession_id"]      # quality filter only, every virus
paper = qc.filter(pl.col("analysed"))["accession_id"]     # the paper's set
```
