# Pipeline Design Challenge — Online Booking Platform

**Course:** Collaborative Tooling  
**Author:** Varun Saint Ange  
**Date:** November 2026  

---

## 1. Pipeline Architecture

Here is the general execution flow for our CI/CD pipeline:

```mermaid
flowchart TD
    A["Push or Pull Request"] --> B{"Is there a newer commit running?"}
    B -- Yes --> C["Cancel older run"]
    B -- No --> D["Start Pipeline"]

    subgraph Parallel Stage
        D --> E["Job: Lint & Formatting\n(ESLint + Prettier)"]
        D --> F["Job: Unit & Integration Tests\n(Jest + PostgreSQL Service)"]
    end

    E --> G["Job: Build & Docker Image"]
    F --> G

    G --> H{"Target Branch & Event?"}
    H -- "Push to develop" --> I["Deploy to Staging"]
    H -- "Push to main" --> J["Deploy to Production\n(Manual approval gate)"]
    H -- "Pull Request" --> K["Pipeline Finished\n(No deployment on PR)"]
```

### Stage Breakdown
- **Triggers:** Pull requests target `develop` and `main`. Pushes happen on `develop` (when features merge) and `main` (when releases go out).
- **Parallel Checks:** As soon as code is pushed, linting/formatting and automated tests start at the same time on separate runners.
- **Build Stage:** Runs only after both quality checks and tests pass completely.
- **Deployments:** Staging deploys automatically on `develop`. Production deploys only from `main` and requires manual confirmation from an admin/team lead.

---

## 2. Key Decisions & Rationale

### Parallel vs Sequential Jobs
I chose to run linting/formatting and tests in parallel because they don't depend on each other. If someone forgets a semicolon or has bad indentation, ESLint catches it in 15–20 seconds without having to wait for the test suite. 

On the other hand, the build and packaging steps must be sequential. There is no reason to spend compute minutes building a Docker image if unit tests are failing. We only build if both linting and testing finish green.

### Caching Strategy
We use `actions/setup-node@v4` with `cache: 'npm'`. This caches the global npm download cache (`~/.npm`) using the hash of `package-lock.json` as the cache key.
- **Why not cache `node_modules` directly?** In my experience, caching `node_modules` can sometimes cause sneaky issues with native binaries or permissions across different runner environments. Caching the npm store and running `npm ci` gives us the best of both worlds: it's fast (downloads are local) and deterministic.
- **Cache Invalidation:** As soon as someone adds or updates a package, `package-lock.json` changes, which creates a new cache key and pulls the fresh packages automatically.

### Artifacts and Output Sharing
Rather than compiling the React frontend and Node backend separately in multiple jobs, the `build` job does the complete compilation once. It produces the production bundle and saves it using `actions/upload-artifact@v4`.

When `deploy-staging` or `deploy-production` runs, it downloads that exact zip artifact. This guarantees that what we tested on staging is byte-for-byte identical to what gets deployed to production.

### Triggers & PR Safety
- On a **Pull Request**, we run linting, tests, and a dry-run build. We never deploy from an unmerged PR branch because the code hasn't been reviewed or approved yet.
- On a **Merge to develop**, we run all checks and auto-deploy to the staging environment so the team can verify features.
- On a **Merge to main**, we deploy to production.

### Failure Handling
If any step fails (a test fails or ESLint throws an error), GitHub Actions immediately marks that job as failed and skips all downstream jobs (`build`, `deploy`). The branch protection rules on GitHub prevent the PR from being merged until the author fixes the issue and pushes a clean commit.

### Production Protection & Secrets
Production uses GitHub Environments (`environment: production`):
1. **Required Reviewers:** At least one senior developer or tech lead must click "Approve and deploy" before the job starts.
2. **Environment Secrets:** Production credentials (database connection strings, API keys) are restricted to the `production` environment so developer branches and pull requests cannot access them.

---

## 3. Real-World Scenarios

### Scenario 1: Tests now take 15 minutes. How would you reduce pipeline time?
If test runtime balloons to 15 minutes, developer feedback loops slow down dramatically. I would tackle this with three practical steps:
1. **Test Sharding:** Split the test suite across multiple parallel runners using Jest's `--shard` flag with a matrix strategy in GitHub Actions (for example, 4 parallel runners running `jest --shard=1/4`, `2/4`, etc.). This cuts the runtime down to under 4 minutes.
2. **Split Fast Unit Tests from Slow Integration/E2E Tests:** Run unit tests (which take seconds) on every push and PR. Keep the slower end-to-end tests or browser tests for the merge step to `develop`/`main` or a nightly schedule.
3. **Run Changed Tests First:** In pull requests, use `jest --onlyChanged` to run only the tests related to files touched in that specific branch before running the rest.

### Scenario 2: The team adds a staging environment. How would the deployment flow change?
We follow a Git Flow approach:
- Developers branch off `develop` (e.g., `feat/add-booking-filters`).
- When ready, they open a PR into `develop`. Once checks pass and the code is reviewed, it merges into `develop`.
- Merging into `develop` automatically deploys to **Staging** and runs automated smoke tests against the live staging URL.
- Once the staging build is verified by QA or the product team, a release PR is opened from `develop` into `main`. Merging into `main` is what triggers the **Production** deployment.

### Scenario 3: A developer pushes several commits quickly. Should all pipeline runs execute?
No, running every intermediate commit wastes GitHub Actions minutes and clogs up the runner queue.

To fix this, I added a top-level `concurrency` rule:
```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```
If a developer pushes commit `A`, and then 30 seconds later pushes commit `B`, GitHub Actions will automatically cancel the workflow for commit `A` and only run the latest commit `B`. The only exception is the `main` branch, where we let deployment jobs complete so production history remains consistent.

### Scenario 4: Dependency installation is repeated in several jobs. Is there a better approach?
Yes. Running `npm ci` across 3 or 4 jobs means downloading and extracting packages repeatedly.
1. The simplest and most reliable approach is what we have: `actions/setup-node@v4` with `cache: 'npm'`. This keeps the tarballs cached on the runner, so `npm ci` takes only ~5-8 seconds per job instead of a minute.
2. If we wanted to go further, we could create an initial `setup` job that runs `npm ci` once and uses `actions/cache` to cache the entire `node_modules` folder keyed by `hashFiles('package-lock.json')`. Downstream jobs then restore `node_modules` directly without running npm at all.

### Scenario 5: A deployment fails halfway through. How would you reduce the risk of a broken environment?
A failed deployment should never leave users with a 502 error or corrupted data. I would protect against this using:
1. **Blue/Green Deployments:** Instead of updating live containers in-place, we spin up the new version (Green) alongside the running version (Blue). We run a health-check (`GET /health`). If the health check responds with `200 OK`, we switch the reverse proxy / load balancer traffic to Green. If it fails, traffic remains on Blue and users notice nothing.
2. **Safe Database Migrations (Expand/Contract):** Database schema changes must always be backward-compatible with the previous release. We add new columns without dropping old ones until the new code is stable.
3. **Automated Rollback:** If the health-check fails within 2 minutes of deployment, the pipeline automatically issues a rollback command to restore the previous release container.
