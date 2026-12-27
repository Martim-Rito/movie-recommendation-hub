# Movie Recommendation Hub

A cloud-native movie recommendation platform: Flask microservices behind an Nginx proxy, an Angular frontend, a small LLM (Qwen2.5-0.5B-Instruct served by llama.cpp on CPU) with a deterministic fallback, and a self-hosted Kubernetes deployment on Google Cloud provisioned with Terraform and Ansible, with GitLab CI/CD and monitoring.

> **About this repository.** This is a cleaned snapshot of a project developed collaboratively by three students on the GitLab instance of Instituto Superior Técnico (IST), as part of a master's course (September to October 2026). The original repository history is not included. Credits are in [AUTHORS.md](AUTHORS.md). Deployment-specific values (cloud project, registry, GitLab host, administrator IPs) were replaced with placeholders; see [docs/SETUP.md](docs/SETUP.md#configuration-placeholders).

## What it does

- Accounts and sessions, private or public profiles, watched history and watchlists, search for movies and for other users' public profiles.
- Personalised recommendations requested with filters (genres, languages, cast, directors, release years, duration, count).
- A background agent that prepares recommendations ahead of login.
- Metrics, logs and a dashboard for the services and the cluster.

## Architecture

```mermaid
flowchart LR
  Browser["Browser"] -->|"HTTP :30080 (NodePort)"| Ingress["ingress-nginx"]
  Ingress --> Proxy["Nginx proxy"]

  subgraph App["Application (Kubernetes namespace g15-app)"]
    Proxy -->|"/"| FE["Angular frontend"]
    Proxy -->|"/api/user/"| US["User Service"]
    Proxy -->|"/api/movie/"| MS["Movie Service"]
    Proxy -->|"/api/recommendation/"| RS["Recommendation Service"]

    US -->|"generation gateway, service token"| RS
    US -->|"movie lookup"| MS
    RS -->|"user context, internal API"| US
    RS -->|"candidate catalogue"| MS
    RS -->|"candidate selection, JSON schema"| LLM["llama.cpp: Qwen2.5-0.5B-Instruct"]
    MS -.->|"watched-history cleanup on catalogue reset"| US

    Agent["Background agent (CronJob)"] -->|"list users"| US
    Agent -->|"enqueue auto jobs"| RDB

    US --- UDB[("User DB")]
    MS --- MDB[("Movie DB")]
    RS --- RDB[("Recommendation DB and generation_jobs queue")]
  end

  TMDB["TMDB API"] -.->|"catalogue ingestion only"| MS

  subgraph Obs["Observability (namespace g15-monitoring)"]
    Prom["Prometheus"] -.->|"scrape /metrics"| US
    Prom -.->|"scrape /metrics"| MS
    Prom -.->|"scrape /metrics"| RS
    Alloy["Alloy"] -->|"pod logs"| Loki["Loki"]
    Grafana["Grafana"] --> Prom
    Grafana --> Loki
  end
```

Each service owns its PostgreSQL database; no service reads another service's database. The browser talks only to the Nginx proxy, and recommendation generation is reached through the User Service, which keeps the service token private. Recommendation requests are queued in the `generation_jobs` table and executed by a worker, so the API answers immediately with a job id.

The diagram was checked against the Nginx routes (`app/proxy/`), the service URL settings in the code and the Kubernetes manifests (`infra/k8s/`); the original course diagram is in `docs/images/architecture.png`.

![Application architecture and observability](docs/images/architecture.png)

![Platform: Terraform, Ansible, Kubernetes, Helm and Kustomize](docs/images/platform.png)

## Recommendation pipeline

Implemented in `app/backend/recommendation-service/services/`.

1. **Profile.** Built from watched and saved movies, with time decay (half-life of 180 days) and a lower weight for the watchlist.
2. **Candidates.** Hard filters on the catalogue, then a deterministic score that combines genre, director, cast, language, release year and duration.
3. **LLM selection.** The model does not rank. It receives the top candidates under temporary integer keys (never database IDs) and must answer with a list of keys that satisfies a JSON schema. The answer is validated; one retry is allowed.
4. **Fallback.** If inference fails or the answer is invalid, the deterministic ranking is used. Both paths end in the same assembly step, so ordering, scores and explanations never differ.
5. **Explanations.** The reasons shown to users are generated from data (the user's profile and the movie's metadata), not by the model.
6. **Persistence.** Results replace the previous set atomically, so a failed generation never erases a valid set.

Background (`auto`) recommendations use only the deterministic selection by default (`AUTO_INFERENCE_ENABLED=false`), because CPU inference takes tens of seconds per request.

## Technology

| Area | Technology |
| --- | --- |
| Backend | Python 3.12, Flask 3.1, psycopg 3, gunicorn, Prometheus client |
| Frontend | Angular 21, TypeScript, Vitest |
| Data | PostgreSQL 18 (one instance per service) |
| LLM | llama.cpp serving Qwen2.5-0.5B-Instruct (Q4_K_M), CPU only |
| Infrastructure | Terraform, Ansible, kubeadm (self-hosted Kubernetes), Kustomize, Helm, Google Compute Engine |
| Observability | Prometheus, Grafana, Loki, Alloy |
| CI/CD | GitLab CI (runners inside the cluster), Kaniko, Skopeo, digest-pinned deployment |

