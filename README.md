# Collaborative Tooling — G2 Assignment

Student repository for the EPITA **Collaborative Tooling** course.

**Student:** Varun Saint Ange  
**Class:** G2  

---

## What this repository contains

1. **Git Flow & Quality Hooks:**
   - Pre-commit and commit-msg enforcement using **Husky** and **Commitlint** (`@commitlint/config-conventional`).
   - Code formatting checked with **Prettier** and linted with **ESLint**.
   - TypeScript compilation and testing with **Jest** + coverage reports.

2. **GitHub Actions CI/CD Pipeline:**
   - `.github/workflows/ci.yml`: Runs on push and PRs (`quality`, `build-and-test`, `deploy`, and `release`).
   - Architecture, trade-offs, and scenario answers documented in [`docs/pipeline-design.md`](./docs/pipeline-design.md).

3. **Automated Dependency Management:**
   - Configured **Renovate Bot** (`renovate.json` and `.github/workflows/renovate.yml`) with automated schedule, PR groupings, and Dependency Dashboard.

4. **Semantic Release:**
   - Automated semantic versioning and release notes using `.releaserc.json` and GitHub Actions.

---

## Local Development

```bash
# Install dependencies
npm ci

# Run formatting check
npm run format:check

# Run linter
npm run lint

# Build TypeScript
npm run build

# Run unit tests with coverage
npm test
```

## Useful Links
- [Pipeline Architecture & Decision Rationale](./docs/pipeline-design.md)
- [Branching Rules](./BranchRules.md)
