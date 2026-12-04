# Contributing to Sahayak AI

Thanks for helping. Small, focused pull requests are easiest to review.

## Set up

```bash
git clone https://github.com/alokjaiss/sahyak-ai.git && cd sahyak-ai
npm install
npm run build && npm run seed
npm start   # http://localhost:8787 (dashboard) and /demo (widget)
```

No API keys or database are needed: it runs on embedded Postgres (PGlite) and an offline model.

## Before you open a pull request

Run what CI runs:

```bash
npm run lint
npm run typecheck
npm test        # 52+ tests on embedded PGlite
npm run eval    # RAG evals; CI fails below 85%
npm run build
```

- Add a test for every bug fix and new behaviour (`apps/api/test`).
- If you change chunking, retrieval or prompts, run `npm run eval` and include the before/after pass rate in the PR description.
- Keep the widget dependency-free and small (it is 3.8 kB gzipped today).
- Never commit API keys or `.env`.

## Good places to start

- Issues labelled [good first issue](https://github.com/alokjaiss/sahyak-ai/labels/good%20first%20issue).
- More eval questions in [`evals/dataset.json`](evals/dataset.json), especially Hinglish and other Indian languages.
- Platform guides in [`skills/sahayak-website-assistant/SKILL.md`](skills/sahayak-website-assistant/SKILL.md).

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/): `feat(widget): ...`, `fix(rag): ...`, `docs: ...`.

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
