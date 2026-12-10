# DevOps CI/CD Portfolio

A phased portfolio project combining application development, CI/CD, containers,
Kubernetes, infrastructure as code, and open-source AI. The current Python
application is a small example used to exercise the delivery pipeline.

## Run locally

Use Python 3.12, matching the CI runner and container.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
python app.py
python -m unittest discover -v
```

## Roadmap

| Phase | Scope | Status |
| --- | --- | --- |
| 1. CI fundamentals | GitHub Actions, automated tests, workflow logs, and pull requests | Complete |
| 2. Containerization | Build and smoke-test a Docker image in CI | Complete |
| 3. Infrastructure as Code | Terraform formatting and validation, plus a Kubernetes Job on kind | Complete |
| 4. Security and quality | Linting, test coverage, dependency auditing, code scanning, image vulnerability scanning, and branch protection | Configured locally; GitHub verification and branch protection pending |
| 5. Jenkins comparison | Recreate the pipeline locally with Docker and a Jenkinsfile | Planned |
| 6. RAG knowledge assistant | Build a local DevOps assistant using Ollama, Chroma, and Streamlit, then adapt Docker and Kubernetes and add mocked AI tests | Planned |
| 7. Agentic troubleshooting | Read CI logs, retrieve guidance, classify failures, and suggest fixes | Planned |
| 8. Portfolio documentation | Add architecture, setup instructions, examples, limitations, and a demo | Planned |

The AI direction is **RAG first, then Agentic AI**. Run the model locally to
avoid a paid API or cloud GPU; use GitHub Actions to test the application
without requiring a live model. Keep agent tools read-only initially and require
human approval before any infrastructure or deployment changes.

The [original planning conversation](https://chatgpt.com/share/6b05a91f-dc50-83e9-a32f-3a2ee1a3d652)
contains the CI/CD phases and proposed AI architecture. This roadmap combines
them into incremental deliverables.

## Phase 4 setup

The [CI workflow](.github/workflows/ci.yml) runs Ruff, unit tests with branch
coverage, `pip-audit`, and a Trivy scan before the existing container and
Kubernetes smoke tests. The separate [CodeQL workflow](.github/workflows/codeql.yml)
scans Python and GitHub Actions. [Dependabot](.github/dependabot.yml) checks
Python development tools and GitHub Actions for updates weekly.

Run the local quality checks after installing the development tools:

```bash
python -m ruff check .
python -m coverage run -m unittest discover -v
python -m coverage report
python -m pip_audit --local
```

Coverage must reach 100% for application statements and branches. The script's
`__main__` entry point is excluded from that measurement and smoke-tested
separately by running the application and container. The dependency audit checks
the installed environment, including transitive development dependencies; the
application currently has no third-party runtime dependencies. Trivy blocks
fixable HIGH and CRITICAL OS/library vulnerabilities. Unfixed vulnerabilities
are excluded by the current policy; a passing scan is not a guarantee of
security. CI pulls the latest base image, and the Dockerfile applies available
Debian package updates during the build.

### GitHub activation and completion criteria

1. If CodeQL default setup is already enabled, switch to advanced setup in
   **Settings > Code security** before using the checked-in CodeQL workflow.
2. Push these changes to a branch and open a pull request targeting `main`.
3. Verify `Run Python Tests`, `Analyze (actions)`, and `Analyze (python)` pass,
   including the image scan and Kubernetes Job output check.
4. In **Settings > Branches** or **Settings > Rules > Rulesets**, protect `main`:
   require a pull request, require the three passing checks above, and require
   branches to be up to date before merging. Select the actual check names after
   they appear in a workflow run. If working solo, do not require a separate
   approving reviewer unless another collaborator is available.
5. Confirm the rule is active and blocks merging a pull request with failing
   required checks. Mark Phase 4 complete only after the workflow and repository
   settings have been verified.

Branch protection is a GitHub repository setting, not something these workflow
files enable. CodeQL also requires an eligible public repository or the
appropriate GitHub Code Security entitlement for a private repository.