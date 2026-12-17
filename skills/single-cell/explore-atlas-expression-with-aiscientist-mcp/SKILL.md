---
name: explore-atlas-expression-with-aiscientist-mcp
description: Answer a gene expression query such as "show LRAT across retinal cell types" on a large single-cell or single-nucleus atlas .h5ad with raw counts, by calling the atlas-expression-exploration MCP server from the aiscientist-mcp repository. Select fresh all-cell dot plots, violin plots and UMAP expression maps for a changing marker panel, or a full query for per-cell normalized expression, donor-aware tables and a report. Use when asked where a gene is expressed in an atlas, to compare a few genes across annotated cell types, to produce standard expression figures for a gene list, or to install or register this MCP server. Not a differential expression test.
license: MIT
compatibility: Requires conda or mamba with the aiscientist-mcp packages (common, atlas-expression-exploration) installed from GitHub, or apptainer with the pinned server image, and an MCP client (Claude Code or any stdio MCP client) or the bundled aiscientist-mcp CLI client. The full-atlas step streams the count matrix in bounded blocks. Slurm is optional. Network only to install and for the one-time HGNC download.
metadata:
  category: single-cell
  version: "0.0.4"
  status: community
  author: "Jin Li"
  tags: "scrna-seq, snrna-seq, gene-expression, mcp, scanpy, dot-plot, violin-plot, umap, cell-atlas, retina"
  tested-with: "aiscientist-mcp common 0.0.2, atlas-expression-exploration 0.0.2 (conda), 0.0.3 (image), 0.0.4 (image, with common 0.0.4, on the full atlas) and 0.0.5 (image, on an atlas without a class column), 0.1.0 (source and pinned image, author retina and CELLxGENE eye mirrors), mcp 2.3.0, scanpy 1.12.5, anndata 0.13.4, Python 3.13.18, Claude Code 2.1.309"
  compute: "MCP 0.1.0 source via stdio, 3.18M nuclei, 47 markers, 8 readers: four full-cell PNGs in 36.17 s at 1.77 GiB peak process-tree PSS; full query through plots and report in 43.13 s at 1.78 GiB. On 28 CELLxGENE eye files, 47-marker PNGs took 14.99–134.74 s (median 24.57 s), max 1.71 GiB server-tree PSS."
  image: "docker://ghcr.io/lijinbio/mcp-atlas-expression-exploration@sha256:8099c255aec1b990e65299674bbc9faae9a431082503e640ed45199de1598f3f"
  cpus: "8"
  mem_gb: "16"
  time_limit: "04:00:00"
  requires-gpu: "false"
  scheduler: "optional"
  requires-network: "install"
  requires-secrets: "none"
---

# Explore gene expression in an atlas with the atlas-expression-exploration MCP server

