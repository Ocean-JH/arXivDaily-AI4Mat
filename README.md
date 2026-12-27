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

## Latest Papers (5)

_No new papers were found in the latest check; showing the most recent additions._

*Last checked: 2026-12-27 09:10:14 (SGT)*

### 1. Staged Crystal Generation for Structure Prediction and Bandgap-Guided Discovery

**Authors:** Jiaqi Wan, Zhennan Zhang, Haoting Zhang, Junjie Wang, Jian Sun

**Published:** 2026-12-20

**Category:** cond-mat.mtrl-sci

**ID:** 2612.33361v2

**Link:** [https://arxiv.org/abs/2612.33361v2](https://arxiv.org/abs/2612.33361v2)

**Summary:** Crystal structure prediction and property-guided materials discovery rely on generating plausible crystal candidates, yet chemical composition, lattice parameters, and atomic coordinates have distinct representations and conditional dependencies. Monolithic sequence models require large parameter counts and struggle to propagate structural conditions accurately across variables. Here we present StageCrystal, a staged framework decoupling crystal generation into conditionally linked composition, lattice, and fractional-coordinate modules connected by feature-wise linear modulation (FiLM) and cross-attention, enabling targeted single-module upgrades across tasks. Bottleneck analysis shows that lattice prediction is the primary factor limiting structure recovery; replacing the lattice head with conditional flow matching yields StageCrystal-Flow (68.10 M parameters, roughly one-third the size of 200 M-scale baselines), exceeding an 82% 20-candidate match rate on MP-20 with markedly lower geometric error. For 3.0 eV wide-band-gap design, a 41.89 M configuration achieves a 6.3% yield of stability-, novelty-, and first-principles-verified candidates.

---

### 2. DiffraCSP: Asynchronous Dual-Stream Flows for Crystal Generation and Diffraction Inversion

**Authors:** Hanyu Gao, Bin Cao, Chenlin Chai, Qiang Liu

**Published:** 2026-12-24

**Category:** cs.LG

**ID:** 2612.41067v1

**Link:** [https://arxiv.org/abs/2612.41067v1](https://arxiv.org/abs/2612.41067v1)

**Summary:** De novo crystal generation asks which structures could form, yet materials discovery often demands knowing which structure actually formed. We present DiffraCSP, a continuous-flow framework that unifies de novo generation with diffraction-based structure determination. Its dual-stream Transformer reconstructs 3D crystal structures directly from full 1D powder X-ray diffraction (PXRD) profiles and compositional constraints, without prior indexing or space-group assignment. On PXRD-Bench profiles with known element counts and unseen structural prototypes, DiffraCSP recovers 51.46% of structures within 20 candidates, compared with 11.12% for a composition-only model and 35.89% for the strongest PXRD baseline. Without PXRD, the same model generates 1,000 crystals de novo on MP-20 in 6.4 seconds, with 42.68% satisfying all three criteria of stability, uniqueness, and novelty. DiffraCSP thus bridges predictive and experimental materials discovery by proposing novel structures before synthesis and revealing unknown structures after synthesis.

---

### 3. Maximal Chiral Radiation Engineering with Bound States in the Continuum and Momentum-Locked Valley Emission

**Authors:** Gianluca Balestra, Sergio Balestrieri, Laura Polimeno, David Maria Tobaldi, Iolena Tarantini, Massimo Cuscunà, Gianluigi Zito, Marco Esposito

**Published:** 2026-12-24

**Category:** physics.optics

**ID:** 2612.40808v1

**Link:** [https://arxiv.org/abs/2612.40808v1](https://arxiv.org/abs/2612.40808v1)

**Summary:** Helicity-selective radiation zeros associated with quasi-bound states in the continuum (qBICs) are often engineered in particular geometries, whereas predictive control over their momentum-space trajectories and the extent of chiral radiation remains challenging. Here, we develop a symmetry-guided analytical inverse-design framework based on the simple radiation zeros and the momentum- and asymmetry-dependent leakage laws of parent BIC states. Crossing a simple zero reverses the complex radiation phase by \\ensuremathπ; in a phase-compatible common-pole TE/TM pair, this enables opposite quadrature relations at reciprocal momenta. In-plane asymmetry controls radiative-amplitude balance, while out-of-plane slant shifts the zero and thereby displaces the helicity-selective points. We implement this strategy in a monolithic silver metasurface containing three-dimensional nanohelical apertures. The geometry hybridizes otherwise polarization-separated resonances, producing common-pole radiation amplitudes and extended regions of complementary circular radiation. A multimode Hamiltonian and complex radiation operator, tested against full-wave simulations, Jones-matrix analysis and angle-resolved spectroscopy, separate photonic band hybridization from coherent leakage interference. Spectral alignment with the A-exciton of monolayer WS\\ensuremath{_2} transfers the engineered helicity--momentum texture to room-temperature photoluminescence, producing momentum-locked circular emission with local dissymmetry approaching the theoretical limit of 2. These results establish symmetry-derived radiation laws as a route to controlling chiral-domain extent, radiative loss and valley-linked light--matter interactions over extended energy--momentum regions.

---

### 4. A Periodic Bayesian Flow for Material Generation

**Authors:** Hanlin Wu, Yuxuan Song, Jingjing Gong, Ziyao Cao, Yawen Ouyang, Jianbing Zhang, Hao Zhou, Wei-Ying Ma, Jingjing Liu

**Published:** 2025-02-04

**Category:** cs.LG

**ID:** 2502.02016v2

**Link:** [https://arxiv.org/abs/2502.02016v2](https://arxiv.org/abs/2502.02016v2)

**Summary:** Generative modeling of crystal data distribution is an important yet challenging task due to the unique periodic physical symmetry of crystals. Diffusion-based methods have shown early promise in modeling crystal distribution. More recently, Bayesian Flow Networks were introduced to aggregate noisy latent variables, resulting in a variance-reduced parameter space that has been shown to be advantageous for modeling Euclidean data distributions with structural constraints (Song et al., 2023). Inspired by this, we seek to unlock its potential for modeling variables located in non-Euclidean manifolds e.g. those within crystal structures, by overcoming challenging theoretical issues. We introduce CrysBFN, a novel crystal generation method by proposing a periodic Bayesian flow, which essentially differs from the original Gaussian-based BFN by exhibiting non-monotonic entropy dynamics. To successfully realize the concept of periodic Bayesian flow, CrysBFN integrates a new entropy conditioning mechanism and empirically demonstrates its significance compared to time-conditioning. Extensive experiments over both crystal ab initio generation and crystal structure prediction tasks demonstrate the superiority of CrysBFN, which consistently achieves new state-of-the-art on all benchmarks. Surprisingly, we found that CrysBFN enjoys a significant improvement in sampling efficiency, e.g., ~100x speedup 10 v.s. 2000 steps network forwards) compared with previous diffusion-based methods on MP-20 dataset. Code is available at https://github.com/wu-han-lin/CrysBFN.

---

### 5. Generative AI-Driven Discovery of Metal Phosphide Semiconductors for Photovoltaics and Thermoelectrics

**Authors:** Benhao Zhu, Muhammad Faizan, Zewei Li, Wenshuo Li, Feifei Ren, Jiahao Xie, Lijun Zhang

**Published:** 2026-06-08

**Category:** cond-mat.mtrl-sci

**ID:** 2606.10251v2

**Link:** [https://arxiv.org/abs/2606.10251v2](https://arxiv.org/abs/2606.10251v2)

**Summary:** Metal phosphides span diverse crystal structures and bonding motifs for energy conversion, yet stability-driven crystal generation overwhelmingly yields metals rather than semiconductors. Here we combine prototype substitution, MatterGen generation, a fine-tuned DPA3 potential, and density functional theory validation against all experimentally known phases across about 137,000 metal phosphides spanning 76 elements. Among 1,754 stable crystals (726 absent from existing databases), only 137 (8%) are semiconductors, concentrated in electron-balanced Zintl phosphides combining alkali or alkaline-earth metals with d$^{10}$ or p-block elements. Because DPA3 atomic descriptors naturally distinguish phosphorus bonding motifs, searching the descriptor neighborhood of known semiconductors recovers 21 additional stable semiconductors missed by the initial phonon screen and improves semiconductor yields in targeted generation. Functional screening alongside known phases identifies 31 photovoltaic and 18 thermoelectric candidates, including eight new structures each, such as direct-gap RbZnP, layered ACdP (A = K, Rb, Cs), Sr$_3$AlP$_3$, multi-valley n-type NaMg$_4$P$_3$, and low-thermal-conductivity p-type KPAu$_2$. Electronic-structure analysis traces their optical absorption and carrier transport to the asymmetric band edges of electron-balanced metal-phosphorus frameworks, providing concrete targets for synthesis.

---

<!-- ARXIV_PAPERS_END -->
