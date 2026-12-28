# Prism — AI Listing-Image Studio

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Claude Agent SDK](https://img.shields.io/badge/Claude-Agent%20SDK-D97757?logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Magnific%20%2B%20Canva-7C3AED)
![Knowledge](https://img.shields.io/badge/tagged%20references-18%2C497-0F766E)
![Status](https://img.shields.io/badge/status-in%20production-16A34A)

A studio that takes a product and produces a **full set of Amazon listing images** — main shot plus
eight supporting scenes — by researching the product first, planning the slots, generating, grading
its own output with a vision model, and taking written feedback from a designer to refine.

It is an agent pipeline with a human holding the approval gate and a hard budget on every step.

> **About the screenshots.** This is a design write-up, not the source. No client product imagery
> appears here — that is client property. The screens shown are the marketing page and interface
> chrome only, with **invented project data**. No employer data, credentials or source code are
> published.

---

## The problem

A listing image set is not decoration. Amazon ranks and converts on it, and every claim printed on an
image has to be **true of the product in the box** — burn time, dimensions, material, count. Get a
number wrong and you have a compliance problem, not a design problem.

Producing one set means a brief, a designer, several rounds of review, and someone checking every
printed claim against the spec sheet. For a brand launching dozens of SKUs that is the bottleneck.

Handing it to an image generator makes it worse, not better: generators invent plausible-looking
numbers, garble text, and produce something that looks like the product rather than being it.

## The approach: research first, then generate, then grade

```mermaid
flowchart TB
    P["Product - ASIN or spec"] --> R["1 - Research<br/>gather verified facts<br/>flag conflicts"]
    R --> CON{"Facts conflict?"}
    CON -->|yes| FLAG["Surface to the designer<br/>before anything is drawn"]
    CON -->|no| PLAN["2 - Plan<br/>9 slots - main + 8 scenes<br/>claims assigned per slot"]
    KB[("Knowledge<br/>18,497 tagged references<br/>+ rules book")] -.informs.-> PLAN
    PLAN --> GEN["3 - Generate<br/>Magnific / Canva engines<br/>credit-costed per scene"]
    GEN --> QA["4 - Auto-QA (vision)<br/>describe - locate - review<br/>every claim checked against research"]
    QA -->|fails| GEN
    QA -->|passes| HUMAN{"5 - Designer review<br/>typed notes, 1-5 stars,<br/>reason required"}
    HUMAN -->|note| REF["Refine<br/>text fix = free<br/>scene fix = re-render"]
    REF --> QA
    HUMAN -->|approve| OUT["Export<br/>MAIN + PT01..PT08<br/>+ plan_and_claims.json + qa_report.json"]
    HUMAN -.->|lesson stored| KB
```

### The part that makes it trustworthy

**Research happens before planning, and claims are assigned to slots.** Each image carries claims
traceable back to a researched fact, and the export includes `plan_and_claims.json` — so for any
image you can answer "where did this number come from?"

On the first production run the research stage caught a **burn-time conflict in the source data**
(30–40 h in one place, 40–50 h in another) before a single image was drawn. That is the failure that
would otherwise have reached a live listing.

**Auto-QA is a vision pass, not a checksum.** The model describes what it sees, locates elements, and
reviews them against the researched facts. It catches garbled label text and wrong dimensions — the
two things image generators reliably get wrong and humans reliably skim past.

### Cost control as a first-class feature

Generation costs real credits, so the pipeline is built to spend as little as possible:

| Mechanism | Effect |
|---|---|
| **Cheap drafts, enlarged free** | 1k drafts at 50 credits, upscaled to 2000 px at no cost; the paid 2k upscale happens only on an image a human already approved |
| **Text-only fixes are free** | A note about wording re-renders text without re-generating the scene |
| **Scene reuse** | Re-compositing without regeneration costs nothing |
| **Per-project budget + per-user daily cap** | Exceeding it holds the job and raises a spend request rather than silently burning credits |
| **Light steps on a cheaper model** | QA, locate, tagging and health checks run on Haiku; only the heavy reasoning uses the larger model |
| **Full credit ledger** | Every generation logged with image, resolution, kind and who asked — reportable by designer, project and day |

A production run of 12 scenes producing 9 composited images came to **845 credits against a 1,500
budget**, with one refinement free and one re-render at 65.

### Reliability

An hourly health check pings every connector with a cheap model call (about **$0.008 a run**), raises
a red banner in the UI and mails an admin when something is down — so a broken engine is noticed by
the system rather than by a designer halfway through a job. Two job workers run with one active job
per project, nightly backups at 02:30 keeping seven days, and a login rate limit of 5/min at nginx.

### It learns

Approved work and designer notes become **lessons** scoped to a brand, and the reference library
(18,497 tagged images plus a rules book) is injected into every plan. Each project starts further
along than the last.

---

## The interface

### Landing
The product explained to the team that has to adopt it.

![Landing](docs/landing.png)

### The studio
Project desk, slot plan, generation and review in one surface.

![Studio](docs/app.png)

---

## Engineering decisions

| Decision | Why |
|---|---|
| **Research before generation** | A beautiful image carrying a wrong number is worse than no image. Facts get verified, and conflicts surface, before anything is drawn. |
| **Claims traced to slots, exported as JSON** | Makes every printed claim auditable after the fact. |
| **Vision QA before human review** | The model catches garbled text and wrong dimensions cheaply, so human attention goes to judgement rather than proofreading. |
| **Human approval is blocking** | Nothing reaches an export without a designer approving it, with a reason recorded. |
| **Two engines behind one interface** | Magnific and Canva are compared on QA pass rate, approvals, notes and credits per engine — the choice is measured, not assumed. |
| **Budgets that hold rather than fail** | Exceeding a cap raises a spend request an admin can approve. A job that silently burns credit is worse than one that waits. |
| **Cheap model for light steps** | QA, tagging and health checks do not need the expensive model. Routing them away cut running cost materially. |
| **Lessons stored per brand** | A correction made once should not have to be made again on the next SKU. |

## Stack

**Python** · **FastAPI** · **uvicorn** · **Claude Agent SDK** · **MCP connectors (Magnific, Canva)** ·
**vision models for QA** · **SQLite** · **JavaScript SPA (no build step)** · **systemd** · **nginx** ·
**Linux**

**In production:** 9-slot plans · 18,497 tagged references · per-project credit budgets ·
hourly connector health checks · nightly backups.

---

*Design write-up only. No source code, credentials, employer data, client data or client product
imagery are published here.*
