# FreightChaser AI — SLAY HACKS 2026

**One line:** Paste any forwarder / supplier message → get a delay-risk score (0–100), plain-English reasons, and a ready-to-send follow-up in English + Chinese — in seconds.

**Author:** 白泽 (Bai Ze) · **Event:** SLAY HACKS 2026, Devpost — https://slayy-hacks.devpost.com/

## The problem

Small importers and e-commerce sellers lose real money when a shipment stalls: demurrage and detention fees, missed sales, dead stock. The warning signs are always in the chat history — "held by customs", "port congestion", a forwarder who stops replying, a promised date that slips — but nobody reads a month of messages systematically. Big companies have TMS software; a small trader in Jiangxi does not.

## What it does

1. **Paste** a forwarder / supplier message (English, Chinese, or mixed) + shipped / promised / last-update dates — or tap one of the 3 built-in sample scenarios.
2. **Analyse:** on-device NLP extracts entities (bill of lading, PO, container no., ports, dates) and risk signals (customs hold, congestion, silence, vessel disruption, demurrage risk…), then a weighted, transparent scoring model produces a 0–100 risk score with a verdict (Low / Medium / High / Critical).
3. **Act:** three ready-to-send follow-up messages (Polite / Firm / Urgent escalation), each in English + Chinese, with copy buttons; a next-steps checklist tailored to the risk band; a downloadable `.txt` report; and a local history (browser `localStorage` only) so you have a paper trail.

## AI / tech used — honestly stated

- **No cloud LLM call, no API key, no server.** The prototype uses **on-device, rule-based NLP + a weighted scoring model**: bilingual keyword/pattern matching, regex entity extraction, and explainable scoring — every point in the score is listed with its reason, so judges can audit it.
- **Why:** a small importer should not have to send commercial messages to a third-party server, and the tool must work offline at zero cost. The scoring model is structured so an optional LLM can later be plugged in as a second opinion (see Roadmap).
- **Stack:** static HTML + CSS + vanilla JavaScript. Zero dependencies, zero build step.

## How to run

```bash
# Option A — just open it:
open prototype/index.html        # macOS
# or double-click index.html in any browser

# Option B — serve locally (same result):
cd prototype && python3 -m http.server 8000
# then open http://localhost:8000
```

No install, no sign-up, no network needed. Works in Chrome / Edge / Firefox / Safari.

## Try it (30 seconds)

1. Click **Scenario 2 — Customs hold + port congestion** → expect a High/Critical score with customs + congestion + overdue reasons.
2. Click **Scenario 1 — Normal, in transit** → expect a Low score.
3. Click **Scenario 3 — Forwarder gone silent** → expect a High/Critical score, the Urgent escalation message, and the "contact the carrier directly" checklist item.
4. Paste your own message (any language mix) and press **Analyse risk**.

## Project structure

```
prototype/
├── index.html   # UI (English UI; input/output bilingual EN + 中文)
├── app.js       # all logic: samples, entity extraction, scoring, messages, checklist, history
├── styles.css   # styling, no framework
└── README.md    # this file
```

## Roadmap (if time before the Dec 7 deadline)

- Optional LLM second opinion (user-pasted API key, never stored server-side) for free-form reasoning on ambiguous messages.
- Live carrier tracking lookup (carrier + voyage no. → status page link).
- Cost estimator: demurrage $/day × overdue days.

## Judging criteria — how this maps

| Criterion (official page) | How FreightChaser fits |
|---|---|
| Innovation & Originality 25% | Risk-scoring + bilingual chase-message generation for small traders — a niche big TMS tools ignore |
| Technical Implementation 25% | Working, offline, zero-dependency app; testable pure functions (`node --check`, unit checks) |
| Real World Impact 20% | One missed container can cost more than a month's margin for a small importer |
| AI Integration & Responsible Use 15% | On-device NLP, explainable scores, no data leaves the browser — privacy by design |
| UX & Presentation 15% | 1-screen flow: paste → verdict → copy message; 3 one-click samples |

*Note: the judge panel on the Devpost page also lists a points version (Innovation 30 / Technical 30 / Design & UX 20 / Presentation & Impact 20). Both versions are recorded in `../research.md`.*

## Disclaimer

Risk scores are a decision aid based on the text you paste, not a guarantee about a real shipment. Verify critical shipments with your carrier / forwarder directly.
