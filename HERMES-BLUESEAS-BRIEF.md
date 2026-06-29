# Hermes + Claude Code + OneDrive — Operator's Brief for Blue Seas AI

**Prepared for:** Bart Puszko, Blue Seas AI
**Date:** 2026-06-29
**Goal context:** Currently ~AUD $6k MRR; ~$5–7k more MRR landing over 6–8 weeks; target **$30k MRR in ~3 months**; focus on law firms (+ adjacent accounting/financial-advisory).

**Working assumptions you confirmed:**
1. Hermes intent = **ops co-pilot first, then productize** for law firms.
2. GTM = **law firms flagship + 1–2 adjacent niches** (accounting / financial advisory — fits your finance/risk/compliance background).
3. OneDrive = **progressive, read-only sandbox first**.
4. Deliverable = this brief, saved here as a reference doc.

> Written in the voice of a seasoned AI-systems + professional-services GTM advisor. Every factual claim was researched against primary sources and adversarially fact-checked; corrections from that pass are baked in and flagged where they matter. Sources at the end.

---

## 0) Direct answers to your exact questions (TL;DR)

- **Install on a VPS, not your MacBook.** Use a VPS as the always-on home for Hermes. Hostinger has a genuine one-click Hermes template; that's the fastest hardened path. Your 2020 **Intel** MacBook Pro can't run the Hermes *desktop app* at all (it's Apple-Silicon-only), and Intel macOS is officially "unsupported" for Hermes — another reason the laptop is the wrong host.
- **Is Hermes a great tool alongside Claude Code? Yes — you understood it correctly.** They're complementary, not competing (mental model in §1).
- **Best progressive way to let it "see" your OneDrive business?** Read-only mirror of *non-sensitive* folders first, via a **dedicated least-privilege Microsoft account or Graph `Sites.Selected` permission** + `rclone copy` (never `rclone sync`). Earn trust in stages (§5).
- **Messaging app?** Start with **Telegram** (easiest), locked to your user ID only. Switch to **Signal** (end-to-end encrypted) if your chats with the agent might ever include sensitive context. Keep client-identifying detail out of the chat channel regardless (§7).
- **Should you give it write access to your whole business OneDrive? No — and your fear is well-founded** (§2, §11). There's a *documented Claude Code data-loss bug specifically with OneDrive*, and Hermes by default has unrestricted file access. Start read-only.
- **Can Hermes help you hit $30k MRR? Yes — mainly by multiplying your *selling* capacity, not your delivery** (§10). The honest read: $30k in *exactly* 90 days from here is a **stretch**; $20–24k by month 3 and $30k by month 4–5 is the realistic base case unless you already have warm deals near signing.

---

## 1) Why Hermes complements Claude Code (you're right)

Think of them as two different shaped tools:

| | **Claude Code** | **Hermes Agent** |
|---|---|---|
| Where it lives | At your keyboard (terminal/IDE) | Always-on, on a server |
| Interaction | Synchronous — you drive it | Asynchronous — you message it (Telegram/Signal), it works while you don't |
| Best at | Building, coding, editing files, deep multi-step work *with you watching* | Running recurring ops, monitoring, follow-ups, drafting, nudging — *24/7, hands-off* |
| Memory | Per-session + CLAUDE.md | Persistent memory + self-authored "skills" that improve over time + cron jobs |
| Your use | Build the AI systems you sell; iterate on your site/tools | Run Blue Seas' back-office and your outbound while you sleep |

So yes: Claude Code is your **build copilot**; Hermes is your **always-on chief-of-staff**. The "AI OS" you want is the *combination* — Claude Code to build, Hermes to operate — with OneDrive and GitHub as the data layer underneath. They don't conflict; they cover different halves of the day.

Hermes specifics (verified against Nous Research's official docs/GitHub):
- Open-source (MIT), self-hosted, **self-improving**: it writes "skills" from experience, keeps persistent memory (`MEMORY.md`/`USER.md` + a local SQLite store), runs **cron jobs**, and exposes a local web dashboard. `hermes doctor` diagnoses config.
- One **gateway** process routes 25+ messaging surfaces (Telegram, Discord, Slack, WhatsApp, Signal, Email, CLI).
- Model-agnostic: Nous Portal (one login, 300+ models), OpenAI/Codex OAuth, Anthropic Claude, OpenRouter, Gemini, and **fully local** models (Ollama, vLLM, LM Studio). You can point it at Claude for quality or a local model for privacy.

---

## 2) The risk truth (so we're clear-eyed, not fearful)

Three hard facts justify a cautious, staged rollout:

1. **Hermes' default config has NO sandbox.** The default "local" terminal backend runs commands directly as your user — it can read/write/delete anything your account can. The docs literally warn: *"don't let the agent operate from sensitive directories."* Pointed at your live OneDrive on default settings, a bad instruction or a prompt-injection could do real damage. ✅ Mitigations exist (manual approval mode by default, a non-overridable destructive-command blocklist, Docker/SSH isolated backends, allowlists). A past sandbox-bypass vulnerability (issue #4146) was **real but is now patched** (fixed 29 May 2026) — the lesson stands: **rely on the container/VM boundary, not just the approval prompt.**

2. **There is a documented Claude-Code-specific data-loss bug with OneDrive.** GitHub issue `anthropics/claude-code #62140` (confirmed open via the GitHub API): when OneDrive **Files-On-Demand** has "dehydrated" a file to a placeholder, Claude Code can read the *stub* and write back *truncated* content — silently. Reported real losses: a 158 KB decisions file cut to 114 KB; a 258 KB HTML file seen as 24 KB. *No error, no warning.* This is structurally present on **macOS too** (File Provider "dataless" files). This is the single most important reason not to run agents directly on your synced OneDrive tree. (Caveat: it's a user bug report, not an Anthropic-confirmed defect — but it's corroborated and the failure mode is well understood.)

3. **You're a custodian of confidential, possibly privileged, legal data.** Under Australia's **Privacy Act APP 8 / s16C**, you remain accountable for what any *overseas* recipient (incl. an offshore AI endpoint) does with personal information — each cross-border send can be a "disclosure." Putting privileged client material into the wrong AI tool can **waive legal professional privilege** and breach **ASCR Rule 9** confidentiality. (Sources: OAIC, Clayton Utz, Law Society of NSW 2026 AI guide.)

**Conclusion:** your instinct to *not* hand an autonomous agent your whole business OneDrive is correct. We don't solve that with fear — we solve it with architecture.

---

## 3) Recommended architecture (the safe shape)

```
   You ──(Telegram/Signal, allowlisted to you only)──►  HERMES GATEWAY
                                                          (Hostinger VPS, hardened,
                                                           Docker backend, non-root)
                                                              │
                                          terminal.cwd = /home/hermes/workspace   (safe, non-sensitive)
                                                              │
                        ┌─────────────────────────────────────┴───────────────────────┐
                        ▼                                                               ▼
        READ-ONLY mirror of selected                                   WRITE only to a walled-off
        NON-sensitive OneDrive folders                                 "Hermes-Workspace" folder
        (rclone copy, read-only Graph scopes,                          (separate library; humans
         dedicated service account)                                     promote approved outputs)
                        ▲                                                               
                        │  NEVER rclone sync · NEVER delete rights on live tree         
        ┌───────────────┴───────────────┐
        │  Your LIVE client OneDrive     │   ◄── agent has NO path here in early stages
        │  + independent 3-2-1 backup    │       (backup is unreachable by the agent)
        └────────────────────────────────┘

   SEPARATELY, on your own machines:
     Claude Code  ──►  code in  C:\dev  /  ~/dev   (OUTSIDE OneDrive)  ──►  GitHub (real backup)
                       documents/deliverables  ──►  OneDrive (exported, not edited in place)
```

Two boundaries do the heavy lifting:
- **A separate, least-privilege identity** that can *physically only see* what you grant (hard limit).
- **A container/VM** that contains anything the agent does (blast-radius limit).
Everything else (approval prompts, read-only flags) is defense-in-depth on top.

---

## 4) Step-by-step install plan (staged)

### Phase 0 — Prep (this week, before any agent touches anything)
- [ ] **Stand up an independent backup of OneDrive** (third-party M365 backup with point-in-time restore + one immutable/offline copy). *Native version history (~500 versions) and the recycle bin (93 days **total**, then permanent deletion) are NOT backups.* Run a **test restore**. The agent's identity must never be able to reach or delete this backup.
- [ ] **Move your working code off OneDrive** (see §6). This protects you from bug #62140 today, independent of Hermes.
- [ ] Decide region: for your *own-ops* (non-client) use, any VPS region is fine. For anything that will touch *client* data later, prefer an **Australian region** (see §8).

### Phase 1 — Hermes on a VPS, no OneDrive yet (Day 1–2)
- [ ] Buy a **Hostinger KVM 2** VPS (2 vCPU / 8 GB RAM / 100 GB NVMe). *Price reality:* ~US$6.99/mo intro, **~US$19.49/mo on renewal** (≈ AUD $10 → ~AUD $28), 12/24-month terms. (Nous says Hermes runs on a "$5 VPS"; KVM 2 gives comfortable headroom once the browser tool/Chromium runs. KVM 1 is the bare floor.)
- [ ] **Harden the box (day one):** create a non-root sudo user; SSH **key-only** (`PermitRootLogin no`, `PasswordAuthentication no`); `ufw` default-deny inbound, allow only 22/80/443; install `fail2ban` + `unattended-upgrades`.
- [ ] Deploy Hermes via the **one-click template** (Hostinger → Docker Manager → Compose → one-click → "Hermes"), or the official Docker image. Set a strong admin user/password.
- [ ] **Change the terminal backend off "local" → `docker`** with CPU/mem/disk limits. Set `terminal.cwd` to a dedicated non-sensitive dir. **Never run the gateway as root.**
- [ ] Keep **approvals.mode = manual** (default). Never use `off`/`--yolo`.
- [ ] Put all secrets (LLM keys, bot token) in `~/.hermes/.env`, `chmod 600`. Add `.env` + `config.yaml` to `.gitignore`.
- [ ] Connect **Telegram** (BotFather → token) and set `TELEGRAM_ALLOWED_USERS` to **your ID only**. Treat the bot token as a full-control secret; rotate via BotFather `/revoke` if leaked.
- [ ] Keep the **dashboard on localhost**; reach it via SSH port-forward, never an open port.
- [ ] Run `hermes doctor`. Then live-test with harmless tasks (web research, drafting). **No OneDrive yet.**

### Phase 2 — OneDrive **read-only sandbox** (Week 1–2)
- [ ] Create a **dedicated Microsoft 365 "service" account** (NOT a lawyer's account, no admin roles) **OR** register a Graph app with **`Sites.Selected`** permission. Grant it **READ** on exactly **one** folder/library — `Hermes-Inbox` — containing only deliberately **non-sensitive, non-privileged** docs (e.g., marketing assets, templates, your own SOPs).
- [ ] On the VPS, configure `rclone` for OneDrive with **read-only scopes** (`access_scopes = "Files.Read Files.Read.All offline_access"` — rclone's *default* is full ReadWrite.All, so you must override). Pull with **`rclone copy`**, scheduled, **never `rclone sync`**.
- [ ] Agent reads from the **local mirror** only — it has no path back to OneDrive. Verify audit logging works. This is where Hermes starts being genuinely useful (summarizing, drafting from your knowledge base) with near-zero risk.

### Phase 3 — Walled-off **read/write workspace** (Week 3–4, only after Phase 2 is clean)
- [ ] Create a **separate** `Hermes-Workspace` library — *not* your live matter tree. Grant the service account/app **WRITE only there** (`Sites.Selected` role = write, or `Files.SelectedOperations.Selected`).
- [ ] Agent writes outputs there; **a human promotes approved outputs** into the real client folders. Agent still has **no delete rights** and **no access** to the live tree.

### Phase 4 — Broader read (later, gated)
- [ ] Only after audit logs, version history, *and a verified restore* are proven, widen **READ** per-folder via `Sites.Selected`. Still no destructive sync, still no delete on the live tree, ideally still write-segregated. Gate each widening on: clean audit trail + working restore test + client-consent posture confirmed (§9).

---

## 5) The OneDrive access model in detail

**Identity (the real boundary):**
- Best: **Graph `Sites.Selected`** — defaults to *zero* access until an admin explicitly binds the app to a named site/library with a role of **read** or **write**. Tightest, auditable, role-based. (Verified: it's a 3-gate process — consent the scope in Entra, grant the resource-level permission, token carries the scope.)
- Simpler alternative: a **dedicated service account** that is a member of *only* the Hermes folder. Even a misconfigured tool can then physically only touch that folder.
- **Do not** rely on **OneDrive "selective sync"** as security — it only controls what downloads to a device; the account still has full access.

**Transfer (never destructive):**
- `rclone copy` = add/update only, never deletes. `rclone sync` = **destructive mirror that DELETES** anything not on the source — one wrong path can wipe the destination, and after 93 days the recycle bin purge makes it unrecoverable from M365 alone.
- If you ever truly need a sync, gate it with `--dry-run`, `--max-delete <small N>`, `--backup-dir`. **Never toward the live tree.**

**Safety nets:**
- Independent **3-2-1(-1-0) backup** outside Microsoft, agent can't reach it. Test restores before *any* write access.
- Raise version-history limits, but treat them as recovery aids, not backups.

**What NOT to do:** give the agent (or its account) delete/admin rights on the live tree; run `rclone sync` at OneDrive; store the OAuth token/rclone config in cleartext on an unhardened box; treat selective sync as a permission boundary.

---

## 6) Fix your current Claude Code + OneDrive setup

This matters **today**, separate from Hermes:

1. **Move all working code OUT of OneDrive.** Windows: `C:\dev`. Mac: `~/dev` or `~/Projects` (and make sure it's not under a synced Desktop/Documents — disable iCloud Desktop & Documents sync if on). Putting a `.git` folder in OneDrive is widely reported to **corrupt repos** (Microsoft's own Git tooling warns about it); `node_modules` triggers "600,000 changes" sync storms.
2. **GitHub (private repos) is your real backup** for code — `git push` regularly. **Commit before and after each Claude Code session**, so any bad edit is one `git revert` away.
3. **OneDrive = documents/deliverables only.** Structure e.g. `OneDrive/BlueSeas/{Contracts, Proposals, Reports, Exports, Marketing}` — no source tree, no `.git`.
4. **Export, don't edit-in-place.** Have Claude Code produce deliverables locally, then copy the finished artifact into OneDrive. Avoid Claude Code reading/writing files that live directly in OneDrive (bug #62140).
5. If you *must* touch a OneDrive file: ensure it's fully hydrated ("Always keep on this device") and verify with `stat` that `Blocks` is non-zero before editing. Better: don't.
6. **Claude Code permissions:** rules evaluate **deny → ask → allow** (a deny anywhere wins; enforced by Claude Code, not the model). Use **plan mode** for exploration; keep edits at "ask"; **never** `bypassPermissions`/auto mode outside a VM/container; add a **deny rule for the OneDrive path** so Claude can't edit synced files at all. Allowlist only a few known-safe commands.
7. Note this in `CLAUDE.md` so the assistant is reminded "source of truth = git/local; OneDrive = documents-only; export, don't edit in place" (guidance shapes behavior but isn't an enforced wall — pair with the deny rules above).

---

## 7) Which messaging app?

- **Start: Telegram.** Easiest setup (BotFather), reliable, great for learning. **Lock the allowlist to your user ID only** (gateway denies everyone by default — keep it that way). The bot token = full control of the agent; guard it like a password. Telegram bot traffic is **not** end-to-end encrypted.
- **Upgrade to Signal** if your conversations with the agent could ever include sensitive context — Signal is **E2E-encrypted by default**, redacts phone numbers in logs. Trade-off: needs a phone number + `signal-cli` setup.
- **Skip** WhatsApp/Discord/Slack for now (more moving parts; same token-leak exposure as Telegram).
- **Golden rule regardless of app:** the messaging channel is just a *remote control*. Keep **client-identifying detail out of chat** — the confidential data should live in the file layer (§5) under your AU-residency/consent controls, not be pasted into a Telegram thread.

---

## 8) Cost summary (indicative, AUD)

- **VPS:** Hostinger KVM 2 ≈ AUD $10/mo intro → **~$28/mo renewal**. (Budget for the renewal.)
- **Model tokens:** software is free; you pay per-use. Third-party 2026 estimates: budget ~AUD $10–12/mo (cheap/local model), mid ~$25–40/mo, premium (Claude Opus/Sonnet heavy) ~$60–120/mo. *Nous publishes no official pricing — these are estimates.* Pin cron jobs to a specific model to control spend.
- **Data residency add-ons (when client data is in play):** M365 Advanced Data Residency / Multi-Geo (Australia PDL) and a third-party backup are additional. For *own-ops* use you don't need these yet.

> **AU residency note:** Hostinger's one-click Hermes template may not be offered in its Sydney region — confirm at checkout. If you need AU residency for client data, alternatives with Australian regions are **DigitalOcean SYD1**, **Vultr Sydney/Melbourne**, **Contabo Sydney** (cheapest), each via a manual Docker pull. **Hetzner has no AU region** (Singapore nearest) — only use it if AU residency isn't required.

---

## 9) Compliance guardrails (don't skip — it's also a sales asset)

- **Keep client data in an Australian M365 geo** and route AI processing only to an **enterprise endpoint under commercial terms with a no-training guarantee** and, ideally, a **Zero Data Retention (ZDR)** agreement.
  - *Important ZDR caveats:* ZDR is **not universal** across Claude products — it applies to the **Claude Messages API (commercial keys)** and **Claude Code**, but **Claude Teams/Enterprise UIs are not ZDR-eligible**, and some agentic features (Files API, code execution, MCP connector, Agent Skills) are excluded. Even under ZDR, inputs may be retained up to 2 years if flagged for policy violations. Residency (`inference_geo`) is a *separate* control from ZDR.
- **Privilege & confidentiality:** never put privileged/identifiable client material into public/consumer AI. For any AI handling client data, ensure: a provider contract barring use/sharing, the dominant-purpose-of-legal-advice test, human supervision, and **informed client consent / engagement-letter disclosure** of AI use.
- **Turn this into positioning:** "human-in-the-loop + Australian data residency + Law Society-aligned governance" is exactly the message that *shortens* legal sales cycles (see §10) and is a moat generic AI agencies can't match — leaning on your AUSTRAC-grade compliance pedigree.

---

## 10) The $30k MRR plan (go-to-market)

### 10.1 Reality check (devil's advocate on the timeline)
Legal buying cycles run **6–18 months** (committee consensus, any partner can veto; ~40–60% of B2B deals die in "no decision"). Your trajectory: ~$6k now → ~$11–13k by week 6–8 (the deals landing) → you'd then need **+$17–19k MRR in the last ~4–6 weeks** to hit $30k by month 3. At ~$3k/retainer that's ~6 net-new retainers in ~5 weeks *while delivering* — **very aggressive for a solo founder**.

**Honest base case:** $20–24k by month 3, **$30k by month 4–5** — *unless* you already have warm deals near signing. $30k in exactly 90 days is a **stretch goal**, achievable only if the funnel is **pre-loaded with warm referrals on day 1**. Plan to it, but track leading indicators (below) so under-pace is caught by week 4, not week 12.

### 10.2 The offer ladder (this is your cycle-compressor)
Don't sell the retainer first. Sell a **paid, single-partner-approvable entry offer** (keep it < ~$10k AUD to dodge committee/procurement):

1. **AI Readiness Audit** — AUD **$3.5k–$6k**, 2–3 weeks → always ends with **one quantified quick-win** + a roadmap whose obvious next step is a build. *(You already have the asset: the AI-Native Blueprint + the free AI Readiness Starter Kit as the top-of-funnel magnet.)*
2. **Fixed-scope build/pilot** — AUD **$6k–$12k**, 3–4 weeks → deploy **one** wedge use case end-to-end with a measured before/after. *(Your "live in 14–21 days" builds map here.)*
3. **Managed-service retainer** — the recurring revenue.

The paid audit converts a 6-month "should we trust AI" decision into a 2-week "should we spend $5k to find out" decision, pre-qualifies budget, and builds sunk-cost momentum into the build. Your **$1.3M-recovered / 87%-time-saved** case studies collapse the reference-checking stage (note: these are *your own* marketing metrics — true and usable in your sales, just know they're vendor-stated, not independently audited).

### 10.3 Pricing math to $30k MRR
Tiers (AUD/mo managed service): **$2k Maintain / $3.5k Optimise / $5–6k Partner.** ~9–12 retainers gets you there:
- **Mix A (balanced):** 4×$2k + 4×$3.5k + 2×$5k = **$32k** (10 clients)
- **Mix B (premium):** 2×$2k + 4×$3.5k + 3×$5k = **$33k** (9 clients)
- **Mix C (volume):** 6×$2k + 3×$3.5k + 2×$5k = **$32.5k** (11 clients)

From ~$6k (≈2–3 retainers) you need **~7–9 net-new retainers in 12 weeks**. At a strong **40–50% audit→retainer attach**, that means **~16–20 paid audits/builds in the funnel.** One-offs aren't MRR but they (a) fund the ramp and (b) *are* the funnel — sell every build with the retainer as the default "keep-it-working" next step (price the build so ongoing tuning is the rational choice; bundle the first 1–2 months of retainer into the build close).

### 10.4 Channels, ranked by speed-to-revenue (12-week window)
1. **Warm referrals + your finance/risk/compliance network** (fastest — skips reference-checking). Week 1: ask every past/audit client and your 16-yr network for 1–2 intros to law / accounting / advisory firms.
2. **Partner / white-label with practice-management vendors** — LEAP, Smokeball, Actionstep (and their implementer ecosystems). AU firms standardize on these; position as the automation/integration layer on top of their AI features. Warm distribution, ~weeks to stand up.
3. **LinkedIn + email omnichannel** to SE-QLD principals & practice managers — ~30–40 targeted touches/day. *Plan funnel volume off realistic medians: ~3–5% cold-email reply, ~27% LinkedIn accept / ~11% post-connect reply* (the "10.7% consulting reply" figure is top-quartile, not baseline). **This is where Hermes earns its keep** (§10.6).
4. **One narrow webinar / lunch-and-learn** ("Recover $X in unbilled time with AI" / "Stop losing 35% of your inquiries") — high-quality leads, but ~25% of resulting sales close *post*-event (allow lag).
5. **Law Society / bar / accounting-body events** — **QLS Symposium 2026 is literally themed on Generative AI**; great for credibility + list-building, slowest for direct revenue.
6. **Narrow case-study content** — necessary sales-enablement, not a standalone fast channel.

*Effort split:* ~50% referrals+partnerships, ~30% LinkedIn/email, ~20% one webinar + one event.

### 10.5 Wedge use cases (lead with the one that matches the firm)
- **Intake / lead conversion (24/7 instant response)** — for plaintiff/PI/family/conveyancing. ~35% of firm inquiries get *no* response; faster response dramatically lifts conversion. *(Stat hygiene: the famous "21x" is 21× more likely to *qualify/reach a conversation* — 2007 MIT study — not 21× revenue; "400% lift" is a vendor estimate. Use directionally, don't oversell.)*
- **Time-capture / billing recovery** — for commercial law + **accounting/advisory**. Capture rates <75%; lawyers log ~49 hrs but only ~37 get invoiced (~$230k/attorney/yr unbilled at $400/hr); contemporaneous capture recovers ~18–25%. **This is the direct analogue to your "$1.3M recovered" story** — the most solid headline number in the whole dataset.
- **Document drafting/review** — high time-saving (your "87%"), but more accuracy scrutiny → sell as *internal* efficiency to keep the cycle short.
- **Client comms / status updates** — easy retainer add-on.
- **Knowledge management** — highest long-term value, longest to prove → reserve for Tier-3 expansion.

### 10.6 How Hermes multiplies your *selling* capacity (dogfood it)
This is the honest answer to "how does Hermes get me to $30k": it expands the **pipeline you can personally hold** (your real bottleneck), not your delivery ceiling.
- **Instant lead response & qualification** on your own site/inbound — *this is literally the intake wedge you sell; run it on yourself as live proof.*
- **Always-on outbound drafting** — personalize + sequence + follow up LinkedIn/email so you sustain 10× the touches without 10× the hours.
- **Scheduling + pre-call research + proposal/SOW drafting** to cut admin.
- **Nurture slow-cycle accounts** so none go cold during the 6–18 month decisions.
- **Cron-driven cadence:** daily "who hasn't replied / who's gone quiet / what's due" briefings to Telegram.

> Caveat baked in: Hermes does **not** remove the solo delivery ceiling. Plan a **contractor/VA or productised delivery templates by ~week 6** — a single founder running ~10 retainers + new builds saturates around week 6–8, and quality dips drive churn just as you hit target.

### 10.7 90-day plan (week-by-week skeleton)
- **Wk 0:** Backups + move code off OneDrive (§0/§6). Phase-1 Hermes on VPS (ops only).
- **Wk 1:** Referral blitz (every past client + network). Stand up Hermes intake on *your* site (proof). Productize the audit (fixed scope, fixed price, quantified-quick-win guarantee).
- **Wk 2:** Launch LinkedIn+email outbound (Hermes-assisted). Open LEAP/Smokeball/Actionstep partner conversations. Phase-2 OneDrive read-only sandbox live.
- **Wk 3–4:** Run first paid audits. Book the webinar/lunch-and-learn. Begin converting audits → builds.
- **Wk 5–6:** First builds → retainers. **Bring on a VA/contractor or templatize delivery.** Phase-3 walled-off workspace if useful.
- **Wk 7–10:** Scale outbound + referrals; convert builds to retainers; present at a QLS/accounting event.
- **Wk 11–13:** Push retainer count to the mix in §10.3; lock in onboarding that embeds the agent into daily workflow (anti-churn).
- **Throughout — leading indicators (track weekly, not just MRR):** paid audits booked/wk; audit→build attach %; build→retainer attach %; active pipeline value; touches/day.

---

## 11) Devil's advocate — blind spots, and "am I overly cautious?"

**Where your caution is exactly right:**
- **Don't run the always-on agent on your MacBook Pro, and don't give it write access to your live business OneDrive.** Between bug #62140, Hermes' no-sandbox default, and APP 8 / privilege exposure, that combination is genuinely the high-risk path. A VPS in a container is the right call.
- Your 2020 **Intel** MBP can't even run the Hermes desktop app (Apple-Silicon-only) and Intel macOS is "unsupported" — so the laptop question partly answers itself.

**Where you may be *over*-cautious (the other side of the coin):**
- **Fear is making you delay starting at all.** The read-only sandbox (Phase 2) carries near-zero risk and delivers real value *this week*. Perfect-safety paralysis costs you the selling leverage you need for $30k. **Start read-only now; expand later.** Caution about *write* access ≠ reason to avoid *read* access.
- **You're conflating "my business lives in OneDrive" with "the agent must live in OneDrive."** It mustn't. The agent lives on the VPS; it only ever sees a *copy* of a *subset* until you choose otherwise.

**Blind spots you may not have considered:**
1. **Backups before agents.** Most people skip this. A verified, agent-unreachable restore is the thing that lets you sleep — do it in Phase 0.
2. **Your code on OneDrive is already a live risk** (bug #62140) *regardless of Hermes*. Fix it this week.
3. **Client consent / engagement-letter disclosure of AI use** — easy to forget, and it's both a compliance requirement and a trust-builder. Bake it into your SOW template.
4. **Delivery ceiling, not demand, is your real $30k constraint.** Line up help by week 6.
5. **Client concentration** — if 2–3 Tier-3 clients are >50% of MRR, one loss blows the target. Cap any client at ~15–20%.
6. **Churn math** — SMB managed-service churn runs 3–7%/mo. Hitting $30k in month 3 ≠ holding it in month 6. Onboarding that embeds the agent into daily workflow is your retention moat.
7. **Token-leak = full compromise.** A leaked Telegram bot token (or an unhardened VPS) is a confidentiality incident in its own right. Allowlist + key-only SSH + encrypted secrets are non-negotiable.
8. **Two LinkedIn company pages** split your SEO/social equity — consolidate (a quick housekeeping win surfaced in the research).

**Direct answer to "should I install Hermes on my MacBook Pro and give it access to my whole OneDrive business?":** **No.** Install it on a hardened VPS in a Docker backend; give it **read-only** access to a **copy** of **selected non-sensitive** folders first; never give it delete rights on the live tree; expand only after backups + consent + audit are proven. That gets you 90% of the upside at ~5% of the risk.

---

## 12) What NOT to do (consolidated)
- ❌ Run Hermes on default "local" backend, as root, or in `--yolo`.
- ❌ Run the always-on agent on the MacBook Pro; expose the dashboard on an open port.
- ❌ Give the agent (or its account) delete/admin rights on your live OneDrive; run `rclone sync` toward OneDrive.
- ❌ Treat OneDrive selective sync, version history, or the recycle bin as a backup or a permission boundary.
- ❌ Put working code / `.git` inside OneDrive; let Claude Code edit files living directly in OneDrive (bug #62140).
- ❌ Paste privileged/identifiable client data into chat or into any AI endpoint without contract + AU residency + consent.
- ❌ Sell the retainer cold first; rely on a cold pipeline to hit $30k in 90 days; let 2–3 clients become >50% of MRR.
- ❌ Treat the approval prompt as your only security wall (use the container/VM boundary).

---

## 13) Self-critique of this brief (limitations)
- **Pricing & specs are point-in-time and partly third-party.** Hostinger's live price, AU-region template availability, and Hermes' "official minimum specs" should be confirmed at purchase — the vendor pages blocked automated reads, so some figures rest on reputable secondary sources.
- **Your business details rely on indexed snippets** (blueseas.ai blocked direct fetch). The "$2,500/mo" starting price and case-study specifics are *your own marketing claims*, repeated faithfully but not independently verified — confirm current copy before I build client-facing assets on them.
- **The $30k-in-90-days plan is demand-and-capacity-sensitive.** I've given the realistic base case ($30k by month 4–5) rather than tell you what you want to hear; the 90-day figure holds only with a pre-loaded warm pipeline.
- **GTM benchmarks vary by source** — I've used medians and flagged the dated/borrowed stats (21x, 42-hour, 400%) so you don't over-promise them to a skeptical legal buyer.
- **Bug #62140 is a user report, not an Anthropic-confirmed defect** — but it's corroborated and the failure mode is real; the mitigations cost you nothing, so treat it as true.
- **I'm an AI advisor, not your lawyer or compliance officer.** The APP 8 / privilege / ASCR points are real and well-sourced, but get them blessed by someone accountable before privileged data flows.

---

## 14) Key sources
**Hermes:** Nous Research docs (`hermes-agent.nousresearch.com`), GitHub `NousResearch/hermes-agent` (README, `security.md`, `providers.md`, platform-support, messaging docs), issue #4146 (patched via PR #34497).
**VPS:** Hostinger Hermes template + KVM pricing (vpsbenchmarks, whtop, cybernews), Hetzner/DigitalOcean/Contabo/Vultr region & pricing docs, Hermes hardening guides.
**File access / compliance:** rclone docs (`onedrive`, `sync`), Microsoft Learn (Selected permissions, version-history & retention limits, Advanced Data Residency), OAIC APP 8 / cross-border guidance, Clayton Utz & Law Society of NSW 2026 AI guidance (privilege/ASCR Rule 9), Anthropic data-retention/ZDR docs.
**Claude Code + OneDrive:** `anthropics/claude-code` issue #62140 (GitHub API-confirmed), Microsoft Community / Microsoft Learn on Git-in-OneDrive corruption, `code.claude.com/docs/en/permissions`.
**GTM:** legaltechmg, Law.com, Databox (sales cycles), abovethelaw / mohrmktg (intake), Clio / lawaccounting / ebillity (billing recovery), LEAP/Smokeball/Actionstep, outreaches.ai / thedigitalbloom (outbound benchmarks), optif.ai (churn), QLS events, LEAP "Profitability in Law 2026" (AU AI-trust survey — vendor-sourced).
**Blue Seas AI:** blueseas.ai (snippets), Australian AI Awards 2025 finalists, Sunshine Coast Business Awards, AUSTRAC/CBA $700M penalty (June 2018).
```
