# .github/AGENTS.md

GitHub configuration: CI/CD, repo settings, Renovate.

## Structure

```
.github/
├── actions/setup-pnpm/        # Composite action: pnpm + Node + Playwright
├── agents/                    # Copilot custom agents
│   ├── reviewer.agent.md      # PR review agent
│   └── test-writer.agent.md   # Test authoring agent
├── workflows/                 # CI/CD pipelines
├── copilot-instructions.md    # Global Copilot coding agent instructions
├── CODEOWNERS
├── renovate.json5
└── settings.yml
```

## Workflows

| Workflow                    | Trigger                    | Purpose                                            |
| --------------------------- | -------------------------- | -------------------------------------------------- |
| `main.yaml`                 | push/PR                    | Lint → Test → Build → Deploy                       |
| `test-accessibility.yaml`   | PR                         | WCAG audit                                         |
| `test-coverage.yaml`        | PR                         | Vitest + E2E coverage                              |
| `test-performance.yaml`     | PR/weekly                  | Lighthouse Core Web Vitals                         |
| `visual-tests.yaml`         | PR/dispatch                | Screenshot regression                              |
| `renovate.yaml`             | schedule                   | Dependency updates                                 |
| `update-repo-settings.yaml` | push                       | Sync .github/settings.yml                          |
| `cache-cleanup.yaml`        | PR close/weekly            | GitHub Actions cache cleanup                       |
| `fro-bot.yaml`              | mentions/PR/daily/dispatch | AI agent: reviews, daily oversight + autohealing   |
| `copilot-setup-steps.yaml`  | dispatch/push/PR (self)    | Copilot coding agent environment setup             |

## Conventions

- Secrets: `${{ secrets.* }}` only
- Agent model: `fro-bot.yaml` picks it with one expression by kind of work, `FRO_BOT_MODEL_REVIEW` for pull request events and `FRO_BOT_MODEL_ACT` for every other event. The two conditions are complements, and each tier falls back to `FRO_BOT_MODEL` inside its own condition, so an unset tier never borrows the other tier's model
- Caching: pnpm store via `setup-pnpm`
- Artifacts: Upload test reports

## Anti-Patterns

- Never commit secrets
- Never skip CI without justification
