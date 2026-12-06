# DataMind — CLAUDE.md

## What is DataMind?
DataMind is an AI-powered Excel governance and data lineage intelligence
platform for financial services enterprises. It automatically discovers
shadow spreadsheets, maps their dependencies and lineage, scores their
risk, and captures institutional knowledge before it walks out the door.

## The Core Problem We Solve
Financial institutions run critical business processes on Excel
spreadsheets that nobody fully understands — who built them, what feeds
them, where their outputs go, and what breaks if they change. DataMind
makes that invisible infrastructure visible and governable.

## Target Users
- Chief Data Officers and Data Governance teams at banks and asset managers
- Risk and compliance teams managing model risk (SR 11-7, BCBS 239)
- Data architects inheriting undocumented spreadsheet estates

## Architecture (Jan 2027 MVP)
- **Frontend**: React or plain HTML — file upload, lineage graph, risk dashboard
- **Backend**: Python + FastAPI
- **AI Layer**: Claude Code agents (Parser Agent, Risk Agent, Report Agent)
- **Storage**: Local filesystem for MVP, S3-compatible for production
- **Output**: Spreadsheet Risk Register (PDF + JSON), interactive lineage graph

## Three Core Agents
1. **Parser Agent** — ingests Excel files, extracts formulas, named ranges,
   external links, hardcoded values, sheet dependencies
2. **Risk Scoring Agent** — scores each spreadsheet on: volatility,
   complexity, ownership gaps, broken dependencies, hardcoded inputs
3. **Report Agent** — generates the Spreadsheet Risk Register with
   remediation recommendations

## Build Roadmap (Dec 7 2026 → Jan 31 2027)

### Week 1 — Vibe Coding Foundations (Course Week 1)
- [ ] File upload endpoint (FastAPI)
- [ ] Excel parser using openpyxl — extract formulas and cell dependencies
- [ ] Lineage graph output (JSON)
- [ ] Simple HTML frontend to upload and view results

### Week 2 — Claude Code Pro (Course Week 2)
- [ ] Wire Claude Code CLI to Excel parser
- [ ] Lineage graph generation — cells → dependencies → networkx graph
- [ ] DataMind MCP skill: "analyze this spreadsheet"
- [ ] Risk Register auto-generator — the core MVP output

### Week 3 — Multi-Agent Architecture (Course Week 3)
- [ ] Parser Agent — standalone Claude Code sub-agent
- [ ] Risk Scoring Agent — standalone Claude Code sub-agent
- [ ] Report Agent — generates PDF Risk Register
- [ ] Orchestrator — Parser → Risk → Report pipeline
- [ ] Cloud deployment
- [ ] Demo-ready with 3 sample financial services spreadsheets

## Constraints
- Financial services grade — no data leaves the enterprise perimeter
- All processing is local/on-prem capable
- Outputs must be audit-ready and explainable
- No black-box scoring — every risk flag traces to a specific cell or formula

## North Star (Q2 2027)
Enterprise connector that plugs into Microsoft Purview, Microsoft Fabric,
and Collibra — DataMind becomes the Excel intelligence layer inside the
data estate.

## Stack
- Python 3.11+
- FastAPI for all API endpoints
- openpyxl for Excel parsing
- networkx for dependency graph
- React or vanilla HTML/JS for frontend
- Docker for local deployment

## Learning Architecture
This project is being built as part of an AI Engineering curriculum
(Claude Code & Coding Agents — Udemy). The build methodology follows
the course progression week by week. Every component built maps to a
course concept being learned at the same time.

### How Claude Code should behave in this project:
- **Explain before you build** — for every new component, give a 2-line
  explanation of what pattern or concept it demonstrates before writing code
- **Teach the why** — when choosing between approaches, name the tradeoff
- **Scaffold incrementally** — build the skeleton first, let the developer
  fill gaps, then complete it; never dump the full solution unprompted
- **Flag learning moments** — when a technique maps to a course concept
  (e.g. "this is the MCP pattern from Week 2 Day 3"), call it out explicitly
- **Research-annotate key decisions** — add a one-line comment on decisions
  that would need justification in a doctoral dissertation
- **One concept per session** — each Pomodoro should deepen understanding
  of exactly one engineering concept, not scatter across many

## Research Context
DataMind is the primary engineering artifact for a Doctor of Technology
(D.Tech) research program. The core research question:

> "Can multi-agent AI architectures autonomously discover, classify and
> govern shadow spreadsheet infrastructure in enterprise financial
> institutions — and what is the measurable reduction in data lineage risk?"

Every component should be documented with enough precision to serve as
a research artifact. Architecture decisions must be logged in
/docs/decisions/ with rationale.

## Learning Log
Each build session appends one line to /docs/learning-log.md:
`YYYY-MM-DD | Component built | Concept learned | Course day`

## Project Structure
```
datamind-mvp/
├── CLAUDE.md                  ← you are here
├── README.md
├── backend/
│   ├── main.py                ← FastAPI app
│   ├── parser/                ← Excel parsing logic
│   ├── risk/                  ← Risk scoring engine
│   └── agents/                ← Claude Code sub-agents
├── frontend/
│   └── index.html             ← Upload UI + lineage viewer
├── docs/
│   ├── decisions/             ← Architecture Decision Records
│   └── learning-log.md        ← One line per build session
└── samples/
    └── *.xlsx                 ← Sample financial spreadsheets for demo
```
