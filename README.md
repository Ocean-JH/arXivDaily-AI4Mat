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

## Latest Papers (3)

_No new papers were found in the latest check; showing the most recent additions._

*Last checked: 2026-12-12 19:42:27 (SGT)*

### 1. MatterGen2: Inverse design of inorganic materials with up to 100 atoms

**Authors:** Daniel Zügner, Andrew Fowler, Max Großmann, Daniel de Souza, Bastiaan S. Veeling, Cristiana Diaconu, Arnab Mondal, Yuhyun Cha, Rui Jiao, Yeqi Bai, Fabian L. Thiemann, Rafał Karczewski, Rianne van den Berg, Luigi Carratino, Maik Riechert, Hannes Schulz, Deniz Gunceler, Ryota Tomioka, Roberto Sordillo, Rosa De Rosa, Shoko Ueda, Tian Xie, Claudio Zeni, Robert Pinsler

**Published:** 2026-12-10

**Category:** cond-mat.mtrl-sci

**ID:** 2612.17224v1

**Link:** [https://arxiv.org/abs/2612.17224v1](https://arxiv.org/abs/2612.17224v1)

**Summary:** Generative models promise to accelerate materials discovery by directly proposing candidates that meet target properties. Yet most existing models struggle to generate stable, symmetric structures with more than 20 atoms, restricting the potential search space. We present MatterGen2, a diffusion model for generating highly symmetric structures with up to 100 atoms that is adaptable to inverse design tasks via iterative fine-tuning. Compared with MatterGen, our model is trained on 3.8 times as many structures and has a more expressive architecture with ten times as many parameters, yet generates structures almost 70 times faster. In contrast to other generative models, MatterGen2 generates structures with more than 20 atoms of which, on average, 20% meet our stability, uniqueness, and novelty criteria. These criteria require symmetry and reduce overcounting of alloys of known structures as novel. We also demonstrate that MatterGen2 explores materials beyond the reach of element substitution by proposing stable structures from more than 8,000 novel structure prototypes. Finally, we show that MatterGen2's performance in unconditional generation transfers to inverse design. When steered towards materials with both a wide band gap and a high dielectric constant, the model generates 260 structures that meet our criteria and satisfy the targets when validated with first-principles calculations. This results in a nine-fold increase over the number of structures we found by screening our training data.

---

### 2. Alloy Engineering of Chiral-Anomaly Transport Signatures into a Group-IV Semiconductor

**Authors:** Michael D. Randle, Omar Concepción, Patrick Zellekens, Marti Cabre Crawford, Prateek Kaul, Ambrishkumar J. Devaiya, Jonas Buchhorn, Koji Ishibashi, Thomas Schäpers, Detlev Grützmacher, Norio Kumada, Dan Buca

**Published:** 2026-12-10

**Category:** cond-mat.mes-hall

**ID:** 2612.16474v1

**Link:** [https://arxiv.org/abs/2612.16474v1](https://arxiv.org/abs/2612.16474v1)

**Summary:** Integration of chiral transport phenomena into the CMOS platform underlying modern computation has the potential to transform information processing. However, transport signatures associated with the chiral-anomaly have remained confined largely to low-symmetry, difficult to process materials and have been essentially unexplored in conventional CMOS-compatible semiconductors. Here we show that dilute carbon alloying drives the group-IV semiconductor germanium-tin (GeSn) into a distinct magnetotransport regime. Carbon-alloyed GeSn (CGeSn) films exhibit pronounced negative longitudinal magnetoresistance together with a robust planar Hall effect. The magnetic field, angular, temperature, and composition dependence of these responses follow the transport phenomenology of the chiral-anomaly and closely mirror that reported for established topological materials. Remarkably, these signatures emerge in a material whose global topological electronic structure is as of yet unexplored, revealing an unexpected transport regime beyond current theoretical descriptions of GeSn based alloys. The systematic evolution of this behavior with carbon incorporation demonstrates that material design approaches focused on dilute alloy engineering provide a powerful route to realizing chiral-anomaly transport signatures in conventional semiconductors. These results establish CGeSn as a CMOS-compatible platform for exploring emergent chiral transport phenomena and motivate the development of a microscopic theory capable of explaining their origin.

---

### 3. TrussOrbit: Edge-Orbit Sequence Modeling for Truss Metamaterial Inverse Design

**Authors:** Jingyu Wu, Qibiao Li, Tengyu Luo, Youcheng Cai, Ligang Liu

**Published:** 2026-12-10

**Category:** cs.LG

**ID:** 2612.16335v1

**Link:** [https://arxiv.org/abs/2612.16335v1](https://arxiv.org/abs/2612.16335v1)

**Summary:** Inverse design of periodic truss metamaterials maps a target mechanical response to diverse, physically valid unit-cell topologies. Existing sequence representations repeat symmetry-equivalent elements, whereas paired supervision overlooks multiple valid structures matching the same stiffness target. We present TrussOrbit, a structural language model conditioned on nine effective-stiffness components for periodic truss metamaterial inverse design. Its Edge Orbit Truss Representation (EOTR) encodes node geometry and strut connectivity through Pmmm symmetry orbits, shortening autoregressive sequences and lowering invalid generation. A unified data pipeline consolidates four public sources into 1.49 million canonical structures relabeled under a common finite-element protocol. Setwise Marginal Credit Optimization (SMCO) assigns sequence-level marginal credit across fixed-size candidate groups using stiffness-matching and binary validity feedback. On the unified benchmark, TrussOrbit covers 100% of the canonical dataset, accelerates single-pass generation by more than sixfold over the fastest external baseline, and achieves leading stiffness-matching accuracy and structural validity among compared models under the same inference-time budget. Ablations confirm that EOTR and SMCO jointly improve structural validity and stiffness-matching accuracy over supervised fine-tuning. The code will be made publicly available upon acceptance.

---

<!-- ARXIV_PAPERS_END -->
