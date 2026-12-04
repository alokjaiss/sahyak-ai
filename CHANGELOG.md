# Changelog

All notable changes to Sahayak AI are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## [0.2.0] - 2026-12-04

### Added
- Agent skill [`skills/sahayak-website-assistant/SKILL.md`](skills/sahayak-website-assistant/SKILL.md): lets Claude Code, Codex, Cursor and other SKILL.md agents set up Sahayak on a business website end to end, with embed steps for WordPress, Shopify, Wix, Webflow, Next.js and plain HTML.
- Animated demo of the widget in the README.
- `CONTRIBUTING.md` and this changelog.

### Security
- Patched advisories in `undici`, `zod` and `qs` (semver-compatible updates). `npm audit` reports 0 vulnerabilities.

## [0.1.0] - 2026-09-29

First public version. The exact code is kept on the [`release/v0.1.0`](https://github.com/alokjaiss/sahyak-ai/tree/release/v0.1.0) branch.

### Added
- Embeddable chat widget (3.8 kB gzipped, Shadow DOM).
- Hybrid RAG: pgvector + Postgres full-text search fused with Reciprocal Rank Fusion; every answer cites its source.
- Hindi, Hinglish and English replies.
- Tool-calling agent: lead capture, WhatsApp handoff, knowledge search.
- Multi-tenant API and owner dashboard (knowledge, playground, leads, conversations).
- Anthropic, OpenAI and OpenAI-compatible providers, or a fully offline mock model.
- 52 tests, an eval suite that gates CI, Docker, and one-click Render deploy.

[0.2.0]: https://github.com/alokjaiss/sahyak-ai/compare/release/v0.1.0...main
[0.1.0]: https://github.com/alokjaiss/sahyak-ai/tree/release/v0.1.0
