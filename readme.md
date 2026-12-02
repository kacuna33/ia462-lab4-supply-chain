This repository contains a minimal Python Flask application packaged in a hardened Docker containe. It demonstrates end to end software supply-chain security controls. It includes pinned dependencies and hash verification to automated CI/CD vulnerability scanning, SBOM generation, and pull-request gating.



Week 8 Slide Topic: Controls Implemented in This Repository 

**Pinning vs. Floating Dependencies** |  Exact version pins in requirements.txt (flask==3.1.3, werkzeug==3.1.9), Reproducible SHA-256 hashed lockfile (requirements.lock) generated with pip-tools (pip-compile --generate-hashes) and installed via pip install --require-hashes. Digest-pinned base image in Dockerfile (python:3.11-slim@sha256:7032841967d07aa3353905945dc186901c89b6b319c61425f4439f677a4a8a34) instead of floating tags like "latest".
**GitHub Dependency Security Tools** Enabled dependency graph, dependabot alerts, dependabot security alerts, and Secret scanning with push protection under repository settings. Also, added .github/dependabot.yml to check weekly for updates across pip, docker, and github-actions ecosystems.
**Dependency Confusion & Supply Chain Attacks** I Enforced cryptographic hash verification (--require-hashes) during container builds to prevent tampered packages. Hardened Dockerfile by running as a non-root user (appuser), patching OS packages (apt-get upgrade -y), and stripping unused build tools (pip uninstall -y setuptools wheel) to eliminate base-image CVEs. Enabled Branch protection on main requiring pull requests, approving reviews, conversation resolution, and passing status checks with no bypassing.
**Securing Dependencies in GitHub Actions** I Pinned every third-party GitHub Action in .github/workflows/ to an immutable 40-character full commit SHA rather than mutable version tags. Applied least-privilege permissions blocks (contents: read, and pull-requests: write` only where needed for PR comments).
**Software Bill of Materials (SBOM)** I Automated SPDX JSON (sbom.spdx.json) and table (sbom.table.txt) SBOM generation in CI using Syft. Generated and committed local SPDX, CycloneDX, and table SBOM snapshots in sboms/ (merged via PR #7). Exported GitHub's native SPDX SBOM via Insights - Dependency graph  Export SBOM
**Integrating Dependency Scanning into CI/CD** Built .github/workflows/security-pipeline.yml running on every push and PR to main with four jobs:1. Build Docker Image 2. Vulnerability Scan (Trivy) (CRITICAL,HIGH, exit-code: 1, ignore-unfixed: true) 3. Generate SBOM (Syft, SPDX) 4. Python Dependency Audit (pip-audit --strict)
**GitHub's Dependency Review Action** I Added .github/workflows/dependency-review.yml triggered on pull_request to fail on high or higher severities, deny incompatible licenses (GPL-2.0, AGPL-3.0), and post a summary comment directly on every PR. |





To verify that the CI/CD gates block known vulnerable dependencies from reaching main (demonstrated in closed PR #6):

1. Create a new branch off main:

   git checkout -b test/introduce-vulnerable-dep
2. Downgrade requirements.txt to known-vulnerable versions:
    flask==2.0.0
    werkzeug==2.0.0
3. Regenerate the hashed lockfile:
    python -m piptools compile --generate-hashes --output-file=requirements.lock requirements.txt
4. Commit and push the branch, then open a Pull Request against main.
5. Observe the automated gates fail and block the merge
6. Close the Pull Request without merging to keep main clean.

