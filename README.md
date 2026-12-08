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

## New Papers (4)

*Last checked: 2026-12-08 15:24:46 (SGT)*

### 1. Universal crystal structure determination from powder diffraction via deep learning and a closed-loop agentic framework

**Authors:** Wendi Cai, Fanyang Mo

**Published:** 2026-12-07

**Category:** physics.chem-ph

**ID:** 2612.11138v1

**Link:** [https://arxiv.org/abs/2612.11138v1](https://arxiv.org/abs/2612.11138v1)

**Summary:** Determining three-dimensional crystal structures from powder X-ray diffraction (PXRD) is a longstanding inverse problem in chemistry and materials science, because one-dimensional projection erases reflection phases and overlaps diffraction peaks. Existing machine-learning solvers remain chemically fragmented--largely limited to inorganic lattices or rigid frameworks--and rely on open-loop prediction that leaves forward diffraction physics untapped. Here we introduce PRISM, a universal powder-inversion framework spanning flexible organic molecules, inorganic solids and extended periodic networks across all seven crystal systems and 230 space groups. PRISM integrates two deep-learning models--a multimodal crystallographic symmetry predictor and a symmetry-manifold flow-matching crystal generator guided by real-time forward diffraction--within a closed-loop agent that interprets diffraction residuals to revise symmetry hypotheses, resample conformations and refine structures. On a 1,000-crystal benchmark, blind PRISM resolves 53.7% of targets within 2 Å packing RMSD in 53 s, rescues misranked symmetries beyond open-loop generation, responds causally to diffraction cues across pattern distortions and polymorphs, and reaches 69.3% without retraining when external symmetry is supplied. On 206 unseen experimental patterns from the Crystallography Open Database, blind PRISM solves 44.7% of structures--3.8-fold higher than GALLOP-Pawley and 7.1-fold higher than FOX parallel tempering--reaches up to 50.5% with known space groups and identifies reliable solutions with 100.0% precision at 10% coverage (95.1% at 20%). By replacing black-box prediction with verifiable, symmetry-aware physical reasoning, PRISM provides a rapid, self-auditing platform for pharmaceutical solid-form screening, functional-material discovery and expert-guided crystallography.

---

### 2. InvDesTool: A Toolkit for Inverse Design of Inorganic Crystals

**Authors:** Xin-De Wang, Ze-Feng Gao, Zhong-Yi Lu

**Published:** 2026-12-04

**Category:** cond-mat.mtrl-sci

**ID:** 2612.07421v2

**Link:** [https://arxiv.org/abs/2612.07421v2](https://arxiv.org/abs/2612.07421v2)

**Summary:** Pretrained crystal generators provide several routes to inorganic structure design, but differences in their inputs, dependencies, and output formats complicate studies that use more than one model. We present InvDesTool, an open-source Python toolkit for composition-based crystal structure prediction and de novo generation. It validates user-defined cases, allocates a candidate budget, and dispatches sampling to the configured backend environment. The toolkit links exported structures and unsuccessful attempts to the original inputs and effective sampling settings. In a Ti$_2$O$_4$ study, all three generators recover rutile and DiffCSP also recovers anatase. In de novo generation, DiffCSP and CrystalFlow each export 32 structures from a shared dataset with three specified cell sizes. A pressure-conditioned SiO$_2$ example yields smaller cell volumes per atom at a target pressure of 50~GPa than at 0~GPa.

---

### 3. Conformal Crystal Graph Transformer with Robust Encoding of Periodic Invariance

**Authors:** Yingheng Wang, Shufeng Kong, John M. Gregoire, Carla P. Gomes

**Published:** 2026-12-06

**Category:** cs.LG

**ID:** 2612.10046v1

**Link:** [https://arxiv.org/abs/2612.10046v1](https://arxiv.org/abs/2612.10046v1)

**Summary:** Machine learning techniques, especially in materials design, hold immense promise for predicting the properties of crystal materials and accelerating the discovery of novel crystals with desirable traits. However, crystals obey unique geometric symmetries that must be faithfully encoded in crystal representations. Although prior work has explored various graph constructions for periodic invariance, their robustness under structural perturbations remains limited. Moreover, effectively capturing 3D angular information in graph-based crystal models remains challenging. We address both challenges in this work. First, we introduce a physically weighted graph construction on the Niggli-reduced cell that robustly encodes periodic invariance, together with a conformal angle-preservation strategy: each bond angle is encoded by a learnable harmonic map on its intrinsic two-dimensional chart, regularized toward conformality by a scale-invariant discrete Dirichlet energy. Second, we propose CrystalFormer, a graph transformer that is exactly E(3)- and periodically invariant. It applies a unified identity-residual attention convolution to both the atom graph and a chemistry-weighted bond-angle line graph, and incorporates long-range periodic interactions via cell-size-normalized attention over infinite lattice sums of interatomic potentials. Evaluated across five JARVIS-DFT crystal property prediction benchmarks, CrystalFormer achieves the lowest test MAE on all five tasks, reducing prediction error by 4% to 42% relative to the strongest prior baselines, even with a compact 1.55M-parameter variant.

---

### 4. High-Pressure Structural Evolution, Thermodynamic Behavior, and Mechanical Properties of Be-Fe Intermetallics

**Authors:** Qi-Dong Hao, Hao Wang, Hong-Xing Song, Xiang-Rong Chen, Hua Y. Geng

**Published:** 2026-12-04

**Category:** cond-mat.mtrl-sci

**ID:** 2612.07473v1

**Link:** [https://arxiv.org/abs/2612.07473v1](https://arxiv.org/abs/2612.07473v1)

**Summary:** Beryllium (Be) are essential materials in advanced technologies due to their low density, high specific stiffness, and excellent thermal properties. As a common impurity and alloying element in Be, iron (Fe) not only forms a variety of intermetallics with Be but also significantly influences the physical properties of Be-based materials. In this work, crystal structure prediction combined with first-principles calculations was employed to systematically investigate the structural stability, thermodynamic properties, and mechanical behavior of Be-Fe intermetallics over the pressure range of 0-300 GPa. The results reveal a rich pressure-dependent phase diagram. Thermodynamic calculations show that Fe incorporation preserves the favorable thermal characteristics of Be while suppressing thermal expansion and improving high-temperature stability. In addition, Fe incorporation significantly enhances the mechanical rigidity and incompressibility of Be-based intermetallics, with Fe-rich phases exhibiting superior resistance to volume compression under extreme pressure conditions. These findings provide important theoretical guidance for the design of Be-based materials, deepen the understanding of the structure-property relationships of Be-Fe intermetallics, and highlight their potential applications under extreme conditions.

---

<!-- ARXIV_PAPERS_END -->
