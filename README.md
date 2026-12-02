# AI & SaaS Subscription Pricing Reference (2026)

A fact-checked, developer-friendly dataset tracking **official US list pricing, API token rates, billing traps, and tier limits** across major AI assistants, coding tools, LLM APIs, cloud storage, hi-res audio, and creator platforms in 2026.

- **Machine-readable CSV:** [`data/pricing-2026.csv`](data/pricing-2026.csv) (ready for Pandas, DuckDB, or spreadsheets)
- **Last verified:** December 2026 against official vendor checkout and API documentation pages
- **Maintained by:** [AITopUp](https://aitopup.io) — independent digital subscription reseller (not affiliated with any vendor listed below)

---

## 1. AI Chat & Coding Tools

| Service | Free Tier | Entry Paid Tier (Official US) | Higher Self-Serve Tiers | Key 2026 Watch-Out | Official Pricing | Detailed Notes |
|---|---|---|---|---|---|---|
| **ChatGPT (OpenAI)** | $0 (capped) | Plus: $20/mo | Pro: $200/mo | Plus includes Codex CLI in rolling 5h windows | [openai.com](https://openai.com/chatgpt/pricing/) | [Guide](https://aitopup.io/blog/chatgpt-pricing/) |
| **Claude (Anthropic)** | $0 (capped) | Pro: $20/mo ($17/mo annual) | Max: $100/mo · Ultra: $200/mo | Includes Claude Code CLI; rolling usage windows | [claude.com](https://claude.com/pricing) | [Guide](https://aitopup.io/blog/claude-pro-vs-max/) |
| **Google AI (Gemini)** | $0 | Google AI Pro: $19.99/mo | Google AI Ultra: $249.99/mo | Bundles Workspace features & cloud storage | [one.google.com](https://one.google.com/about/google-ai-plans/) | [Guide](https://aitopup.io/blog/gemini-thinking-vs-pro/) |
| **Cursor** | Free Hobby | Plus: $8/mo · Premium: $30/mo | Super: $100/mo · Ultra: $200/mo | Plus covers native models only; third-party models use prepaid credits on Premium+ | [cursor.com](https://cursor.com/pricing) | [Guide](https://aitopup.io/blog/cursor-vs-claude-code/) |

## 2. LLM API Token Rates (Per 1M Tokens, USD)

| Provider & Model | Standard Input | Cached Input | Output | Key 2026 Billing Lever | Official Docs | Detailed Notes |
|---|---:|---:|---:|---|---|---|
| **DeepSeek V4.1 Flash** *(off-peak / peak)* | $0.15 / $0.30 | $0.003 / $0.006 | $0.60 / $1.20 | Automatic free cache writes (50x cheaper hit); 50% off outside 01:00–04:00 & 06:00–10:00 UTC weekdays | [api-docs.deepseek.com](https://api-docs.deepseek.com/) | [Guide](https://aitopup.io/blog/deepseek-api-pricing/) |
| **DeepSeek V4 Pro** *(off-peak / peak)* | $0.66 / $1.32 | $0.022 / $0.044 | $1.98 / $3.96 | 1M context window; 500 concurrent requests | [api-docs.deepseek.com](https://api-docs.deepseek.com/) | [Guide](https://aitopup.io/blog/deepseek-api-pricing/) |
| **Anthropic Claude API** | Tiered (Haiku / Sonnet / Opus) | Up to 90% off reads | ~5x input rate | Prompt caching + 50% off Message Batches API | [docs.anthropic.com](https://docs.anthropic.com/) | [Guide](https://aitopup.io/blog/claude-api-pricing/) |
| **OpenAI Codex CLI (API vs Plan)** | Metered or ChatGPT Plus/Pro | Prompt caching supported | Metered | Use `codex login` for flat subscription allowance; API key for CI/scripts | [github.com/openai/codex](https://github.com/openai/codex) | [Guide](https://aitopup.io/blog/codex-cli/) |

## 3. Productivity & Cloud Storage

| Service | Free Tier | Individual Paid Tier (Official US) | Team / Higher Tier | Key 2026 Watch-Out | Official Pricing | Detailed Notes |
|---|---|---|---|---|---|---|
| **Notion** | $0 (1,000-block team cap) | Plus: $10/seat/mo annual ($12 mo) | Business: $20/seat/mo annual ($24 mo) | Full Notion AI bundled into Business+; standalone add-on retired for new Plus workspaces | [notion.com](https://www.notion.com/pricing) | [Guide](https://aitopup.io/blog/notion-pricing/) |
| **Dropbox** | $0 (2 GB) | Plus (2 TB): $9.99/mo annual ($11.99 mo) | Standard: $15/user/mo annual (3 TB+ pooled) | Annual billing saves ~16–20% over monthly | [dropbox.com](https://www.dropbox.com/plans) | [Guide](https://aitopup.io/blog/dropbox-pricing/) |
| **Microsoft OneDrive** | $0 (5 GB) | Basic 100 GB / M365 Personal (1 TB) | Family (up to 6 TB) | Compare storage-only vs full Office apps bundle | [microsoft.com](https://www.microsoft.com/en-us/microsoft-365/onedrive/compare-onedrive-plans) | [Guide](https://aitopup.io/blog/onedrive-pricing/) |

## 4. Hi-Res Audio & Creator Tools

| Service | Free Tier | Individual Paid Tier (Official US) | Higher Tier | Key 2026 Watch-Out | Official Pricing | Detailed Notes |
|---|---|---|---|---|---|---|
| **Tidal** | No free tier (US) | Individual: $11.99/mo (Aug 2026) | Family: $19.99/mo · DJ: $19.99/mo | 24-bit/192 kHz HiRes FLAC + Dolby Atmos included; MQA retired | [tidal.com](https://tidal.com/pricing) | [Guide](https://aitopup.io/blog/tidal-vs-qobuz/) |
| **Qobuz** | Trial only | Studio Solo: ~$129.99/yr ($12.99/mo) | Sublime: ~$179.99/yr | Annual Studio undercuts Tidal; Sublime adds DRM-free FLAC store discounts | [qobuz.com](https://www.qobuz.com/us-en/music/streaming/offers) | [Guide](https://aitopup.io/blog/qobuz-vs-spotify/) |
| **Suno AI** | 50 credits/day (non-commercial) | Pro: $10/mo ($8/mo annual) | Premier: $30/mo ($24/mo annual) | Separate generation credits & monthly download caps (20 Pro / 60 Premier) | [suno.com](https://suno.com/pricing) | [Guide](https://aitopup.io/blog/suno-pricing/) |
| **vidIQ** | $0 (150 AI credits) | Boost: $199/yr (~$16.58/mo) | MAX: $468/yr (~$39/mo) | Base tiers cover 1 YouTube channel; MAX adds 11 hrs/mo Shorts clipping | [vidiq.com](https://vidiq.com/pricing/) | [Guide](https://aitopup.io/blog/vidiq-vs-tubebuddy/) |
| **WooRank** | Short trial | Pro: $89.99/mo ($639/yr, 1 site) | Premium: $199.99/mo ($1,599/yr, 5 sites) | White-label PDFs & LeadGen widget unlock on Premium | [woorank.com](https://www.woorank.com/en/pricing) | [Guide](https://aitopup.io/blog/woorank-pricing/) |

---

## Using the CSV Dataset

```python
import pandas as pd

df = pd.read_csv("data/pricing-2026.csv")
print(df[["category", "service", "tier", "official_us_price_usd"]].to_string(index=False))
```

## Contributing

Spot an official vendor price or limit change? Open an Issue or Pull Request with the official vendor pricing URL and date verified.

License: MIT.
