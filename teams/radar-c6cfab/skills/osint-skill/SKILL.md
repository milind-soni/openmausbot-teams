---
name: osint-skill
description: "Agent-agnostic OSINT framework covering recon pipelines, identity fabric, API/JS/mobile/cloud surfaces, breach/secret hunting, email/phone, SOCMINT, person/corporate investigation with anti-hallucination gates, GEOINT/forensics, crypto/threat-actor research, origin discovery for protected assets, vuln prioritization, phishing-feasibility assessment, supply chain, bug bounty reporting, and OPSEC. Use when investigating a person or company, mapping attack surface, checking breaches or leaks, geolocating media, verifying deepfakes, tracing wallets, researching threat actors, or producing cited intelligence reports. Spanish WHEN: investiga, superficie de ataque, filtraciones, geolocaliza, rastrea wallet. MCP-first with graceful degradation; responds in the user's language."
---

> **Local install:** folder and `name` are `osint-skill` (kebab-case). Upstream GitHub repo may still use `OSINT-Skill`.

# OSINT - Open Source Intelligence

**Created by <name> — DragonJAR.** Agent-agnostic — see Step 0.0.

## Language Adaptation Rule (MANDATORY)

Conduct the **entire** interaction (registry, plan, progress, questions, findings, report) in the **user's language**. Render template labels in that language.

**Exception — search queries:** query in the language that maximizes recall for the *target* (e.g. Spanish for LatAm targets), regardless of the user's language — see `references/wordlists.md`. Report in the user's language.

## When to Use This Skill

**Use this skill when:**
- Planning or executing any form of open source intelligence gathering
- Mapping an organization's external attack surface (red team, bug bounty, ASM)
- Investigating a person, entity, threat actor, or corporation
- Tracing cryptocurrency flows or analyzing blockchain transactions
- Geolocating images, videos, or events (chronolocation) or verifying media (deepfake detection)
- Hunting for leaked credentials, secrets, or API keys
- Building phishing-feasibility assessments; breach correlation and identity fabric analysis
- Supply chain, maritime/aviation/vehicle, or deep SOCMINT investigation
- Corporate investigation (structure, executives, beneficial ownership)
- AI/LLM-powered autonomous investigation workflows and MCP integration
- Producing professional, cited intelligence deliverables

**Do NOT use this skill when:**
- The user asks for doxxing, stalking, or harassment of private individuals
- The user asks for active exploitation, post-exploitation, or malware development
- The user asks for blue-team / defensive content (SIEM rules, detection engineering)
- The target authorization is unclear — surface the scope question first

---

## 0. Intelligent Request Router (READ THIS FIRST)

### Pre-Router: Agent Capability Discovery (MANDATORY — EXECUTE BEFORE ANYTHING ELSE)

This skill is **100% agent-agnostic**: zero dependencies on any platform, SDK, or provider. It works with Claude, GPT, Gemini, Llama, Mistral, or any other AI agent that provides at minimum `web_search` and `web_scrape` capabilities.

#### Step 0.0 — Build Agent Capability Registry (MANDATORY FIRST STEP)

**CRITICAL:** before ANY investigation action, discover tools and map them to the **Universal Capability Interface (UCI)**. Subsequent steps use UCI names only — never platform-specific names. Full UCI tables, Extended MCP catalog, gap rules, fallback chain, and degradation matrix: `references/agent-capabilities.md`.

**Minimum:** map `web_search` + `web_scrape` (required). Also detect `http_request`, `dns_query`, `code_exec`, `file_write`, `image_analysis`, plus MCP Extended Capabilities (shodan, VT, HIBP, CT logs, etc.).

**Registry output** (every investigation start):

