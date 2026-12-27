# Third-party software, models and data

This project depends on the open-source components below. It does not copy their source code into the repository, except where stated. Licences are those declared by each project; the **Verified** column says how the licence was checked when this snapshot was prepared.

- **Local metadata**: read from the installed package metadata of the pinned version.
- **Declared upstream**: taken from the project's published licence; not re-checked in an offline environment. Verify before relying on it.

The licence of this project itself has not been chosen (see [README.md](README.md#license)). Redistributing any Docker image, model or chart is subject to its own licence.

## Backend (Python 3.12)

Direct dependencies pinned in `app/backend/*/requirements.txt`.

| Package | Version | Licence | Verified | Used by |
| --- | --- | --- | --- | --- |
| Flask | 3.1.3 | BSD-3-Clause | Local metadata | all services |
| psycopg (with `psycopg-binary`) | 3.3.6 | LGPL-3.0-only | Local metadata | all services |
| prometheus_client | 0.26.0 | Apache-2.0 AND BSD-2-Clause | Local metadata | all services |
| argon2-cffi | 25.1.0 | MIT | Local metadata | User Service |
| gunicorn | 23.0.0 (installed in the Docker images) | MIT | Declared upstream | User and Recommendation services |
| pytest, pytest-cov (tests only) | 9.1.1, 7.1.0 (range `>=8,<10` and `>=6,<8`) | MIT | Local metadata | tests |

Flask pulls in Werkzeug (BSD-3-Clause) and Jinja2 (BSD-3-Clause); the complete transitive set is pinned in each `requirements.lock`. `psycopg` is LGPL-3.0: it is used as an unmodified, separately installed library.

## Frontend (Node 24)

From `app/frontend/package.json`.

| Package | Version | Licence | Verified |
| --- | --- | --- | --- |
| @angular/common, compiler, core, platform-browser, router | 21.2.23 | MIT | Local metadata |
| @angular/build, @angular/cli (dev) | 21.2.24 | MIT | Local metadata |
| @angular/compiler-cli (dev) | 21.2.23 | MIT | Declared upstream |
| rxjs | 7.8.2 | Apache-2.0 | Local metadata |
| tslib | 2.8.1 | 0BSD | Local metadata |
| TypeScript (dev) | 5.9.3 | Apache-2.0 | Local metadata |
| vitest, @vitest/coverage-v8 (dev) | 4.1.11 | MIT | Local metadata |
| jsdom (dev) | 30.1.2 | MIT | Local metadata |

The API documentation pages (`static/swagger.html`) load Swagger UI (`swagger-ui-dist` 5.33.1, Apache-2.0, declared upstream) from the jsDelivr CDN at view time; nothing is bundled.

## Container images and runtime components

| Component | Where | Licence (declared upstream) |
| --- | --- | --- |
| Python 3.12 slim base image | backend Dockerfiles | PSF licence (Python); Debian packages under their own licences |
| Node 24 (build stage) | frontend Dockerfile | MIT |
| Nginx 1.28 (alpine) | frontend and proxy images | BSD-2-Clause |
| PostgreSQL 18 (alpine) | database StatefulSets, `compose.yaml` | PostgreSQL licence |
| llama.cpp (`ghcr.io/ggml-org/llama.cpp`, pinned by digest in `infra/k8s/app/inference/deployment.yaml`) | inference Deployment | MIT |
| Alpine Linux 3.24.2 (CI tooling base image, pinned by digest) | CI tooling | Packages under their own licences |
| Skopeo (`quay.io/skopeo/stable`, pinned by digest) | CI image publishing | Apache-2.0 |
| Kaniko | CI image builds | Apache-2.0 |

## Model

| Model | Use | Licence |
| --- | --- | --- |
| Qwen2.5-0.5B-Instruct, GGUF Q4_K_M (`Qwen/Qwen2.5-0.5B-Instruct-GGUF`) | candidate selection, downloaded from Hugging Face at first start of the inference Pod; not stored in this repository | Apache-2.0, as stated in `infra/k8s/app/inference/deployment.yaml`; check the model card before redistributing |

## Infrastructure tooling and charts (installed at deploy time, not bundled)

| Component | Pinned version | Licence (declared upstream) |
| --- | --- | --- |
| kube-prometheus-stack (Helm chart; includes Prometheus and Grafana) | 91.5.0 | Apache-2.0 (chart); Grafana is AGPL-3.0 |
| Loki (Helm chart) | 7.3.0 | AGPL-3.0 |
| Alloy (Helm chart) | 1.13.0 | Apache-2.0 |
| ingress-nginx (Helm chart) | 4.15.1 | Apache-2.0 |
| Calico (CNI) | v3.32.2 | Apache-2.0 |
| local-path-provisioner | v0.0.31 | Apache-2.0 |
| Terraform (CLI) and providers (hashicorp/helm, hashicorp/kubernetes) | provider constraints in `infra/terraform/app/versions.tf` | Terraform CLI: Business Source License 1.1; the providers: see their repositories |
| Ansible (CLI) | not pinned | GPL-3.0 |
| Kubernetes and kubeadm | see `infra/ansible/site.yaml` | Apache-2.0 |

The AGPL and GPL components run as separate services or are used as command-line tools; this repository contains only their configuration.

## Data and artwork

- **Movie metadata and posters: TMDB.** Catalogue data is fetched from the TMDB API by the ingestion scripts (`app/backend/movie-service/db/ingestion/`) with the operator's own TMDB read token. No catalogue data and no posters are included in this repository (poster files are git-ignored). **This product uses the TMDB API but is not endorsed or certified by TMDB.** Use of the API and of its images is governed by the [TMDB terms of use](https://www.themoviedb.org/api-terms-of-use); the application shows TMDB attribution on its Credits page (`app/frontend/src/app/assets/credits/tmdb.svg`).
- **Sample users.** The ingestion scripts generate synthetic accounts (names, usernames, passwords) from the word lists in `app/backend/user-service/db/ingestion/assets/`. They are for local development only. The default development account created by the ingestion scripts must never be used outside a local machine.
- **Screenshots.** The images in `docs/images/` are screenshots of the application running with synthetic data. Screenshots that displayed movie posters were removed.
- **Avatars and icons.** The avatar and favicon SVG files in `app/frontend/src/app/assets/` are part of the project; their individual authorship was not recorded in the repository and should be confirmed by the authors.
