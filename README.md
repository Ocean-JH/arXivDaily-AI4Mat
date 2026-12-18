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

*Last checked: 2026-12-18 09:12:54 (SGT)*

### 1. Machine-Learning-Accelerated Crystal Structure Prediction of the Chalcohalide CuBiSeCl2: Competing Phases and Optoelectronic Properties

**Authors:** Ibrahim Buba Garba, Frew Gashaw Asefa, Saadi Chabane, Abdulgaffar Abdurrazaq, Abdullahi Lawal, Abdulsalam Aji Suleiman, Mukhtar Lawan Adam

**Published:** 2026-12-08

**Category:** cond-mat.mtrl-sci

**ID:** 2612.13390v2

**Link:** [https://arxiv.org/abs/2612.13390v2](https://arxiv.org/abs/2612.13390v2)

**Summary:** Metal chalcohalides are emerging as lead-free absorber materials for optoelectronic applications owing to their tunable band gaps and chemical stability. In mixed-cation systems such as CuBiSeCl$_2$, the stereo chemically active Bi$^{3+}$ lone pair and Cu$^{+}$ delocalisation make many local coordination environments energetically accessible, resulting in a complex and largely unexplored polymorph landscape. Here we combine symmetry-constrained random crystal structure prediction (CSP) using a foundation machine-learning interatomic potential with density functional theory validation to map this landscape for the recently synthesized CuBiSeCl$_2$. This framework recovers the experimental $Pnma$ phase and identifies eight previously unreported low-energy polymorphs within 100~meV/atom. Among these, the $Cmc2_1$ and $P2_12_12_1$ phases with direct, and indirect band gaps of 1.22 and 1.10 eV, respectively, with symmetry-allowed band-edge transitions, and optical absorption in the visible range, making them promising photovoltaic absorber candidates. The polar $P3m1$ phase shows sizable Rashba spin splitting at both the valence and conduction band edges, with sizeable $α_R = 1.71$ eV Å at the VBM, suggesting potential for spintronic applications. These results demonstrate that machine-learning-accelerated structure prediction can efficiently uncover functional chalcohalide polymorphs for optoelectronic and spintronic applications.

---

### 2. The Acridine Polymorph Landscape: Characterization and Selective Control by Additives

**Authors:** Adam Lahouari, Hengyu Zhou, Nikolaos Galanakis, Michael Kilgour, Daisuke Kuroshima, Jihye Han, Bart Kahr, Mark E. Tuckerman, Alexander G. Shtukenberg, Jutta Rogal

**Published:** 2026-10-27

**Category:** cond-mat.mtrl-sci

**ID:** 2610.37597v2

**Link:** [https://arxiv.org/abs/2610.37597v2](https://arxiv.org/abs/2610.37597v2)

**Summary:** Polymorphism in molecular crystals presents a major challenge for controlling crystallization. Here, we combine experiment and theory to characterize the polymorph landscape of acridine and investigate its selective control by additives. Melt crystallization experiments resolve the previously unknown structure of form VIII, while topological crystal structure prediction recovers all seven known unsolvated polymorphs with determined crystal structures. Combining a fine-tuned machine-learned interatomic potential with anharmonic free energy calculations reproduces the experimentally observed stability relationships and reveals a shallow free energy landscape. Finally, experimentally observed additive-induced polymorph preferences correlate with mixed-crystal substitutional defect energies and topological similarities between additive and acridine crystal structures. Together, these results provide a comprehensive picture of acridine polymorphism, linking crystal structure, thermodynamic stability, and additive-controlled crystallization.

---

### 3. 2D-S$^{2}$CG: Structure- and Symmetry-Constrained Two-Dimensional Crystal Generation for Quantum Materials Design

**Authors:** Yi-Chun Hung, Ting-Wei Hsu, Qimin Yan, Arun Bansil

**Published:** 2026-12-16

**Category:** cond-mat.mtrl-sci

**ID:** 2612.26931v1

**Link:** [https://arxiv.org/abs/2612.26931v1](https://arxiv.org/abs/2612.26931v1)

**Summary:** Structural motifs and crystalline symmetry play a central role in determining electronic properties of quantum materials, yet systematically realizing prescribed motifs with compatible symmetries in experimentally viable two-dimensional (2D) crystals remains challenging. In this connection, we discuss our Structural and Symmetry-constrained Two-Dimensional Crystal Generation (2D-S$^{2}$CG) framework, which is a diffusion-based scheme that generates 2D crystals while simultaneously enforcing layer-group symmetries and prescribed structural motifs. We apply 2D-S$^{2}$CG to the CuO$_2$ plane, Lieb lattice, and kagome lattice motifs, identifying over 1,000 structurally valid, unique, and stable candidates through a seven-stage prescreening. Following structural relaxation using machine-learning interatomic potentials, subsequent density functional theory relaxation confirms 70 structures that preserve or even enhance their layer-group symmetry. Band-structure calculations for selected candidates from each motif recover the characteristic expected electronic features associated with the prescribed lattices, while also revealing additional emergent features in some cases, demonstrating the feasibility of symmetry-preserving motif realization in 2D materials. 2D-S$^{2}$CG provides a foundation for future engineering of motif-derived electronic structures, including heterostructures based on the stacking and twisting of 2D layers.

---

<!-- ARXIV_PAPERS_END -->
