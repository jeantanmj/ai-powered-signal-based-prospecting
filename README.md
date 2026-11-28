# AI-Powered Signal-Based Prospecting

> I don't just execute a sales process. I rethink, redesign and improve how it works.

A signal-driven, AI-powered outbound prospecting system I designed to solve a practical challenge in my own B2B sales work across APAC.

Rather than using AI only to speed up individual tasks, I redesigned the prospecting workflow itself: how opportunities are discovered, qualified, prioritised and approached.

**The objective:** spend less time searching for prospects and more time on meaningful commercial opportunities and relationships.

| Connection acceptance | Daily prospecting time | Workflow evolution |
|---|---|---|
| ~5–6% → **37%** | Full day → **under 1.5 hours** | **17 rulebook versions** |

This project is a practical application of my [multi-AI workspace](https://github.com/jeantanmj/multi-ai-workspace). That repository explains how I organise and collaborate with AI. This one shows how I apply that approach to a real commercial problem.

---

## 1. The problem: rethinking traditional prospecting

Outbound prospecting is a core part of my role. Rather than treating it as a repetitive task, I began treating it as a system that could be continuously improved.

My approach evolved through three stages.

| Stage | Approach | Acceptance | Time |
|---|---|---|---|
| **1. Manual** | Searched Sales Navigator by title and region, reviewed profiles one by one, and used AI to draft generic connection notes. | ~5–6% | Full day, including evenings and commute |
| **2. AI-assisted** | Still found prospects manually, but used AI to analyse their profiles, structure the information and personalise outreach. | ~8–9% | Largely unchanged |
| **3. AI-powered** | AI discovers companies against my ideal customer profile, researches commercial signals, qualifies opportunities, verifies decision-makers and drafts outreach built on the signal. | **37%** | **Under 1.5 hours a day** |

The turning point was recognising that improving individual messages was not enough. The bigger opportunity was to improve how prospects were discovered and selected in the first place.

I shifted the focus from **who fits my target profile** to **why this company, why this person, and why now**.

## 2. What I designed

I redesigned prospecting as a human-directed, AI-powered workflow, with clearly defined inputs, decision criteria, outputs and feedback loops.

```mermaid
flowchart LR
    A[Overnight research<br/>across target regions] --> B[Company discovery<br/>ICP + commercial signals]
    B --> C[Qualification<br/>and scoring]
    C --> D[Decision-maker<br/>verification]
    D --> E[Outreach draft<br/>+ lead tracking]
    E --> F[Morning summary,<br/>my review and spot-checks]
    F --> G[Outreach and<br/>conversations]
    G --> H[Performance review]
    H -.rulebook update.-> A
```

### Key design principles

- **Runs while I sleep:** research runs in the cloud overnight, so my laptop doesn't need to be on. By morning, qualified leads and a summary are ready for review.
- **Signals first, not job titles:** instead of starting with titles and scrolling through profiles, the system starts with company-level developments that may point to a commercial opportunity.
- **Every lead carries the same evidence:** company fit, commercial signal, source, persona, qualification score and outreach angle.
- **One shared rulebook:** every research run follows the same version-controlled instructions, and each improvement is picked up by the next run.
- **Human accountability:** I keep ownership of the framework, commercial judgement, quality standards and relationship-sensitive decisions.

The goal is not to automate everything. It is to decide which activities benefit from automation and where human judgement creates the most value.

## 3. How a lead qualifies

I translated my commercial judgement into a structured qualification framework that AI can apply consistently.

Each lead must pass the following stages in order. If it fails a mandatory criterion, research stops.

### Stage 1: Company fit
The company must match the ideal customer profile: relevant industry, size, data requirements and technical capabilities.

### Stage 2: Commercial-intent gate
The company must show credible, dated and sourced evidence of potential buying intent, scoring at least 30 of 45 points.

| Points | Signal category | Examples |
|---|---|---|
| 45 | Active buying | Public tender, or an announced migration with a timeline |
| 40 | Established need | Already uses competing technology, or has publicly stated cost or performance challenges |
| 35 | Investment in capabilities | Several relevant job openings, or a newly appointed leader |
| 30 | Emerging commercial opportunity | New programme, licence, funding round or regulatory deadline |
| 15 | Awareness only | Conference talk or technical blog post. *Cannot qualify on its own.* |

These signals indicate potential commercial relevance, not confirmed purchase intent.

### Stage 3: Opportunity scoring
A minimum total of 60 out of 100, combining commercial intent, signal recency, persona relevance and reachability.

### Stage 4: Decision-maker verification
The system identifies the relevant decision-maker or workload owner, verifies they currently work at the company, and confirms their profile link.

### Stage 5: Signal-based outreach
Each qualified prospect gets a short "Why Now" and a personalised outreach draft grounded in the signal. The aim is to start a relevant conversation, not deliver a product pitch.

### Illustrative example (fictional)

| Field | Assessment |
|---|---|
| Company | Mid-sized digital bank |
| Persona | Head of Data Platform |
| Signal | Three streaming-data roles advertised within 45 days |
| Qualification | 35 intent + 14 recency + 25 persona + 4 reachability = **78/100** |
| Why Now | Recent hiring suggests investment in real-time data capabilities |
| Outreach angle | A conversation about the data infrastructure challenges of building out those capabilities |

A strong technical fit alone is not enough. The commercial-intent gate was introduced to prioritise opportunities with a credible reason to engage now.

## 4. Human judgement and AI delegation

I approach AI delegation much as I would manage a team: set clear expectations, define quality standards, delegate execution and review performance.

| My responsibility | AI's responsibility |
|---|---|
| Define commercial strategy and ICP | Discover relevant companies |
| Design qualification and scoring logic | Research and assess signals |
| Set quality standards and exclusions | Apply the documented criteria |
| Define communication style and tone | Prepare personalised outreach |
| Review performance and exceptions | Consolidate research and reporting |
| Manage relationship-sensitive conversations | Support conversation preparation |

I don't micromanage every research activity. I focus on designing a reliable framework, doing spot-checks, and stepping in where mistakes carry real commercial or reputational consequences. Every reply to an active prospect conversation is reviewed by me.

The more clearly I can articulate my expectations and decision logic, the more effectively I can delegate.

## 5. Guardrails: turning failures into system improvements

Building the workflow exposed weaknesses that weren't apparent in the initial design. Rather than correcting the same mistakes again and again, I turned each failure into a preventive rule.

| Failure | Business impact | Preventive rule |
|---|---|---|
| **Headlines lie.** A lead was picked from an outdated LinkedIn headline, and the invite went to someone who had already left the company. | Wasted outreach capacity on an unqualified contact | Verify the latest employment entry when qualifying the lead, and again before outreach |
| **Errors handed back to me.** Broken or guessed profile links stopped sending and needed my manual troubleshooting, for prospects the system had found itself. | Research inefficiency transferred to me | Accept only profile links that were observed live and confirmed twice |
| **A reply missed across two inboxes.** I had already replied in one inbox, and a follow-up went out from the other. | Credibility: it looks like a seller who doesn't check her work, or an unchecked AI | Check both inboxes before every message |

The principle behind these rules: **automation should reduce operational friction while protecting the human side of selling.**

Every recurring error is a chance to improve the system, not just correct its output.

## 6. Continuous improvement and design evolution

The workflow is a living system, not a one-time automation project.

**Cross-checking assumptions.** When I hit a problem, I discuss it with colleagues and with different AI tools, challenge the proposed solutions and weigh alternatives before changing anything. The commercial-intent gate came out of this process. It challenged my earlier assumption that technical relevance alone was enough to justify prospecting.

**Version-controlled learning.** The rulebook has gone through 17 versions. The changes reflect operational experience, observed failures, new insights and better qualification logic. Documenting each decision preserves the reasoning behind the workflow and reduces the need to repeat instructions.

**Next iteration.** A structured performance feedback loop covering:
- connection acceptance, replies and meetings
- performance by signal type, persona and region
- research volume versus qualification quality
- false positives and possibly missed opportunities
- scoring calibration based on observed outcomes

The aim is to move from a rule-based workflow towards one increasingly informed by actual commercial outcomes.

## 7. Results and measurement

| Metric | Observed result |
|---|---|
| Manual connection acceptance | ~5–6% |
| AI-assisted connection acceptance | ~8–9% |
| AI-powered connection acceptance | **37%** |
| Stage 3 sample | 37 accepted from 101 researched invitations |
| Weekly acceptance snapshots | 36% and 38% |
| Daily prospecting time | From a full day plus evenings to **under 1.5 hours** |

Beyond efficiency, the workflow changes how I spend my time: less manual searching, more commercial analysis, system improvement and meaningful conversations.

*Measurement notes: figures are snapshots from my own tracking in November 2026. Earlier acceptance rates and time spent are approximate historical estimates. The commercial-intent gate was introduced later, so its separate impact is still being evaluated. Connection acceptance is an early engagement indicator, not a measure of pipeline or revenue. Replies and meetings are being tracked for later evaluation.*

## 8. What this project shows about me

My strength is combining commercial experience, systems thinking and a builder's mindset to solve practical business problems.

I can zoom out to challenge the overall strategy, and zoom in on the details that decide whether an individual opportunity is worth pursuing.

Rather than limiting AI to individual productivity tasks, I look for ways to redesign the underlying workflow: turning commercial knowledge into clear decision frameworks, setting guardrails, and deciding where human judgement matters most.

I'm driven by curiosity, a willingness to challenge conventional approaches and continuous improvement. I enjoy combining different ideas, technologies and ways of working into practical solutions.

To me, AI adoption isn't just about doing existing work faster. It's about seeing the chance to work differently, and having the initiative to design that change.

---

*This repository documents the workflow design, the commercial decision framework and the lessons learned from using it. Examples are anonymised or fictional. Proprietary business information, prospect data and internal operating instructions are excluded.*
