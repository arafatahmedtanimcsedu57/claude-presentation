---
marp: true
theme: default
size: 16:9
paginate: true
footer: Claude in Our Engineering Team · 2026
---

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;700&display=swap');

:root {
  --bg:      #0D1117;
  --surface: #161B22;
  --violet:  #7C3AED;
  --cyan:    #06B6D4;
  --text:    #F0F6FC;
  --muted:   #8B949E;
  --codebg:  #1E2A3A;
  --success: #10B981;
  --warning: #F59E0B;
  --border:  #30363D;
  --accent:  #7EE787;
}

section {
  background-color: var(--bg);
  color: var(--text);
  font-family: 'Inter', sans-serif;
  font-size: 20px;
  line-height: 1.6;
  padding: 52px 60px 72px;
  border-left: 4px solid var(--cyan);
  box-sizing: border-box;
  position: relative;
}

h1, h2, h3 {
  font-family: 'JetBrains Mono', monospace;
  font-weight: 700;
  margin: 0 0 12px;
  padding: 0;
}

h1 {
  font-size: 48px;
  color: var(--cyan);
  line-height: 1.2;
}

h1::before { content: '# '; color: var(--accent); }

h2 {
  font-size: 34px;
  color: var(--cyan);
  padding-bottom: 12px;
  border-bottom: 2px solid var(--border);
  margin-bottom: 28px;
}

h2::before { content: '## '; color: var(--accent); }

h3 {
  font-size: 22px;
  color: var(--text);
  margin-top: 20px;
  margin-bottom: 8px;
}

h3::before { content: '### '; color: var(--accent); }

ul, ol { padding-left: 28px; margin: 0; }
li { margin-bottom: 10px; }
li::marker { color: var(--accent); }

strong { color: var(--accent); font-weight: 700; }
em { color: var(--cyan); font-style: normal; }

pre {
  background-color: var(--surface);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 18px 20px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 14px;
  line-height: 1.5;
  overflow-x: auto;
  margin: 12px 0;
}

code {
  background-color: var(--codebg);
  color: var(--accent);
  padding: 2px 6px;
  border-radius: 4px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.88em;
}

pre code {
  background: transparent;
  padding: 0;
  color: var(--text);
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 17px;
  margin-top: 12px;
}

th {
  background-color: var(--surface);
  color: var(--cyan);
  font-family: 'JetBrains Mono', monospace;
  font-weight: 700;
  padding: 10px 14px;
  border: 1px solid var(--border);
  text-align: left;
}

td {
  padding: 9px 14px;
  border: 1px solid var(--border);
  color: var(--text);
}

tr:nth-child(even) td { background-color: rgba(255,255,255,0.03); }

blockquote {
  border-left: 3px solid var(--violet);
  padding: 10px 16px;
  margin: 12px 0;
  background: rgba(124,58,237,0.08);
  color: var(--text);
  font-style: normal;
  border-radius: 0 6px 6px 0;
}

footer {
  font-size: 13px;
  color: var(--muted);
  font-family: 'JetBrains Mono', monospace;
  position: absolute;
  bottom: 24px;
  left: 60px;
  right: 60px;
  text-align: right;
}

footer::before { content: '// '; color: var(--accent); }

section::after {
  font-family: 'JetBrains Mono', monospace;
  font-size: 13px;
  color: var(--muted);
}

/* Lead (title) slide */
section.lead {
  display: flex;
  flex-direction: column;
  justify-content: center;
  border-left: 4px solid var(--violet);
  background: radial-gradient(ellipse at 60% 40%, rgba(124,58,237,0.18) 0%, var(--bg) 65%);
}

section.lead h1 {
  font-size: 52px;
  line-height: 1.15;
  margin-bottom: 20px;
}

section.lead h1::before { content: ''; }

section.lead p {
  font-family: 'JetBrains Mono', monospace;
  color: var(--muted);
  font-size: 19px;
  margin: 8px 0;
}

/* Section divider slide */
section.section {
  display: flex;
  flex-direction: column;
  justify-content: center;
  border-left: 4px solid var(--success);
  background: radial-gradient(ellipse at 30% 60%, rgba(16,185,129,0.12) 0%, var(--bg) 60%);
}

section.section h2 {
  font-size: 44px;
  border-bottom: none;
  margin-bottom: 8px;
}

section.section h2::before { content: ''; }
section.section p { color: var(--muted); font-size: 20px; }

/* Two-column layout */
.cols {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
  margin-top: 4px;
}

