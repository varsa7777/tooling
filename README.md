# Collaborative Tooling — Varun Saint Ange (`varsa7777`)

Repository for the EPITA **Collaborative Tooling** course, integrating Git Flow, Commitlint/Husky, GitHub Actions CI/CD, Renovate Bot, and Semantic Release.

**Student:** Varun Saint Ange  
**GitHub:** `@varsa7777`  
**Group:** G2  

---

## Repository Highlights

- **Conventional Commits & Git Hooks:** Enforced locally via `husky` (`.husky/commit-msg`) and `commitlint.config.js`.
- **CI/CD Pipeline (`.github/workflows/ci.yml`):**
  - `Code Quality`: Prettier formatting + ESLint checks
  - `Build & test`: TypeScript build + Jest unit tests with coverage artifact
  - `Release`: Automated versioning, `CHANGELOG.md`, and GitHub Releases via `semantic-release` (Node 26)
  - `Deploy`: Production build & deployment step on `main`
- **Dependency Automation:** `renovate.json` + `.github/workflows/renovate.yml` with grouped minor/patch updates, automerge for safe devDeps, and `needs-review` gating for major updates.
- **Pipeline Design Document:** [`docs/pipeline-design.md`](./docs/pipeline-design.md) (architecture diagram, design trade-offs, and 5 real-world scenarios, referencing `lab8-pygame` & TypeScript workflows).

---

## Local Commands

```bash
npm ci                # Install dependencies
npm run format:check  # Verify Prettier formatting
npm run lint          # Run ESLint
npm run build         # Compile TypeScript
npm test              # Run Jest with coverage (Linux/CI)
```
