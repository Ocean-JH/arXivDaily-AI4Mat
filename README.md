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

*Last checked: 2026-12-23 09:57:15 (SGT)*

### 1. Charting the electronic structure of experimentally known inorganic crystals

**Authors:** Junfeng Qiao, Giovanni Pizzi, Nicola Marzari

**Published:** 2026-12-21

**Category:** cond-mat.mtrl-sci

**ID:** 2612.34988v1

**Link:** [https://arxiv.org/abs/2612.34988v1](https://arxiv.org/abs/2612.34988v1)

**Summary:** Powered by recent algorithmic developments, we systematically calculate the Kohn-Sham band structure of unique, stoichiometric, inorganic, and experimentally known crystalline solids. Once materials that are predicted to be magnetic or that contain lanthanides or actinides are discarded, we are left with 24,020 crystals; we capture the electronic structure of 22,085 of these with ~2 million maximally localised Wannier functions. Thanks to this exact mapping and most compact representation, we are able to perform the ultra-fine Brillouin zone integrations needed to compute numerically precise properties, and demonstrate here their power in three distinct applications: identifying high-performance thermoelectrics, discovering candidate materials with large nonlinear Hall responses, and designing heterostructures that host two-dimensional electron gases. In addition, the curated data, the full database, and the entire provenance tree of all calculations are openly distributed, showcasing complete accessibility and reproducibility, and supporting further efforts in machine learning and materials discovery. The work highlights the power of electronic-structure driven and Wannier-based approaches in accelerating computational materials discovery for complex properties.

---

### 2. Crystoria: A Large-Scale Crystal Dataset Linking Thermodynamic and Dynamical Stability for Materials AI

**Authors:** Ke-Xin Pang, Ze-Feng Gao, Yan Gao, Zhong-Yi Lu

**Published:** 2026-10-28

**Category:** cond-mat.mtrl-sci

**ID:** 2610.38195v2

**Link:** [https://arxiv.org/abs/2610.38195v2](https://arxiv.org/abs/2610.38195v2)

**Summary:** Large-scale crystal databases have transformed materials discovery by making millions of structures and thermodynamic properties accessible to materials informatics. Yet dynamical stability remains sparsely characterized at a comparable scale because its evaluation is substantially more computationally demanding than conventional structure and energy calculations. This mismatch creates a critical gap between the rapidly expanding crystal-structure space and the physical information available for materials research and machine learning. Here we introduce Crystoria, a large-scale crystal dataset designed to bring dynamical stability to the scale of modern materials data. We construct Crystoria by systematically curating low-energy and metastable inorganic crystals, standardizing their structural identities, and combining machine-learning-accelerated structural relaxation with phonon-based dynamical screening. The resulting dataset contains 2,518,716 crystal structures, spanning 89 elements, 208 of the 230 space groups, and primitive cells containing 1-48 atoms. Among them, 1,733,459 structures (68.82%) are classified as dynamically stable, revealing substantial variation in dynamical stability across chemical and crystallographic space. By bringing dynamical stability to the scale of millions of crystal structures, Crystoria provides a physically grounded foundation for materials artificial intelligence (AI) and enables systematic exploration of the dynamical crystal landscape.

---

### 3. Staged Crystal Generation for Structure Prediction and Bandgap-Guided Discovery

**Authors:** Jiaqi Wan, Zhennan Zhang, Haoting Zhang, Junjie Wang, Jian Sun

**Published:** 2026-12-20

**Category:** cond-mat.mtrl-sci

**ID:** 2612.33361v1

**Link:** [https://arxiv.org/abs/2612.33361v1](https://arxiv.org/abs/2612.33361v1)

**Summary:** Crystal structure prediction and property-guided materials discovery rely on generating plausible crystal candidates, yet chemical composition, lattice parameters, and atomic coordinates have distinct representations and conditional dependencies. Monolithic sequence models require large parameter counts and struggle to propagate structural conditions accurately across variables. Here we present StageCrystal, a staged framework that decouples crystal generation into conditionally linked composition, lattice, and fractional-coordinate modules, using feature-wise linear modulation (FiLM) and cross-attention to unify crystal structure prediction and bandgap-guided design. Given composition alone, StageCrystal (about 65 M parameters, under one-third the size of 200 M-scale autoregressive baselines) exceeds an 80% match rate across 20 candidates on MP-20, outperforming 200 M-scale counterparts. For 3.0 eV wide-bandgap discovery, StageCrystal (about 42 M parameters) achieves a 6.3% overall yield of stability-, novelty-, and first-principles-verified target candidates. Ablations confirm that lattice FiLM conditioning and coordinate cross-attention drive these gains, establishing dependency-aware modular decoupling as a compact paradigm for crystal generation.

---

<!-- ARXIV_PAPERS_END -->
