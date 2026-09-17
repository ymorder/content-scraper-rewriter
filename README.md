# Content Scraper & Rewriter

A single-file browser tool that takes a subject, finds the top source via search, scrapes it, rewrites it in human voice (English / Hebrew), and inline fact-checks the rewrite against the source.

No backend, no signup. You bring your own LLM API key — it lives in `localStorage` and is sent only to your chosen provider.

## Quick start

1. Open `scraper.html` in any modern browser (double-click works).
2. Open **⚙️ LLM API settings**, pick a provider, paste your key, hit **Save** then **Test key**.
3. Type your subject → **Search** → click a result → pick language → **Rewrite + Fact-check**.
4. Copy the markdown or download as `.md`.

## Supported providers

- **OpenAI** — `gpt-4o-mini`, `gpt-4o`, etc.
- **Anthropic** — `claude-3-5-sonnet`, etc. Requires your account to allow direct browser access, or run via a proxy.
- **OpenRouter** — any model they route.
- **Custom** — any OpenAI-compatible endpoint (LM Studio, Ollama with `--cors`, Together, Groq, etc.).

## How it works

- **Search** — Auto mode tries Google, falls back to DuckDuckGo HTML. Google frequently returns a CAPTCHA page through CORS proxies, so DuckDuckGo is the reliable default.
- **Scrape** — Fetches via 4 rotating CORS proxies. Extracts the article body with Mozilla Readability after stripping navs, ads, scripts, footers, and sidebars.
- **Rewrite** — A strict editorial prompt bans ~20 common AI tells ("in today's fast-paced world", "delve into", "moreover", "in conclusion", "let's dive in", "game-changer", "navigate the landscape", etc.) and Hebrew equivalents ("בעולם המודרני והדינמי", "חשוב לציין", "נכון להיום", ...).
- **Fact-check** — A second LLM pass compares the rewrite to the original and appends inline badges: `[⚠️ UNVERIFIED: …]` for added claims, `[❌ CONTRADICTS: …]` for conflicts. Conservative — only flags things that genuinely diverge.

## Manual fallback

If a site blocks scraping (Cloudflare, paywall, JS-only SPA), open **paste article URL + content manually** in step 1 and drop the article text in. The tool will skip search and go straight to rewrite + fact-check.

## Limitations

- **Google rankings ≠ DuckDuckGo rankings.** If you need exact Google SERPs, swap in SerpAPI (one method to change).
- **CORS proxies are public infrastructure.** They rate-limit, rotate, and occasionally go down. The app rotates through 4 of them.
- **LLM fact-checking is heuristic.** Always review the badges; treat the tool as a first-pass assistant, not a substitute for editorial review.
- **Long articles = long prompts.** Articles > ~15K words may exceed context; chunk the source if you hit truncation.

## Files

```
content-scraper-rewriter/
├── scraper.html    # The whole app (HTML + CSS + JS, single file)
├── README.md       # This file
└── LICENSE         # MIT
```

## License

MIT.
