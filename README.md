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

## Latest Papers (2)

_No new papers were found in the latest check; showing the most recent additions._

*Last checked: 2027-01-01 10:26:39 (SGT)*

### 1. MagLM: A Domain-Adapted Large Language Model Framework for Magnetic-Property Prediction and Inverse Design

**Authors:** Aditya Chopra, Nikolai Silkin, Ajay Kumar, Yaroslav Mudryk, Anis Biswas, Prashant Singh

**Published:** 2026-12-30

**Category:** cond-mat.mtrl-sci

**ID:** 2612.47541v1

**Link:** [https://arxiv.org/abs/2612.47541v1](https://arxiv.org/abs/2612.47541v1)

**Summary:** Predictive design of magnetic materials requires models that connect composition and crystal structure to magnetic performance while accounting for the variability of experimental data. We present MagLM, a domain-adapted framework built on an open-weight large language model, for magnetic-property prediction and inverse design. Four open-weight LLM configurations were evaluated on 22,597 observation-property records, with test partitions grouped by composition and measurement source. On test records yielding valid predictions from both models, multitask fine-tuning reduced mean absolute error (MAE) by 63.6-95.4% relative to the pretrained model. MAEs were 83.15 K for Curie temperature ($R^2 = 0.729$), 22.13 A m$^2$/kg for mass-specific saturation magnetization ($R^2 = 0.584$), and 47.75 kJ/m$^3$ for maximum energy product ($R^2 = 0.570$). Structural conditioning produced no statistically resolved improvement over composition-only specialists, whereas multitask learning lowered the maximum-energy-product MAE by 20 kJ/m$^3$ relative to the structure-enriched specialist (95% CI: 4.45-35.78 kJ/m$^3$). For synthesized Er$_{2-x}$Yb$_x$In ($x = 0, 0.5, 1.0$), predicted Curie temperatures were 54, 18, and 1.7 K, compared with measured values of 47, 16, and 4 K, reproducing the suppression of magnetic ordering with Yb substitution. In inverse design targeting a Curie temperature of 600 K, all evaluated formulas were valid, and 139 of 140 draws satisfied the requested crystal system. MagLM thus provides a framework for quantitative property inference and constrained candidate generation, although phase stability and target-property attainment of generated candidates require independent validation.

---

### 2. Continuous invariant-based asymmetries of periodic crystals quantify deviations from higher symmetry

**Authors:** Surya Majumder, Daniel Widdowson, Yury Elkin, Olga Anosova, Andrew I Cooper, Graeme M Day, Vitaliy Kurlin

**Published:** 2025-10-15

**Category:** math.MG

**ID:** 2510.13746v4

**Link:** [https://arxiv.org/abs/2510.13746v4](https://arxiv.org/abs/2510.13746v4)

**Summary:** Ideal symmetry is known to break down under almost any noise. One measure of asymmetry in a periodic crystal is the relative multiplicity Z' of geometrically non-equivalent units. However, Z' discontinuously changes under almost any displacement of atoms, which can arbitrarily scale up a primitive cell. This discontinuity was recently resolved by a hierarchy of invariant descriptors that continuously change under all small perturbations. We introduce a Continuous Invariant-based Asymmetry (CIA) to quantify (in physically meaningful Angstroms) the deviation of a periodic crystal from a higher symmetry form. Our experiments on several Crystal Structure Prediction datasets show that about a half of simulated crystals have high values of CIA, while all experimental structures in these datasets have CIA=0. On the other hand, many crystals with high values Z' in the Cambridge Structural Database (CSD) turned out to be close to more symmetric forms with Z'&lt;=1 due to low values of CIAs.

---

<!-- ARXIV_PAPERS_END -->
