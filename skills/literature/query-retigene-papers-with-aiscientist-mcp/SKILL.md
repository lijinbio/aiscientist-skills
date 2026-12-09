---
name: query-retigene-papers-with-aiscientist-mcp
description: Answer a question about inherited retinal disease genes from RetiGene, by calling the retigene-rag MCP server of the aiscientist-mcp repository. Its tools look genes up in the RetiGene gene table (status, inheritance, phenotype and functional categories, diseases, expression, key papers; exact lists and counts), search the RetiGene papers (about 1,700 full texts) by keyword and by embedding, run a corpus-wide curation that grades each gene from its own sentences, each row with a verbatim quote, PMID and page, and read a table of the mechanisms the papers state per gene (HI, DN, GOF, LOF). Use when asked what RetiGene records about a gene, which genes meet conditions ("autosomal dominant LCA genes"), which genes the RetiGene papers report with a property ("What are haploinsufficient genes in RetiGene papers?"), what these papers say about a gene, disease or method, or to install or register this server. For another corpus without the server, use read-whole-corpus-with-claude.
license: MIT
compatibility: Requires the aiscientist-mcp packages (common, retigene-rag) or the pinned server image, a copy of the RetiGene index (about 440 MB) with a RetiGene gene table release for the lookups, an MCP client or the bundled CLI client, and a model set in the server's environment (a Claude key or an OpenAI-compatible endpoint; validated on Claude Haiku 5.5). The skill holds no secret. No GPU. Network for the model calls.
metadata:
  category: literature
  version: "0.0.8"
  status: community
  author: "Yijun Sun"
  tags: "literature, rag, mcp, retina, inherited-retinal-disease, haploinsufficiency, gene-curation, claude"
  tested-with: "aiscientist-mcp common 0.0.2 and retigene-rag 0.0.1 (pip, and the image of containers/retigene-rag; the measurements here refer to 0.0.1 unless marked; 0.0.7 to 0.0.10 were run on the index and gene table below with Claude Haiku 5.5, the curation and agents reading its A genes with verify_genes and record_verdicts; 0.0.11's gene-mechanism tools were run on the package's test index, and on the lab's index the table build was estimated, not yet run; 0.0.12's search_passages ranking was compared with 0.0.11's on the lab's index, RCHENLAB/AiScientist #152 item 7), mcp 2.3.0, anthropic 1.13.0, Python 3.13.3, Claude Haiku 5.5 and Claude Sonnet 5.5, Claude Code 2.1.205; the RetiGene index of 2026-10-11 (1,736 papers, 426,706 sentences) and the RetiGene gene table v1.15 (779 records)"
  compute: "one curation: 2.5-3.5 min, 711-770 model calls, 2.2-2.4 M input and 0.45-0.49 M output tokens, $0.31-0.39 with Claude Haiku reading and reviewing ($0.78 with a Claude Sonnet review); asked again it is reused at once, and with rerun it takes 17 s from the reply cache; a gene table lookup answers in one call (27 questions asked twice with Claude Haiku: 53 of 54 correct, the 44 table questions in about 2 turns each); other calls 2-15 s each as one-shot CLI or container calls, most of it loading the corpus (about 2 GB of memory), except verify_genes, record_verdicts and read_passage, which since 0.0.10 read a look-up in RETIGENE_CACHE (2-7 s in a Slurm job on HPC3; the first after a curation from an older release builds it, 16-31 s); no GPU"
  image: "docker://ghcr.io/lijinbio/mcp-retigene-rag@sha256:929fc30828a92bfe8e69c2e3a9e7299320818333a61e5d7384a363768eeed686"
  cpus: "2"
  mem_gb: "8"
  time_limit: "01:00:00"
  requires-gpu: "false"
  scheduler: "none"
  requires-network: "runtime"
  requires-secrets: "none"
---

# Query the RetiGene papers with the retigene-rag MCP server

