# Development process
- Branching: feature branches → pull requests → merge to main.
- Issues: one per task; reference in commits/PRs (e.g., “closes #3”).
- Commits: small, clear summaries in present tense.
- Tests: run `pytest`; CI runs on each push (GitHub Actions).
- Releases: tag v0.1.0 after demos and tests pass.