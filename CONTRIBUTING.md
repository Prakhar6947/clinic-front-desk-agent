# Contributing

Thank you for checking out **clinic-front-desk-agent**!

## Workflow

1. Fork the repository and create a feature branch (`git checkout -b feat/short-description`).
2. Copy the relevant `.env.example` template(s) for local configuration — never commit real secrets or `.env` files.
3. Make focused, well-scoped changes and follow the formatting defaults in `.editorconfig`.
4. Run the verification checks below before opening a pull request.
5. Use clear [Conventional Commit](https://www.conventionalcommits.org/) messages (e.g., `feat:`, `fix:`, `docs:`, `ci:`).

## Local Verification

```bash
# Backend unit tests
python -m unittest discover -s tests -v

# Frontend lint & build
cd frontend && npm ci && npm run lint && npm run build
```

## Pull Requests

Fill out the PR checklist with what changed and how you verified it.