.cols-3 {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 18px;
}

/* Stat box */
.stat {
  background: var(--surface);
  border-top: 3px solid var(--cyan);
  border-radius: 6px;
  padding: 14px 16px;
  text-align: center;
}

.stat .num {
  font-family: 'JetBrains Mono', monospace;
  font-size: 34px;
  font-weight: 700;
  color: var(--cyan);
  display: block;
}

.stat .label {
  font-size: 14px;
  color: var(--muted);
  margin-top: 4px;
}

/* Panel cards */
.panel {
  background: var(--surface);
  border-radius: 6px;
  padding: 16px 18px;
  font-size: 17px;
}

.panel.before { border-left: 3px solid var(--warning); }
.panel.after  { border-left: 3px solid var(--success); }
.panel.violet { border-left: 3px solid var(--violet); }
.panel.cyan   { border-left: 3px solid var(--cyan); }

.panel .panel-title {
  font-family: 'JetBrains Mono', monospace;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 0.05em;
  margin-bottom: 10px;
  display: block;
}

.panel.before .panel-title { color: var(--warning); }
.panel.after  .panel-title  { color: var(--success); }
.panel.violet .panel-title { color: var(--violet); }
.panel.cyan   .panel-title  { color: var(--cyan); }

/* Badge */
.badge {
  display: inline-block;
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  font-weight: 700;
  padding: 3px 8px;
  border-radius: 4px;
  vertical-align: middle;
  margin-right: 6px;
  letter-spacing: 0.04em;
}

.badge-cyan   { background: rgba(6,182,212,0.15);  color: var(--cyan); }
.badge-violet { background: rgba(124,58,237,0.15); color: var(--violet); }
.badge-green  { background: rgba(16,185,129,0.15); color: var(--success); }
.badge-amber  { background: rgba(245,158,11,0.15); color: var(--warning); }

/* Metric row */
.metric {
  display: flex;
  align-items: center;
  gap: 12px;
  background: var(--surface);
  border-radius: 6px;
  padding: 10px 16px;
  margin-top: 10px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 15px;
}

.metric .arrow { color: var(--accent); font-weight: 700; }
.metric .fast  { color: var(--success); font-weight: 700; }

/* Terminal CTA */
.terminal {
  background: #0A0E14;
  border-radius: 8px;
  padding: 20px 22px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 15px;
  color: var(--accent);
  border: 1px solid var(--border);
  line-height: 1.8;
}

.terminal .comment { color: var(--muted); }
.terminal .cmd     { color: var(--cyan); }
.terminal .out     { color: var(--text); padding-left: 18px; }
</style>

<!-- _class: lead -->
<!-- _paginate: false -->

# Claude in Our<br>Engineering Team

How we ship faster, review smarter,<br>and focus on what matters.

Engineering All-Hands · 2026 · ~28 min + Q&A

---

## Agenda

- **The Problem** — where does our eng time go?
- **What is Claude** — and what makes it different
- **4 Use Cases** — Code Gen, Review, Docs, Architecture
- **ROI** — the hard numbers
- **Adoption Plan** — individual → team → company
- **Role Guide** — how everyone uses Claude
- **Next Steps** — starting Monday

---

<!-- _class: section -->

# The Problem

Where does our engineering time actually go?

---

## Time Drain

<div class="cols">
<div>

### Pain Points

- 🔍 Spelunking unfamiliar code before touching it
- 📝 Boilerplate: CRUD, DTOs, tests — every feature
- 🐛 Debugging typos that cost 40 minutes
- 📄 Docs that are always "someone else's problem"
- 🏗️ Architecture debates without neutral synthesis
- 🕐 Waiting for a senior to unblock a simple question

</div>
<div>

<div class="stat" style="margin-bottom:14px">
  <span class="num">42%</span>
  <div class="label">of eng time on non-feature work<br><em style="color:#8B949E;font-size:12px">McKinsey 2023</em></div>
</div>
<div class="stat" style="margin-bottom:14px">
  <span class="num">2 hrs</span>
  <div class="label">lost per dev/day to context-switching</div>
</div>
<div class="stat" style="margin-bottom:14px">
  <span class="num">67%</span>
  <div class="label">of devs say poor docs slow them down</div>
</div>
<div class="stat">
  <span class="num">3×</span>
  <div class="label">longer to onboard without good docs</div>
</div>

</div>
</div>

> **Bottom line:** The problem isn't skill — it's **cognitive overhead**.