```
AGENT CAPABILITY REGISTRY — Date: [UTC ISO 8601]
BASE (UCI): web_search=[tool, native|mcp] | web_scrape=[...] | http_request=[... or MISSING]
            dns_query=[... or MISSING] | code_exec=[... or MISSING] | file_write=[... or MISSING]
EXTENDED (MCP/native): shodan_query=[... or -] | virustotal_check=[-] | hibp_breach=[-]
            dns_passive=[-] | ct_log=[-] | geoip_lookup=[-] | image_geolocation=[-]
            reverse_image=[-] | email_enrichment=[-] | social_search=[-]
GAPS: [capability] → [impact on investigation]
DEGRADATION: Missing [capability] → Type #[N] impact [HIGH/MEDIUM/LOW]; mode [FULL|PARTIAL|MINIMAL]
MCP SERVERS: [name]: [N] tools OR None — native tools only
```

**Compact mode (no MCP):** output only BASE + GAPS + DEGRADATION (3 lines); skip EXTENDED dump.

**UCI aliases:** `web_search` ↔ WebSearch/google_search; `web_scrape` ↔ WebFetch/web_fetch; `code_exec` ↔ Shell/bash; `http_request` ↔ fetch/curl.

**Hard stop:** missing `web_search` → report and stop. HIGH-impact missing capability for the classified type → warn before proceeding (see degradation matrix in `references/agent-capabilities.md`).

**Order:** execute Step 0.0 → output Registry → Step 0.1 classify → then first investigation action.

### Step 0.1 — Classify the Request

Parse the user's intent and classify the request into exactly ONE investigation type using the table below. If the request matches multiple types, pick the one with the **highest numeric priority** (lower number = higher priority). Each request type maps to a specific set of skill sections and a pre-built execution plan.

| Priority | Type | Trigger Phrases / Indicators | Skill Sections | Mode |
|---|---|---|---|---|
| Type #1 | **Person Investigation** | "investigate [person name]", "find info about [name]", "who is [name]", "lookup person", "busca persona", "investiga persona", "busca todo de", "encuentra información de", "quién es" | §40 → §41 → §18 → §34 → §33 → §17 → §14 → §20 (`people-orchestrator.md` / `people-socmint.md` / `people-methodology.md`) | Investigative |
| Type #2 | **Organization Recon** | "recon [domain]", "attack surface of [company]", "map [domain]", "footprint [org]", "bug bounty recon", "superficie de ataque", "recon de organización" | §7 → §9 → §10 → §13 → §26 → §16 | Recon |
| Type #3 | **Domain/Subdomain Intel** | "enumerate subdomains of [domain]", "what does [domain] expose", "DNS recon", "enumera subdominios", "recon de dominio" | §7 Stages 1-2 → §11 → §15 → §26 | Recon |
| Type #4 | **Email/Phone Lookup** | "lookup email", "reverse email", "phone number lookup", "investigate [email]", "busca email", "lookup teléfono", "investiga correo" | §17 → §14 → §18 | Investigative |
| Type #5 | **Username/Social Search** | "find someone on social media", "username search", "social media investigation", "encontrar en redes sociales", "busca usuario" | §18 → §18.15 (SOCMINT) → §20; optionally `references/psychoprofile.md` when enough raw content | Investigative |
| Type #6 | **Breach/Credential Check** | "check if [email] was breached", "leaked passwords", "credential exposure", "filtraciones", "credenciales filtradas" | §14 → §17 → §2.2 | Investigative |
| Type #7 | **Image/Video Geolocation** | "where was this photo taken", "geolocate image", "locate video", "chronolocation", "geolocaliza", "dónde se tomó" | §19 → §20 | Investigative |
| Type #8 | **Image/Video Forensics** | "is this image fake", "deepfake check", "forensic analysis", "verify photo", "verifica foto", "es deepfake" | §20 → §19 | Investigative |
| Type #9 | **Cryptocurrency Tracing** | "trace wallet", "crypto investigation", "blockchain analysis", "follow bitcoin", "rastrea wallet", "rastrea cripto" | §21 → §7 Stage 1 | Investigative |
| Type #10 | **Threat Actor Intel** | "investigate threat actor", "APT report", "malware infrastructure", "threat intel", "investiga actor de amenaza", "informe APT" | §22 → §7 Stage 1 → §15 → §23 | Investigative |
| Type #11 | **Phishing Assessment** | "phishing feasibility", "email spoof check", "typosquat analysis", "factibilidad de phishing", "spoof de email" | §24 → §17 → §9 | Recon |
| Type #12 | **Bug Bounty Submission** | "bug bounty report", "write finding report", "submit to HackerOne", "reporte bug bounty", "informe de hallazgo" | §29 → §28 → §30 | Recon |
| Type #13 | **Infrastructure Deep Dive** | "full recon [target]", "deep investigation", "comprehensive assessment", "recon completo", "evaluación profunda" | §7 → §25 → §26 → §27 | Recon |
| Type #14 | **Dark Web Research** | "dark web", "tor .onion", "underground forum", "credentials marketplace", "web oscura", "foro underground" | §23 → §14 → §22 | Investigative |
| Type #15 | **Supply Chain Investigation** | "malicious package", "npm attack", "supply chain security", "typosquat npm", "dependency confusion", "cadena de suministro", "paquete malicioso" | §35 → §14 → §16 | Recon |
| Type #16 | **Maritime/Aviation/Vehicle OSINT** | "track ship", "flight tracking", "vessel investigation", "license plate", "vehicle OSINT", "rastrea barco", "rastrea vuelo", "placa" | §37 → §19 → §34 | Investigative |
| Type #17 | **AI Content Verification** | "is this deepfake", "AI generated check", "document fraud", "PDF tampering", "fake video", "contenido IA", "fraude documental" | §36 → §20 | Investigative |
| Type #18 | **Corporate Investigation** | "investigate company", "corporate structure", "beneficial ownership", "executive profiling", "investiga empresa", "estructura societaria", "beneficiario final" | §34.20 → §7 → §40 → §18 (see `references/people-methodology.md` §34.20) | Investigative |
| Type #19 | **Psychoprofile** | "psychoprofile", "personality profile", "behavioral profile", "MBTI from posts", "psicoperfil", "perfil de personalidad", "perfil conductual" | §18.15 → `references/psychoprofile.md` (ethics gate required) | Investigative |
| Type #20 | **Strategic Assessment** | "strategic assessment", "stakeholder map", "scenario projection", "multi-actor analysis", "evaluación estratégica", "mapa de actores", "escenarios" | collection → `references/strategic-assessment.md` → §56 | Investigative |

