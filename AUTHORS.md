# Authors

Movie Recommendation Hub was developed collaboratively by three students in the group repository on the GitLab instance of Instituto Superior Técnico (IST), as a master's course project, between 13 September and 19 October 2026. This repository is a cleaned snapshot without the original history, so the commit-level credit lives in the original GitLab repository.

| Author | Main areas of work in the original repository |
| --- | --- |
| **Martim Rito** | Recommendation Service (profile, candidate scoring, LLM selection, validation and fallback, asynchronous job queue, background agent), the User Service gateway for generation, the recommendation screens of the frontend, the CI/CD delivery pipeline (build, publish, dry run, deploy, rollback), the load-test and recommendation-latency scripts and write-up in `infra/load/` |
| **Ricardo Henriques** | Cluster infrastructure (Terraform, Ansible, Kubernetes manifests and monitoring), infrastructure checks in `infra/tests/` |
| **Vasco Conceição** | Application foundation (User Service, Movie Service, shared backend library, most of the frontend), development scripts and test tooling, project documentation |

How to read this table: it summarises the authors' own git history in the original repository (commits and the lines of text and code that survived in the final tree), and it is indicative, not a measure of effort. Several areas were worked on by more than one author, and the infrastructure and CI/CD areas overlap. The authors should review and correct it before publication.

## Acknowledgements

- The project was carried out for a course at IST. The course assignment and the course staff's example material are not part of this snapshot.
- Third-party software, models and data are listed in [THIRD_PARTY.md](THIRD_PARTY.md).
