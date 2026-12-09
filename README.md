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

*Last checked: 2026-12-09 14:25:08 (SGT)*

### 1. Machine-Learning-Accelerated Crystal Structure Prediction of the Chalcohalide CuBiSeCl$_2$: Competing Phases and Optoelectronic Properties

**Authors:** Ibrahim Buba Garba, Frew Gashaw Asefa, Saadi Chabane, Abdulgaffar Abdurrazaq, Abdullahi Lawal, Abdulsalam Aji Suleiman, Mukhtar Lawan Adam

**Published:** 2026-12-08

**Category:** cond-mat.mtrl-sci

**ID:** 2612.13390v1

**Link:** [https://arxiv.org/abs/2612.13390v1](https://arxiv.org/abs/2612.13390v1)

**Summary:** Metal chalcohalides are emerging as lead-free absorber materials for optoelectronic applications owing to their tunable band gaps and chemical stability. In mixed-cation systems such as CuBiSeCl$_2$, the stereo chemically active Bi$^{3+}$ lone pair and Cu$^{+}$ delocalisation make many local coordination environments energetically accessible, resulting in a complex and largely unexplored polymorph landscape. Here we combine symmetry-constrained random crystal structure prediction (CSP) using a foundation machine-learning interatomic potential with density functional theory validation to map this landscape for the recently synthesized CuBiSeCl$_2$. This framework recovers the experimental $Pnma$ phase and identifies eight previously unreported low-energy polymorphs within 100~meV/atom. Among these, the $Cmc2_1$ and $P2_12_12_1$ phases with direct, and indirect band gaps of 1.22 and 1.10~eV, respectively, with symmetry-allowed band-edge transitions, and optical absorption in the visible range, making them promising photovoltaic absorber candidates. The polar $P3m1$ phase shows sizable Rashba spin splitting at both the valence and conduction band edges, with sizeable $α_R = 1.71$~eV\\,Å at the VBM, suggesting potential for spintronic applications. These results demonstrate that machine-learning-accelerated structure prediction can efficiently uncover functional chalcohalide polymorphs for optoelectronic and spintronic applications.

---

### 2. Phase-Resolved Electronic Structure of van der Waals ferromagnet Fe$_{5-x}$GeTe$_2$

**Authors:** Khadiza Ali, Craig Polley, Balasubramanian Thiagarajan, Gerardina Carbone, Tao Wang, Paula Angulo-Portugal, Frederik Schiller, Laura Fernández, Bing Zhao, Saroj P. Dash

**Published:** 2026-12-08

**Category:** cond-mat.mtrl-sci

**ID:** 2612.13319v1

**Link:** [https://arxiv.org/abs/2612.13319v1](https://arxiv.org/abs/2612.13319v1)

**Summary:** Van der Waals magnets with broken inversion symmetry provide a route to generate self-spin-orbit torque and chiral magnetic interactions that can stabilize topological spin textures. The Fe-rich Fe$_N$GeTe$_2$ family (N=3,4,5) is particularly promising for such devices because it combines high-temperature ferromagnetism, strong spin-orbit coupling, and structurally tunable Fe sublattices, offering opportunities for new spintronic devices. However, realizing these functionalities in a reproducible manner requires microscopic control of Fe stoichiometry and vacancy ordering, which can modify crystal symmetry, magnetic interactions, and electronic states. Here, we combine atomic-resolution scanning tunnelling microscopy with spatially resolved core-level and angle-resolved photoemission spectroscopy to reveal the phase-resolved electronic structure of nominal Fe$_{5-x}$GeTe$_2$ for the first time. We show that Fe deficiency is accommodated through spatially segregated domains with distinct structural and electronic fingerprints. The Fe$_{5}$GeTe$_2$ phase exhibits a reconstruction of its electronic structure associated with Fe(1)-sublattice ordering, whereas Fe$_{4}$GeTe$_2$ is unchanged over the same temperature range. These findings identify local Fe stoichiometry and Fe-sublattice organization as key microscopic parameters governing the electronic states from which spin-orbit torques and chiral magnetic interactions can emerge. Spatial control of these phases therefore provides a materials-design pathway toward reproducible spintronic devices with room-temperature van der Waals magnets.

---

### 3. Doubly Metastable Synthesis for Accelerated Quantum Materials Discovery

**Authors:** Kyuho Lee, Berit H. Goodge, Soonhyun Kwon, Yash Anand, Theo Manev, Maximilien F. Debbas, Weiliang Luo, Takehito Suzuki, Heather J. Kulik, Joseph G. Checkelsky

**Published:** 2026-10-09

**Category:** cond-mat.mtrl-sci

**ID:** 2610.13859v2

**Link:** [https://arxiv.org/abs/2610.13859v2](https://arxiv.org/abs/2610.13859v2)

**Summary:** New physics emerges from new materials, which in turn rely on the development of new synthesis techniques. Identifying the enlargement of metastable synthesis window as enabling for realizing novel materials, we develop diffusion-activated epitaxy, a technique which combines two metastable synthesis methods of diffusion and epitaxy. We observe that within a narrow window of investigated synthesis space we can experimentally identify the stabilization of four distinct phases, three of which show X-ray diffraction and scanning transmission electron microscopy characterization data that are incompatible with the crystal structures registered in experimental and computational inorganic structure databases. These results suggest an enlarged metastable synthesis window is enabled by this synthesis approach, identifying doubly metastable synthesis as a promising method for exploration of quantum materials.

---

<!-- ARXIV_PAPERS_END -->
