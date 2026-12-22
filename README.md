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

*Last checked: 2026-12-22 11:00:18 (SGT)*

### 1. AI-resistance of materials science: the château fort in the AI era

**Authors:** Hengwei Luan, Ying Li, Hengtong Bu

**Published:** 2026-12-19

**Category:** cs.AI

**ID:** 2612.31364v1

**Link:** [https://arxiv.org/abs/2612.31364v1](https://arxiv.org/abs/2612.31364v1)

**Summary:** Artificial intelligence (AI) has achieved remarkable success across multiple academic fields, particularly in mathematics and other abstract disciplines. In experimental sciences such as materials science, however, AI has primarily accelerated screening and candidate proposal rather than resolving general fundamental problems, and its future role remains uncertain. In this work, we introduce the AI-resistance to describe problems in materials science that no known algorithm is guaranteed to solve every instance in polynomial steps, including AI. Although AI could exploit massive computing power, it may nonetheless be insufficient or not cost-effective to solve a broad class of fundamental problems in materials science, whereas experiments are not limited by computational complexity. Then, seven such AI-resistant problems are summarized, including multi-electron interactions, Ising model, atomic cluster optimization, crystal structure prediction, structure reconstruction, polymer conformation, and composition and processing parameters optimization. These problems are across electronic, atomic and macroscopic scales, indicating the wide span of AI-resistance in materials science. Further, the implications of AI-resistance for experiments and AI for materials science are discussed. AI-resistance may function like a château fort and give the experimental sciences lasting significance against the impact of AI.

---

### 2. FamilySpaceV2: Joint Composition and Structure Control for Crystal Generation

**Authors:** Haowei Hua, Wanyu Lin

**Published:** 2026-12-19

**Category:** cs.CE

**ID:** 2612.31873v1

**Link:** [https://arxiv.org/abs/2612.31873v1](https://arxiv.org/abs/2612.31873v1)

**Summary:** Material properties depend on both chemical composition and crystal structure, making joint control of these two aspects important for targeted materials discovery. However, existing generative models primarily focus on either composition or structure control, while their joint control remains relatively underexplored. In this work, we propose FamilySpaceV2, a flow matching framework for joint composition and structure control. We first observe that atomic species representations in different crystal generative models exhibit strong local agreement in elemental family membership. Motivated by this observation, we construct a multi-source distribution that enables elemental family control through source selection. We further incorporate symmetry-constrained geometric modeling and group averaging to preserve the prescribed crystallographic symmetry throughout generation. FamilySpaceV2 integrates these two mechanisms into a unified framework, enabling flexible composition and structure control without additional model training or guidance. Experiments on MP-20 and MPTS-52 demonstrate competitive crystal generation performance, while comparisons with existing controllable generative models demonstrate superior performance in joint composition and structure control. Code is available at https://github.com/hhw11/FamilySpaceV2

---

<!-- ARXIV_PAPERS_END -->