---

<!-- _class: section -->

# What is Claude?

Built for deep technical work

---

## Claude Overview

<div class="cols">
<div>

### Key Specs

<div class="stat" style="margin-bottom:12px">
  <span class="num">200K</span>
  <div class="label">token context window (~150K words)</div>
</div>
<div class="panel cyan" style="margin-bottom:12px">
  <span class="panel-title">API + MCP</span>
  Integrate into your tools. Connect Figma, GitHub, Jira natively via Model Context Protocol.
</div>
<div class="panel violet">
  <span class="panel-title">Claude Code CLI</span>
  Custom skills + slash commands encoded into shared team workflows — checked into source control.
</div>

</div>
<div>

### Not vs. Is

| ✗ Not | ✓ Is |
|---|---|
| A search engine | A reasoning engine |
| Magic oracle | Senior pair partner |
| Real-time data | 150K-word working memory |
| Autocomplete | Codebase-aware architect |

<br>

> Made by **Anthropic** — an AI safety company. Designed to be honest and correct over confidently wrong.

</div>
</div>

---

## Why Claude?

| Feature | **Claude** | Copilot | ChatGPT |
|---|---|---|---|
| Context window | ✅ **200K tokens** | ~16K | 128K |
| Whole-repo understanding | ✅ Excellent | ◑ Limited | ◑ Moderate |
| Custom skills / slash commands | ✅ Claude Code | ✗ No | ✗ No |
| MCP integrations | ✅ Native | ✗ Limited | ◑ Plugins |
| Architecture reasoning | ✅ Strong | ✗ Code-only | ◑ Good |
| Calibrated honesty | ✅ Safety-focused | ◑ Moderate | ◑ Moderate |
| CLI integration | ✅ Claude Code | ✅ VS Code | ✗ Manual |

> The headline differentiator: paste 10 files of logs, code, and config — only Claude holds it all.

---

<!-- _class: section -->

# Use Case 1 / 4

Code Generation

---

## Code Generation

<div class="cols">

<div class="panel before">
<span class="panel-title">📝 YOUR PROMPT — 30 seconds</span>

```
Create a TypeScript auth service:
- Email + password login
- Zod input validation
- bcrypt password hashing (salt 12)
- Prisma + PostgreSQL lookup
- Signed JWT (7d expiry)
- Typed AppError on failures
- Full Jest test suite
  (happy path + 4 error cases)
```

</div>

<div class="panel after">
<span class="panel-title">⚡ CLAUDE OUTPUT — 5 minutes, complete</span>

```typescript
import { z } from 'zod';
import bcrypt from 'bcrypt';
import jwt from 'jsonwebtoken';
import { prisma } from './db';
import { AppError } from './errors';

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});

export async function authenticateUser(
  input: unknown
): Promise<{ token: string }> {
  const { email, password } = schema.parse(input);
  const user = await prisma.user.findUnique(
    { where: { email } }
  );
  if (!user) throw new AppError('NOT_FOUND', 404);
  const valid = await bcrypt.compare(
    password, user.hash
  );
  if (!valid) throw new AppError('UNAUTHORIZED', 401);
  return { token: jwt.sign(
    { sub: user.id }, process.env.JWT_SECRET!,
    { expiresIn: '7d' }
  )};
}
// + 80 lines of Jest tests generated ✓
```

</div>
</div>

<div class="metric">
  <span>⏱ Manual: <strong>45–60 min</strong></span>
  <span class="arrow">→</span>
  <span>⚡ With Claude: <strong class="fast">5 min</strong></span>
  <span class="arrow">→</span>
  <span class="fast">~10× faster</span>
</div>

---

<!-- _class: section -->

# Use Case 2 / 4

Code Review & Debug

---

## Code Review

<div class="cols">

<div class="panel before">
<span class="panel-title">🐛 BUGGY PYTHON — can you spot it?</span>

```python
def process_orders(orders: list[dict]) -> dict:
    """Aggregate order totals by customer."""
    result = {}
    for order in orders:
        customer = order['customer_id']  # KeyError risk
        total    = order['total']
        if customer not in result:
            result[customer] = []
        result[customer].append(total)

    averages = {                         # division by zero?
        k: sum(v) / len(v)
        for k, v in result.items()
    }
    return sorted(averages.items(),      # wrong return type!
                  key=lambda x: x[1],
                  reverse=True)
```

</div>

<div class="panel after">
<span class="panel-title">🔍 CLAUDE REVIEW — 45 seconds</span>

