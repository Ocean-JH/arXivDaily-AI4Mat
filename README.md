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

## New Papers (4)

*Last checked: 2026-12-01 18:23:08 (SGT)*

### 1. Attribute-Enriched Crystal Graph Learning for Optical-Spectrum Prediction and Photovoltaic Materials Discovery

**Authors:** Quach Thi Thai Binh, Nguyen Tran Gia Bao, Vu Thi Hanh Thu, Mingda Li, Nguyen Tuan Hung

**Published:** 2026-11-29

**Category:** cond-mat.mtrl-sci

**ID:** 2611.40041v1

**Link:** [https://arxiv.org/abs/2611.40041v1](https://arxiv.org/abs/2611.40041v1)

**Summary:** Accurate prediction of energy-dependent optical responses directly from crystal structures can accelerate the discovery of energy materials. This study develops attribute-enriched Graph Isomorphism Networks with Edge Features (AE-GINE) and a self-supervised variant (SAE-GINE) to predict dielectric spectra from periodic crystal structures. Explicit physicochemical node and edge descriptors distinguish chemically different neighboring atoms with similar geometric separations. Using 9,915 paired crystal-spectrum samples, AE-GINE reduces the test mean absolute error by approximately 10--12% relative to the basic GINE representation. Self-supervised initialization provides further improvements under selected optical-label conditions. A dedicated SAE-GINE directly predicts absorption-coefficient spectra for photovoltaic screening of 1,172 external Zintl-like and ternary $AB_2C_2$ structures ($C=\\mathrm{P}$ or $\\mathrm{N}$). The procedure identifies 50 Zintl-like and 16 $AB_2C_2$ candidates above a spectroscopic limited maximum efficiency threshold of 30%, corresponding to 65 unique structures after deduplication. First-principles optical calculations are used to assess the shortlisted candidates. The framework connects chemically informed crystal representations, optical-spectrum learning, and targeted photovoltaic materials screening.

---

### 2. Chemical Substructure Representations for Hierarchical Learning in Metal-Organic Frameworks

**Authors:** Michał Sanocki, Julija Zavadlav

**Published:** 2026-11-28

**Category:** cs.AI

**ID:** 2611.38905v1

**Link:** [https://arxiv.org/abs/2611.38905v1](https://arxiv.org/abs/2611.38905v1)

**Summary:** Machine-learning models for metal-organic frameworks operate primarily at the atomic level, often overlooking their layered chemical and structural organization, spanning atoms and functional groups, organic linkers, inorganic nodes, and the three-dimensional porous framework. Here, we introduce hierMOF, a framework that captures this hierarchy by decomposing MOFs into their constituent building blocks and learning transferable representations at each structural level. These pretrained representations are integrated with atomic information through message passing and cross-level information exchange to predict MOF properties. Across band-gap, gas adsorption, and water stability, hierMOF achieves state-of-the-art predictive performance, consistently outperforming the corresponding atom-only baselines and reducing prediction errors by up to 55\\%. Furthermore, our explainable AI approach attributes model predictions to individual chemical building blocks, providing insights into their contributions to MOF properties. Our results establish chemically informed hierarchical learning as a promising approach for accurate, data-efficient, and interpretable property prediction for the design of porous materials and computational materials discovery.

---

### 3. Stacking-ratio-tuned interlayer coupling in $\\text{EuCu}_2\\text{ZnAs}_2$ and $\\text{Eu}_3\\text{Cu}_4\\text{Zn}_4\\text{As}_6$ intergrowths

**Authors:** Zhiyu Zhou, Xiyu Chen, Xin-Yu Zhao, Yaran Duan, Shiran Tao, Guang-Han Cao, Shuai Dong, Zhi-Cheng Wang

**Published:** 2026-11-28

**Category:** cond-mat.mtrl-sci

**ID:** 2611.38671v1

**Link:** [https://arxiv.org/abs/2611.38671v1](https://arxiv.org/abs/2611.38671v1)

**Summary:** Function-oriented materials design increasingly relies on modular construction. Using a bottom-up block-layer (BL) strategy, two layered intergrowth compounds, $\\text{EuCu}_2\\text{ZnAs}_2$ (1212 phase) and $\\text{Eu}_3\\text{Cu}_4\\text{Zn}_4\\text{As}_6$ (3446 phase), are designed and grown from Pb flux. Both structures stack alternating Zintl-type $[\\text{EuZn}_2\\text{As}_2]$ and metallic $[\\text{EuCu}_4\\text{As}_2]$ blocks along the $c$-axis and retain the rhombohedral symmetry ($R\\bar{3}m$) of the Cu-rich parent. Varying the BL stacking ratio from $1:1$ to $1:2$ tunes interlayer magnetic coupling and carrier density. $\\text{EuCu}_2\\text{ZnAs}_2$ orders antiferromagnetically at $T_{\\text{N}} = 22.5\\text{ K}$ and, on further cooling, undergoes an AFM-to-AFM spin reorientation, whereas $\\text{Eu}_3\\text{Cu}_4\\text{Zn}_4\\text{As}_6$ enters a canted AFM state at $T_{\\text{N}} = 20.5\\text{ K}$ that carries a weak ferromagnetic moment arising from inequivalent Eu sublattices. Both compounds show metallic transport dominated by the $[\\text{EuCu}_4\\text{As}_2]$ sublattices, with negative magnetoresistance above $T_{\\text{N}}$ that reverses to a large positive MR in the ordered state; the extra Zintl spacer in the 3446 phase dilutes the carrier concentration and lowers the conductivity. These results establish the block-layer stacking ratio as a direct, disorder-free control parameter for tuning magnetic order and carrier density, and point to a general route to functional magnetic intergrowths.

---

### 4. PolymerGPT: A Decoder-Based Generative Model for Inverse Polymer Design Conditioned on Properties and Scaffolds

**Authors:** Charlie Pyle, Adarsh Gadari, C. Adrian Figg, Zhenquan Jia, Yaohang Li, Chunjiang Zhu

**Published:** 2026-08-02

**Category:** cs.AI

**ID:** 2608.01431v2

**Link:** [https://arxiv.org/abs/2608.01431v2](https://arxiv.org/abs/2608.01431v2)

**Summary:** Polymer property prediction and inverse generative design targeting desired properties are important components of machine learning-assisted polymer design. Inverse design is particularly challenging when candidate materials must meet several property requirements. In this paper, we present PolymerGPT, a decoder-only generative pre-trained transformer (GPT) model that generates polymer repeat units conditioned on property targets and, optionally, a specified scaffold. The model incorporates property information into the generative process through learned conditioning prefixes and accepts up to 37 property inputs. We evaluate unconditional, property-conditioned, and scaffold-conditioned generation, as well as the effects of model size, training-set size, and generation size. PolymerGPT achieves superior performance for conditional and unconditional generations while usually maintaining high validity, uniqueness, and novelty. In a five-property design demonstration, we specify targets for glass-transition temperature, bulk and chain electronic band gaps, electron affinity, and crystallinity, while setting the remaining 32 property inputs to their training-set means. Top generated candidates show close agreement with the five targets according to surrogate predictions. The conditioning framework can be extended to investigate additional property combinations.

---

<!-- ARXIV_PAPERS_END -->
