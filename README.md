# Personal AI Agent Ops

A personal multi-agent system I design and operate on [Grok Bot](https://grok.com): seven specialized assistants that run household and personal operations, coordinated by one orchestrator.

I am Shigeru Tagaya (多加谷成). I use this setup every day, and I am starting to turn the useful parts into standalone tools. This repository is a public description of that system. It contains no private data, photos, credentials, or financial figures.

- X: [@shigeruuuuuuu](https://x.com/shigeruuuuuuu)

## Architecture

```mermaid
flowchart TB
  User[Shigeru] --> Orch[Grok Bot - Orchestrator]

  Orch --> Career[Career bot]
  Orch --> Finance[Finance bot]
  Orch --> Dining[Dining bot]
  Orch --> Sweeps[Sweepstakes bot]
  Orch --> Sec[Secretary bot]
  Orch --> Priv[Privacy bot]

  Routines[Scheduled routines] --> Orch
  Routines --> Sec
  Routines --> Sweeps
  Routines --> Priv

  subgraph Hub[Information hub]
    Drive[Google Drive]
  end

  subgraph Tools[Connected tools]
    Gmail
    Calendar
    Sheets[Sheets / Docs]
    Xapp[X]
    Maps[Google Maps]
    Health[Apple Health]
    MF[Money Forward - read only]
  end

  Career --> Hub
  Finance --> Hub
  Dining --> Hub
  Sweeps --> Hub
  Sec --> Hub
  Priv --> Hub
  Orch --> Hub

  Career --> Tools
  Finance --> Tools
  Dining --> Tools
  Sweeps --> Tools
  Sec --> Tools
  Priv --> Tools
  Orch --> Tools
```

The orchestrator owns roles, routines, and handoffs. It runs a daily evening check so reports are not missed and decisions that need me are gathered in one place. Each specialist works in its own domain and writes lasting artifacts back to Google Drive, which is the system of record.

## The team

| Bot | Role |
| --- | --- |
| **Grok Bot** (orchestrator) | Assigns work, keeps routines in sync, verifies status against source systems, and runs the daily evening missed-report check. |
| **Career bot** | Keeps professional profiles consistent and screens inbound career mail. Drafts replies and applications; never sends or applies without my approval. |
| **Finance bot** | Reads household finances from Money Forward (read-only) and proposes how to improve saving and allocation. It does not place trades or move money. |
| **Dining bot** | Watches reservation openings at hard-to-book restaurants and books only after I confirm the date, party size, and cancellation terms. |
| **Sweepstakes bot** | Searches a few times a week. It may enter free, low-risk web forms on its own, and it asks me first when an entry needs a purchase, a public social post, or looks high-risk. It uses a dedicated email address, not my personal inbox. |
| **Secretary bot** | Sends a morning briefing: deadlines, calendar conflicts, and a weekly money check. Family and household events live on a shared calendar. |
| **Privacy bot** | Runs periodic checks for leaked personal data and people-search listings, and supports password-hygiene work. Findings are reported; account changes wait for my approval. |

## How the system is run

**Drive as the hub.** Finished work and the latest versions go in dated files under topic folders. Older versions are moved, not deleted. Bots read the latest Drive copy before editing, and they write back after they change something. Sharing settings are not changed unless I ask.

**Routines, not ad-hoc nagging.** Recurring work is scheduled: the morning briefing, the evening orchestration check, sweepstakes search a few times a week, and a monthly privacy review. When two daily checks overlapped, I merged them into one evening routine. When usage was climbing, I cut the sweepstakes search from a near-daily job to three weekday mornings.

**Approval gates.** Bots do the research, drafting, and follow-up so I do not have to. Sending a message, making a purchase, moving money, or contacting anyone outside the system still requires my explicit OK.

**Verify, then report.** Status is checked against the actual mailbox, calendar, or finance record. Another bot's "not done" is not trusted until it is confirmed.

**Usage discipline.** The team shares one Grok plan. I watch which bots consume the weekly limit and shrink low-value recurring work first.

## Prototype: best-shot selection for family photos

I ran a first prototype of photo triage with the Gemini Decisions API (`gemini-decision-1`, `google-genai`, API version `v1beta`). The model is not fine-tuned. Quality is adjusted by rewriting the rubric, setting thresholds, and using accepted or rejected examples as references.

Each photo was scored on four questions:

- **Sharp** (yes/no): is the main subject in focus and free of motion blur?
- **Subject** (yes/no): is the intended subject clearly visible?
- **Not a memory** (yes/no): is this a screenshot, receipt, menu, or other non-photo artifact?
- **Best-shot** (score): how strong is this as an album candidate?

On a batch of **158 family photos**, every request succeeded in about **21 seconds** (eight parallel workers). The pipeline filtered obvious rejects (blur and non-memory images) and ranked the rest for a short human review, which is then used to tighten the rubric, including a stricter threshold for night-shot blur.

This repository does not include any photographs or filenames.

## What's next

I want to turn this operational system into small products, built with the **Grok API** and **Grok Build**:

1. **A reusable photo-selection tool** — take the Decisions prototype above, add a review loop, and make the rubric and thresholds easy to tune.
2. **Outing route optimization** — plan a day's stops with Google Maps (travel time, opening hours, and walking vs. transit), then drop the plan onto the household calendar.
3. **Tighter agent ops** — better evaluation of bot output, clearer handoffs, and lower token use without dropping coverage.

Apple Health and Google Maps are already connected. I am treating them as inputs for the tools above, not as finished products.

## Privacy

This is a public description of a private system. Do not expect source code for the production bots, personal documents, or credentials in this repository. If I later publish a tool, it will be stripped of household data and shipped as a separate project.

---

## 日本語要約

Grok Bot上で、司令塔1つと専門bot6つの計7体を日常運用している。Googleドライブを正とし、朝の期限確認・夜の報告漏れチェック・週数回の探索などルーティンで回し、送信・購入などの不可逆操作は必ず本人確認を挟む。家族写真158枚をGemini Decisions API（`gemini-decision-1`）でシャープさ・被写体・非思い出画像・ベストショット度に分けて約21秒で選別する試作も行った。次は写真選別ツールと外出ルート最適化を、Grok API / Grok Buildで独立したプロダクトにしたい。