**🔴 Bug 1 — Wrong return type** *(line 16)*
`sorted()` returns `list[tuple]`, not `dict`.
**Fix:** `return dict(sorted(...))`

**🟡 Bug 2 — KeyError risk** *(line 5)*
`order['customer_id']` raises if key missing.
Use `.get()` or validate at boundary.

**🟡 Bug 3 — Division by zero** *(line 13)*
Empty orders → empty dict, silently OK here but document it.

**💡 Suggestion — use `defaultdict`**
```python
from collections import defaultdict
result = defaultdict(list)
```
Cleaner than manual `if key not in` guard.

</div>
</div>

<div class="metric">
  <span>⏱ Senior review: <strong>~8 min avg</strong></span>
  <span class="arrow">→</span>
  <span class="fast">Claude first pass: <strong>45 sec</strong></span>
  <span class="arrow">→</span>
  <span>Free senior time for architecture & logic</span>
</div>

---

<!-- _class: section -->

# Use Case 3 / 4

Documentation

---

## Documentation

<div class="cols">
<div>

### Why docs don't happen

- 😩 Writing docs after shipping feels like going backwards
- 📋 No agreed format or level of detail
- 🔄 Docs go stale the moment code changes
- ⏰ 2–3 hours for a well-written ADR or API ref
- 🤷 Juniors don't know what context to include

<div class="metric" style="margin-top:16px">
  <span>Manual: <strong>2–3 hrs</strong></span>
  <span class="arrow">→</span>
  <span class="fast">With Claude: <strong>20 min</strong></span>
</div>

</div>
<div>

### 3-Step Workflow

<div class="panel cyan" style="margin-bottom:10px">
  <span class="panel-title">STEP 1 — Paste the code</span>
  "Here's my auth service. Generate JSDoc, a README section, and an ADR explaining the JWT strategy."
</div>

<div class="panel violet" style="margin-bottom:10px">
  <span class="panel-title">STEP 2 — Review & refine</span>
  Claude's first pass captures 80–90% of what you need. One or two follow-up prompts shape the tone.
</div>

<div class="panel after">
  <span class="panel-title">STEP 3 — Keep it live</span>
  When code changes, paste the diff. "Update the docs to reflect these changes" — done in 2 minutes.
</div>

</div>
</div>

---

<!-- _class: section -->

# Use Case 4 / 4

Architecture & Planning

---

## Architecture

<div class="cols">
<div>

> **Engineer:** We're hitting scaling issues with our Rails monolith. Team is split: microservices vs. staying monolith. 8 devs, 50K DAU, mostly CRUD + one heavy image-processing job.

> **Claude:** Full microservices is **premature** at your scale. The bottleneck — image processing — is a classic Strangler Fig candidate.
>
> **Phase 1:** Extract image processing as a single async worker service. Your monolith calls it via message queue. Zero risk to core flows.
>
> **Phase 2:** If DAU hits 200K+, evaluate the next extraction. Not before.

> **Engineer:** Can you draft the ADR for this?

> **Claude:** Sure — here's ADR-0012: Image Processing Service Extraction…

</div>
<div>

### What makes this powerful

<div class="panel violet" style="margin-bottom:12px">

- Knows patterns: Strangler Fig, CQRS, Saga, Event Sourcing — and **when each applies**
- Reasons about **your specific constraints**, not generic advice
- No hidden agenda — it will tell you "don't microservices yet"

</div>

| Output | Time |
|---|---|
| ADR draft | 2 min vs 45 min |
| RFC from raw notes | Structured in minutes |
| Feature → dev tasks | Sequenced with deps |
| Trade-off analysis | On demand |

</div>
</div>

---

<!-- _class: section -->

# ROI

The hard numbers

---

## Business Impact

<div class="cols-3">
<div class="stat">
  <span class="num">55%</span>
  <div class="label">faster code generation on greenfield tasks</div>
</div>
<div class="stat">
  <span class="num">2×</span>
  <div class="label">faster onboarding on unfamiliar codebases</div>
</div>
<div class="stat">
  <span class="num">40%</span>
  <div class="label">reduction in documentation time per sprint</div>
</div>
<div class="stat">
  <span class="num">30%</span>
  <div class="label">fewer review cycles before merge</div>
</div>
<div class="stat">
  <span class="num">8 hrs</span>
  <div class="label">saved per engineer per week</div>
</div>
<div class="stat">
  <span class="num">20%</span>
  <div class="label">capacity gain — 1 full day recovered/week</div>
