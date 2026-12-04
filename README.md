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

*Last checked: 2026-12-04 11:24:05 (SGT)*

### 1. Symmetry-Breaking De Novo Crystal Generation via Markovian Jump Diffusion

**Authors:** Van Khoa Nguyen, Alexandros Kalousis

**Published:** 2026-08-13

**Category:** cs.LG

**ID:** 2608.13457v2

**Link:** [https://arxiv.org/abs/2608.13457v2](https://arxiv.org/abs/2608.13457v2)

**Summary:** Generating crystals has recently attracted significant interest due to their broad applications in materials science. However, existing generative models struggle to produce complete crystallographic specifications, limiting their ability to capture full crystal symmetries and structural dependencies. In particular, current state-of-the-art approaches generate crystals only up to site symmetries and rely on sampling space groups from empirical distributions during inference. Inspired by \\emph{spontaneous symmetry breaking} in physics, where crystals break symmetries of the underlying system, we propose a novel diffusion-based framework that generates full crystallographic specifications by reversing from the lowest-symmetry priors. Our method leverages a Markovian jump-diffusion process to model these symmetry-breaking dynamics, enabling it to traverse different space groups in a physically motivated manner. Our model, dubbed \\emph{Symmetry-breaking Crystal Diffusion} (SbCD), introduces a principled approach to explicitly incorporate inter-space-group transitions into the generative process. In de novo crystal generation experiments, SbCD substantially outperforms its symmetry-preserving counterpart and performs competitively on thermodynamic stability on MPTS-52, offering a promising perspective for generative modeling of crystalline materials. Our code and model weights are publicly available: https://github.com/v18nguye/SbCD.

---

### 2. LiPNOF: A Predicted Mixed-Anion Deep-Ultraviolet Nonlinear Optical Material

**Authors:** Polina Yu. Cherezova, Dmitry V. Rybkovskiy, Artem R. Oganov

**Published:** 2026-12-02

**Category:** cond-mat.mtrl-sci

**ID:** 2612.03485v1

**Link:** [https://arxiv.org/abs/2612.03485v1](https://arxiv.org/abs/2612.03485v1)

**Summary:** We combine evolutionary crystal structure prediction with first-principles calculations to determine the ground-state structure of the equiatomic Li-P-N-O-F composition and identify LiPNOF, a mixed-anion compound that is predicted to be dynamically and thermodynamically stable and to exhibit promising NLO properties. LiPNOF crystallizes in the noncentrosymmetric monoclinic space group Cc (No. 9) and forms a three-dimensional framework of PN$_2$OF and LiO$_2$FN tetrahedra that share anions and alternate throughout the structure. HSE06 calculations yield an indirect band gap of 7.0 eV and a nearly equal direct gap, corresponding to a band-gap-derived cutoff wavelength of approximately 177 nm. The largest second-harmonic generation coefficient, $|d_{33}|$ = 1.61-1.66 pm V$^{-1}$, is about three times the value obtained for KDP within the same computational scheme, and the maximum birefringence reaches $Δn$ = 0.105 at 1064 nm. The calculated refractive-index dispersion further indicates that phase matching is possible at a fundamental wavelength of 378.9 nm, corresponding to second-harmonic generation at 189.5 nm in the DUV region. Relative to a broad NLO dataset, LiPNOF lies on the three-dimensional Pareto front of cutoff edge, birefringence, and SHG coefficient --- three mutually competing figures of merit, so that no compound in the dataset is simultaneously better in all of them, and data-driven models predict it to be synthesizable. These results indicate that phosphorus-centered P-N-O-F units may serve as building blocks for Be-free non-$π$-conjugated DUV NLO materials.

---

<!-- ARXIV_PAPERS_END -->
