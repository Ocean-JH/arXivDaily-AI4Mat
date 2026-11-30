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

*Last checked: 2026-11-30 11:07:16 (SGT)*

### 1. GEM-x: Exploration-driven Materials Discovery using Gaussian Mixtures and Ensemble Learning

**Authors:** Shauryaraj Jilkar, Shoubhanik Nath, Ali Mesbah

**Published:** 2026-11-26

**Category:** cs.LG

**ID:** 2611.35567v1

**Link:** [https://arxiv.org/abs/2611.35567v1](https://arxiv.org/abs/2611.35567v1)

**Summary:** Generative modeling offers a promising route to discovering crystalline materials beyond known databases, yet existing models often sample densely populated regions of composition-structure space, limiting novelty of the generated candidates. Here, we introduce GEM-x, a Gaussian mixture flow-matching framework that operates in a learned latent space and models the denoising velocity as a Gaussian mixture parametrized by a sparsely gated mixture-of-experts network, enabling multimodal, exploration-oriented sampling. We benchmark GEM-x against six leading generative models, including the All-atom Diffusion Transformer (ADiT), and assess the energetic plausibility of 1,000 generated candidates using r2SCAN density functional theory calculations. GEM-x generates stable or metastable, unique, and novel structures at a rate of 12.3%, compared with 9.6% for ADiT, representing a 28% relative improvement. This advantage is driven primarily by the generation of metastable, unique, and novel structures, for which GEM-x achieves a rate of 10.4% versus 7.1% for ADiT, a 46% relative improvement. Metastable phases are particularly attractive targets for materials discovery, as they can be experimentally realizable while offering functional properties superior to those of their thermodynamically stable counterparts. The findings suggest that exploration-driven generative modeling can expand the accessible materials landscape.

---

### 2. Agentic Deep Elastic Strain Engineering of Semiconductor Electronic Properties

**Authors:** Zhe Shi

**Published:** 2026-11-25

**Category:** cond-mat.mtrl-sci

**ID:** 2611.35316v1

**Link:** [https://arxiv.org/abs/2611.35316v1](https://arxiv.org/abs/2611.35316v1)

**Summary:** Deep elastic strain engineering (ESE) seeks the strain tensor that reaches a target electronic property at the least elastic energy. Machine-learning surrogates made this six-dimensional search tractable, but each campaign still needs an expert to pose the constrained problem and check the answer. We delegate that step to large-language-model (LLM) agents. A designer agent converts a one-sentence target into a constrained inverse problem and solves it through first-principles active learning on a valley-resolved, symmetry-equivariant surrogate. An independent verifier agent re-checks each candidate with valley-sampled hybrid-functional (HSE06) band edges and elastic stability. On pre-registered held-out tasks for Si and diamond, 8 of 10 agent runs and 8 of 9 runs of a scripted, LLM-free version of the same toolkit returned verified designs, whereas constrained Bayesian optimization, lacking a higher-fidelity check, never met the diamond 2 eV target at full HSE06. The verified states include a multiaxial diamond state that reaches 2 eV at about half the elastic energy of $\\langle 110 \\rangle$ uniaxial tension, and a phonon-stable direct-gap Si state that needs 35-40% less energy than the published triaxial route evaluated at the same level of theory. Because the LLM-free version matched the agent's success count, reliability in these runs came from the toolkit and the verification loop; the LLM's contribution was to turn a one-sentence goal into a correct constrained problem. Pairing a language model that formalizes the problem with deterministic search tools and an independent higher-fidelity verifier offers a template for verifiable autonomous inverse design beyond strain engineering.

---

<!-- ARXIV_PAPERS_END -->
