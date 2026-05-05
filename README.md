### nicolasmertens

Building at the edge of AI tooling — products, agents, infra.
NYC. Belgian. Software + real-estate development.

---

#### Shipping

- **[notesmesh.com](https://notesmesh.com)** — Apple Notes, backlinked planner.
  Native macOS menubar app + AppleScript-bridged daemon, body-preserving
  protobuf round-trip, `[[wikilinks]]` resolved across thousands of notes,
  calendar bridge via `notesmesh://event/<uid>`, pre-cached zero-latency
  back-navigation, bi-monthly planning cadence baked in.
- **[1test.me](https://1test.me)** — personality intelligence platform.
  HIGH5 + IPIP-VIA (public domain). Free top-5 → $9 full profile → $19
  playbook → $29/mo team & relationship reports. React + Vercel,
  auto-deploys.
- **[dossierkit.com](https://dossierkit.com)** — chief-of-staff / memory
  broker for Claude Code sessions. Cross-session context, daily briefs,
  agent dossiers, "GUIs for agents" surface.
- **MRTNS Projects** — full-fledged real-estate ERP. Next.js + Postgres
  (GCP) + Google Cloud Storage. AI-first ingest pipeline: bank
  reconciliation across 14 accounts and ~4,000 transactions, Gemini 2.0
  Flash OCR for invoices via Vertex AI, notarial-deed sync via a
  reverse-engineered NABAN (Belgian eID/itsme) API, multi-currency
  cashflow projection, project-level P&L across 8 buildings / 34 units /
  19 sales / 11 loans.
- **Victor** — autonomous chief-of-staff agent. Always-on Hetzner box,
  Sonnet 4.6 via Max, full Gmail/Drive/Calendar scopes, Telegram pilot
  UI, brain of ~2k facts + ~65k comms (domain-tagged: mrtns / personal /
  tech / household), biweekly skill review cadence.
- **Forge** — agentic CLI tailored to daily ops, fork of the claw-code
  lineage. Trinity model routing (large-preview / thinking / mini),
  Gemini 2.5 Flash vision, custom Stark-style UX.

#### Always-on agent fleet

Forty-plus hours/week in Claude Code. Production agents I run for myself:

- **Victor** — email triage, calendar, brain, daily/weekly digests
- **Yuki morning brief** — 06:00 ET email of new accounting invoices
  with PDFs, via Resend timer + Yuki API + Playwright write-back
- **Brain compiler** — hourly LLM compilation of comms → wiki articles,
  served through a custom MCP tool
- **OCR batch** — Mac-Mini cron, Gemini Flash on real-estate invoices
  (78+ processed in a single overnight sweep)
- **NABAN deed sync** — daily pull of new Belgian notarial deeds + OCR
- **/loop self-pacing tasks** — deploy babysitting, brief generation,
  signal monitoring on dynamic-pace cron

#### Custom MCP servers

Built and run in production:

- `brain-mcp` v2 — search 2k facts + 65k comms, domain-tagged, local
- `notesmesh` — Apple Notes protobuf round-trip
- `peekaboo` — full macOS automation (screen capture, clicks, hotkeys,
  drag, scroll, window management)
- `gws` — Gmail / Drive / Calendar
- `x-cli` — X/Twitter fetch (tweet/thread/user/search)
- `naban` — Belgian notarial deed platform reverse-engineered
- `yuki` — accounting API + Playwright bridge

#### Custom Claude Code skills & plugins

Bi-monthly planner · Yuki audit · bank reconciliation · dossier
compilation · tax filing prep · daily-note workflow · /loop self-pacer ·
memory broker · domain-availability checker · onboarding-guide builder ·
naban deed sync · OCR batch runner.

#### Native tooling

- **notesmesh** — Swift menubar app + signed `.app` + Full-Disk-Access
  first-run flow + AppleScript daemon bridge
- **iOS companion** *(in build)* — clipboard / capture / chat surface
  over Tailscale to home fleet, replacing Paste / Setapp
- **Custom Swift utilities** — Maccy replacement, screenshot router,
  small menubar agents talking to the home fleet over Tailscale

#### Local inference & OSS models

- **M5 Max** running **MLX** for low-latency on-device inference
- **Huggingface** as primary model surface — Qwen 2.5, Llama 3.x,
  DeepSeek-V3, GLM-4.6, MLX community quants, smolagents, embeddings
- **Ollama** for ad-hoc local serving
- **GLM-4.6** (Zhipu) wired into **opencode** for agentic coding
  experiments — frontier-class open weights, executed via free-world
  proxy
- **LiteLLM** for routing across **Anthropic**, **Gemini**, **OpenAI**,
  **Mistral**, **Fireworks**, **Groq**, and local **MLX**, with fallback
  + unified billing

#### Self-hosted infra

A small fleet of Hetzner boxes glued with Tailscale:

- **`victor`** — chief-of-staff agent
- **`v1`** — venture ops (1Test, notesmesh waitlist, future pilots)
- **`stalwart-1`** — self-hosted mail (Stalwart). SMTP/IMAP/JMAP, DKIM,
  ACME, programmable rules pipeline. Mail as substrate for agents.
- **`Mac Mini`** — 14 sync crons (iMessage, WhatsApp, email, contacts,
  notes, calendar, voice memos, iCloud docs), brain-webhook, embeddings
- **`M5 Max`** — dev primary + local inference + dreaming/walker loops

Tailscale userspace networking + SOCKS5 proxy across the fleet.
Cloudflare for DNS, R2, Workers, Registrar. Vercel for product surfaces.
GCP Postgres for ERP. SQLite for almost everything else.

#### Stack

`Next.js 16` (Cache Components · PPR) · `React 19` · `TypeScript` ·
`Swift` (notesmesh native) · `Tailwind` · `shadcn/ui`
`Claude Sonnet 4.6 / Opus 4.7` · `Gemini 2.0/2.5 Flash` · `Qwen 2.5` ·
`Llama 3.x` · `DeepSeek-V3` · `GLM-4.6` · `MLX`
`MCP` · `Vercel AI SDK` · `AI Gateway` · `Workflow DevKit` · `LiteLLM` ·
`Fireworks` · `Groq` · `opencode` · `aider`
`Postgres` · `SQLite` · `Cloudflare` (R2 / Workers / Registrar) ·
`Hetzner` · `Tailscale` · `Stalwart` · `GCP` · `Resend` · `Playwright`

#### Background

15+ years building software products and Belgian real-estate development.
Currently splitting time between AI tooling ventures (notesmesh, 1Test,
dossierkit) and a real-estate portfolio in Antwerp. Previously involved
with BelCham and multiple ventures.

`mail@nicolasmertens.com`