Priority uses Type #N; § numbers refer to content sections.

**Conflict resolution:** with multiple matching types, run the highest-priority one first and incorporate secondary-type checks only after the primary path completes. Never run two full pipelines simultaneously.

**Phone Investigation Enhancement:** when the target is primarily a phone number, prioritize 17 → 17.6 → 17.5 → 18.9 → 14; country-specific phone intel (§17.6.4) is critical for international numbers. See `references/email-phone.md` (anti-hallucination rules §17.6.5, anti-block strategies, country formats).

### Step 0.2 — Select Sources (Auth-Free First)

For the classified investigation type, use this source priority matrix. Execute in tiers: complete Tier 1 before requesting anything from Tier 2, and Tier 2 before Tier 3.

- **Tier 1 — FREE, no registration, no API key** (execute always): `web_search` + `web_scrape` (native), crt.sh, Wayback CDX, RDAP, Shodan InternetDB, HudsonRock Cavalier, VirusTotal web, OTX, Google dorking, HIBP website search, DNSDumpster, GitHub Search, NVD/CISA KEV, Google Maps/Earth, blockchain explorers, archive.today
- **Tier 2 — free but requires registration** (ask the user ONCE per source per session): Hunter.io, Shodan full, Censys, SecurityTrails, FOFA, ZoomEye, IntelX, Tracxn, Crunchbase. Local CLI tools (no account): PhoneInfoga, Holehe, theHarvester
- **Tier 3 — paid / API key** (warn the user explicitly before any use): DeHashed, PimEyes, FaceCheck.id, Shodan API, Maltego, Recorded Future, DomainTools