Dependency versions and licences: [THIRD_PARTY.md](THIRD_PARTY.md).

## CI/CD

Tests run on pushes to the development and master branches. On master the pipeline also builds the images with Kaniko, publishes them with Skopeo, runs a deployment dry run and then deploys by image digest. The deploy job takes a lock, refuses to run if the cluster has drifted from the recorded state, checks that every Pod runs the published digest and rolls back automatically on failure; a manual rollback job is also provided. Details: [infra/ci-cd/README.md](infra/ci-cd/README.md). The pipeline files are GitLab-specific and use placeholder hosts, registry and project path.

## Getting started

Requirements: Python 3.12, Node 24, Docker with Compose, Nginx. A TMDB read token is needed to import a movie catalogue.

```sh
cp app/backend/movie-service/.env.example app/backend/movie-service/.env
cp app/backend/recommendation-service/.env.example app/backend/recommendation-service/.env
cp app/backend/user-service/.env.example app/backend/user-service/.env
docker compose up -d --wait
```

Then follow [docs/SETUP.md](docs/SETUP.md) for the services, the frontend, the proxy, catalogue ingestion and the cloud deployment. Never commit `.env` files or tokens.

## Tests

The repository contains backend tests for the three services and the shared library, tests for the helper scripts and frontend tests (Vitest). Run them with `sh scripts/testing/run-tests.sh` after installing the locked test dependencies described in [docs/SETUP.md](docs/SETUP.md#9-run-checks).

### Checks run on this portfolio version

These are the only test runs performed on this cleaned copy, made after sanitising it. They are not the authors' original results, and the original project's own test results are not reproduced here.

| Component | Collected | Result |
|---|---|---|
| movie-service | 119 | 119 passed |
| recommendation-service | 886 | 727 passed, 159 skipped (PostgreSQL integration tests that need `DATABASE_URL`) |
| user-service | 303 | 303 passed |
| shared library (`app/backend/common`) | 19 | 19 passed |

- Run with `pytest` in a network-less namespace, with an empty environment (no `.env` files loaded), so no database, GCP, GitLab or TMDB connection was possible. The Python environments were the pre-existing ones from the original working copy; nothing was installed.
- **Not run:** the frontend (Vitest) tests, the repository-level helper-script tests, the 159 skipped PostgreSQL tests, coverage measurement, the infrastructure checks in `infra/tests/`, Terraform, Ansible and any deployment.
- Passing unit tests with mocked dependencies do not show that the deployed system works, and they say nothing about recommendation quality.

## Results documented by the authors

These come from the original course experiments (not re-run for this portfolio version) and are reproduced from [infra/load/](infra/load/README.md); they describe the environments they ran on, not general performance.

- **Latency of one LLM-backed recommendation** (14 sequential requests, 2 vCPUs, Qwen2.5-0.5B): median 63.0 s with 30 candidates (n = 4) and 26.4 s with 11 to 13 candidates (n = 4); a repeated identical prompt took about 3 s because llama.cpp reused its prompt cache. Time is dominated by prompt evaluation on CPU.
- **HTTP load** (no inference, separate three-VM test cluster, one run per step): successful throughput saturated at about 53 requests/s with 50 virtual users, and the declared target (p95 under 500 ms) was not met. The bottleneck was not identified.

![Load study](docs/images/fig-load.png)

## Limitations

- With this small model, the LLM selection matched the deterministic ranking in the authors' runs, so it does not currently improve recommendation quality. No offline evaluation of recommendation quality (for example precision or recall) is included.
- CPU inference is slow (tens of seconds per request), so automatic recommendations are deterministic.
- The cloud environment used for the course was destroyed after the evaluation; there is no live demo.
- Load figures are from one run per step on a test cluster and are not a capacity guarantee.
- Placeholders must be replaced before deploying (see [docs/SETUP.md](docs/SETUP.md#configuration-placeholders)); the pinned `ci-tools` image digest is a placeholder.

## Screenshots

| | |
| --- | --- |
| ![Sign in](docs/images/ui-02-login.jpg) **Sign in** | ![Create account](docs/images/ui-01-register.jpg) **Create account** |
| ![Search users](docs/images/ui-04-search-users.jpg) **Search other users' public profiles (synthetic sample users generated by the ingestion scripts)** | |

Screenshots that show movie posters were left out because the artwork belongs to third parties.

## Credits and licence

- Authors: see [AUTHORS.md](AUTHORS.md). The project was developed collaboratively by Martim Rito, Ricardo Henriques and Vasco Conceição.
- Movie data comes from TMDB at ingestion time. This product uses the TMDB API but is not endorsed or certified by TMDB. Other third-party software, models and attributions: [THIRD_PARTY.md](THIRD_PARTY.md).

### License

No licence has been selected yet, and none is granted by this repository. A licence will be added only after all three authors have agreed on one; until then the default copyright rules apply.
