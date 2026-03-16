# Contributing

Branch workflow, commit conventions, and PR process for all contributors.

## Package Management

This project uses **pnpm only** — never npm or yarn for any operation.

- Use `pnpm` for all package commands (`pnpm install`, `pnpm add`, `pnpm remove`)
- Use `pnpm dlx` instead of `npx`
- Never generate `package-lock.json` or `yarn.lock`
- Always commit `pnpm-lock.yaml` to git

## Branch Model

| Branch | Protection | Purpose |
|--------|-----------|---------|
| `main` | Protected — PR required, no direct push, no force push, no delete | Stable release branch |
| `dev` | Direct push allowed, no force push, no delete | Active development |
| `prod` | Protected — PR required, no direct push, no force push, no delete | Production deployment |
| Feature branches | Unrestricted | New work in progress |

### Feature Branch Naming

All feature branches are created from `dev`:

- `feat/xxx` or `feature/xxx` — new features
- `fix/xxx` — bug fixes
- `mvp/xxx` — milestone features

### Promotion Flow

```
feature → dev → main → prod
```

- Feature branches merge to `dev` (direct push or PR)
- `dev` merges to `main` via PR (required — main is protected)
- `main` merges to `prod` via PR (required — prod is protected)

## Conventional Commits

All commits follow the conventional commit format:

```
type(scope): description
```

### Commit Types

| Type | Purpose |
|------|---------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation changes |
| `chore` | Maintenance tasks (deps, config) |
| `refactor` | Code restructuring without behavior change |
| `test` | Adding or updating tests |
| `style` | Formatting, whitespace, semicolons |
| `perf` | Performance improvements |
| `ci` | CI/CD configuration |
| `build` | Build system changes |

## PR Process

1. **Feature PRs** merge to `dev` — can be direct push or PR
2. **dev to main** — via PR (required by branch protection)
3. **main to prod** — via PR (required by branch protection)
4. Promotion PRs (dev to main, main to prod) require a documentation check — verify README is current and relevant wiki pages are updated

## Documentation

- Wiki updates must accompany any feature that changes documented behavior
- Test count changes must update the Testing section in README.md and the relevant wiki page
- README.md must not exceed 150 lines; all narrative documentation lives in the GitHub Wiki

## Semantic Versioning

This project follows semantic versioning: **MAJOR.MINOR.PATCH**

| Component | When to Increment | Example |
|-----------|-------------------|---------|
| **MAJOR** | Significant capability milestone or breaking changes | v1.0.0 = fully working product |
| **MINOR** | New feature or MVP shipped | v1.1.0 = branding system added |
| **PATCH** | Bug fixes and small improvements | v1.1.1 = autoplay fix |

Releases are tagged on `main` using: `git tag -a vX.Y.Z -m "Release vX.Y.Z"`

The `package.json` version must match the release tag before promoting to prod.