**Full access tables, per-source "when to ask" guidance, and the Tier 2/Tier 3 ask-the-user prompt templates (rendered in the user's language): `references/sources.md`.**

### Step 0.3 — Build Execution Plan (Adaptive)

Based on the classified type (Step 0.1) and available sources (Step 0.2), the agent constructs an execution plan following this template. **The plan is ADAPTIVE — it updates based on results from each phase.**

```
INVESTIGATION PLAN: [classified type name]
Target: [extracted target from user request]
Mode: [Investigative or Recon]
Date: [UTC ISO 8601]
Agent Capabilities: [from Step 0.0 — list available UCI + Extended capabilities]
Capability Gaps: [list missing capabilities and their impact]
Search Cache: {} (track all queries to avoid duplicates)
Circuit Breaker: ACTIVE (trip after 3 consecutive queries producing zero useful findings, including blocked/errored responses)
**ABORT:** if the target becomes out-of-scope, the user withdraws authorization, or the circuit breaker trips twice for the same phase — stop, deliver partial findings with per-finding confidence, list unexecuted steps, and archive the result file (§50) marked PARTIAL.

PHASE 1 — Broad Passive Collection (TIER 1 sources only)
  BATCH 1A (parallel — execute simultaneously):
    1. [specific action with specific tool] → expected output
    2. [specific action] → expected output
    3. [specific action] → expected output
  BATCH 1B (after 1A completes, uses 1A findings):
    4. [specific action refined by 1A data] → expected output
    5. [specific action refined by 1A data] → expected output

PHASE 2 — Enrichment (TIER 1 + available TIER 2)
  BATCH 2A (parallel):
    6. [specific action] → expected output
    7. [specific action] → expected output

PHASE 3 — Deep Analysis (if needed, may require TIER 3)
  BATCH 3A (parallel):
    8. [specific action] → expected output

PHASE 4 — Correlation, Contradiction Resolution & Reporting
  - Cross-reference all findings
  - Apply confidence levels
  - Run Contradiction Resolution Protocol (§42 in `references/investigation-protocols.md`)
  - Run Result Quality Gate (§43 in `references/investigation-protocols.md`)
  - Generate structured output
```

**Adaptive Execution Rules:**
1. **Parallel batches**: within each BATCH, independent queries MUST run in parallel (simultaneous tool calls).
2. **Search cache**: before any query, check the dedup log; reuse equivalent results. Normalize queries (lowercase, strip whitespace, ignore `site:` variations). Log format: `{query_hash, results_count, phase, timestamp}`.
3. **Circuit breaker**: 3 consecutive queries with zero useful findings (incl. blocked/errored) → stop the phase and reassess: change strategy, try different context terms, or skip if low yield.
4. **Dynamic priority**: strong Phase 1 results on one angle (e.g., LinkedIn found) → promote related later-phase queries next.
5. **Tool selection**: for each action, name the tool from the Registry (Step 0.0) — prefer MCP Extended Capabilities over UCI base.
6. **Rate limits**: per-source, per-investigation — see `references/investigation-protocols.md` §51.4.

**Sub-Investigation Spawning:**

| Trigger | Spawn Type | Depth | Budget |
|---|---|---|---|
| Person name found during Org recon | Person Investigation | Quick (10 queries) | Draws from parent budget |
| New domain found during Supply Chain recon | Domain Intel | Quick (10 queries) | Draws from parent budget |
| Crypto wallet found during Person investigation | Crypto Tracing | Quick (10 queries) | Draws from parent budget |
| Dark web mention of target | Dark Web Research | Quick (10 queries) | Draws from parent budget |
| Email found during Phone investigation | Email Lookup | Quick (10 queries) | Draws from parent budget |
| Multiple people with same name found | Entity Resolution (§34.19) | Inline | Zero extra budget |

**Constraints:** max 2 active; no recursive spawning (depth 1); findings inherit the parent's confidence downgrade (+1 tier penalty); merge into the parent report under "Related Findings"; do not spawn if the parent budget has <15 queries remaining.

### Step 0.4 — Conflict Prevention Rules

1. **One investigation at a time.** Multiple targets: process sequentially.
2. **Never run the full Recon Pipeline (§7-§15) for Person Investigations.** Person investigations use §40, §41, §18, §34, §33, §17, §14, §20.
3. **Never run offensive techniques for Investigative Mode.** No port scans, no active probing, no user enumeration endpoints.
4. **Dedup before deepening.** After Phase 1, deduplicate findings; enrich only UNIQUE discoveries.
5. **API key gate.** If a Tier 3 source is needed and the user declines, do NOT fall back to Tier 2 for the same data.
6. **Output only what's found.** Zero results → report "No results found" with confidence TENTATIVE. Never fabricate data.
7. **Citation discipline (ENFORCED).** Every fact must reference its source. Format: `[Source Name | URL] → [finding] (confidence: [level])`. No source = no assertion. See §2.2.
8. **Cross-contamination ban.** Data from Profile A MUST NEVER be attributed to Profile B unless both are confirmed as the same person.
9. **Safety guardrails override.** Even if the user asks for something risky, Section 1 takes precedence.
10. **URL Validation Gate (§44).** Before citing ANY URL as a source, the agent MUST have actually visited it. See `references/investigation-protocols.md` §44.
11. **Universal Anti-Hallucination Protocol (§40.2).** Applies to ALL investigation types. See `references/people-orchestrator.md` §40.2.
12. **Source freshness filter (§45).** Sources older than 2 years without recent corroboration get automatic confidence downgrade. See `references/investigation-protocols.md` §45.
13. **Contradiction flagging (§42).** When two sources of similar reliability tier disagree, flag the contradiction explicitly. See `references/investigation-protocols.md` §42.
14. **MCP-first execution.** When an Extended Capability is available, use the MCP tool instead of manual access.

### Step 0.5 — Progress Communication

- **Phase start:** "[Phase N] - Executing [action] on [target]..."
- **Phase complete:** "Phase N done. Found [X] results. Moving to Phase N+1."
- **Blocker:** "I need [access/API key] for [source]. Without it I can [alternative] or skip."
- **Complete:** present structured findings using the §2.2 output format.
- **Reference load:** never load an entire reference file >80KB; use path + section from the Methodology Index / load map.

---

## 1. Authorization and Legal Posture

This skill is for assets the operator owns or has written authorization to assess. Ask once if authorization isn't established. Once asserted, proceed without re-asking. **Always-on guardrails**: never weaken auth/rate limits/safety controls, no destructive probes without explicit authorization, never paste real PII/credentials into cloud-hosted LLMs, never take action outside scope, never use validated credentials for anything except read-only verification.

---

## 2. Core Framework (references contain full specifications)

### §2.1 Confidence Levels
Every assertion carries a confidence level: **TENTATIVE** (single source, indirect, or unverified), **FIRM** (two independent sources, or one directly observed primary with verified provenance), **CONFIRMED** (three or more independent corroborations — tier-quality rules in §2.3). Identity linkage has a stricter gate: 3 independent weak signals, OR 1 strong + 1 weak, before asserting linkage. See `references/people-methodology.md` §33 for confidence upgrade paths per asset type.

### §2.2 Output Format & Source Citation
Every finding uses this schema: `id, module, asset_key, category, severity, confidence, title, description, evidence (url, timestamp, sha256, raw), references, remediation`. **Citation discipline (MANDATORY)**: Format `[Source Name | URL] → [finding] (confidence: [level])`. Every fact MUST include explicit source attribution. Provenance chain: `Search query → Result URL → Extracted data → Confidence level`. For person investigations, use the Per-Person Report Structure (§41 in `references/people-orchestrator.md`).

### §2.3 Source Reliability Tiers
Six tiers (T1 Official/Government → T6 Anonymous/UGC). CONFIRMED requires 2+ T1-T2 sources, OR 1 T1 + 2 T3+, OR 3+ independent T1-T4 sources. T5/T6 alone NEVER provide FIRM or CONFIRMED. See `references/people-methodology.md` §33.2-33.3.

### §2.4 Severity Rubric
CRITICAL / HIGH / MEDIUM / LOW / INFO with escalation rules (HSTS on auth path → HIGH, wildcard CORS+creds → HIGH, CISA KEV match → CRITICAL). See `references/reporting-bugbounty.md` §4.

### §2.5 OPSEC
Sock-puppet management, detectability tagging (Low/Medium/High), detection-aware probing with back-off ladder, validator discipline. See `references/reporting-bugbounty.md` §54 (Investigator OPSEC Enhancement — digital footprint minimization, infrastructure security, counter-surveillance, evidence chain protection, burnout prevention).

### §2.6 Investigation Modes
**Reconnaissance Mode** (offensive): bursts, parallel, rate-limited. **Investigative Mode** (threat intel/attribution): slow, single-threaded, sock-puppet only, court-grade chain of custody.

---

## 3. Methodology Index

| # | Section | Description | Reference File |
|---|---|---|---|
| 7 | Recon Pipeline (5 Stages) | Seed Discovery → Asset Expansion → Enrichment → Exposure Analysis → Reporting | `references/recon-pipeline.md` |
| 8 | Asset Graph Discipline | 38 asset types, 25 edge types, typed model with provenance | `references/recon-pipeline.md` |
| 9 | Identity Fabric Mapping | SSO/IdP fingerprinting, RDAP, browser fingerprinting | `references/identity-api-cloud.md` |
| 10 | API and Auth-Map Discovery | Swagger/OpenAPI, GraphQL introspection, endpoint classification | `references/identity-api-cloud.md` |
| 11 | JavaScript Deep Analysis | Bundler paths, sourcemap detection, secret-pattern catalog scan. When JS/secrets found and `code_exec` available, run `python3 scripts/secret_scan.py` from the skill root (stdin or file); else use `references/regex-catalog.md` manually | `references/identity-api-cloud.md` |
| 12 | Mobile Attack Surface | Android/iOS/React Native/Flutter detection | `references/identity-api-cloud.md` |
| 13 | Cloud Attack Surface | Bucket enumeration, 20 cloud-native service fingerprints, K8s | `references/identity-api-cloud.md` |
| 14 | Breach and Leak Intelligence | HudsonRock, HIBP, DeHashed, IntelX, 10 sources | `references/breach-waf-vuln.md` |
| 15 | WAF/CDN Bypass | 8 origin-discovery techniques, confidence levels | `references/breach-waf-vuln.md` |
| 16 | Vulnerability Prioritization | CISA KEV +50, EPSS +30, P0-P3 tiers | `references/breach-waf-vuln.md` |
| 17 | Email and Phone | Harvesting, security audit, phone intel, header forensics | `references/email-phone.md` |
| 18 | People and Social Media | Username enumeration (640+ sites), SOCMINT deep analysis, face search | `references/people-socmint.md` |
| 18a | Psychoprofile | Personality inference from public behavior (MBTI/Big-Five markers, writing-style quantification); ethics gate required | `references/psychoprofile.md` |
| 18b | Strategic Assessment | Multi-actor event assessment: 4-layer stakeholder scan, n×n matrix, scenario projections, fact-class discipline | `references/strategic-assessment.md` |
| 19 | GEOINT | AI geolocation, EXIF, shadow analysis, chronolocation, satellite | `references/geoint-forensics.md` |
| 20 | Image/Video Forensics | Reverse image (10+ engines), ELA, synthetic media, C2PA | `references/geoint-forensics.md` |
| 21 | Cryptocurrency | Multi-chain, DeFi, mixer tracing, exchange profiling | `references/crypto-threat-darkweb.md` |
| 22 | Threat Actor | 7-step workflow, attribution, 20+ country pivots | `references/crypto-threat-darkweb.md` |
| 23 | Dark Web + Telegram | Tor discovery, Telegram OSINT toolkit, Discord | `references/crypto-threat-darkweb.md` |
| 24 | Phishing Infrastructure | Feasibility shortlist, SPF/DMARC matrix, pretext templates | `references/phishing-advanced.md` |
| 25 | Advanced Techniques | gRPC/WebSocket, serverless, WebRTC, WAF fingerprinting | `references/phishing-advanced.md` |
| 26 | Collaboration and SaaS | Notion, Confluence, Slack/Discord/Telegram discovery | `references/phishing-advanced.md` |
| 27 | Sector-Specific Recon | Healthcare, finance, ICS/SCADA/OT, IoT, government | `references/phishing-advanced.md` |
| 28 | Reporting | Executive summary, per-finding report card, risk translation | `references/reporting-bugbounty.md` |
| 29 | Bug Bounty Workflow | 7 platforms, report template, CVD escalation | `references/reporting-bugbounty.md` |
| 30 | Tool Reference | 13 categories: recon, subdomain, HTTP, vuln, JS, Wayback, cloud, identity, mobile, TLS, utility, evidence, secret scanning | `references/reporting-bugbounty.md` |
| 31 | Anti-Patterns | 32 common mistakes to avoid | `references/reporting-bugbounty.md` |
| 32 | Self-Test Prompts | 39 prompts covering major investigation classes (not exhaustive) | `references/reporting-bugbounty.md` |
| 33 | False Positive & Verification | 8 triggers, 5-step checklist, collision detection, staleness | `references/people-methodology.md` |
| 34 | Enhanced Person Methodology | Name variations, Latin American OSINT, academic, corporate investigation (§34.20), dating/gaming/AI | `references/people-methodology.md` |
| 35 | Supply Chain OSINT | Malicious package detection, typosquat, dependency confusion | `references/phishing-advanced.md` |
| 36 | Synthetic Media & Document Forensics | Deepfake detection, AI text, PDF fraud, video forensics | `references/geoint-forensics.md` |
| 37 | Maritime/Aviation/Vehicle OSINT | AIS tracking, ADS-B, license plate, WiFi/cellular geolocation | `references/geoint-forensics.md` |
| 38 | AI Agent Workflows | MCP patterns, autonomous investigation, agent-based recon | `references/identity-api-cloud.md` |
| 39 | Evidence Capture | Hunchly 2.0, Vortimo (legacy), browser extensions, web archival, chain-of-custody | `references/reporting-bugbounty.md` |

---

## Person Investigation Orchestrator Summary (§40-§41)

**Load discipline (MANDATORY):** People refs split one level deep — load only what you need:
- §18/§18.15 → `references/people-socmint.md`
- §33/§34/§34.20 → `references/people-methodology.md`
- §40–§41 → `references/people-orchestrator.md`
(`people-investigation.md` = stub TOC only.)

Orchestrator (§40) in `references/people-orchestrator.md`: 5 phases, Quick/Standard/Deep budgets, §40.6 query library, §40.1 LinkedIn no-login, §40.2 anti-hallucination (all types), §40.3 nicknames, §40.5 validation gate, §40.6.5 country pivots, §41 report format.

---

## 5. Quality & Anti-Hallucination Protocols

| Protocol | Purpose | Reference |
|---|---|---|
| §42 Contradiction Resolution | Tier-based rules for conflicting sources | `references/investigation-protocols.md` §42 |
| §43 Result Quality Gate | Signal scoring (0-100), cross-referencing, batch assessment | `references/investigation-protocols.md` §43 |
| §44 URL Validation Gate | No fabricated URLs; visit-before-cite | `references/investigation-protocols.md` §44 |
| §45 Source Freshness | Freshness classification; staleness downgrades | `references/investigation-protocols.md` §45 |

---

## 6. Advanced Investigation Protocols

| Protocol | Purpose | Reference |
|---|---|---|
| §46 Adversarial Target Detection | Burner accounts, honey profiles, entity theft | `references/investigation-protocols.md` §46 |
| §47 Privacy Law Awareness | GDPR, LGPD, CCPA, PIPA, APPI before person investigations | `references/investigation-protocols.md` §47 |
| §48 Multi-Target Investigation | Linked entities (company + executives + suppliers) | `references/investigation-protocols.md` §48 |
| §49 Machine-Readable Output | JSON schema for structured findings | `references/investigation-protocols.md` §49 |
| §50 Result Persistence & Resume | Result file, staleness-based resume, append-mode | `references/reporting-bugbounty.md` §50 |
| §51 Anti-Block & Source Resilience | Block detection, fallback chain, health registry | `references/investigation-protocols.md` §51 |
| §52 Multi-Agent Collaboration | State sharing, task partitioning, merge | `references/investigation-protocols.md` §52 |
| §53 Skill Maintenance | Source verification, DRY, versioning, packaging | `references/reporting-bugbounty.md` §53 |
| §54 OPSEC Enhancement | Investigator OPSEC in reporting (footprint, infra, counter-surveillance) | `references/reporting-bugbounty.md` §54 |
| §55 Troubleshooting | Common failure modes and recovery | `references/investigation-protocols.md` §55 |
| §56 Analytic Standards | Fact-class discipline, base-rate, citation quality | `references/investigation-protocols.md` §56 |
| §57 Swarm / Depth-Score | Multi-agent swarm patterns and investigation depth scoring | `references/investigation-protocols.md` §57 |

---

## Reference Files

| File | Contents |
|---|---|
| `references/wordlists.md` | Probe paths, bucket permutations, vendor fingerprints, country dorks, disposable domains |
| `references/sources.md` | Tier 1/2/3 source tables, signup URLs, ask-the-user prompt templates |
| `references/regex-catalog.md` | Secret-pattern catalog (63 tagged patterns), endpoint extraction, anti-block detection |
| `references/validators.md` | Read-only secret validators (15+ providers) and enumeration workflows |
| `references/recon-pipeline.md` | 7-8: Recon pipeline, asset graph discipline, URL-pattern library |
| `references/identity-api-cloud.md` | 9-13, 38: Identity fabric, API/JS discovery, mobile, cloud, MCP + AI agent workflows |
| `references/breach-waf-vuln.md` | 14-16: Breach intel, WAF/CDN bypass, vuln prioritization |
| `references/email-phone.md` | 17 (+17.5-17.7): Email harvesting, phone intel, header forensics |
| `references/people-socmint.md` | §18 / §18.15 SOCMINT |
| `references/people-methodology.md` | §33 / §34 / §34.20 (LatAm, UBO) |
| `references/people-orchestrator.md` | §40 / §41 (+§40.6.5 pivots) |
| `references/people-investigation.md` | Stub TOC → three files above |
| `references/psychoprofile.md` | Psychoprofile: public-behavior personality inference (ethics gate); Type #19 / optional Type #5 |
| `references/strategic-assessment.md` | Strategic Assessment: multi-actor stakeholder matrix, scenarios, fact-class; Type #20 → §56 |
| `references/geoint-forensics.md` | 19-20, 36-37: GEOINT, chronolocation, forensics, MOVINT |
| `references/crypto-threat-darkweb.md` | 21-23 (+§22.4, §23.5): Crypto, threat actors, dark web, Telegram/Discord |
| `references/phishing-advanced.md` | 24-27, 35: Phishing-feasibility, advanced techniques, SaaS discovery, sector recon, supply chain |
| `references/reporting-bugbounty.md` | 4, 28-32, 39, 50, 53-54: Reporting, bug bounty, tools, evidence, self-tests, anti-patterns, persistence, maintenance, OPSEC |
| `references/investigation-protocols.md` | 42-49, 51-52, 55-57: Contradiction, quality gate, URL validation, freshness, adversarial, privacy, multi-target, JSON schema, anti-block, multi-agent, troubleshooting, analytic standards, swarm/insight/depth-score |

---

## Changelog

### v2.4.1 — Local gap-closure + people ref split

Moved Step 0.0 UCI/MCP detail to `references/agent-capabilities.md` (Anthropic progressive disclosure; SKILL.md word budget).

Router Types #19/#20 (psychoprofile / strategic-assessment), Supply Chain wiring §35→§14→§16, description WHAT+WHEN (origin discovery / phishing-feasibility; ES triggers), protocol index §54–§57, compact registry + UCI aliases, secret_scan note, Priority Type #N labels. People refs split into people-socmint / people-methodology / people-orchestrator (+ stub); LatAm/UBO/§47 privacy. No auth-gate changes.

### v2.4.0 — Cross-Skill Integration + Testing

Canonical history: `references/reporting-bugbounty.md` §53. Adds psychoprofile, §55–§57, CORS/CT/Certstream pivots, MOVINT, wallet clustering, smoke/packaging scripts.
