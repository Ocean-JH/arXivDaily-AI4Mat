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

*Last checked: 2026-12-16 17:42:25 (SGT)*

### 1. Explainable Learning of Debye Temperature for Physics-Guided Materials Discovery

**Authors:** Shaswat Pathak, Vardhman Dwivedi, Albert Linda, Somnath Bhowmick

**Published:** 2026-12-13

**Category:** cond-mat.mtrl-sci

**ID:** 2612.20764v1

**Link:** [https://arxiv.org/abs/2612.20764v1](https://arxiv.org/abs/2612.20764v1)

**Summary:** The Debye temperature provides a characteristic energy scale for lattice dynamics and is linked to a wide range of thermodynamic and transport phenomena. Here, we develop an interpretable machine learning framework to identify the material descriptors governing Debye temperature and translate these relationships into quantitative design principles. Using data from more than 11000 inorganic compounds, partial least squares regression first reduces more than 20 material properties to four governing descriptors: the shear modulus, Young's modulus, atomic volume, and density. The compact set enables symbolic regression using SISSO to yield an analytical scaling relation that recovers the established elastic Debye description while providing accurate predictions across chemically diverse materials and agreement with a broad experimental dataset. Guided by these design principles, targeted screening of the Open Quantum Materials Database identifies 23 dynamically stable high Debye temperature compounds (&gt; 1000 K), including transition-metal ceramics and UHTCs. First-principles phonon calculations further reveal that high Debye temperature can coexist with either high or strongly suppressed lattice thermal conductivity, depending on optical phonon contributions and phonon scattering. This phonon diversity underlies a range of extreme thermal and mechanical properties across the predicted materials, including high thermal conductivity, superhardness, phonon glass thermal transport, and thermoelectric functionality. The results establish an interpretable route from macroscopic elastic properties to targeted discovery of materials with extreme vibrational and thermal characteristics.

---

### 2. Trustworthy materials discovery from machine learning at a fraction of ab initio cost

**Authors:** Can Polat, Mustafa Kurban, Erchin Serpedin, Hasan Kurban

**Published:** 2026-12-12

**Category:** cs.LG

**ID:** 2612.20220v1

**Link:** [https://arxiv.org/abs/2612.20220v1](https://arxiv.org/abs/2612.20220v1)

**Summary:** Machine learning now ranks millions of candidate materials and molecules, outpacing ab initio verification. Yet accurate rankings alone cannot determine how to allocate a limited verification budget while controlling false discoveries. Here we introduce AuditMatML, an adaptive conformal framework combining pilot-guided screening with a fresh target-pool audit to control the false discovery rate (FDR). Across an evaluation spanning 1.27 million candidate entries in crystals, catalysts, frameworks, molecules and proteins, AuditMatML achieved state-of-the-art performance in comparison with ten alternatives, attaining the highest mean certified recall among FDR-controlling procedures and reaching 97.7-100% of empirical oracle-screen recall. By accounting for competing crystal phases and differences in energy references, AuditMatML connects statistical error control to reliable stability assessment. In a campaign evaluating crystal structures predicted by GNoME, AuditMatML confirmed 335 previously unverified stable crystals versus 21 for historical-prior screening, with the audit accounting for 17% of total audit-and-verification compute, enabling reliable AI-driven discovery.

---

<!-- ARXIV_PAPERS_END -->
