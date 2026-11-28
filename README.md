<img src="https://raw.githubusercontent.com/ARAYN7011/ARAYN7011/main/assets/banner.png" alt="Aryan Pasreja: I build AI systems that run in production without a human watching them" width="100%">

# Aryan Pasreja

**AI Applied Engineer. I build AI systems that run in production without a human watching them.**

**Now:** on the GTM AI team at [Fello](https://hifello.com), a real-estate tech company. Since Nov 2026 I own the agents our sales, marketing and customer-success teams work through: the assistants they ask in chat, the outbound agent that writes to prospects, the sales workspace that ranks their day, and the data that tells them who to talk to. Most of the code is private, so every claim below links to a public write-up or a merged pull request where one exists.

---

## What I've shipped

| | What it is | Proof |
|---|---|---|
| **Agent platform** (Oct 2026–now) | A shared backend for the company's AI assistants. They answer pipeline questions, search recorded sales calls, build sheets, charts and pages, and act on internal apps from Google Chat. Reads run as the person asking; every write needs a human yes, and write tools sit behind an allowlist. | Eval suite and 1,900+ automated tests. Cut a slow CRM lookup from 45 s to 1.4 s. |
| **[Felix Sells](https://github.com/ARAYN7011/felix-sells)** · outbound SDR (Jul 2026–now) | Signal-driven email and SMS. One model decides, another writes, and one compliance gate in code checks do-not-contact, send windows, attempt caps and auto-pause. I also built a native SwiftUI operator app in four days. | 59 frozen eval cases gate every prompt change. The app has 445 tests; screen loads went from 5–12 s to about 300 ms. Write-up with a demo video. |
| **[Revenue OS](https://github.com/ARAYN7011/revenue-os)** · AI sales workspace (Sep 2026–now) | The daily tool for account executives: a ranked next-action feed, pipeline cleanup, and AI-drafted texts and emails sent in two clicks and written back to the CRM. | A frozen grader passes 85% of real AE messages and catches every deliberately broken draft. Write-up with a demo video. |
| **Team-size enrichment** | Infers real-estate team size from a name and a company — a signal no vendor sells. | 117 tests, 1,534 req/s on the enqueue path. One run enriched 1,755 records in 86 minutes, with zero pipeline failures. |
| **Content platform** | Led the blog pipeline through four generations, from an n8n flow to a writer → fact-checker → guardrail → scorer loop. Co-built the rebuild that takes one brief to blog, email and ads, with human review before publishing. | A link allowlist makes hallucinated URLs impossible to publish. |
| **30-day sales competition** (Feb–Apr 2026) | Daily scoring, an automated weekly bracket, and an AI cold-call practice coach over realtime voice. | About 3,969 scored entries from a live cohort. |
| **[GEO Audit Playbook](https://github.com/ARAYN7011/geo-audit-playbook)** | How I measured whether AI assistants recommend a business. | I closed the side business with zero clients; the write-up keeps the method that worked. |
| **Open source** | 25 merged pull requests across 21 projects in November 2026, including [Phoenix](https://github.com/phoenixframework/phoenix/pull/6922), [Hex](https://github.com/hexpm/hex/pull/1318), [Psalm](https://github.com/vimeo/psalm/pull/15151), [Excelize](https://github.com/qax-os/excelize/pull/2527) and [JSqlParser](https://github.com/JSQLParser/JSqlParser/pull/2939). | Small, tested fixes. |

## How I work

1. **Put the invariants in code, never in the prompt.** A prompt can't guarantee anything, so I don't ask it to.
2. **Treat prompts as deployment artifacts.** They are versioned, and they ship only after clearing frozen evals and tests against real conversations.
3. **Design for the model being wrong.** Capped retry budgets, null over a wrong answer, and a named failure taxonomy, so "success rate is 40%" becomes a ranked list of what to fix next.
4. **Sit with the people who use the thing,** and own the outcome, not the ticket.

## Mistakes I've published

- A closed side business with zero clients, and what the ten-second objection taught me. → [GEO Audit Playbook](https://github.com/ARAYN7011/geo-audit-playbook)
- An LLM memory that kept growing because I told it to "preserve all prior touchpoints". That was an instruction bug, not a model bug. → [Felix Sells](https://github.com/ARAYN7011/felix-sells)

---

**Path:** [Fello](https://hifello.com) · AI Applied Engineer, GTM AI Agents · Sep 2025 → now · Monarch Labs · AI Automation Engineer (freelance) · May → Sep 2025 — a viral-story-to-newsletter pipeline; the client reported getting 3–4 hours a day back · RePut.ai · Junior Software Developer · Feb → Jun 2025 — hiring-flow automation (Slack, ClickUp, Calendly, DocuSign) and a voice-chat-with-PDFs tool · B.Tech, Computer Science, VIT · 2021 → 2025 · Salesforce Certified AI Associate

**Stack:** Python · TypeScript · Next.js · FastAPI · Postgres/Supabase · Celery/Redis · Claude API · MCP · OpenRouter · ElevenLabs · Twilio · Langfuse · SwiftUI · Docker · Railway

[LinkedIn](https://www.linkedin.com/in/aryan-pasreja/) · [Email](mailto:aryanpasreja@gmail.com)
