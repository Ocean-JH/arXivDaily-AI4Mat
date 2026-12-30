# ArXiv Daily — AI for Materials Science

ArXiv Daily is a focused, automatically updated index of research at the
intersection of artificial intelligence and materials science.

[Browse the live site](https://ocean-jh.github.io/arXivDaily-AI4Mat/) ·
[Search the archive](https://ocean-jh.github.io/arXivDaily-AI4Mat/archive.html)

## What it tracks

- Machine learning for materials discovery and inverse design
- Crystal structure prediction
- Generative models for materials
- Related computational materials science research

The search expression, result limit, and arXiv request pacing live in
[`config.json`](config.json). The default client requests up to 100 records per
page, retaining the configured 500-result search limit. Smaller pages reduce
response time and avoid repeatedly requesting a large response during arXiv
server failures. HTTP 5xx errors and read timeouts halve the failing page size
down to 25 records, keeping the same offset and using the smaller size for later
pages. Rate limits (HTTP 429) keep the same request and respect the cooldown.
Requests remain sequential with a 10-second delay between pages (at least
3 seconds is required by the [arXiv API terms](https://info.arxiv.org/help/api/tou.html)).
Temporary HTTP and network failures retry the same page up to five times, with
60, 120, 240, then 300-second backoff and a small random delay. The starting
backoff and cap are configurable through `arxiv_retry_backoff_seconds` and
`arxiv_retry_max_seconds`. Server `Retry-After` instructions take precedence,
including HTTP dates. Retries share a 15-minute wait budget across the search;
if a cooldown exceeds the remaining budget, the search stops instead of retrying
early. Requests have 10-second connection and 60-second read timeouts.
See the
[arXiv API query documentation](https://info.arxiv.org/help/api/user-manual.html#51-details-of-query-construction)
before adapting the query for another topic.

## Local setup

Python 3.13 is used in automation.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install --requirement requirements.txt
python -m pip install --requirement requirements-dev.txt
npm install --ignore-scripts --no-package-lock
```

Run the tracker from the repository root:

```bash
python arxiv_tracker.py
```

The command contacts arXiv, updates the local paper state, and regenerates the
README, home page, archive pages, search index, feed, sitemap, and deployment
status. If arXiv remains unavailable with a rate-limit or server error after
the configured retries, an existing installation rebuilds from its latest
saved results so a temporary upstream outage does not block deployment. A failed
refresh displays a notice on the home page, records `"status": "stale"` in
`site-status.json`, and emits a GitHub Actions warning. A new generation timestamp
therefore does not imply a successful arXiv refresh. Review the resulting diff
before committing it.

## Architecture

- `arxiv_tracker.py` handles arXiv ingestion, version-aware deduplication, and
  durable state updates.
- `arxiv_client.py` adds bounded backoff and respects server cooldowns using
  the pinned `arxiv==2.2.0` client's parsing and pagination.
- `site_renderer.py` renders the paginated site, search data, feeds, sitemap,
  and health metadata from normalized paper records.
- `templates/` and `static/` contain the source HTML, CSS, JavaScript, and image
  assets.
- `data/known_papers.json` and `data/results/` are the durable ingestion state.
- `data/archive-search-index.json` is the compact public search index.
- `index.html`, `archive.html`, `archive/page-*.html`, `feed.xml`,
  `sitemap.xml`, and `site-status.json` are generated outputs.
- `scripts/prepare_site_artifact.py` validates generated HTML and assembles a
  strict allowlist of files for GitHub Pages.

The Pages artifact intentionally excludes Python source, templates, tests,
configuration, and ingestion-state files.

## Tests and validation

Run the same checks used by CI:

```bash
python -m pytest
python -m compileall -q arxiv_client.py arxiv_tracker.py site_renderer.py scripts tests
python -m ruff check .
python scripts/prepare_site_artifact.py check
for script in static/js/*.js; do node --check "$script"; done
npm run test:frontend
```

Pull requests and pushes to `main` run these checks without write permissions.

## Updates and deployment

The daily workflow runs at 06:00 Singapore time, on pushes to `main`, and when
manually dispatched. A second schedule at 12:17 Singapore time retries the
refresh if the saved status is still `stale`. A healthy status skips that
recovery run before it queries arXiv or deploys. The workflow tests the
project before generation, commits generated
changes with the GitHub Actions bot, packages only public files, and deploys
them through the protected `github-pages` environment. A final smoke check
compares the deployed `site-status.json` timestamp with the artifact from the
same run and requires `"status": "ok"`. Saved content is still deployed during
an arXiv outage, but the workflow then fails explicitly so a successful
deployment cannot hide a failed refresh.

The deployment requires **GitHub Actions** under **Settings → Pages → Source**.
The workflow rejects every other publishing source before generation begins.
It uses the repository-provided token and requires no personal access token or
deployment secret.

## Contributing

Issues and pull requests for query improvements, UI refinements, and pipeline
hardening are welcome. Please run the test and validation commands above before
opening a pull request.

## Acknowledgements

Paper metadata is provided by [arXiv](https://arxiv.org/). Please respect
arXiv's API access and attribution requirements.

---

## Latest generated paper list


<!-- ARXIV_PAPERS_START -->

## New Papers (3)

*Last checked: 2026-12-30 10:26:10 (SGT)*

### 1. Inversion of Characterization Data for Mixtures and Disordered Materials

**Authors:** Yannah J. U. Melle, Xiangrui Li, Jiawei Guo, Kumar Sundaram, Jazmyn Lu, Everett Grethel, Joshua Huang, Daniel Schwalbe-Koda

**Published:** 2026-12-28

**Category:** cond-mat.mtrl-sci

**ID:** 2612.45522v1

**Link:** [https://arxiv.org/abs/2612.45522v1](https://arxiv.org/abs/2612.45522v1)

**Summary:** Recovering atomic-scale models from diffraction, scattering, or spectroscopy data is an ill-posed inverse problem that becomes increasingly degenerate as materials become more disordered. At the same time, advances in self-driving laboratories and computational materials design require computational models capable of handling increasingly complex, real-world datasets with little to no human supervision. Here, we review how computational methods have been developed to tackle this inversion in an increasingly automated fashion. First, we frame the problem as the inference of a posterior over structures, in which the likelihood relates candidate structures to the measurement and the prior selects among structures indistinguishable by a particular measurement. Then, we survey methods from classical crystallographic solution and refinement to generative models conditioned on characterization data, specifically across mixtures and disordered materials, where learned priors carry a growing share of the inversion. Finally, we discuss the limitations of each method, the gap between simulated and experimental data, the theoretical limits imposed by degenerate observables, and the benchmarks needed to evaluate inversion methods. Addressing these challenges may extend automation toward materials whose properties are governed by disorder and processing history rather than by a single idealized structure.

---

### 2. ShiftMind: Dual-System Reinforcement Learning for NMR Structure Elucidation

**Authors:** Jiarun Liu, Yutang Ge, Xueqing Chen, Changhao Nai, Boxiao Wang, Zhaoran Feng, Yaning Cui, Hanzheng Li, Peng Jin, Fanjie Xu, Xiaohong Ji, Tianci Yangfeng, Junjie Wang, Yongqi Jin, Zheng Zhang, Hongshuai Wang, Muhao Ge, Dongxu Cui, Qi Wen, Zexu Xiao, Kun Liu, Jiankun Wang, Jinbo Hu, Wenbo Shen, Baoshuo Jia, Ye Li, Ruoxue Liao, Linfeng Zhang, Weinan E, Guojiang Zhao, Zhifeng Gao

**Published:** 2026-12-28

**Category:** cs.LG

**ID:** 2612.44685v1

**Link:** [https://arxiv.org/abs/2612.44685v1](https://arxiv.org/abs/2612.44685v1)

**Summary:** A decade of research on molecular, protein and crystal structure prediction has yielded specialist models and, more recently, LLM agents, but how best to combine them in a unified training framework remains open. We introduce dual-system reinforcement learning (RL) and use it to train ShiftMind, an agent that infers molecular structures from nuclear magnetic resonance (NMR) spectra. A frozen specialist (System 1) proposes candidates, which a reasoning language model (System 2) verifies and revises using chemical knowledge acquired during pretraining. A dual reward credits correct identifications and gives a bonus for recovering the answer when every call to System 1 ranks another molecule first. From 400613 molecular records we construct 23808 bilingual question pairs, grouped by available evidence to define a curriculum for mixed RL. Alignment RL then teaches the agent to request missing evidence and explain its ranking. We also study world modeling and on-policy distillation. ShiftMind-176B combines a looped Transformer with recursive self-improvement at inference time. Built on Flash Next with 6B active backbone parameters per token, it leads both benchmarks with Top-1 accuracies of 91.41% on Spectune-524 and 90.20% on FairNMR-500 with formula (90.82% overall). On Spectune-524, its Top-1 accuracy exceeds the specialist's top-20 coverage by 4.01 percentage points. These results suggest that agents can help chemists recover overlooked structures, raising the question of whether similar gains are possible beyond NMR.

---

### 3. Crystal Topology as a Prior for Generative Materials Design

**Authors:** Rundong Yao, Hang Xiao, Yan Chen, Xiaobin Deng, Yujie Ke, Xi Chen, Lei Wang, Siqi Shi

**Published:** 2026-12-27

**Category:** cond-mat.mtrl-sci

**ID:** 2612.43229v1

**Link:** [https://arxiv.org/abs/2612.43229v1](https://arxiv.org/abs/2612.43229v1)

**Summary:** The network of contacts between atoms shapes a crystal's stability and properties. Known crystals record such networks, yet most generative models have to infer them while placing atoms. Here we turn these coordination networks into an explicit prior. We introduce symSLICES, an encoding that compresses them by crystallographic symmetry without losing any connection. To let models read this encoding, we extend self-attention to handle multiple periodic contacts per atom pair. Without element labels, a network becomes a topology template, around which our diffusion model CryWeave generates elements and geometry. Trained only on MP20, CryWeave yields 33.40% stable or metastable, unique and novel crystals, the highest on LeMat-GenBench among open-source models without reinforcement learning. Choosing templates from crystals near a target bandgap or bulk modulus steers generation without fine-tuning and outperforms property-fine-tuned MatterGen. Templates also improve Chemeleon2 and MatterGen. Crystal databases thus become libraries of reusable coordination networks for inverse design.

---

<!-- ARXIV_PAPERS_END -->
