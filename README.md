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
manually dispatched. It tests the project before generation, commits generated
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

*Last checked: 2026-12-03 01:14:23 (SGT)*

### 1. Chemical Substructure Representations for Hierarchical Learning in Metal-Organic Frameworks

**Authors:** Michał Sanocki, Julija Zavadlav

**Published:** 2026-11-28

**Category:** cs.AI

**ID:** 2611.38905v2

**Link:** [https://arxiv.org/abs/2611.38905v2](https://arxiv.org/abs/2611.38905v2)

**Summary:** Machine-learning models for metal-organic frameworks operate primarily at the atomic level, often overlooking their layered chemical and structural organization, spanning atoms and functional groups, organic linkers, inorganic nodes, and the three-dimensional porous framework. Here, we introduce hierMOF, a framework that captures this hierarchy by decomposing MOFs into their constituent building blocks and learning transferable representations at each structural level. These pretrained representations are integrated with atomic information through message passing and cross-level information exchange to predict MOF properties. Across band-gap, gas adsorption, and water stability, hierMOF achieves state-of-the-art predictive performance, consistently outperforming the corresponding atom-only baselines and reducing prediction errors by up to 55 %. Furthermore, our explainable AI approach attributes model predictions to individual chemical building blocks, providing insights into their contributions to MOF properties. Our results establish chemically informed hierarchical learning as a promising approach for accurate, data-efficient, and interpretable property prediction for the design of porous materials and computational materials discovery.

---

### 2. KiriSMILES: a line notation and open platform for kirigami design, simulation, and AI agents

**Authors:** Paul Z. Hanakata

**Published:** 2026-11-24

**Category:** cond-mat.soft

**ID:** 2612.00034v1

**Link:** [https://arxiv.org/abs/2612.00034v1](https://arxiv.org/abs/2612.00034v1)

**Summary:** Kirigami metamaterials, thin sheets architected with patterns of cuts, display a wide range of mechanical properties and have found many applications. Their designs, however, are typically shared as figures, design-specific parameters, or cut files, which makes them hard to compare, reuse, or collect into data sets. Motivated by the role of line notations such as SMILES in chemistry, we introduce KiriSMILES (kirigami simplified metamaterial-input line-entry system), a framework that encodes a kirigami cut pattern as a short string and computes its mechanical response from that string. In analogy with a crystal described by a Bravais lattice and a basis, a string describes a pattern as a motif of cuts repeated on a lattice, or as pieces combined by symmetry operations; every string maps to a well-defined finite pattern that can be checked for validity and assigned a canonical identity. We also introduce an open, end-to-end platform that writes and checks strings, generates figures and meshes, runs finite element simulations with FEniCSx through a job scheduler, exports designs to physics engines such as MuJoCo, and exposes these tools to AI agents through the Model Context Protocol (MCP). To demonstrate the framework, we encode 20 representative published designs, from single slits to hierarchical cuts, kirigami skins, multistable metamaterials, and kirigami shells, as strings, and show that their simulated responses are consistent with published experiments and simulations. KiriSMILES and its platform give researchers and engineers a common language for describing, storing, and simulating kirigami designs, and provide a foundation for surrogate modeling and inverse design.

---

<!-- ARXIV_PAPERS_END -->
