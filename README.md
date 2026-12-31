# ShadowFlow-DeepSeek-n8n

**Own your AI workflow. Route it your way. Pay for the model, not another per-task markup.**

`ShadowFlow-DeepSeek-n8n` is a local-first automation starter kit for builders who want DeepSeek-compatible flexibility without being locked into one API, one hosted agent, or one pricing meter.

This free GitHub pack gives you the quick win: an offline n8n demo, a failover routing blueprint, and the complete playbook. The paid pack adds the full Go source, the single-binary harness, and three API-backed production workflows.

`Go` · `BYOK` · `Local-first` · `n8n-ready`
> 🚀 **[Get the Full Paid Pack ($19 One-Time) on Gumroad →](https://zhufeng.gumroad.com/l/shadowflow)**
> Includes full Go source code, single-binary harness, multi-API failover config, 4 playbooks, and 3 production n8n workflows.
---

## The five reasons builders switch

### 1. Written in Go (Single Binary / Zero Dependencies)

The ShadowFlow harness is pure Go standard library. No Python environment, no Node runtime, no package manager, and no framework sprawl. Build once, get one `shadowflow.exe`, and launch your browser UI. The HTML, CSS, and JavaScript are embedded in the binary.

### 2. Zero Censorship / No Refusals

ShadowFlow adds **no content filter and no refusal layer of its own**. It is plumbing, not a gatekeeper. Send work to the OpenAI-compatible provider, open-weight host, or local model you choose for your lawful use case.

> Model behavior still belongs to your chosen provider. "Zero Censorship / No Refusals" describes ShadowFlow's routing layer, not a guarantee about every upstream model. Always follow your provider's terms and applicable law.

### 3. Unlimited Local Executions ($0 Per-Task Fees)

There are no credits, no run tokens, no seat meter, and no ShadowFlow fee per task. Run the harness as often as your machine and workflow allow. Your only inference cost is what your selected provider charges — or nothing extra when you route to a local model such as Ollama.

### 4. Multi-API Auto-Failover

Stop letting one rate limit ruin a batch. Set a priority order and let the router move down the chain:

- Network errors, timeouts, HTTP 408/409/429, and 5xx responses are retryable.
- Failed providers cool down before they are probed again.
- `401`, `403`, `400`, and similar configuration/auth failures are not retried blindly on the same provider.
- Empty or invalid model responses trigger the next provider.
- The first healthy response wins; successful recovery clears that provider's cooldown.

The included `config.example.json` shows the four routing controls: `provider_order`, `provider_cooldown_seconds`, `max_retries_per_provider`, and `retry_backoff_ms`.

### 5. 100% Local Ghost Mode (No Cloud Logs)

Your sessions, external state ledger, playbooks, and outputs live in plain files on your own disk. ShadowFlow has no analytics, no account system, and no ShadowFlow cloud. There is no hosted dashboard quietly accumulating your prompts.

> **Privacy fine print:** requests sent to a third-party API still reach that provider and are governed by its logging and retention policy. For end-to-end local inference, use a local model. "No Cloud Logs" means no ShadowFlow-operated cloud logs.

---

## What you get in this free GitHub pack

| File | What it does |
| --- | --- |
| `README.md` | The product playbook, routing notes, and buying guide. |
| `demo-workflow.json` | One importable, English-language n8n workflow. It runs **offline** with no API key and turns a sample brief into four SEO content angles. |
| `config.example.json` | A placeholder-only blueprint for priority routing and automatic failover across a primary API, a backup gateway, and local Ollama. |

No key is bundled. No live endpoint is preconfigured. No telemetry is hidden in the files.

---

## Try the free demo in under a minute

1. Open n8n and choose **Import from File**.
2. Select `demo-workflow.json`.
3. Open **Demo Brief** and change the topic, audience, keyword, promise, or tone if you like.
4. Click **Execute workflow**. The final node returns four structured content angles.

The demo uses only n8n's Manual Trigger, Set, and Code nodes. It makes no HTTP calls, needs no credentials, and is safe to run repeatedly.

**Expected result:** four items, each with an angle, SEO title, meta description, hook, outline, and CTA suggestion.

---

## The routing blueprint, in plain English

Here is the decision flow implemented by the paid Go harness and previewed by `config.example.json`:

```text
incoming task
   |
   v
primary_deepseek ---- healthy ----> answer
   |
   +-- transient failure --> bounded retry with backoff --> cooldown
   |
   +-- auth/config error --> skip immediately, no pointless retry
   v
open_weight_host ----> retry/cooldown if needed
   v
backup_gateway ------> retry/cooldown if needed
   v
local_ollama --------> zero per-task fee fallback
   v
clear, named failure report if every route is unavailable
```

The config file intentionally uses only placeholders such as `YOUR_PRIMARY_API_KEY` and `https://YOUR_PRIMARY_ENDPOINT/v1`. The free pack is a blueprint; the Go harness in the paid pack consumes this schema directly.

---

## Three jobs the full pack is built for

### 01 · Bulk human-tone SEO rewrite

Paste a batch of source drafts, set your brand, primary keyword, language, target length, and tone, then run each article through your model route. The workflow returns clean Markdown, word count, keyword coverage, and a review flag — not a wall of raw API responses.

Use it for content refreshes, localized landing pages, topic clusters, and turning one strong brief into several publishable drafts.

### 02 · Long-form fiction chapter factory

Turn a story bible and ordered beat sheet into multiple chapter drafts in one run. Each request carries genre, audience, point of view, voice rules, continuity constraints, and the chapter's exact beat. Output is separated into chapter metadata, word count, and editable Markdown.

It is designed for serial fiction, niche genre fiction, and authors who want a fast first pass before human line edits.

### 03 · Pain-point mining and multi-channel distribution

Feed in voice-of-customer notes, reviews, or interview excerpts. The first model call extracts structured pain points with source quotes. The workflow then rewrites each pain point into channel-native drafts for LinkedIn, X, and email — with your offer and CTA, plus a human-review flag.

It is a research-to-draft pipeline, not a spam cannon. Nothing is auto-posted.

---

## What is inside the $19 ready-to-run pack

| Component | Included |
| --- | --- |
| Complete Go source | `main.go`, `core.go`, `go.mod`, embedded `index.html`, and starter playbooks |
| Go harness features | Browser chat UI, session history, external state ledger, circuit breaker, tool approval, hard verification tools, failover router |
| `01-seo-bulk-human-rewrite.json` | Three-article sample batch with prompts, HTTP node, quality checks, and Markdown output |
| `02-long-form-fiction-chapters.json` | Story bible plus three-beat sample and batch chapter packaging |
| `03-pain-point-distribution.json` | Structured pain extraction, three channels, and review-ready copy |
| Full router config | Four named provider slots, priority order, cooldown, retries, backoff, timeouts, and safety limits |
| `QUICKSTART.md` | Three steps: add keys, launch or import, start running |

The pack is self-contained. Bring your own provider keys. No subscription is required from ShadowFlow.

---

## Who it is for

- **SEO teams and solo operators** who publish often enough to feel per-task pricing.
- **Fiction writers and serial publishers** who want structured, chapter-by-chapter first drafts from a stable story bible.
- **Growth marketers** who want to mine real customer language and turn it into reviewable channel copy.
- **Developers and tinkerers** who prefer a readable Go program, plain JSON config, and local files over another opaque SaaS.

## Who it is not for

- Anyone expecting a hosted account, managed proxy pool, or done-for-you API credits.
- Anyone expecting a guarantee of search rankings, ad approvals, virality, or passing an AI detector.
- Anyone who needs automatic posting or unsupervised publishing. These workflows stop at drafts for human review.
- Anyone looking to break provider terms or applicable law. Don't.

---

## Honest boundaries

**BYOK means BYOK.** You supply endpoints, API keys, and model IDs. Inference can cost money with third-party providers. "Unlimited" refers to ShadowFlow's execution allowance, not free inference from someone else's API.

**Failover handles infrastructure failures.** It retries timeouts, rate limits, server errors, and malformed responses. It does not promise that every model will answer every prompt, and a refusal is not automatically reclassified as an outage.

**Refusals are model-dependent.** ShadowFlow's router has no built-in content filter. Your chosen provider or local model may still apply its own policies. Use the routing freedom responsibly.

**Your keys stay in your config.** `config.json`, `sessions/`, and `workspace/` can contain private material. Never commit them, and never share a pack that already contains them. The template here ships with placeholders only.

**Outputs are drafts.** Models can be wrong, repetitive, or overly confident. The bundled prompts ask for grounded writing, and the workflows flag results for human review — use that flag.

---

## FAQ

**Do I need n8n for the free demo?**
Yes. The free demo is an n8n workflow. It uses only built-in core nodes. The paid Go harness runs separately in your browser.

**Does ShadowFlow work only with DeepSeek?**
No. The harness and the n8n templates speak the OpenAI-compatible `/chat/completions` shape. Use DeepSeek-compatible endpoints, other compatible hosts, or local Ollama. The project name highlights the DeepSeek-oriented starter setup, not a hard vendor lock-in.

**Is the $19 pack a subscription?**
No. It is a one-time pack price for the files described above. You still pay your own inference provider when you use cloud models.

**Can I run everything locally?**
The harness and local routing can be fully local when pointed at a local model. The free demo is already fully offline. Third-party cloud calls are always optional and always your choice.

**Why not just wire a single API key into a script?**
You can. ShadowFlow is for when you want session state, a verification loop, approval gates, readable provider ordering, and batch workflows that keep working when the first endpoint does not.

---

## Start with the free demo. Upgrade when you want the whole engine.

The full pack is **$19 one time**. You get the complete Go source, the three production-oriented workflow templates, the full failover config, and the three-step quickstart. Bring your own keys and keep your data on your own machine.

[Get the Full Ready-to-Run Pack ($19) →]([https://zhufeng.gumroad.com/l/shadowflow]

*Unofficial community templates & wrapper (BYOK). Not affiliated with or endorsed by DeepSeek, n8n, Ollama, or any model provider.*
