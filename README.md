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

## New Papers (2)

*Last checked: 2026-12-07 10:59:43 (SGT)*

### 1. Predicting molecular crystal stability to experimental accuracy

**Authors:** Benjamin X. Shi, Kristina M. Herman, Flaviano Della Pia, Venkat Kapil, Andrea Zen, Peter R. Nagy, Sotiris Xantheas, Angelos Michaelides

**Published:** 2026-03-02

**Category:** cond-mat.mtrl-sci

**ID:** 2603.02180v2

**Link:** [https://arxiv.org/abs/2603.02180v2](https://arxiv.org/abs/2603.02180v2)

**Summary:** The crystal structure adopted by a molecule determines its performance across applications from pharmaceuticals to organic electronics. Predicting this structure remains a formidable challenge, requiring sub-kilojoule-per-mole accuracy that necessitates gold standard wavefunction methods from quantum chemistry. However, their high cost --- orders of magnitude higher than density functional theory --- has limited these methods to crystals of small model molecules, far from the large ($&gt;$20-heavy-atom) molecules typical of pharmaceuticals. Here, we introduce LNO-MBE-CCSD(T), making high-accuracy wavefunction theory routinely applicable to technologically relevant molecular crystals. This is enabled by new developments to local correlation and many-body expansion techniques that reduce the equivalent CPU cost to a level comparable with periodic hybrid density functional theory using plane-waves. These advances allow us to predict crystal stability within experimental uncertainty across diverse molecular crystals, including the X23 organic crystals and ICE13 ice polymorphs as well as seven polymorphs of ROY, five of axitinib, and two of rotigotine. Axitinib and rotigotine are both marketed pharmaceuticals exemplifying extensive conjugation and conformational flexibility, respectively, whose late-emerging polymorphs caused costly disruptions that reliable computational screening could help prevent. This diverse set of high-quality reference data also enabled us to optimize a new density functional (B86bPBE50-revXDM) that overcomes quantitative and qualitative failures of established workhorse functionals. More broadly, our work provides a practical, open-source route to high-accuracy electronic-structure modeling of previously inaccessible large, flexible molecules for organic crystal structure prediction.

---

### 2. Does Multi-Task Learning Work for Crystals? A Systematic Study and a Knowledge-Guided Mixture-of-Experts

**Authors:** Jianan Nie, Peiyao Xiao, Kaiyi Ji, Peng Gao

**Published:** 2026-12-03

**Category:** cs.LG

**ID:** 2612.06549v1

**Link:** [https://arxiv.org/abs/2612.06549v1](https://arxiv.org/abs/2612.06549v1)

**Summary:** Crystal property prediction is essential for accelerating materials discovery in energy, catalysis, and electronics. Despite significant progress, most recent approaches use single-task learning (STL), training one model per property. The cost of characterizing a material thus scales linearly with the number of properties, and the physical coupling among properties is ignored. Multi-task learning (MTL) is the principled alternative, yet it has not been systematically explored for crystalline materials. To the best of our knowledge, we present the first systematic study of MTL for crystal multi-property prediction, covering representative scalarization, gradient-manipulation, and Mixture-of-Experts (MoE) methods on three major benchmarks (SNUMAT, JARVIS-DFT, and Materials Project) spanning 18 properties. Our study reveals a pronounced efficiency-performance trade-off among existing MTL methods. Scalarization methods do not perform reliably across datasets, while gradient-manipulation methods incur substantial computational costs without consistently achieving better accuracy. MoE, although architecturally the best fit for scaling to many properties, underdelivers because its purely data-driven routing is blind to task relations. We analyze inter-property relationships from both physical-chemical principles and label-space correlations, and encode the resulting physical knowledge into MoE routing through a hierarchical grouping strategy. GroupMoE is a plug-and-play architecture that routes each property through a group-specific sub-MoE complemented by shared experts. It consistently outperforms the evaluated MTL methods across all three benchmarks, achieving the lowest overall performance degradation relative to STL, measured by $Δm\\%$ (1.92 on SNUMAT, 25.60 on JARVIS-DFT, and 35.99 on Materials Project), while training over $3\\times$ faster than separate per-property models.

---

<!-- ARXIV_PAPERS_END -->
