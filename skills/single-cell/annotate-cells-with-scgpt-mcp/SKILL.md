---
name: annotate-cells-with-scgpt-mcp
description: Transfer cell labels from an approved reference model through an already configured scgpt-annotation MCP service. Use for GPU inference on an AnnData query when the validated harness and model are staged, draw the labels on a UMAP and check them against the query's own clusters, labels and marker genes with the service's comparison tool; do not substitute it for a marker-only annotation or assume the service is installed.
license: MIT
metadata:
  category: single-cell
  version: 0.1.2
  status: community
  tags: mcp, scgpt-annotation
  tested-with: aiscientist-mcp-scgpt-annotation 0.0.4, common 0.0.4, torch 2.3.0, scGPT 0.2.4, scanpy 1.11.5, anndata 0.11.4, matplotlib 3.10.9, scikit-learn 1.7.2; real GPU annotation, UMAP and comparison on 480 HECA cells
  compute: NVIDIA V100 or A30, 4 CPUs, 48 GB requested; 480 cells x 36601 genes; 0.0.4 V100 annotation with its UMAP figures 48.9 seconds (1.4 GB peak); scgpt_compare on 4 CPUs 17-28 seconds (1.0 GB peak), no GPU
  requires-gpu: 'true'
  scheduler: optional
  requires-network: install
  requires-secrets: none
  mcp-server: scgpt-annotation
  mcp-package-version: 0.0.4
  image: "docker://ghcr.io/lijinbio/mcp-scgpt-annotation@sha256:70832095d65c0e7c2292529d47d6774705b18b0be236d36f88851de5f2b8c171"
  cpus: "4"
  mem_gb: "48"
  time_limit: "01:00:00"
---

# Annotate cells with the scGPT MCP service

This is reference-model inference with the validated scGPT harness. It does not ask a language
model to name cells. Use the client's registered `scgpt-annotation` tools and advertised names;
if unavailable, retain the existing approved scGPT deployment. Do not invent an MCP prefix,
download unapproved weights, or change the released standalone workflow's environment. The pinned image is the upstream `scgpt-annotation-v0.0.4` release; external assets remain operator supplied.

## Verify external assets and GPU

The operator stages the validated `step1_preprocess.py`, `step2_inference.py` and helpers,
sets `SCGPT_REFACTOR`, and provides the trained reference through `SCGPT_MODEL_DIR`.
The reference requires `best_model.pt`, `vocab.json`, `id2type.json`, and `dev_train_args.yml`.
Harness and model are external, read-only assets; they are not bundled with this skill.
The MCP Python runtime is separate from the validated torch/CUDA scientific interpreter.

Use an authorized `.h5ad` query from `SCGPT_DATASET` or `SCGPT_READ_ROOTS`. An explicit
`model_dir` must be admitted by `SCGPT_MODEL_ROOTS`. GPU availability is checked by default;
`SCGPT_REQUIRE_CUDA=0` is an operator diagnostic setting, not evidence of GPU inference.

## Run and retrieve the result

Call `scgpt_annotate` with a stable `analysis_id` and optional admitted `dataset`/`model_dir`.
Poll `scgpt_job_status(analysis_id, task_id)` to `COMPLETED` for Slurm/local execution. Save the
Slurm job ID when present. Inline execution waits inside the caller's GPU allocation. A failed
call provides a task ID for inspecting its failure evidence; do not use stale predictions.

Collect `predictions_csv` under `artifact_root`, and verify one prediction per expected barcode.
The response contains `n_cells`, `n_cell_types`, `label_counts`, `species_harmonization`, and
`input_compatibility`. Read the per-cell confidence values from the CSV rather than assuming
that a high aggregate label count establishes accuracy.

The same call draws the labels: `figures/scgpt_umap_labels.png` (predicted labels) and
`figures/scgpt_umap_confidence.png` (per-cell confidence), with the coordinates in
`data/scgpt_umap.csv`. `embedding.source` says whether the query's own `X_umap` was used or a
UMAP was computed (normalised counts, 2,000 variable genes, PCA, 15 neighbours, fixed seed).
`confidence` summarises the per-cell values; `cells_without_prediction` and
`predictions_not_in_query` count barcodes found on one side only. A figure that cannot be drawn
leaves the labels unchanged and is reported in `figures_error`.

The original case-folding rule is retained: uppercase names are used only when their vocabulary
overlap is at least five times the exact match count and at least 1,000 genes greater. A changed
rule explicitly reports the cross-species name-based orthology assumption. New AnnData nullable
string indices/metadata are converted only in a private working copy when needed by the old
scientific environment; `input_compatibility` records those fields. Expression values and the
original query are not rewritten by that storage conversion.

## Compare the labels with the query's groups and markers

After a completed annotation, call `scgpt_compare` with the same `analysis_id`. It runs on CPU
and reads the annotation's predictions by barcode. Reference columns are the `.obs` columns named
in `reference`, else the first of `leiden`, `louvain`, `seurat_clusters`, `clusters`, `cluster`,
`majorclass`, `cell_type`, `celltype`, `cell_type_annotation`, `annotation` and `subclass` that
the query carries (at most three), else Leiden clusters computed on the query. For each column it
writes `tables/scgpt_vs_<column>_confusion.csv` and `figures/scgpt_vs_<column>_heatmap.png`, and
reports the majority agreement, adjusted Rand index, normalised mutual information, each group's
top label, purity and median confidence, and the groups below 50% purity. For the first column
it draws `figures/scgpt_umap_vs_<column>.png` (reference and labels side by side) and
`figures/scgpt_confidence_by_<column>.png`. Marker genes by predicted label go to
`figures/scgpt_marker_dotplot.png` and `tables/scgpt_marker_expression.csv`: pass `markers`
(`{"Rod": ["RHO", "GNAT1"], ...}`, matched ignoring case, missing genes listed) for canonical
markers, or it takes the top three genes of each reference group. `tables/scgpt_comparison.json`
holds the full record.

Report the agreement measures with the figures, and name low-agreement groups and
low-confidence labels rather than forcing agreement. `exact_name_agreement` is rough: reference
taxonomies name classes differently. A reference coarser than the model's labels (major classes
against bipolar or amacrine subtypes) has low purity by construction: read those rows of the heatmap,
not the purity alone. Agreement with a computed clustering is consistency with
the data's structure, not accuracy. The known mouse-to-human retinal transfer needs particular
care for glial and vascular labels. `crossvalidate-scgpt-vs-leiden` describes the same method
for a separate, hand-run analysis.

A real V100 run on 480 public human-retina cells matched the original deployed harness's
barcode-aligned predictions and confidence values with zero differences at tolerance 1e-6,
using identical weights, scientific image and prepared query. Matched A30 runs also agreed
exactly between old and new workflows. Comparing A30 with V100 preserved all 480 labels but
changed 35 confidence values by at most 0.0026; record the GPU when comparing confidence.
Nullable-string compatibility
was exercised on a new AnnData checkpoint. The released 0.0.4 image on the same 480 cells (V100) gave the
same 480 labels and confidence values as the original harness, drew both UMAP figures on the query's
`X_umap`, and `scgpt_compare` (CPU job) against `majorclass` gave majority agreement 0.677, adjusted
Rand index 0.743 and normalised mutual information 0.768: BC and AC, which the model splits into
subtypes, are the groups below 50% purity. This is migration parity, not an accuracy benchmark
or proof that a different model/species transfer is valid. Record the actual model/harness/image
identities, GPU, task IDs, cell counts, compatibility changes and collected outputs.