The [aiscientist-mcp](https://github.com/lijinbio/aiscientist-mcp) server `retigene-rag` exposes two
sources as MCP tools: the RetiGene gene table, a curated database of inherited retinal disease genes, and
the RetiGene corpus, the full text of those genes' key papers. This skill holds no code and no secret: every step is a tool call, and the
curation reads with the model of whoever runs the server, set by the variables in step 2.

- In an MCP client such as Claude Code, call the tools directly.
- In a shell or batch script, use the bundled client:
  `aiscientist-mcp --server retigene-rag-mcp call <tool> '<json>'`.

The index is the AiScientist shared dataset `retigene`: 1,736 papers with text, 39,563 passages, 426,706
sentences, the passages' PubMedBERT vectors, the paper manifest and the HGNC table. It is only read, never
written. The gene lookups read a RetiGene gene table release, `Full_gene_table_v<version>.tsv` from
https://retigene.erdc.info/, which the server does not ship: put it in the index folder or its
`gene_table/` folder, or name it with `RETIGENE_GENE_TABLE`. Replace every `/path/to/...` with your own values.

## When to use

- "Is PRPF31 an established gene, and how is it inherited?", "Which genes cause autosomal dominant LCA?",
  "How many cilium genes cause RP?": what RetiGene itself curates. `get_gene` and `find_genes` answer from
  the gene table, exactly and completely, with no model call. Do not search the papers for these.
- "Which genes in the RetiGene papers are haploinsufficient?" or another list of every gene with a
  dosage property: the curation reads every sentence that states it, not the top-k passages.
- "Which AD RP genes do the RetiGene papers state a dominant-negative mechanism for?", "Is RHO's mechanism
  stated as gain of function?": `find_mechanisms` and `get_mechanism_evidence` read the gene-mechanism table,
  with no model call (step 5).
- "What do the RetiGene papers say about PRPF31 / Coats disease / AAV dosing?": search by meaning or by
  exact words, then read the passages.
- Installing, registering or troubleshooting the `retigene-rag` server.

## When NOT to use

- Another corpus, or no server: `read-whole-corpus-with-claude` reads a `chunks.jsonl` directly.
- Evidence outside these papers (ClinGen, OMIM, PubMed at large): the grades use the corpus text only.
- A property other than haploinsufficiency for the curation: its rules are written for that one. Use
  `find_mechanisms` for dominant-negative, gain- or loss-of-function genes, and `search_sentences` and
  `read_passage` for others.

## 1. Install the server

The install is pinned to release tags of `lijinbio/aiscientist-mcp`: `common-v0.0.2` and
`retigene-rag-v0.0.12`.

```bash
python3.13 -m venv /path/to/envs/retigene-mcp
source /path/to/envs/retigene-mcp/bin/activate
pip install mcp==2.3.0 anthropic==1.13.0 numpy
for t in common-v0.0.2 retigene-rag-v0.0.12; do
  pip install --no-deps --force-reinstall "git+https://github.com/lijinbio/aiscientist-mcp@${t}#subdirectory=packages/${t%-v*}"
done
aiscientist-mcp --server retigene-rag-mcp tools   # lists the 17 tools below
```

`search_passages` also needs the embedding stack, CPU only:
`pip install --index-url https://download.pytorch.org/whl/cpu torch==2.15.0 && pip install sentence-transformers==6.2.0`.
The curation and the other tools do not.

**Container.** The image holds the server, the embedding stack and the query model at the revision that made
the index's vectors (its vectors for stored passages equal the stored ones, cosine 1.000000). It was tested
one container per call, with the index mounted read-only and `AISCI_EXECUTOR=inline`:

```bash
docker run --rm -e AISCI_EXECUTOR=inline -e AISCI_DATA_DIR=/work/data -e RETIGENE_INDEX=/index \
  -e ANTHROPIC_API_KEY -v /path/to/datasets/retigene/v2026.11:/index:ro -v /path/to/work:/work \
  ghcr.io/lijinbio/mcp-retigene-rag@sha256:929fc30828a92bfe8e69c2e3a9e7299320818333a61e5d7384a363768eeed686 aiscientist-mcp --server retigene-rag-mcp tools
```

With apptainer, pull the same digest (`apptainer pull mcp-retigene-rag_0.0.12.sif docker://...`), pass the
settings as `APPTAINERENV_<name>` and bind the index and the data folder.

## 2. Configure

| Variable | Meaning | Tested value |
| --- | --- | --- |
| `RETIGENE_INDEX` | a version of the shared dataset `retigene` | `/path/to/datasets/retigene/v2026.11` |
| `RETIGENE_GENE_TABLE` | a RetiGene gene table release; unset: the highest `Full_gene_table_v*.tsv` in the index folder or its `gene_table/` | unset (v1.15 in `gene_table/`) |
| `AISCI_DATA_DIR` | data root; curations go to `<root>/retigene-rag/<curation_id>/` | `/path/to/data/aiscientist-mcp` |
| `AISCI_EXECUTOR` | `inline` (the call returns when the curation ends), `local` (background, for a persistent server) or `slurm` | `inline` |
| `ANTHROPIC_API_KEY` | your own Claude key, when the model is Claude (`ANTHROPIC_BASE_URL` for a proxy) | your key |
| `RETIGENE_CHECK_MODEL`, `RETIGENE_REVIEW_MODEL` | the two readers | `claude-haiku-5-5`, `claude-haiku-5-5` |
| `RETIGENE_PROVIDER`, `RETIGENE_BASE_URL`, `RETIGENE_API_KEY` | `openai` and an OpenAI-compatible endpoint instead of Claude | unset (Claude) |
| `RETIGENE_CACHE` | model replies, reused by later curations, and the corpus look-up (about 32 MB per index); must be writable, or those calls load the corpus | `<root>/retigene-rag/cache` |

## 3. Register the server

**Claude Code.** The key is read from your environment when the server starts (`${ANTHROPIC_API_KEY}`),
so `.mcp.json` holds no secret:

```bash
claude mcp add-json --scope project retigene-rag '{"type":"stdio","command":"/path/to/envs/retigene-mcp/bin/retigene-rag-mcp","env":{"RETIGENE_INDEX":"/path/to/datasets/retigene/v2026.11","AISCI_DATA_DIR":"/path/to/data/aiscientist-mcp","AISCI_EXECUTOR":"local","ANTHROPIC_API_KEY":"${ANTHROPIC_API_KEY}"},"timeout":900000}'
claude mcp get retigene-rag   # project scope: "Pending approval" until you run `claude` and approve
```

`AISCI_EXECUTOR=local` lets `submit_curation` return at once in a persistent session; poll `curation_status`.
**Other MCP clients:** put the same object under `"mcpServers": {"retigene-rag": {...}}`.

## 4. Tools

| Tool | Arguments | Returns | Time (tested) |
| --- | --- | --- | --- |
| `get_gene` | `gene`, `inheritance`, `phenotypes` | every record of the symbol: status, inheritance, phenotypes with their inheritance, functions, diseases, expression, key papers and whether each is in the corpus; `found: false` with similar symbols when absent. `gene` may be an HGNC previous symbol or alias (`matched_by` says which); with `inheritance` or `phenotypes`, what you are about to state, `check.differs` lists what the record does not hold | seconds |
| `find_genes` | `phenotypes`, `inheritance`, `functions`, `status`, `gene_class`, `cell_type`, `cell_group`, `tissue_expression`, `variant_spectrum`, `disease`, `group_by`, `limit` | every gene meeting all conditions: the count, all symbols, the first `limit` rows; with `group_by`, counts per value | seconds |
| `search_sentences` | `terms`, `gene`, `aliases`, `limit`, `offset` | every sentence holding a term, as `PMID p c: sentence` lines, with the total; with `gene`, only sentences naming it (`aliases=true`: or its HGNC aliases) and `gene_facts`, the table's record of it | 10 s |
| `search_passages` | `query`, `terms`, `top_k`, `gene` | the passages that best match the query by meaning and by its words, at most 3 from one paper; `terms` are more words to weigh, not a filter (`terms` in the result gives each one's passage count); with `gene`, its key papers' passages and those naming it first (`scope` on each) and `gene_facts` | 15 s |
| `read_passage` | `pmid`, `chunk` | the passage with citation, title and DOI | seconds |
| `submit_curation` | `question`, `terms`, `estimate_only`, `max_cost_usd`, `rerun` | `curation_id`, `state`, the A and B genes, time, calls, tokens, cost | 2.5-3.5 min; estimate 19 s |
| `curation_status` | `curation_id` | `state`, model calls so far; `OUTDATED` for a curation that retigene-rag 0.0.1 made, which `submit_curation` with the same terms makes again from the reply cache | seconds |
| `get_genes` | `curation_id`, `grades`, `top`, `full` | the gene table: the grade after the agent's reading (`final_grade`, `verified`, `verdict_reason`) beside the curation's; each row has `retigene` (the gene's status and inheritance there, or `not listed`) and `source_check` (the reading of an A's claim in its passage); `verification` names the A genes the agent confirmed, did not read and took down. An A whose RetiGene record is autosomal recessive only, or discarded, is B, with the record in `code_adjusted` | seconds |
| `verify_genes` | `curation_id`, `grades`, `genes`, `offset` | for the agent to read the A genes itself, a page at a time: each gene's claim (the whole sentence) inside its passage, the ids of its other claim sentences, RetiGene's record, the corpus' counter-evidence and the curation's own reading; a gene that already has a verdict is one line (its verdict and sentence) unless `genes` names it; `how` (first page) says what to decide | seconds per page |
| `record_verdicts` | `curation_id`, `verdicts` | keeps the agent's verdict on each gene (`confirmed`, `downgrade_B`, `downgrade_N`, with the sentence it rests on quoted verbatim and a reason); `accepted`, `refused` with why, and the final counts. Only a gene `verify_genes` has shown takes a verdict, and a verdict never raises a grade | seconds |
| `get_evidence` | `curation_id`, `gene`, `pmid`, `grades`, `offset`, `limit` | the sentence table | seconds |
| `evaluate` | `curation_id`, `reference` | A recall (all, 10 ocular, 5 syndromic), B apart, N listed, against the curator reference of 2026-11-04; `after_verdicts`, the same on the final grades | seconds |
| `write_report` | `curation_id` | `report.md`: the A genes (those the agent confirmed, and apart those it did not read), the B genes apart, the agent's downgrades with their reasons, the run | seconds |
| `list_curations` | none | `curations` | seconds |
| `find_mechanisms` | `mechanisms`, `genes`, `support`, `eye`, `human`, `phenotypes`, `inheritance`, `status`, `group_by`, `limit` | every edge of the gene-mechanism table meeting all conditions (`support` `stated` by default): its support, paper and sentence counts, best sentence with PMID and page, RetiGene status; with RetiGene's filters, `retigene_group` names that group's genes without such an edge | seconds |
| `get_mechanism_evidence` | `gene`, `mechanism`, `offset`, `limit` | one gene's edges and the sentences behind them, paged: what each counts as (`stated`, `hedged`, `against`, `none`) and its reading | seconds |
| `build_mechanism_table` | `estimate_only`, `max_cost_usd`, `genes` | builds the table (only when asked; an estimate by default): `build_id`, edges per mechanism and support | 10-20 min; estimate 30 s |

## 5. Look genes up in the gene table

These calls were run on RetiGene v1.15. Every answer names the release it read.

```bash
S="aiscientist-mcp --server retigene-rag-mcp"
$S call get_gene '{"gene": "PRPF31"}'                                    # established, AD, RP, RNA splicing
$S call find_genes '{"phenotypes": ["LCA"], "inheritance": ["AD"]}'      # every gene, with the exact count
$S call find_genes '{"functions": ["Cilium"], "group_by": "phenotype"}'  # counts per phenotype category
```

- Conditions combine with AND. With `phenotypes` and `inheritance` together, each listed phenotype must
  have each listed mode. `status` is `established` unless you pass `candidate`, `discarded` or `any`.
- A value the table does not hold is refused, and the error lists the values it does hold: read them and
  ask again. Inheritance is `AR`, `AD`, `XL` or `MT`.
- A symbol can have two records (established for one phenotype, a candidate for another), and a few
  records are loci; both are marked in the answer.
- `get_gene` also takes an HGNC previous symbol or alias (NPHP6 for CEP290); an alias of several RetiGene
  genes is answered with `ambiguous`, the genes it names.
- A gene's key papers are where a search of the corpus starts, not a filter: in the tested corpus, 37% of
  the sentences that name a gene are in other genes' papers.

**Mechanisms.** The gene-mechanism table holds one row per gene and mechanism (HI, DN, GOF, LOF), read once
from every corpus sentence that names one, and the sentences behind it. An edge is `stated` when a sentence that
names the gene asserts it as the paper's finding in both readings, `hedged` when it is only proposed, `contested`
with sentences for and against, and `ruled_out` with only sentences against.

```bash
$S call find_mechanisms '{"mechanisms": ["DN"], "phenotypes": ["RP"], "inheritance": ["AD"]}'  # AD RP genes with a DN statement
$S call get_mechanism_evidence '{"gene": "CRX"}'                                              # the sentences behind CRX's edges
```

- Its HI edges cover any disease and any stance; for the graded list of haploinsufficient eye-disease genes,
  use the curation (step 6).
- The lookups read the table in the index's `relations/` folder (or `RETIGENE_RELATIONS`). Without one they
  say so. `build_mechanism_table` builds one, about 2,400 model calls, $1-1.6 with Claude Haiku: call it with
  `estimate_only` first, and only when the user asks for the build.

## 6. Ask the haploinsufficiency question

These are the calls of the tested run, in order. In Claude Code they are the tools
`mcp__retigene-rag__search_sentences`, `..._submit_curation`, and so on, with the same JSON arguments.

```bash
S="aiscientist-mcp --server retigene-rag-mcp"
Q="What are haploinsufficient genes in RetiGene papers?"

# 1. What the corpus says (tested: 396 sentences hold "haploinsufficien").
$S call search_sentences '{"terms": ["haploinsufficien"], "limit": 3}'

# 2. What the curation would cost, with no model call (tested: 301 genes, $0.25-0.40, 678-753 calls).
$S call submit_curation "{\"question\": \"$Q\", \"terms\": [\"haploinsufficien\"], \"estimate_only\": true}"

# 3. The curation; note the curation_id (tested: 156 s, 712 calls, $0.31 with Claude Haiku).
$S call submit_curation "{\"question\": \"$Q\", \"terms\": [\"haploinsufficien\"]}"

ID=haploinsufficiency-<id from step 3>

# 4. Read each A gene's claim in its paper (tested: the 15 A genes take six pages), every page, then record
#    every gene's verdict in ONE record_verdicts while the pages are in front of you (an agent: in the same
#    step); the quote is the sentence's words, copied verbatim.
$S call verify_genes "{\"curation_id\": \"$ID\"}"                  # first page, with `how`
$S call verify_genes "{\"curation_id\": \"$ID\", \"offset\": 3}"   # offset = next_offset of the page before
$S call record_verdicts "{\"curation_id\": \"$ID\", \"verdicts\": [{\"gene\": \"PRPF31\", \"verdict\": \"confirmed\", \"sentence_id\": \"<id from the page>\", \"quote\": \"<that sentence>\", \"reason\": \"<one sentence>\"}]}"

# 5. The tables, the score and the report (seconds each).
$S call get_genes "{\"curation_id\": \"$ID\", \"grades\": \"A,B\"}"
$S call get_evidence "{\"curation_id\": \"$ID\", \"gene\": \"PRPF31\", \"limit\": 3}"
$S call evaluate "{\"curation_id\": \"$ID\"}"
$S call write_report "{\"curation_id\": \"$ID\"}"
```

An agent given only the server's tools does the same by itself: in all eight tested agent runs (Claude Haiku
and Claude Sonnet, the question above and "Which genes cause eye disease when one copy is lost, according to
the RetiGene papers?") it searched "haploinsufficien" with variants of its own and called `submit_curation`
once. Words for the same property ("one copy", "reduced dosage") may be added; the curation always reads
the rules' own dosage wording too, and since 0.0.5 the phrases "one copy is lost", "loss of one copy",
"single functional copy" and "heterozygous loss". Since 0.0.6 a sentence is filed under the genes it
names, and under its neighbours' genes only when it names none.

Since 0.0.7 an A needs a sentence that names the gene (or stands in a paper whose title names it) and a
RetiGene record that is not recessive only or discarded, and the review model reads the claim again in its
passage beside the corpus' statements of the gene's inheritance. Since 0.0.8 the agent reads the A genes
itself (step 4). Tested with Claude Haiku on the question above, scored against the curators' 24 genes: the
curation kept the 15 A genes and the 7 B genes apart (without the gene table FSCN2 was also A, since only
RetiGene records it as discarded); three agents read all six pages and kept the 15 A genes after their
verdicts, in 10-13 turns and about $0.02 each. Since 0.0.9 the claim sentence is shown whole (on the
AiScientist staging site PRPF4's and PRPH2's claims, cut at 240 characters, lost the words they rest on and
an agent took both to B), and a page fits the AiScientist bridge's 12,000-character transport. Since 0.0.10
the verdicts are recorded once, after the last page (an agent that recorded after every page ran out of
turns on the production site), a step done again shows the genes already judged as one line each, and these
calls no longer load the corpus.

For a question about one topic:

```bash
$S call search_passages '{"query": "PRPF31 haploinsufficiency retinitis pigmentosa", "top_k": 3}'
$S call read_passage '{"pmid": "24419317", "chunk": 0}'
```

## 7. Validate before using the output

Each curation folder `$AISCI_DATA_DIR/retigene-rag/<curation_id>/` holds `genes.csv` (one row per gene),
`sentences.csv` (one row per sentence read, with its checks), `requests.csv` (what each term found),
`curation.json` (models, terms, time, calls, tokens, cost) and `report.md`. For a gene table answer, check
`release` (the version read) and `total_genes` against the length of `genes`. For a curation check, in
this order:

1. **Coverage** (`found` in the result): sentences and genes found. A term that finds nothing, or far fewer
   sentences than `search_sentences` showed, means a typo. `found.genes_named_nearby_only` counts the genes
   that no sentence of their own names, only a neighbouring one.
2. **Grades**: every A row has a `quote` copied verbatim from the corpus, with its `pmid`, `page` and
   `sentence_id`; `code_adjusted` says where the rules changed the review model's grade, and why, and
   `source_check` how the claim read in its passage.
3. **Unresolved genes** (`unresolved`): genes whose replies could not be read are listed apart and never as
   A. `submit_curation` with `rerun=true` reads them again, the others from the cache.
4. **Against the reference** (`evaluate`): on the haploinsufficiency question every tested run (Claude Haiku 5.5
   reading) listed the 15 A genes as A (10/10 ocular, 5/5 syndromic), kept the 7 B genes apart and listed neither N gene. ABCA4 and FSCN2,
   A in the runs of 0.0.6, are B by their RetiGene record since 0.0.7, and CLN8 is N (its sentence names no gene). FH is factor H, the CFH protein (since 0.0.5, FH is not a gene in a paper on factor H, and a Roman numeral such as "II" is never taken as a gene's previous symbol or alias). With another model, run `evaluate` before
   relying on its list: its recall is its own.
5. **The agent's reading** (`verification` in `get_genes`, `after_verdicts` in `evaluate`): no A gene left
   `unverified`, and every downgrade with the sentence it rests on and its reason. Answer by `final_grade`.

## Report

Include the question, the terms, the index version (`index` in the result), the two models, the A genes and
the B genes apart, each with quote, PMID and page, the run's time, model calls, tokens and cost, and the
caveat that the grades come from the corpus text alone (FZD4 and SOX2 are B on this corpus, though ClinGen
scores them 3).
