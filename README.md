# bf16.ai Roleplay, Fiction & TRPG Templates

[English](README.md) · [简体中文](README.zh-CN.md)

Free, open-source presets, cache-friendly worldbook starters, and long-form fiction / TRPG prompt templates for OpenAI-compatible roleplay, writing, and translation clients powered by [**bf16.ai**](https://bf16.ai).

Every preset and template in this repository is synced 1:1 with the official downloadable files published on `bf16.ai`.

*Note: "bf16" is a brand name, not a numeric precision claim.*

---

## Included Presets & Templates

| File | Live Mirror on bf16.ai | Best For | How to Use |
| :--- | :--- | :--- | :--- |
| [`presets/bf16-sillytavern-chat-completion.json`](presets/bf16-sillytavern-chat-completion.json) | [Download JSON](https://bf16.ai/presets/bf16-sillytavern-chat-completion.json) | SillyTavern | Open **AI Response Configuration → Chat Completion Presets → Import**, then raise `openai_max_context` up to `1000000` for large lorebooks. |
| [`presets/bf16-mobile-rp-config.json`](presets/bf16-mobile-rp-config.json) | [Download JSON](https://bf16.ai/presets/bf16-mobile-rp-config.json) | MiniTavern, Tavo, RikkaHub, Kelivo, Chatbox, Cherry Studio | Reference or import the endpoint URLs, recommended model IDs, and tested sampler presets (`balanced_rp`, `literary_fiction`, `fast_dialogue`). |
| [`templates/bf16-worldbook-lorebook-starter.json`](templates/bf16-worldbook-lorebook-starter.json) | [Download JSON](https://bf16.ai/templates/bf16-worldbook-lorebook-starter.json) | SillyTavern, Chub.ai, MiniTavern, Tavo, Novelcrafter | Import into **World Info / Lorebook**. Constant setting, faction, and voice rules stay pinned at the top so repeated turns hit automatic prompt caching. |
| [`templates/bf16-fiction-mystery-outline-prompt.md`](templates/bf16-fiction-mystery-outline-prompt.md) | [Download Markdown](https://bf16.ai/templates/bf16-fiction-mystery-outline-prompt.md) | Novelcrafter, Cherry Studio, Chatbox, SillyTavern | Paste the System Prompt and static Story Bible + Master Clue Ledger at the top of your project, then run the Chapter Outline & Scene-Beat prompt per chapter. |
| [`templates/bf16-trpg-dm-system-prompt.md`](templates/bf16-trpg-dm-system-prompt.md) | [Download Markdown](https://bf16.ai/templates/bf16-trpg-dm-system-prompt.md) | SillyTavern, Chatbox, Cherry Studio, MiniTavern, Tavo, JanitorAI, Chub.ai | Paste into your system prompt to run an impartial tabletop RPG sandbox with transparent dice checks and an end-of-turn state footer. |

---

## 30-Second Quick Start (3-Field OpenAI-Compatible Setup)

Paste these three fields into any OpenAI-compatible client:

| Field | Value |
| :--- | :--- |
| **1. API Base URL** | `https://api.bf16.ai/v1` |
| **2. API Key** | `sk-bf16-v1-...` — create an account at [bf16.ai/auth/register](https://bf16.ai/auth/register), then create a key in Console → API Keys |
| **3. Model ID** | `deepseek/deepseek-v4.1-flash-uncensored` (recommended daily default) |

- **Clients requiring a different URL format:**
  - **JanitorAI** and **Immersive Translate** expect the full completions URL: `https://api.bf16.ai/v1/chat/completions`.
  - **Cherry Studio** automatically appends `/v1/chat/completions`, so enter `https://api.bf16.ai` as **API Host**.
- **Try before installing:** Test any model statelessly in the browser at [bf16.ai/playground](https://bf16.ai/playground).
- **Using SillyTavern?** Install the official zero-config extension [**BF16-AI/bf16-sillytavern-extension**](https://github.com/BF16-AI/bf16-sillytavern-extension) (`Extensions → Install Extension`) for native Custom Provider registration on SillyTavern 1.20+ and a one-click preset drawer on 1.19.x.

### Prompt Caching Tip

Keep static character cards, constant World Info entries, and your Story Bible at the top of the prompt order, and avoid putting changing timestamps inside the system prefix. Repeated context reads automatically hit prompt caching (`$0.02`–`$0.28` per 1M cached input tokens depending on model).

---

## Live Model Catalog & Pricing (Verified 2026-12-24)

All 10 live entries below were verified directly from [`GET https://api.bf16.ai/v1/models`](https://api.bf16.ai/v1/models). Live catalog and rate-limit tiers are published at [bf16.ai/models](https://bf16.ai/models) and [bf16.ai/pricing](https://bf16.ai/pricing).

### Smart Routers (4)

| Model ID | Context | Max Output | Modalities | Description |
| :--- | :---: | :---: | :---: | :--- |
| `bf16/auto` | 1,048,576 | 131,072 | Text + Image | Smart Router (Balanced verification index & latency; billed at routed model rate) |
| `bf16/auto:fast` | 1,048,576 | 131,072 | Text + Image | Smart Router (Lowest latency & output cost among general-purpose models) |
| `bf16/auto:coding` | 1,048,576 | 131,072 | Text + Image | Smart Router (Highest tool & code adherence) |
| `bf16/auto:reasoning` | 1,048,576 | 131,072 | Text + Image | Smart Router (Verified reasoning-capable models) |

### Open-Weight Models (7 · USD per 1M Tokens)

| Model ID | Display Name | Context | Max Output | Modalities | Input | Cached Input | Output | Recommended Use |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `deepseek/deepseek-v4.1-flash-uncensored` | DeepSeek V4.1 Flash 1214 (Uncensored) | 1,048,576 | 131,072 | Text + Image | `$0.0765` | `$0.030` | `$0.342` | Daily chat, long-lorebook RP, TRPG campaigns |
| `deepseek/deepseek-v4.1-flash-uncensored-fast` | DeepSeek V4.1 Flash 1214 Fast (Uncensored) | 1,048,576 | 131,072 | Text + Image | `$0.108` | `$0.050` | `$0.405` | Fast streaming dialogue, live visual-novel & web translation |
| `qwen/qwen4-35b-a3b-uncensored` | Qwen4 35B-A3B (Uncensored) | 1,048,576 | 131,072 | Text + Image | `$0.058` | `$0.02` | `$0.34` | High-volume drafts, side prompts, budget translation |
| `zai-org/glm-5.3-flash-uncensored` | GLM-5.3 Flash Vision (Uncensored) | 1,048,576 | 131,072 | Text + Image | `$0.30` | `$0.065` | `$1.12` | Chat with images & structured JSON outputs, priced below GLM-5.3 |
| `zai-org/glm-5.3-uncensored` | GLM-5.3 Flagship (Uncensored) | 1,048,576 | 131,072 | Text | `$1.35` | `$0.25` | `$4.20` | Mystery plotting, strict TRPG mechanics, deep reasoning |
| `zai-org/glm-5.4-uncensored` | GLM-5.4 (Uncensored) | 1,048,576 | 131,072 | Text + Image | `$2.00` | `$0.28` | `$4.40` | Plotting and rules reasoning with images; slower output than GLM-5.3 |
| `moonshotai/kimi-k3.1-pro-uncensored` | Kimi K3.1 Pro (Uncensored) | 1,048,576 | 131,072 | Text + Image | `$1.95` | `$0.28` | `$6.90` | Literary long-form fiction, scene-beat prose, deep worldbuilding |

*\*DeepSeek V4.1 Flash 1214 base uncached input/output (`$0.0765/$0.342`) is priced below DeepSeek Official Peak (`$0.30/$1.20`) and Off-Peak (`$0.15/$0.60`) uncached list rates 24/7; cached input (`$0.030/1M`) is priced separately. See the full [pricing disclosure](https://bf16.ai/pricing#pricing-footnote).*

---

## 15 Client 30-Second Setup Guides

Browse the full directory (57 client guides live) at [bf16.ai/docs/clients](https://bf16.ai/docs/clients) or jump straight to a client guide:

| Client | Category | Endpoint Setting | Guide URL |
| :--- | :--- | :--- | :--- |
| **SillyTavern** | Roleplay & Fiction | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/sillytavern |
| **JanitorAI** | Roleplay & Fiction | `https://api.bf16.ai/v1/chat/completions` | https://bf16.ai/docs/clients/janitorai |
| **Chub.ai** | Roleplay & Fiction | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/chub-ai |
| **Novelcrafter** | Roleplay & Fiction | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/novelcrafter |
| **MiniTavern** | Mobile RP | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/minitavern |
| **Tavo** | Mobile RP | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/tavo |
| **RikkaHub** | Mobile BYOK | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/rikkahub |
| **Kelivo** | Mobile RP | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/kelivo |
| **Chatbox** | Desktop & Mobile | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/chatbox |
| **Cherry Studio** | Desktop Studio | `https://api.bf16.ai` *(auto-appends `/v1/chat/completions`)* | https://bf16.ai/docs/clients/cherry-studio |
| **LobeChat** | Web & Self-Hosted | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/lobechat |
| **Open WebUI** | Self-Hosted Web | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/open-webui |
| **TypingMind** | Web & Desktop | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/typingmind |
| **Immersive Translate** | Translation Extension | `https://api.bf16.ai/v1/chat/completions` | https://bf16.ai/docs/clients/immersive-translate |
| **LunaTranslator** | Visual Novel / OCR | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/lunatranslator |

---

## Troubleshooting Guides

- **JanitorAI & Chub.ai Custom Proxy 404, CORS, Streaming & Lorebook Truncation Fix:**
  https://bf16.ai/docs/errors/janitorai-chub-custom-proxy-fix
- **Immersive Translate & LunaTranslator Refusal & HTTP 429 Concurrency Fix:**
  https://bf16.ai/docs/errors/translation-plugin-refusal-rate-limit-fix
- All error troubleshooting guides: https://bf16.ai/docs/errors

---

## Privacy & Data Retention

Per Section 2 of the [**bf16.ai Privacy Policy**](https://bf16.ai/legal/privacy) (and [DPA](https://bf16.ai/legal/dpa) / [AUP](https://bf16.ai/legal/aup)):

- **Inference Prompts & Generated Outputs — 0 seconds retained:** Prompts, character cards, system instructions, tool payloads, reasoning traces, and generated completions are processed transiently in volatile memory (`RAM`) to stream responses and are never written to databases, object storage, or application logs, nor used for model training.
- **Non-Content Operational & Anti-Abuse Metadata — up to 90 days:** Request ID, token counts, latency, HTTP status, model slug, policy error code, and keyed `end_user_hash` are retained on a rolling 90-day window.
- **Financial & Accounting Ledgers — up to 7 years:** Double-entry credit ledgers, top-up orders, refund records, and Prepaid Credit Statements are retained for 7 years under statutory tax and accounting obligations.

---

## Creator Grants, Open-Source & Studio Infrastructure

- **Creator Grants (Dual-Track: `$20–$50` One-Time Grant — up to `$150` for breakout/viral reach + `5%` Permanent Ongoing Token Credits):** Submit your published tutorial, config checklist, walkthrough video, or candid review directly in-page at [bf16.ai/creator-grants](https://bf16.ai/creator-grants) (10 languages live; initial email receipt after 3h; human review after staying publicly live for 72+ hours with meaningful organic views/reads):
  - **Track 1 — One-time grant (repeatable across different clients or models; candid reviews & trade-offs welcome, no hype required):**
    - Written walkthrough, config checklist, or gotcha guide: **`$20` non-cash API credits** (~142M DeepSeek V4.1 Flash 1214 input or 36M output tokens).
    - Video walkthrough or candid deep-dive comparison: **`$50` non-cash API credits** (~357M input or 90M output tokens).
    - Breakout / viral reach bonus: **up to `$150` non-cash API credits** for high-impact guides or videos with substantial genuine readership.
  - **Track 2 — Ongoing `5%` permanent token credits (unlimited readers):**
    - Share your personal link (`https://bf16.ai/?ref=<code>`), append `?ref=<code>` to any client guide (e.g., `https://bf16.ai/docs/clients/sillytavern?ref=<code>`), or use `npx bf16ai claude --ref=<code>` (copy directly on `/creator-grants` after sign-in).
    - Earn **`5%` of each referred reader's paid API spend** as never-expiring API credits (up to `$50` per reader, unlimited readers; auto-credited after a 30-day settlement hold).
    - Readers signing up via your link can get a first top-up bonus; see your referral page for the conditions (Console → Referrals after sign-in).
  - **Eligibility, compliance & etiquette:**
    - **Eligible platforms & visibility:** Posts must be published on established public content platforms — such as YouTube, X (Twitter), Threads, Medium, dev.to, Substack, Zenn, Qiita, note, Velog, active public GitHub repositories, Zhihu, Bilibili, WeChat Official Accounts, Juejin, CSDN, Cnblogs, and compliant practical guides on Xiaohongshu — and remain publicly visible for **72+ hours** with **meaningful genuine organic views/reads** before human review and credit issuance. Explicitly excluded: anonymous paste sites (like Rentry), obscure personal mini-sites, zero-read posts, and deleted posts.
    - **Compliance & community rules:** Strictly non-cash API inference credits only (redeemable solely for API inference; never convertible to cash or monetary disbursement). Share original, helpful guides in appropriate venues — no unsolicited spam in Reddit, Discord, or comment sections — and briefly disclose referral links or grant participation.
- **Open-Source Grants (`$50` non-cash API inference credits):** Maintaining an open-source AI agent, CLI, MCP server, bot, or creative extension? Apply at https://bf16.ai/open-source.
- **Enterprise & Narrative Studios (B2B Inference):** Building an interactive character/story app, serialized fiction platform, visual novel, or automated narrative pipeline? Inspect live commercial resale clearance (`bf16.commercial_resale_permitted` in `GET /v1/models`), multi-route failover, and high-concurrency tiers at https://bf16.ai/enterprise.

---

## License

[MIT](LICENSE)