The [aiscientist-mcp](https://github.com/lijinbio/aiscientist-mcp) server
`atlas-expression-exploration` exposes the gene-expression query as MCP tools. This skill holds no
analysis code: every step is a tool call.

- In AiScientist, use the typed tools in [On AiScientist](#on-aiscientist).
- In another MCP client such as Claude Code, call the server's tools directly.
- In a shell or batch script, use the bundled client:
  `aiscientist-mcp --server atlas-expression-exploration-mcp call <tool> '<json>'`.

For new marker figures, submit the whole list with `figures_only=true`. The job scans the
atlas once for the panel, normalizes counts by each cell's full library and renders PNGs.
Read `files` and `skipped` from the completed `query_status`. Choose the default full query
when the user needs donor support, per-cell values, PDF output or a report. It also writes
`query.h5ad` and the applicable summary tables for downstream tools.

The original author-format benchmark used the Human Retina Cell Atlas snRNA-seq object:

- 3,177,310 nuclei x 36,601 genes, raw counts in `X` (CSR, 8.30e9 non-zeros, 19.5 GB gzip h5ad);
- 10 major classes, 123 cell types, 3 retinal regions, 104 donor labels.

**Standalone reference for the 0.1.0 algorithms.** A fresh process read the author retina atlas
with eight readers and no precomputed expression index. The 47-marker panel rendered four PNGs
in 25.69 s on a cold local file (0.91 GiB peak process-tree PSS). A single RHO query, including
its paired UMAP, took 18.45 s. These times measure the standalone implementation and exclude
MCP transport and job scheduling.

**MCP 0.1.0 source, full retina atlas.** Using a fresh stdio client/server, eight reader
workers and new query directories on the shared filesystem, the 47-marker figures-only
request took 36.17 s through process exit and peaked at 1.77 GiB process-tree PSS. The
single-RHO request took 27.45 s and 1.63 GiB. The 47-marker full query through all plot
exports and the report took 43.13 s and 1.78 GiB. These are individual source-environment
measurements with unmanaged filesystem caches.

**CELLxGENE eye mirrors, MCP 0.1.0 source.** A fresh stdio client/server ran both
query modes on 28 versioned scRNA-seq and snRNA-seq files (20,587–3,177,310 cells per
file), covering RPE/choroid, ocular surface, optic nerve, retina and trabecular
meshwork/ciliary body. All 47 marker columns, full-library sums and per-cell normalized
values matched an independent pass over each raw matrix; maximum absolute
log-normalization error was zero. The full query also reproduced the figures-only PNGs.
Figure requests took a median 24.57 s (14.99–134.74 s, highest server-tree PSS
1.71 GiB). Full queries including the single-marker export and report took a median
20.33 s (14.31–78.00 s, highest PSS 1.82 GiB). The full query followed the figure
query on each node. Times include server startup and shared-filesystem effects.
[Versioned eye-atlas validation](https://github.com/lijinbio/aiscientist-mcp/blob/atlas-expression-exploration-v0.1.0/packages/atlas-expression-exploration/benchmarks/human-eye-atlas.md).

**Dataset-specific literature panels.** Choose markers for the tissue and subset in the request.
The 28-file validation tested 95 genes across 26 panels, with source publications and expected
phenotypes recorded before running each query. All 149 gene requests resolved to unique features.
All 141 directly comparable published groups had detectable RNA. Eight expectations span multiple
annotated states. Use the report's marker summary to compare detection, pooled CP10k and eligible
donors, then consult the detailed table for ties, shared lineage markers and exceptions.
[Per-dataset panels, citations and measured results](https://github.com/lijinbio/aiscientist-mcp/blob/atlas-expression-exploration-v0.1.0/packages/atlas-expression-exploration/benchmarks/eye-markers.md)

**Reader parameters on five eye regions.** The five-region reader sweep used the same 47 markers
and eight workers. With four million stored entries per block, median read times
(two fresh processes per atlas) were 0.28 s for a 21,625-cell RPE/choroid Schwann
subset, 2.30 s for trabecular meshwork/ciliary body, 5.08 s for ocular surface,
8.13 s for optic nerve and 31.24 s for the 3,177,310-cell retina mirror. These times
cover count selection, full-library sums and sparse matrix assembly. They exclude
plotting. On the largest mirror, the same one-million-entry read took 184.77 s first
and 29.43 s on repeat; the shared filesystem cache was unmanaged.
[Versioned Schwann-cell H5AD](https://datasets.cellxgene.cziscience.com/05750780-34b4-4ba0-a5a2-77e8585ad953.h5ad)
and [versioned retina H5AD](https://datasets.cellxgene.cziscience.com/25f1558d-c1f8-49f8-addc-b778d8cbd4aa.h5ad).

**Example with a different panel.** In the human choroidal Schwann-cell subset,
a full query for `MPZ,PRX,MBP,SCN7A,NGFR` found 936 of 1,322 myelinating nuclei
expressed MPZ (70.80%). That group ranked first in pooled library-normalized counts
for MPZ, PRX and MBP. SCN7A ranked first in nonmyelinating cells. NGFR ranked first in
repair-like cells and second in the broader nonmyelinating label. These are descriptive
observations for the tested subset. [Human posterior-eye marker study](https://doi.org/10.1073/pnas.2306153120).

**MCP 0.1.0 tool examples.** On a 320-cell synthetic atlas, an in-process MCP client with the inline
executor ran the RHO and LRAT/RHO figures-only requests and checked the four returned PNGs.
Full LRAT and LRAT/RHO queries returned RPE as the top LRAT class, produced the dot, violin
and feature exports and wrote the report. Exporting RHO from the full panel preserved the
panel overview. The resolver mapped CRALBP, rho and ABCR to RLBP1, RHO and ABCA4.

With the published 0.1.0 image under Apptainer, the CLI listed all nine tools and produced four
RHO PNGs from the synthetic fixture. A fresh five-marker request against the 21,625-cell human
choroidal Schwann-cell file read `raw/X` and returned the cell-type dot plot, violin and UMAP.

Earlier MCP tests:

- **Full atlas, conda env, Slurm.** The LRAT query through §5 with the one-shot CLI (every call
  starts the server), with common 0.0.2 and atlas-expression-exploration 0.0.2. The tables and
  PNGs were identical to those of an earlier commit and agreed with a direct scanpy run to a
  relative 3.7e-6. Version 0.0.3 changes only the image font, and its install command (§1) was
  run as written.
- **Image, apptainer.** The four-gene query `LRAT,CRALBP,rho,ABCR` on a 40,000-nucleus subset,
  with one `apptainer exec --containall` per call and `AISCI_EXECUTOR=inline`. The tables and the
  PNGs were identical to those of the conda env.
- **Full atlas, image 0.0.4, apptainer in a Slurm job.** The query `RPE65 LRAT rho` on the full
  object, one `apptainer exec --containall` with `AISCI_EXECUTOR=inline` in a 4-CPU job: 7 min 59 s
  and 2.2 GB peak (Slurm MaxRSS). The LRAT and RHO rows of `summary_majorclass.tsv` equal those
  written by 0.0.3 for the same atlas in every numeric column (20 rows). The conda install of
  §1 was not run again with the 0.0.4 or 0.0.5 tags.
- **Image 0.0.5, an atlas without a class column.** A 400-cell atlas laid out like the lens file
  of the Human Eye Cell Atlas: `cell_type` (6 values) and `donorid`, no class column, and
  `dataset`, `technology` and `tissue` with one value each. With
  `ATLAS_OBS_COLS=,cell_type,,donorid` the query `CRYAA, CRYBB2, MIP` ran through
  `write_report` in the image (`AISCI_EXECUTOR=inline`). The table, dot plot and violin plot are
  by cell type; `plot_dotplot` names the class plot in `skipped`; `get_summary` at the default
  level returns the cell-type rows with a `note`, and at `region_class` an error that says the
  atlas has no class and region column.

Replace every `/path/to/...`, `<partition>` and `<account>` with your own values.

| Tree | Holds | Example |
| --- | --- | --- |
| server install | a conda env with the two aiscientist-mcp packages | env `visionkb_mcp` |
| data dir (`AISCI_DATA_DIR`) | `atlas-expression-exploration/<query_id>/`: `query.h5ad`, tables, figures, report, job record | `/path/to/data/aiscientist-mcp` |

The atlas is only read, never written.

## When to use

- "Show gene X (and Y) across cell types or classes" in an annotated atlas with raw counts: a dot
  plot, a violin plot, a UMAP feature plot, and a citable table.
- Checking where a candidate gene is expressed before a donor-aware DE or a follow-up experiment.
- Installing, registering or troubleshooting the `atlas-expression-exploration` MCP server.

## When NOT to use

- Comparing conditions or cell types statistically: use a donor-aware pseudobulk DE. The
  percentages and means here are descriptive.
- An atlas with only normalized expression. The workflow needs original counts and matching gene identifiers.
- Computing a composite signature score. This workflow displays each requested gene separately.

## On AiScientist

AiScientist's pinned MCP bridge exposes typed tools when this skill is installed and allowed,
its image matches the server's digest pin, and the deployment has an approved atlas configured.
Attach that atlas or its authorized session copy. For PNG figures, check that the deployed
`submit_query` schema exposes `figures_only`, submit all requested genes with that option,
and collect the completed `query_status.files`. For donor statistics or a report, use the full
query sequence below. Older bridges can use this sequence as well.

`resolve_genes` → `submit_query` → `query_status` → `get_summary`, `plot_dotplot`,
`plot_violin`, `plot_featureplot` → `atlas_write_report(query_id)`.

Use the returned `query_id` for results and report calls. `list_queries` lists previous queries
in this run. `atlas_write_report` is the AiScientist name for the server's `write_report` tool;
it creates the query's `report.md`. AiScientist's separate `write_report` plan step requests the
whole run's manuscript. Use `atlas_write_report` for the Atlas query report. The generic MCP
and CLI examples below retain the server's name `write_report`.

The bridge chooses `ATLAS_OBS_COLS` from the attached file's column names and category counts.
An atlas with no class column, such as the lens files of the Human Eye Cell Atlas, gets its
results by cell type: there is no class-level table or dot plot, and the tools say so. Report
what `skipped` and `note` say instead of describing a class-level result.

The bridge supplies the approved dataset mount, `ATLAS_H5AD`, `AISCI_DATA_DIR`,
`AISCI_EXECUTOR=inline`, job resources and artifact collection. Pass `genes` unchanged; if
specifying `atlas`, use the attached dataset or its authorized source. The bridge validates
that path and omits it from the MCP arguments so the server reads the bound session copy.
`submit_query` finishes inside its outer CPU allocation before returning. Full-query figures,
`summary_*.tsv`, `gene_resolution.tsv` and `report.md` appear in the run's
`gene_expression/<query_id>/` artifacts.

Direct `run_in_environment` shell calls for this skill are refused. If the typed tools are
unavailable, check the deployed bridge, skill/image binding and approved atlas configuration.
The installation, environment and client setup in §§1–3 below are for standalone clients;
AiScientist supplies those settings through its deployment.

## 1. Install the server

The install is pinned to release tags of `lijinbio/aiscientist-mcp`: `common-v0.0.4` and
`atlas-expression-exploration-v0.1.0`.

```bash
mamba create -y -n visionkb_mcp -c conda-forge python=3.13.18 scanpy=1.12.5 anndata=0.13.4 pyarrow=26.0.0 mcp=2.3.0 libdeflate pytest ruff

source "$(conda info --base)/etc/profile.d/conda.sh"
conda activate visionkb_mcp
for t in common-v0.0.4 atlas-expression-exploration-v0.1.0; do
  pip install --no-deps --force-reinstall "git+https://github.com/lijinbio/aiscientist-mcp@${t}#subdirectory=packages/${t%-v*}"
done
aiscientist-mcp --server atlas-expression-exploration-mcp tools   # lists the 9 tools below
```

The solve resolved to numpy 2.5.4, pandas 3.1.0, scipy 1.18.1, matplotlib 3.11.2, seaborn 0.13.2
and h5py 3.16.0 in the historical installation. For eligible gzip-compressed CSR inputs the accelerated reader uses the conda environment’s libdeflate headers and library. Make a system C compiler available as `cc` on the worker’s PATH. Without these components the server uses its standard bounded reader.

**Container.** The same server as a pinned image, with Nimbus Sans for the Helvetica figure text.
With `--containall` the settings of §2 pass as `APPTAINERENV_<name>`, and each call is a fresh
container, so use `AISCI_EXECUTOR=inline` inside a Slurm job:

```bash
apptainer pull mcp-atlas-expression-exploration_0.1.0.sif docker://ghcr.io/lijinbio/mcp-atlas-expression-exploration@sha256:8099c255aec1b990e65299674bbc9faae9a431082503e640ed45199de1598f3f
export APPTAINERENV_ATLAS_H5AD=/path/to/atlas.h5ad APPTAINERENV_AISCI_DATA_DIR=/path/to/data/aiscientist-mcp APPTAINERENV_AISCI_EXECUTOR=inline
S="apptainer exec --containall --bind /path/to mcp-atlas-expression-exploration_0.1.0.sif aiscientist-mcp --server atlas-expression-exploration-mcp"
$S tools
```

Then use this `$S` in §5. The earlier subset image test ran each call in 9-19 s on a 40,000-nucleus subset, against
minutes for a conda env on a network filesystem, where importing scanpy alone took 1-2.5 min.

## 2. Configure

The server reads its settings from environment variables. Set them where you register it (§3),
or export them before using the CLI.

| Variable | Meaning | Tested value |
| --- | --- | --- |
| `ATLAS_H5AD` | default atlas H5AD with counts in author `X` or CELLxGENE `raw/X` and coordinates in `obsm/X_umap` | `/path/to/atlas.h5ad` |
| `AISCI_DATA_DIR` | data root; this server writes under `<root>/atlas-expression-exploration/` | `/path/to/data/aiscientist-mcp` |
| `ATLAS_HGNC` | HGNC complete set; downloaded on first use if missing | `<root>/atlas-expression-exploration/hgnc_complete_set.txt` |
| `ATLAS_OBS_COLS` | defaults to `auto`. An explicit list sets class, cell type, region, donor and optional extra columns. Use an empty field for an absent class or region, e.g. `,cell_type,,donorid` | `auto` |
| `ATLAS_CLASS_ORDER` | display order of classes; others are appended alphabetically | `Rod,Cone,HC,BC,AC,RGC,MG,Astrocyte,Microglia,RPE` |
| `AISCI_EXECUTOR` | `slurm` (sbatch), `local` (background process on this host) or `inline` (foreground; the call returns when the step ends) | `slurm` |
| `AISCI_SLURM` | sbatch options of the first attempt | `--partition=<partition> --account=<account> --cpus-per-task=8 --mem=16G --time=04:00:00` |
| `AISCI_SLURM_FALLBACK` | sbatch options after a preemption, e.g. a non-preemptible partition | same, with the fallback partition |
| `AISCI_JOB_PREFIX` | optional; prepended to the job command, e.g. `apptainer exec --bind /data image.sif` | unset |

For H5ADs identified by their CELLxGENE schema reference, the server reads `raw/X` when
present and resolves symbols against its matching `raw/var/feature_name`. Stable feature
IDs distinguish duplicated symbols. On the eye mirrors, `auto` uses `majorclass` when
available, `author_cell_type` (fallback `cell_type`), `Region` (fallback `tissue`)
and `donor_id`. Author-format files retain the configured author mapping and counts in `X`.

Version 0.1.0 labels missing annotations as `NA`. The figures-only job uses class and cell-type
annotations. The full query also uses donor, region and any configured extra columns. The CSR
reader defaults to 4,000,000 stored entries per worker block. `ATLAS_WORKERS` and
`ATLAS_BLOCK_NNZ` control reader concurrency and block size. The default is up to eight workers,
capped by the available CPUs and the Slurm allocation. `ATLAS_BLOCK_NNZ=1000000`
reduced reader memory in the parameter sweep. `ATLAS_GRID_SIZE` sets the single-marker raster side
(default 440) and `ATLAS_EXPRESSION_BINS` sets the positive violin-bin count (default 512).
Choose the executor by how the server is called:

- `slurm` for a server on a login node, persistent (an MCP client) or one-shot (the CLI).
- `local` only for a persistent server that itself runs on a compute node: the job is a
  detached child of the server and ends if the server or its container exits.
- `inline` when every call is a fresh process or container on a compute node, e.g. one
  `apptainer exec` per call; `submit_query` then blocks until the step ends.

## 3. Register the server

**Claude Code.** This is the command that was tested. The `timeout` (ms) covers the plot tools on
millions of cells:

```bash
claude mcp add-json --scope project atlas-expression-exploration '{"type":"stdio","command":"/path/to/envs/visionkb_mcp/bin/atlas-expression-exploration-mcp","env":{"ATLAS_H5AD":"/path/to/atlas.h5ad","AISCI_DATA_DIR":"/path/to/data/aiscientist-mcp","AISCI_SLURM":"--partition=<partition> --account=<account> --cpus-per-task=8 --mem=16G --time=04:00:00","AISCI_SLURM_FALLBACK":"--partition=<partition> --account=<account> --cpus-per-task=8 --mem=16G --time=04:00:00"},"timeout":900000}'
claude mcp get atlas-expression-exploration   # project scope: "Pending approval" until you run `claude` and approve
```

`--scope project` writes `.mcp.json` in the current directory, which can be committed for a team.
Use `--scope user` for yourself everywhere. **Other MCP clients:** put the same object under
`"mcpServers": {"atlas-expression-exploration": {...}}` in the client's configuration.

## 4. Tools

| Tool | Arguments | Returns | Historical timing |
| --- | --- | --- | --- |
| `resolve_genes` | `genes` (comma- or space-separated), `atlas` | `resolution`: query, atlas_gene, method, candidates | seconds |
| `submit_query` | `genes`, `atlas`, `rerun`, `figures_only` (default false) | `query_id`, `state`, `job_id`, `resolution` (returns at once, or at the end with `inline`; reuses a finished or running query) | seconds |
| `query_status` | `query_id` | `state` (PENDING, RUNNING, COMPLETED, FAILED), `job_id`, `note`, `elapsed_s`; completed figures-only jobs also return `files` and `skipped` | seconds |
| `get_summary` | `query_id`, `level` (`majorclass`, `celltype`, `region_class`), `gene`, `top` | `rows` ranked by pseudobulk CP10k, `table` path | seconds |
| `plot_dotplot` | `query_id` | `files`: `dotplot_<class>.pdf/.png`, `dotplot_<celltype>.pdf/.png`; `skipped`: a plot left out and why | 6-9 min* |
| `plot_violin` | `query_id`, `groupby` | `files`: `violin_<groupby>.pdf/.png` | 7 min* |
| `plot_featureplot` | `query_id`, optional resolved `gene` from the full query | `files`: panel or single-marker PDF/PNG paths | 6-7 min* |
| `write_report` | `query_id` | `file`, `markdown` | 5-6 min* |
| `list_queries` | none | `queries`: query_id, state, genes | seconds |

"seconds" is the tool's own work. \* Earlier server versions on the full atlas, one-shot CLI call from a conda env on a network
filesystem. Most of that time is starting the server and importing scanpy, which every one-shot
call pays: there, even the first `submit_query` took 6.5 min to reach `sbatch`. A persistent MCP
session pays it once, and the image ran each call in 9-19 s on the subset.

The tools behave as follows:

- `query_status` resubmits a preempted Slurm job with `AISCI_SLURM_FALLBACK` and says so in
  `note`.
- Every tool rejects a `query_id` outside the data directory.
- The plot and report tools refuse to run until the query is `COMPLETED`.
- An atlas without a class column (empty first position of `ATLAS_OBS_COLS`) has no `majorclass`
  or `region_class` table and no dot plot by class: `get_summary` at `majorclass` returns the
  cell-type rows with a `note`, `plot_violin` groups by cell type, and `write_report` reports by
  cell type and says so. Without a region column there is no `region_class` table.
- `plot_dotplot` names in `skipped` a plot it left out: a missing column, or one with a single
  value, which groups nothing.

## 5. Run a query

**PNG figures.** Call `submit_query` with `{"genes":"RHO","figures_only":true}` to get
a single-marker view, or pass a comma-separated marker panel in the same request. Copy
the returned `query_id` into `query_status` and poll to completion. Return its PNG
paths, including any skipped groups. For a one-gene result with class annotations,
the UMAP displays two aligned 440 × 440 grids. At each occupied pixel the left panel
shows the most frequent major class and the right panel shows the maximum expression.
A minority cell can supply that maximum. Use the class dot plot for the fraction of
expressing cells. Blank pixels have no cells with finite coordinates. Gray on the
expression map means zero, and expression colors saturate at the positive 99th percentile.

Multi-gene overviews use a 220 × 220 maximum-expression grid per gene. If the atlas lacks
class labels, the feature plot displays expression alone. Violins count every cell, retain
zero counts separately and use 512 positive bins and group-specific Scott smoothing.
Across 87 variable full-group contours in five human eye datasets, the 512-bin outline
had 0.042–0.093% median integrated absolute width error per atlas relative to an
unbinned Scott KDE (worst contour 0.456%). On the five 440 × 440 UMAPs, 99.24–99.97%
of cells shared their pixel’s modal label. Pixel maxima can still come from a minority
class. Dot sizes show the full-cell detection percentage and colors show mean
log-normalized expression.

**Full query.** Leave `figures_only` false for tables, PDFs, a report or follow-up plots.
On a completed full query, `plot_featureplot(query_id, gene="RHO")` selects one resolved
marker from the panel. Use its returned file paths. With no `gene`, the tool renders
the query's entire panel.

The full-query calls from the historical run follow in order. Replace QUERY_ID with the value returned by the current server. Each is shown as the MCP tool call and its
shell form. In Claude Code, the same calls are the tools
`mcp__atlas-expression-exploration__resolve_genes`, `..._submit_query`, and so on, with the same
JSON arguments.

```bash
S="aiscientist-mcp --server atlas-expression-exploration-mcp"

# 1. Check the names first (seconds; a typo or an ambiguous alias shows up here).
$S call resolve_genes '{"genes": "LRAT"}'

# 2. Start the full-atlas step; copy its returned query_id.
$S call submit_query '{"genes": "LRAT"}'

# 3. Poll until COMPLETED (tested with 0.0.4: 8 min, 2.2 GB peak).
$S call query_status '{"query_id": "QUERY_ID"}'

# 4. Results.
$S call get_summary '{"query_id": "QUERY_ID", "level": "majorclass", "top": 3}'
$S call plot_dotplot '{"query_id": "QUERY_ID"}'
$S call plot_violin '{"query_id": "QUERY_ID"}'
$S call plot_featureplot '{"query_id": "QUERY_ID"}'
$S call write_report '{"query_id": "QUERY_ID"}'
```

For several genes, pass them in one call (`"LRAT,CRALBP,rho,ABCR"`): the atlas is loaded once for
all of them.

## 6. Validate before using the output

A completed figures-only query records the generated PNG paths and any skipped plots in
`figures.json`. A completed full query writes these files under
`$AISCI_DATA_DIR/atlas-expression-exploration/<query_id>/`:

| File | Contents |
| --- | --- |
| `gene_resolution.tsv` | query, atlas gene, method, candidates |
| `query.h5ad` | all cells x query genes: `X` log1p(CP10k) using full-transcriptome totals, `layers["counts"]`, ordered categories, `uns["query"]` |
| `summary_{majorclass,celltype,region_class}.tsv` | per group and gene: `n_cells`, `n_expressing`, `pct_expressing`, `mean_lognorm`, `pseudobulk_cp10k`, `n_donors`, `donor_median_cp10k`, `donor_q25_cp10k`, `donor_q75_cp10k`, `frac_donors_detected`, `rank_pseudobulk` |
| figures | `dotplot_*`, `violin_*`, `featureplot` as PDF (editable Helvetica text, rasterized scatter) and PNG |
| `report.md` | summary of the above |
| `state.json`, `done.json`, `job.sbatch`, `job.log` | job record: command, options, job IDs, final state, `/usr/bin/time -v` output |

Check these, in this order:

1. **Resolution** (`resolution` in the `submit_query` result).
   - Every query should have an `atlas_gene`.
   - Report `hgnc_alias` and `hgnc_previous` as reassignments.
   - `ambiguous` lists the candidates; query one of them explicitly.
   - `unresolved` lists close matches.
2. **The job** (`done.json` and `job.log`).
   - `COMPLETED`, with the expected numbers of cells and genes in the logged AnnData.
   - A peak memory close to the request means the next run needs more.
3. **Donor support** for the top groups (`get_summary`): `n_donors` and `frac_donors_detected`.
   - A high percentage in a group with few donors is weak evidence.
   - In the tested atlas, RPE had 863 nuclei and 19 donors with at least 10 nuclei.
4. **Ambient RNA.** Low-level detection across many classes is expected for abundant
   transcripts. Rod genes are found in 5-30% of non-rod nuclei. Small clusters that light up for
   several unrelated rod genes point to contamination or doublets, not expression.

What the reference run looked like:

- LRAT peaks in RPE (6.29 pseudobulk CP10k, 75.7% of nuclei, all 19 donors), 27-fold above
  MG (0.231 CP10k, 7.1% of nuclei).
- Positive controls in one query, `LRAT,CRALBP,rho,ABCR`:
  - `rho` → RHO (case-insensitive), highest in Rod;
  - `ABCR` → ABCA4 (HGNC previous symbol), in Rod and Cone;
  - `CRALBP` → RLBP1 (HGNC alias), in RPE and MG.

## Report

Include:

- the query and each name's resolution method;
- the atlas (path, cells, genes) and the normalization;
- the `query_id`, the Slurm job ID(s) and partition from `state.json`;
- the aiscientist-mcp release tags (or the image digest);
- the top groups, each with `pct_expressing`, `pseudobulk_cp10k` and donor support;
- the figures;
- the caveats: nuclear transcripts, ambient RNA, descriptive statistics, and pooled donor labels
  counted as one donor.

Keep "the run completed" separate from "the pattern is supported across donors".
