# AIVillage Docs — Git Flow + GitHub Actions CI/CD

This package updates the AIVillage project documentation with:

- Git Flow branch strategy
- GitHub identity and push safety rules
- GitHub Actions CI/CD strategy
- preview/staging/production deployment workflow templates
- Conventional Commit and PR requirements
- Codex prompt add-ons for commit/push and CI/CD tasks
- stronger LLM compliance rules in `AGENTS.md`

Recommended placement:

```text
AGENTS.md                -> repo root
docs/*.md                -> repo docs folder
.github/workflows/*.yml  -> repo workflow folder
```

Important:
- Fill owner GitHub identity placeholders in `docs/GIT_WORKFLOW.md` before committing.
- Configure GitHub repository/environment secrets before enabling deployments.
- Do not push from Codex unless explicitly requested.