</div>
</div>

<div class="cols" style="margin-top:18px">

<div class="panel after">
<span class="panel-title">COST: CLAUDE PRO/TEAMS</span>

- $20–50 per engineer / month
- Team of 10: **$200–500/month**

</div>

<div class="panel before">
<span class="panel-title">COST OF NOT DOING IT</span>

- 1 day/week × 10 engineers × avg salary
- **≈ $12K–18K/month** in lost productivity

</div>

</div>

---

## Team Adoption

### Daily Workflow

| Time | Task | How Claude Helps |
|---|---|---|
| Morning | Standup Prep | Summarise yesterday's PRs & blockers |
| Feature Work | Code Generation | Boilerplate → first draft fast |
| Mid-day | Debug & Review | First-pass review before senior eyes |
| PR Time | Docs & ADRs | PR description, inline docs, ADR draft |
| End of Day | Planning | Tomorrow's tasks from today's context |

<div class="cols-3" style="margin-top:16px">

<div class="panel cyan">
<span class="panel-title">👤 INDIVIDUAL</span>

- Install Claude Code CLI
- Add to VS Code / IDE
- Build personal prompt library
- Review output critically

</div>

<div class="panel violet">
<span class="panel-title">👥 TEAM</span>

- Shared skills in `.claude/`
- Standard prompts for reviews & ADRs
- Weekly "Claude wins" retro item
- `CLAUDE.md` per project

</div>

<div class="panel after">
<span class="panel-title">🏢 COMPANY</span>

- Claude Teams (SSO, audit logs)
- MCP: Figma, Jira, GitHub
- Measure velocity & PR quality
- Iterate quarterly

</div>

</div>

---

## Role Guide

<div class="cols">
<div>

**<span class="badge badge-cyan">PRODUCT</span>** `/pm`
- PRDs & feature specs from rough ideas
- User stories + acceptance criteria
- Sprint planning & backlog prioritisation

**<span class="badge badge-violet">SR. / LEAD ENG</span>** `/plan`
- Architecture design & service boundaries
- Feature → sequenced tasks with deps
- ADR drafts in 2 minutes

**<span class="badge badge-green">FRONTEND</span>** `/frontend-design`
- UI components from design specs
- Design system compliance
- Figma URL → React components (MCP)

**<span class="badge badge-amber">DESIGN</span>** `Figma MCP`
- Paste Figma URL → production code
- Extract design tokens into codebase
- Code Connect: Figma ↔ real components

</div>
<div>

### Our Design-to-Product Flow

```
💡 PM + Eng          🎨 Designers
Initial concept  →   Polish & UX
& requirements       design tokens
       ↓
🤖 Claude + Figma MCP
Design URL → production code
       ↓
⚛️ Frontend Devs
Review, integrate, ship
       ↓
✅ Live Product
```

<div class="panel before" style="margin-top:12px">
<span class="panel-title">🚀 JR. ENGINEERS — learning accelerator</span>

- Ask "explain this code" without waiting for a senior
- Get code reviewed by Claude before the PR — arrive with better work
- Ramp up **2× faster** — junior-to-mid gap closes faster

</div>

</div>
</div>

---

<!-- _class: section -->

# Next Steps

Starting Monday

---

## CTA

<div class="cols">
<div>

### Recap ✓

- **42%** of eng time on non-feature work
- **200K** context — Claude in a different class
- Code gen: **45 min → 5 min** with tests
- Review: mechanical bugs in **45 sec, not 8 min**
- Docs: **2–3 hrs → 20 min**
- Architecture: senior thought partner, 24/7
- **ROI: $500/mo cost vs ~$15K/mo** recovered

</div>
<div>

<div class="terminal">
<span class="comment"># Your first 3 actions</span>

<span class="cmd">$ curl -fsSL https://claude.ai/install | sh</span>
<span class="out">→ Install Claude Code CLI</span>

<span class="cmd">$ claude "Explain this codebase to me"</span>
<span class="out">→ Run in your project root today</span>

<span class="cmd">$ # Share your win in #claude-wins</span>
<span class="out">→ Help the team learn faster together</span>

<span class="cmd">$ █</span>
</div>

<div class="panel after" style="margin-top:12px">
<span class="panel-title">GOALS</span>

**Week 1:** Every dev uses Claude on one real task. Share what worked.

**Month 1:** Team skill library in source control. Measure PR cycle time delta.
</div>

</div>
</div>
