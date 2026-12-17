# Supplemental material

Supplemental material of the paper *Can RDF Data Shapes Replace Federation Summaries? Source Selection with SCOPE*.

| Folder | Content |
|--------|---------|
| `comunica/` | The Comunica fork with SCOPE and FedUP as one source selection actor, `actor-optimize-query-operation-result-aware-source-selection`, and its engine configurations (`config-sass.json`, `config-fedup.json`, and the variants of the ablation) |
| `shex-to-summary/` | The shape index reader, the translation into LCGs, the ASK reach, and the FedUP summary builder, with unit tests at 100% coverage, including the running example of the paper |
| `testbed/` | The Ansible playbooks deploying one QLever endpoint per source on a cluster of machines, the generation of descriptive shapes with sheXer, which stand for the shapes a provider would publish, as the benchmarks publish none, and the runner (fedbench) that executes every query in its own process and checks its answers |
| `fedshop/` | The FedShop pipeline: the download of FedShop200, pinned by checksum, the specialized version with its invariant check, the ground truth, the experiment playbooks, the single-machine scripts of the path profile (`local/path_targets.py`) and of the FedUP summary by authority and first path segment (`local/fedup_path.sh`), and the runs reported in the paper (`results/official/`, listed in `results/README.md`) |
| `controlled/` | The controlled federation of Section 5.1: its hand-written shapes, the generator and validator of its data, its queries and ground truth, and its scripts to serve, summarize, run, and report |
| `result-analysis/` | The extracted results of every run, the statistical analysis, the notebooks, and the scripts generating every table and figure of the paper |

## Reproducing the paper

1. **Shapes and summaries.** `testbed/` generates the shapes of every endpoint and builds the FedUP summary, the shape index and its ASK reach (`make summaries`).
2. **Runs.** `testbed/` and `fedshop/` run every engine on every query (`make experiments`), writing one JSON file per engine and query, and a report checking the answers against the ground truth. The path profile runs on a single machine with the scripts of `fedshop/local/`, in the order given in `fedshop/README.md`.
3. **Controlled federation.** `controlled/` runs on a single machine with Docker:
   `uv run controlled generate`, `uv run controlled truth`, `scripts/endpoints.sh up`, `scripts/summaries.sh`, `uv run controlled run`, `uv run controlled report`.
4. **Analysis.** `result-analysis/` reads the reports (`make extract`), runs the statistical tests and writes the tables and figures of the paper (`make paper`). Every number of the paper comes from these files.

The statistics follow the paper: one value per query, the mean of its runs (the median for the requests); the Wilcoxon signed-rank test on the log-ratios of two engines; the geometric mean ratio with a 95% bootstrap confidence interval (10,000 resamples, seed 0), resampling whole templates on FedShop; the exact McNemar test for the numbers of correct answers; and Holm's correction over all the tests of the evaluation.
