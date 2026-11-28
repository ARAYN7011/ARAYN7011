<img src="assets/banner.svg" alt="Aryan Pasreja: AI engineer. I build agents that run in production without a human watching them." width="100%">

# Aryan Pasreja

**AI engineer. I build agents that do real work (calling, writing, ranking, deciding) and I put the safety rules in code, not in the prompt.**

**Now:** owning production AI systems at [Fello](https://hifello.com), a real-estate AI company. Voice and outbound agents, a daily work list for sales reps, a self-correcting content agent. Most of that code is private, so every claim below links to a public write-up or a merged pull request.

---

## Receipts, not adjectives

| I say | Look at this |
|---|---|
| **Put the invariants in code.** A prompt can't guarantee anything, so I don't ask it to. | [Felix Sells](https://github.com/ARAYN7011/felix-sells): an AI teammate that does outbound over email and SMS. The model picks intent; deterministic code gates every send (do-not-contact, call windows, a privacy wall in memory). Write-up with demo video; code private. |
| **Tell people what to do, don't make them ask.** | [Revenue OS](https://github.com/ARAYN7011/revenue-os): one screen each morning that tells a sales rep what to do today, in order, and why. Every number in its data dictionary carries the query that measured it. |
| **Measure before you sell, and publish the miss.** | [GEO Audit Playbook](https://github.com/ARAYN7011/geo-audit-playbook): how I measured whether AI assistants recommend a business. My side business closed with zero clients; the write-up says so and keeps the part that worked. |
| **I fix other people's bugs too.** | 25 merged pull requests across 21 open-source projects in November 2026, for example [Phoenix](https://github.com/phoenixframework/phoenix/pull/6922), [Hex](https://github.com/hexpm/hex/pull/1318), [Psalm](https://github.com/vimeo/psalm/pull/15151), [Excelize](https://github.com/qax-os/excelize/pull/2527), [JSqlParser](https://github.com/JSQLParser/JSqlParser/pull/2939). Small, tested fixes. |

## What I've shipped (numbers from my public write-ups)

- **Autonomous voice agent** that cold-calls and books its own meetings over Twilio and ElevenLabs. Do-not-call, call windows and disclosure rules are gates in code, checked before the phone rings.
- **A team-size signal no data vendor sells**, inferred from an agent's own website. 117 tests. One run enriched 1,755 records in 86 minutes with zero pipeline failures.
- **Arthur, a blog agent that corrects itself.** Writer, fact-checker, guardrail and scorer loop until a draft clears the bar. A link allowlist makes hallucinated URLs impossible to publish.
- **A 30-day sales competition platform** that ran a real cohort: automated brackets, about 3,969 scored entries, and an AI cold-call practice coach.

## How I think about agents

1. **Evals before the agent.** Prompts are deployment artifacts. Changes ship only after clearing a frozen eval set, plus a live simulation that has caught regressions unit tests passed.
2. **Design for the model being wrong.** Sliding-window health checks, no retries on billing errors, and "unknown" kept distinct from "known to be empty".
3. **Third-party text gets a code-level guard,** not a prompt instruction.
4. **Write the postmortem into the repo.** The next engineer should inherit the lesson.

## Mistakes I've published

- A closed side business with zero clients, and what the ten-second objection taught me. → [GEO Audit Playbook](https://github.com/ARAYN7011/geo-audit-playbook)
- An LLM memory that kept growing because I told it to "preserve all prior touchpoints". That was an instruction bug, not a model bug. → [Felix Sells](https://github.com/ARAYN7011/felix-sells)

---

**Stack:** Python · TypeScript · Next.js · FastAPI · Postgres/Supabase · Twilio · ElevenLabs · OpenRouter · MCP · Playwright · Railway

**Path:** Fello (AI Applied Engineer, 2025 to now) · Monarch Labs (AI engineer, freelance, 2025) · RePut.ai (junior developer, 2025) · B.Tech Computer Science, VIT (2021 to 2025) · Salesforce Certified AI Associate

[LinkedIn](https://www.linkedin.com/in/aryan-pasreja/) · [Email](mailto:aryanpasreja@gmail.com)
