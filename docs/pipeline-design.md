# CI/CD Pipeline Architecture — Lab8 Simulation & Collaborative Tooling

**Course:** Collaborative Tooling (EPITA G2)  
**Author:** Varun Saint Ange (`varsa7777`)  
**Date:** December 2026  

---

## 1. Pipeline Architecture

The diagram below outlines the end-to-end automated workflow designed for continuous integration, dependency hygiene, and automated semantic releases (inspired by my `lab8-pygame` Boids simulation and Node/TypeScript tooling setup):

```mermaid
flowchart LR
    A["Git Event\n(Push / PR)"] --> B["Concurrency Guard\n(Cancel stale PR runs)"]
    B --> C["Quality Gate\nPrettier + ESLint"]
    B --> D["Build & Test Gate\nCompile + Jest Coverage"]

    C --> E{"Branch Check"}
    D --> E

    E -- "Pull Request" --> F["PR Status Ready\n(Merge allowed)"]
    E -- "Push to main" --> G["Release Job (Node 26)\nSemantic Release + Changelog"]
    E -- "Push to main" --> H["Deploy Job\nProduction Packaging"]
```

### Workflow Stages
1. **Trigger & Concurrency Control:** Runs automatically on pushes to `main`, `feat/**`, `fix/**`, and `chore/**`, as well as on pull requests targeting `main`.
2. **Parallel Verification (`quality` & `build-and-test`):** Formatting, linting, TypeScript compilation, and test coverage execute simultaneously to give fast feedback.
3. **Artifact Archival:** Coverage reports from `build-and-test` are uploaded as GitHub Actions artifacts with a 7-day retention window.
4. **Release & Deployment (`main` only):** Once a PR is squash-merged into `main` and all gates pass, `deploy` packages the build and `release` runs `semantic-release` to tag the version, update `CHANGELOG.md`, and publish a GitHub Release.

---

## 2. Key Design Decisions & Trade-offs

### Why Run Quality and Build/Test in Parallel?
Code style checks (`prettier --check`, `eslint`) and compilation/testing (`tsc`, `jest --coverage`) have zero runtime dependency on each other. Running them on separate Ubuntu runners cuts total PR wait time roughly in half while keeping failure diagnostics clear.

### Dependency Caching Strategy
Both jobs use `actions/setup-node@v4` with `cache: "npm"`, keyed automatically on `package-lock.json`. Instead of caching `node_modules` directly (which can break across OS/runner updates or skip lifecycle hooks like Husky), caching the npm tarball store keeps `npm ci` deterministic and fast.

### Separating PR Verification from Release/Deploy
Unmerged pull requests never trigger `deploy` or `release`. Only commits landing on `main` (via squash-merge) execute production packaging and `semantic-release`. The `release` job uses **Node.js 26** (required by `semantic-release@26`) and a repository admin token (`RENOVATE_TOKEN`) so automated release commits (`CHANGELOG.md`) can be pushed safely alongside branch protection rulesets.

### Automated Dependency Maintenance (Renovate)
Rather than manually checking for outdated packages, `renovate.yml` runs weekly (plus manual `workflow_dispatch`) using `renovate.json`:
- Minor/patch devDependency updates are grouped and configured for automerge once CI passes.
- Major production updates (e.g., `zod` v4, `date-fns` v4) open isolated PRs labeled `major-update` and `needs-review` so breaking changes are caught by CI before merging.

---

## 3. Five Real-World Scenarios

### 1. Test suite grows to 15 minutes — how do we speed up feedback?
- **Matrix Sharding:** Partition tests across multiple runners (`jest --shard=1/4` through `4/4` or `pytest -n auto` in Python/Pygame projects like `lab8-pygame`), reducing wall-clock duration by ~4×.
- **Tiered Execution:** Run fast unit tests on every PR commit, and move heavy simulation/integration benchmarks to post-merge `main` runs or nightly schedules.
- **Affected-Only Runs on PRs:** Run `jest --onlyChanged` on pull requests so only modules touched by the diff run immediately.

### 2. Adding a Staging environment before Production
- Introduce a `develop` (or `staging`) branch alongside `main`.
- Feature branches (`feat/*`, `fix/*`) merge into `develop`, which auto-deploys to Staging for integration verification.
- Opening and merging a release PR from `develop` → `main` triggers the Production deployment (gated by a GitHub Environment with required reviewer approval).

### 3. Multiple rapid commits pushed to the same PR
- Add a workflow-level `concurrency` block:
  ```yaml
  concurrency:
    group: ${{ github.workflow }}-${{ github.ref }}
    cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}
  ```
- Superseded PR runs cancel automatically so runner minutes aren't wasted on outdated commits, while `main` deployments/releases are never interrupted mid-flight.

### 4. Avoiding repeated `npm ci` overhead across jobs
- Keeping `cache: "npm"` already eliminates network downloads.
- If installation time still dominates, a single upstream `install` job can cache `node_modules` via `actions/cache` (keyed on `runner.os` + `hashFiles('package-lock.json')`) so downstream `quality`, `build-and-test`, and `deploy` jobs restore it in seconds.

### 5. Reducing blast radius if a deployment fails halfway
- **Immutable Build Artifacts:** Build once, upload the artifact, and deploy the exact verified bundle—never rebuild during deploy.
- **Blue/Green or Canary Rollout + Health Check:** Spin up the new instance alongside the active one, verify `/health` returns `200 OK`, and only then shift traffic. On failure, traffic stays on the healthy previous version with zero downtime.
