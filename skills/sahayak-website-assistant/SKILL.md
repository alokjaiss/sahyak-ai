---
name: sahayak-website-assistant
description: Add an AI chat assistant to a business website that answers visitors in Hindi, Hinglish and English from the site's own content, cites its sources, captures leads and hands off to WhatsApp. Use when the user wants a website chatbot, a FAQ bot, a support widget, a lead-capture chat, or a Hindi/English assistant for a clinic, coaching centre, shop, agency or any small business site, on WordPress, Shopify, Wix, Webflow, Next.js or plain HTML.
---

# Sahayak website assistant

Sahayak AI (https://github.com/alokjaiss/sahyak-ai, MIT) is a self-hosted assistant: a Node.js API with Postgres + pgvector, an owner dashboard, and a 3.8 kB embeddable widget. This skill takes a user from nothing to a working assistant on their site.

Work through the steps in order. Ask the user only for what you cannot find yourself: the business name, the website URL, a WhatsApp number (optional), and where they want to host it.

## 1. Get it running

Requirements: Node.js 20+ and git. No API keys or database are needed to start.

```bash
git clone https://github.com/alokjaiss/sahyak-ai.git && cd sahyak-ai
npm install
npm run build
npm start            # http://localhost:8787  (health check: GET /health)
```

With no configuration it runs offline: embedded Postgres (PGlite) and a deterministic extractive model that quotes the business's own documents. For natural, conversational answers, copy `.env.example` to `.env` and set one of:

- `ANTHROPIC_API_KEY` (Claude), or
- `OPENAI_API_KEY`, or any OpenAI-compatible endpoint via `OPENAI_BASE_URL` + `LLM_MODEL` (Gemini, Groq, Ollama; examples are in `.env.example`).

Set `EMBEDDING_PROVIDER=openai` for semantic embeddings; the default local embedder needs no key.

Never write the user's API keys into files that are committed. `.env` is git-ignored.

## 2. Create the business's site

```bash
API=http://localhost:8787
curl -s $API/v1/sites -H "content-type: application/json" \
  -d '{"name":"<Business name>","description":"<one line about the business>","allowedOrigins":["https://<their-domain>"],"whatsappNumber":"91XXXXXXXXXX"}'
```

If the server has `ADMIN_TOKEN` set, add `-H "x-admin-token: $ADMIN_TOKEN"`.

The response holds:
- `secretKey` (`sk_...`): the owner's dashboard login and API key. It is shown **once**: tell the user to store it in their password manager. Do not print it in shared logs.
- `site.publicKey` (`pk_...`): safe to put in HTML.
- `embedSnippet`: the script tag for step 4.

`allowedOrigins` locks the widget to their domain. Use `["*"]` only while testing locally. `whatsappNumber` takes digits with the country code (India: `91` + 10 digits).

## 3. Load the business's knowledge

Import their website (same-origin crawl, up to 50 pages):

```bash
curl -s $API/v1/knowledge/url -H "authorization: Bearer $SK" -H "content-type: application/json" \
  -d '{"url":"https://<their-domain>","crawl":true,"maxPages":25}'
```

Add anything that is not on the site (prices, timings, policies, a Hindi FAQ) as text or Markdown:

```bash
curl -s $API/v1/knowledge/text -H "authorization: Bearer $SK" -H "content-type: application/json" \
  -d '{"title":"Prices and timings","content":"<markdown>"}'
```

Ingestion is idempotent by content hash, so re-running it is safe. `GET /v1/knowledge` lists what is loaded.

Good knowledge makes good answers. Before moving on, check that the content covers the questions visitors actually ask: prices, timings, location, booking, policies, and the same in Hindi if the audience speaks it.

## 4. Test it

```bash
curl -s $API/v1/chat -H "x-site-key: $PK" -H "content-type: application/json" \
  -d '{"message":"What are your timings?","stream":false}'
curl -s $API/v1/chat -H "x-site-key: $PK" -H "content-type: application/json" \
  -d '{"message":"आपकी फीस कितनी है?","stream":false}'
```

Check that each answer is correct, cites a source `[n]`, replies in the question's language, and says it does not know when the content has no answer (try an off-topic question). The dashboard at `$API/` (log in with `sk_...`) has a Playground that shows the retrieved sources and tool calls for each answer, and a demo page at `$API/demo`.

## 5. Add the widget to their site

Paste the `embedSnippet` before `</body>`:

```html
<script src="https://<sahayak-host>/widget.js" data-site-key="pk_..." async></script>
```

Optional attributes: `data-title="Ask us"`, `data-color="#0f766e"`, `data-greeting="Namaste! ..."`, `data-position="left"`, `data-suggestions="Timings|Prices|Book an appointment"`.

Where it goes, by platform:
- **WordPress:** a header/footer code plugin (e.g. WPCode), footer section; or the theme's `footer.php` before `</body>`.
- **Shopify:** Online Store → Themes → Edit code → `theme.liquid`, before `</body>`.
- **Wix:** Settings → Custom code → Add code, "Body - end", all pages.
- **Webflow:** Site settings → Custom code → Footer code.
- **Next.js:** `<Script src="..." data-site-key="pk_..." strategy="afterInteractive" />` from `next/script` in the root layout.
- **Plain HTML:** before `</body>` on every page.

The widget uses Shadow DOM, so the site's CSS and the widget's CSS cannot affect each other.

## 6. Host it

The widget must load from a public HTTPS URL, so `localhost` only works for testing.

- **Free demo:** Render, one click from the README's "Deploy to Render" button (`render.yaml`). It sleeps after 15 idle minutes and resets data on restart, so it suits a demo, not a live business.
- **Real business:** Render or any Docker host with a persistent Postgres that has pgvector (Render Postgres, Neon, Supabase). Set `DATABASE_URL`, `ADMIN_TOKEN`, `PUBLIC_URL`, an LLM key, and `DAILY_MESSAGE_LIMIT` to cap LLM spend. Details: `docs/DEPLOY.md`.

After deploying, re-run steps 2–4 against the public URL (data on the local PGlite database does not move with it), then update the snippet's `src`.

## 7. Hand over to the owner

Tell the owner:
- Dashboard URL and that the `sk_...` key is their password.
- Leads appear under **Leads** (CSV export); full chats under **Conversations**.
- **Overview** shows unanswered questions: add knowledge for those to improve answers.
- To update content, re-import the site or add text in **Knowledge**.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Widget does not appear | Check the browser console. A 403 means the page's origin is not in `allowedOrigins` (`PATCH /v1/site`). |
| Answers say "I don't have that information" | The knowledge base lacks it: add it with `/v1/knowledge/text`. With the offline model, it also happens when the question's words differ from the content's ("timings" vs "classes run"): use the visitor's words in the content, or set an LLM key. |
| Short, quoted answers | The offline model is in use. Set an LLM key. |
| 429 errors | Rate limit (`RATE_LIMIT_PER_MINUTE`) or the daily cap (`DAILY_MESSAGE_LIMIT`). |
| URL import fails | Private or local addresses are blocked on purpose (SSRF protection). Import a public URL or add text. |
