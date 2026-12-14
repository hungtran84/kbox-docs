# kbox docs

Design documentation, roadmap and architecture decision records (ADRs) for **kbox** (k8s base sandbox): a hands-on Kubernetes lab platform where each user gets a dedicated cluster for about 2 hours to work through a task, for example finding and fixing a broken Pod.

- Product and CRD name: **kbox** (API group `kbox.trykbox.com`, kind `LabSession`)
- Future public domain: **trykbox.com**
- Documentation language: English (code and YAML in English)
- Published site: https://hungtran84.github.io/kbox-docs/

## Contents

| Section | Path |
| --- | --- |
| Overview | `docs/index.md` |
| Architecture (overview, components, access mode, networking and security, storage, capacity) | `docs/architecture/` |
| Operator (LabSession CRD, lab lifecycle) | `docs/operator/` |
| 3-phase roadmap | `docs/roadmap.md` |
| ADRs (locked decisions) | `docs/adr/` |
| Open questions | `docs/open-questions.md` |

## Run locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve            # http://127.0.0.1:8000
mkdocs build --strict   # verification build, fails on broken links or warnings
```

## Deploy

The `.github/workflows/docs.yml` workflow builds with `mkdocs build --strict` and deploys to GitHub Pages on every push to `main`. Enable it once: **Settings > Pages > Build and deployment > Source: GitHub Actions**.

## Writing conventions

- English, concise prose, no long em dashes.
- Diagrams are written in Mermaid (fence ```mermaid`).
- For a new architecture decision, add an ADR following the MADR template in `docs/adr/` and update `docs/adr/index.md` and `mkdocs.yml`.
- Origin: the initial content was ported from the original system design page of the IT Lab K8s platform (the project's former names were IT Lab / eLab).
