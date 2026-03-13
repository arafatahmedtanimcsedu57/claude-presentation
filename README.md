# Claude in Our Engineering Team

**Subtitle:** How we use AI to ship faster, review smarter, and focus on what matters.
**Audience:** Engineering All-Hands · 2026
**Duration:** ~28 minutes presentation · 4 live demos · Q&A

---

## Quick Start

### Open the presentation

```bash
# Option 1 — double-click
open index.html

# Option 2 — local server (recommended for smooth font loading)
python -m http.server 8000
# then open http://localhost:8000 in your browser
```

### Keyboard shortcuts

| Key | Action |
|---|---|
| `→` / `Space` | Next slide |
| `←` | Previous slide |
| `F` | Fullscreen |
| `S` | Open speaker notes window |
| `O` | Slide overview |
| `B` | Blackout / pause |
| `Esc` | Exit overview / fullscreen |
| `?` | Show all shortcuts |

---

## Design System

### Color Tokens

| Token | Variable | Hex | Usage |
|---|---|---|---|
| Background | `--bg` | `#0D1117` | Page / slide background |
| Surface | `--surface` | `#161B22` | Cards, panels, containers |
| Accent (violet) | `--violet` | `#7C3AED` | Primary brand, headings |
| Secondary (cyan) | `--cyan` | `#06B6D4` | Stat cards, labels, links |
| Text | `--text` | `#F0F6FC` | Primary body text |
| Muted | `--muted` | `#8B949E` | Secondary text, captions |
| Code background | `--codebg` | `#1E2A3A` | Code blocks, chat bubbles |
| Success | `--success` | `#10B981` | "After" panels, positive metrics |
| Warning | `--warning` | `#F59E0B` | "Before" panels, amber callouts |

### Typography

| Role | Font | Weights |
|---|---|---|
| Headings & body | Inter | 400, 500, 600, 700, 800 |
| Code & monospace | JetBrains Mono | 400, 500, 700 |

Both fonts loaded via Google Fonts CDN.

### Reveal.js Configuration

```js
Reveal.initialize({
  center: false,
  hash: true,
  slideNumber: 'c/t',
  transition: 'slide',
  transitionSpeed: 'fast',
  backgroundTransition: 'fade',
  width: 1280,
  height: 720,
  margin: 0.04,
  minScale: 0.2,
  maxScale: 2.0,
  plugins: [ RevealHighlight, RevealNotes, RevealZoom ]
});
```

---

## Slides

### Slide 1 — Title *(~1 min)*

**Label:** Engineering All-Hands · 2026

**On screen:**
- Headline: "Claude in Our **Engineering Team**" (violet accent)
- Subtitle: "How we use AI to ship faster, review smarter, and focus on what matters."
- Meta line: "~28 min presentation · 4 live demos · Q&A"
- Full-bleed dark background with radial violet glow behind title

**Speaker notes:**
> Welcome everyone. Today I'm going to show you how Claude — Anthropic's AI assistant — can become a daily tool for every role on our team. We'll walk through 4 concrete use cases with real metrics, look at ROI, and end with a practical adoption plan. Total time about 28 minutes plus Q&A.

---

### Slide 2 — The Problem *(~3 min)*

**Label:** The Problem

**Headline:** Where does our engineering time **actually** go?

**On screen — Left column (pain points):**
- 🔍 Spelunking through unfamiliar code trying to understand intent before touching anything
- 📝 Writing boilerplate: CRUD endpoints, DTOs, tests — same patterns, every feature
- 🐛 Debugging errors that turn out to be a one-line typo after 40 minutes of searching
- 📄 Documentation that's always "someone else's problem" — until it bites you
- 🏗️ Architecture debates that cycle without a neutral synthesis of trade-offs
- 🕐 Waiting for a senior to be free just to unblock a straightforward question

**On screen — Right column (stat cards):**

| Stat | Detail |
|---|---|
| **42%** | of eng time on non-feature work (McKinsey 2023) |
| **2 hrs** | lost per dev per day to context-switching |
| **67%** | of devs say insufficient documentation slows them |
| **3×** | longer to onboard without good docs & mentorship |

**Bottom callout (amber border):**
> **Bottom line:** The problem isn't skill — it's **cognitive overhead**. Every minute spent on boilerplate, context-gathering, or waiting is a minute not spent building.

**Speaker notes:**
> These pain points are universal. The stats back them up — nearly half our engineering time isn't going into features. Two hours a day lost to context-switching compounds across a 10-person team into 20 engineering hours every single day. Claude is a force multiplier that attacks each of these directly.

---

### Slide 3 — What is Claude? *(~3 min)*

**Label:** What is Claude?

**Headline:** Built for **deep technical work**

**On screen — Left column (stat cards):**

| Stat | Detail |
|---|---|
| **200K** | token context window (~150K words) |
| **API** | first-class access — integrate into your own tools |
| **MCP** | Model Context Protocol — connect Figma, GitHub, Jira |
| **Skills** | Custom slash commands for team workflows |

**Info card (cyan border):**
> Made by **Anthropic** — an AI safety company. Claude is designed to be honest, thoughtful, and correct over confidently wrong.

**On screen — Right column (NOT/IS grid):**

| ✗ Not a search engine | ✓ Is a reasoning engine |
|---|---|
| Doesn't Google things for you | Understands your entire codebase |
| Knowledge cutoff applies | Reasons about trade-offs |
| Not real-time data | Synthesises complex context |

| ✗ Not a magic oracle | ✓ Is a senior pair partner |
|---|---|
| Can hallucinate — verify output | Available 24/7 instantly |
| Needs good prompts | Never tired, never judgemental |
| Not a replacement for judgement | Deep cross-domain knowledge |

**Speaker notes:**
> 200K token context means you can paste an entire codebase — tens of thousands of lines — and Claude holds it all in "working memory". That's not just a spec feature; it changes what kinds of questions you can ask. The MCP integrations mean Claude can pull live data from Figma, GitHub, Jira directly.

---

### Slide 4 — Why Claude? *(~3 min)*

**Label:** Why Claude?

**Headline:** How does it compare?

**On screen — Comparison table:**

| Feature | **Claude (Anthropic)** | GitHub Copilot | ChatGPT (OpenAI) |
|---|---|---|---|
| Context window | ✓ **200K tokens** | ~8–16K tokens | 128K tokens |
| Whole-repo understanding | ✓ Excellent | ◑ Limited | ◑ Moderate |
| Instruction-following accuracy | ✓ Best-in-class | ◑ Good | ◑ Good |
| Custom skills / slash commands | ✓ Yes (Claude Code) | ✗ No | ✗ No |
| MCP tool integrations | ✓ Native support | ✗ Limited | ◑ Via plugins |
| Architecture reasoning | ✓ Strong | ✗ Code-only | ◑ Good |
| Honesty / calibrated uncertainty | ✓ Safety-focused | ◑ Moderate | ◑ Moderate |
| Terminal / CLI integration | ✓ Claude Code CLI | ✓ VS Code native | ✗ Manual only |

**Speaker notes:**
> The headline differentiator is context window. When you're debugging a production issue and need to paste 10 files of logs, code, and config — only Claude can hold all of that. The custom skills via Claude Code also let us encode team-specific workflows directly into prompts the whole team shares.

---

### Slide 5 — Use Case 1: Code Generation *(~4 min)*

**Label:** Use Case 1 of 4

**Headline:** Code Generation — English → Production Code

**On screen — Left panel (before, amber border):**

```
📝 Your prompt (30 seconds to write)

Create a TypeScript service for user
authentication. It should:

- Accept email + password
- Validate input with Zod
- Hash password with bcrypt (salt 12)
- Check against PostgreSQL via Prisma
- Return a signed JWT (7d expiry)
- Throw typed AppError on failures
- Include full Jest test suite
  covering happy path + 4 error cases
```

**On screen — Right panel (after, green border):**

```typescript
⚡ Claude's output (5 minutes, complete)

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

  const user = await prisma.user.findUnique({
    where: { email },
  });
  if (!user) throw new AppError('NOT_FOUND', 404);

  const valid = await bcrypt.compare(password, user.hash);
  if (!valid) throw new AppError('UNAUTHORIZED', 401);

  const token = jwt.sign(
    { sub: user.id, email: user.email },
    process.env.JWT_SECRET!,
    { expiresIn: '7d' }
  );
  return { token };
}

// + 80 lines of Jest tests generated ✓
```

**Metric badges:**
- ⏱ Manual: 45–60 min → ⚡ With Claude: 5 min → ~10× faster

**Speaker notes:**
> This is a real example. The prompt takes 30 seconds to write. Claude produces a complete, idiomatic TypeScript service with Zod validation, bcrypt hashing, Prisma ORM calls, JWT signing, and a full Jest test suite. A senior engineer doing this manually would take 45–60 minutes. The output isn't just fast — it's correct. We still review it, but there's nothing to invent from scratch.

---

### Slide 6 — Use Case 2: Code Review & Debug *(~4 min)*

**Label:** Use Case 2 of 4

**Headline:** Code Review & Debug — Find it in seconds

**On screen — Left panel (buggy Python, amber border):**

```python
🐛 Buggy Python — can you spot it?

def process_orders(orders: list[dict]) -> dict:
    """Aggregate order totals by customer."""
    result = {}
    for order in orders:
        customer = order['customer_id']
        total    = order['total']

        # BUG: mutable default argument pattern
        if customer not in result:
            result[customer] = []
        result[customer].append(total)

    # BUG: silent division by zero if empty
    averages = {
        k: sum(v) / len(v)
        for k, v in result.items()
    }

    # BUG: returns wrong type — docs say dict
    return sorted(averages.items(),
                  key=lambda x: x[1],
                  reverse=True)
```

**On screen — Right panel (Claude's review, green border):**

```markdown
🔍 Claude's structured review (45 seconds)

## Code Review: process_orders()

### 🔴 Bug 1 — Wrong return type (line 16)
`sorted()` returns `list[tuple]`, not `dict`.
Your docstring and callers expect `dict`.
**Fix:** `return dict(sorted(...))`

### 🟡 Bug 2 — Division by zero risk (line 13)
If `orders` is empty, `result` is `{}` and
the dict comprehension silently returns `{}`.
OK here, but document this behaviour.

### 🟡 Bug 3 — KeyError risk (line 5)
`order['customer_id']` raises KeyError if the
key is missing. Use `.get()` with a fallback
or validate inputs at the boundary.

### 💡 Suggestion — use defaultdict
from collections import defaultdict
result = defaultdict(list)
Cleaner than the manual `if key not in` check.

**Overall:** Logic is sound. Fix return type
before merging — it will break callers.
```

**Metric badges:**
- ⏱ Senior review: ~8 min average → ⚡ Claude first pass: 45 sec → Free up senior time for higher-value review

**Speaker notes:**
> Claude doesn't replace the human reviewer — it augments them. Run Claude first to catch the obvious bugs, type mismatches, and missing error handling. By the time the PR reaches a senior, the mechanical issues are gone and they can focus on architecture and business logic. This dramatically improves the quality of the conversation.

---

### Slide 7 — Use Case 3: Documentation *(~3 min)*

**Label:** Use Case 3 of 4

**Headline:** Documentation — From burden to done

**On screen — Left column (why docs don't happen):**
- 😩 Writing docs after shipping feels like going backwards
- 📋 No one agrees on the right format or level of detail
- 🔄 Docs go stale immediately when code changes
- ⏰ 2–3 hours for a well-written ADR or API reference
- 🤷 Junior devs don't know what context to include
- ⏱ Manual: 2–3 hours per doc → ⚡ With Claude: 20 minutes

**On screen — Right column (3-step workflow cards):**

**Step 1 — Paste the code**
> "Here's my authentication service. Generate JSDoc, a README section, and an ADR explaining the JWT strategy."

**Step 2 — Review & refine**
> Claude's first pass captures 80–90% of what you need. One or two follow-up prompts shape the tone and add missing context.

**Step 3 — Keep it live**
> When code changes, paste the diff. "Update the docs to reflect these changes" — done in 2 minutes.

**Speaker notes:**
> The key insight is that Claude removes the blank-page problem. Nobody loves writing docs, but everyone can edit and improve them. Claude does the hard part — generating the initial structure and content — and you do the easy part of reviewing. The "keep it live" step is the real game-changer. Updating docs used to be a 30-minute chore. Now it's a 2-minute prompt.

---

### Slide 8 — Use Case 4: Architecture & Planning *(~4 min)*

**Label:** Use Case 4 of 4

**Headline:** Architecture & Planning — A senior thought partner

**On screen — Left: chat UI showing a real session:**

> **Engineer:** We're hitting scaling issues with our Rails monolith. Team is split: some want microservices, others say it's premature. We have 8 devs, 50K daily active users, mostly CRUD with one heavy image-processing job. What should we do?

> **Claude:** Based on your constraints (8 devs, 50K DAU, mostly CRUD), **full microservices is likely premature** and will cost you more than it saves for 12–18 months.
>
> The bottleneck you described — image processing — is a classic Strangler Fig candidate. I'd recommend:
>
> **Phase 1:** Extract image processing as a single async worker service (Sidekiq → dedicated service with its own DB). Your monolith calls it via a message queue. Zero risk to core flows.
>
> **Phase 2:** If DAU hits 200K+ or a second clear boundary emerges, evaluate the next extraction. Not before.
>
> This gives you the scaling win you need now without the coordination overhead of a distributed system at your team size.

> **Engineer:** Can you draft the ADR for this decision?

> **Claude:** Sure — here's ADR-0012: Image Processing Service Extraction… [full ADR with context, decision, consequences, alternatives considered]

**On screen — Right column:**

**What makes this powerful (violet border card):**
- Claude knows *patterns*: Strangler Fig, CQRS, Event Sourcing, Saga — and when each applies
- It reasons about your **specific constraints**, not generic advice
- No hidden agenda — it will tell you "don't microservices yet"
- Instantly generates follow-on artefacts: ADRs, diagrams, task breakdowns

**Stat cards:**

| Stat | Detail |
|---|---|
| **ADR** | draft in 2 minutes vs 45 min |
| **RFC** | structured proposal from raw notes |
| **Tasks** | feature → sequenced dev tasks |
| **Risk** | trade-off analysis on demand |

**Speaker notes:**
> This is where Claude really differentiates from autocomplete tools. You're not asking it to finish a line of code — you're having a genuine architectural conversation. Claude knows hundreds of architectural patterns and can apply them to your specific situation. The follow-on ADR generation is huge: it turns a 45-minute writing task into a 2-minute review task.

---

### Slide 9 — ROI / Business Impact *(~3 min)*

**Label:** Business Impact

**Headline:** The ROI case — hard numbers

**On screen — 6 stat cards:**

| Stat | Detail |
|---|---|
| **55%** | faster code generation on greenfield tasks (GitHub/MSFT research, 2023) |
| **2×** | faster onboarding for new engineers on unfamiliar codebases |
| **40%** | reduction in time spent on documentation tasks per sprint |
| **30%** | fewer review cycles before merge on AI-assisted PRs |
| **8 hrs** | saved per engineer per week across all 4 use cases |
| **1 day** | recovered per engineer per week → 20% capacity gain |

**Cost comparison (two cards):**

**Cost: Claude Pro/Teams** (green border)
- $20–50 per engineer/month
- Team of 10: $200–500/month

**Cost of NOT doing it** (amber border)
- 1 day/week × 10 engineers × avg salary
- ≈ $12K–18K/month in lost productivity

**Speaker notes:**
> The ROI math is almost unfair. We're talking $500/month to unlock what could be $12–18K in recovered engineering capacity. Even if the real number is half of what the research shows, it's a 10× return on investment. The question isn't "can we afford Claude?" — it's "can we afford not to use it?"

---

### Slide 10 — Team Adoption *(~3 min)*

**Label:** Team Adoption

**Headline:** Building Claude into the **daily workflow**

**On screen — Daily pipeline (horizontal, left→right):**

| Time | Task | Detail |
|---|---|---|
| Morning | Standup Prep | Summarise yesterday's PRs & blockers |
| Feature Work | Code Generation | Boilerplate → first draft fast |
| Mid-day | Debug & Review | First-pass review before senior eyes |
| PR Time | Docs & ADRs | PR description, inline docs, ADR draft |
| End of Day | Planning | Tomorrow's tasks from today's context |

**On screen — 3 tier cards:**

**👤 Individual Dev** (cyan border)
- Install Claude Code CLI
- Add to VS Code / IDE
- Build personal prompt library
- Review output critically — trust, verify
- Share wins in team Slack channel

**👥 Team Level** (violet border)
- Shared skills in `.claude/` repo folder
- Standard prompts for code review, ADRs
- Weekly "Claude wins" retro item
- Pair sessions to build prompt skills
- `CLAUDE.md` per project with conventions

**🏢 Company Level** (green border)
- Claude Teams account (SSO, audit logs)
- MCP integrations: Figma, Jira, GitHub
- Custom skills for PM, design, engineering
- Measure: velocity, PR quality, doc coverage
- Iterate the tooling quarterly

**Speaker notes:**
> Adoption isn't a big-bang rollout. Start with individuals — let people discover value on their own. Then formalise at the team level with shared prompts and skills checked into source control. The company-level phase is about scale, governance, and measurement. We should be tracking the before/after on PR cycle time and documentation coverage.

---

### Slide 11 — How Each Role Uses Claude *(~3 min)*

**Label:** Role-by-Role Guide

**Headline:** How each role uses **Claude**

**On screen — Design-to-product workflow banner:**

> **Our design-to-product flow:** PM + Engineers define initial UI concept → Designers refine into polished, user-friendly UI → Claude bridges design-to-code with zero friction

```
💡 PM + Engineers         🎨 Designers             🤖 Claude + Figma MCP      ⚛️ Frontend Devs          ✅ Live Product
Initial UI concept         Polish, UX, design        Design URL →               Review, integrate,         User & dev
& requirements             system tokens             production code            ship                       friendly
       →                         →                         →                          →
```

**On screen — 4-column role grid:**

#### Product Team
**Badge:** `PRODUCT` · **Skill:** `/pm`
- PRDs & feature specs from rough ideas
- User stories + acceptance criteria from epics
- Sprint planning: backlog prioritisation, effort estimation
- Competitor research and feature summaries

#### Senior Engineers
**Badge:** `SR. / LEAD ENG` · **Skill:** `/plan`
- Architecture design: service boundaries, data flows
- Break features into sequenced tasks with dependencies
- Tech debt evaluation: risk & effort scoring
- Draft ADRs for team alignment

#### Frontend Team
**Badge:** `FRONTEND` · **Skills:** `/frontend-design` · `react-doctor`
- UI component generation from design specs
- Design system compliance: tokens, spacing rules
- React diagnostics via react-doctor: perf, a11y, anti-patterns
- Figma-to-code: Figma designs → React components

#### Designers
**Badge:** `DESIGN` · **Tool:** `Figma MCP server`
- Paste Figma URL → production-ready code
- Extract design tokens directly into codebase
- Code Connect: link Figma components to real code
- Auto-generate component specs & design system docs

**On screen — Jr. Engineers full-width callout (amber border):**

> 🚀 **Jr. Engineers — Claude as a learning accelerator**
> - Ask "explain this code" without waiting for a senior to be free
> - Understand unfamiliar patterns, libraries, or architecture decisions on demand
> - Get code reviewed before asking a senior — arrive with better PRs
> - Ramp up 2× faster on new codebases — junior-to-mid gap closes faster

**Speaker notes:**
> This is the slide I want everyone to take a screenshot of. Every role gets concrete value — this isn't just a developer tool. Note our actual workflow: PM and engineers define the initial UI concept together, then designers refine it into something polished and user-friendly. Claude with the Figma MCP closes the final gap — paste a Figma URL and get production React code. The entire design-to-code pipeline accelerates. For junior engineers, Claude is a 24/7 senior pair partner that never makes them feel judged for asking a "basic" question.

---

### Slide 12 — Conclusion / CTA *(~1 min)*

**Label:** Next Steps

**Headline:** What we're asking for — **starting Monday**

**On screen — Left: recap checklist:**
- ✓ 42% of eng time goes to non-feature work — Claude attacks this directly
- ✓ 200K context window puts Claude in a different class for code work
- ✓ Code gen: 45 min → 5 min on boilerplate with tests
- ✓ Review: mechanical bugs caught in 45 sec, not 8 min
- ✓ Docs: 2–3 hrs → 20 min with Claude-assisted workflow
- ✓ Architecture: senior thought partner, 24/7, for every engineer
- ✓ ROI: $500/mo cost vs ~$15K/mo in recovered capacity (10-person team)
- ✓ PM + Eng define UI → Designers polish → Claude bridges to code

**On screen — Right: terminal CTA block (blinking cursor):**

```bash
# Your first 3 actions

$ curl -fsSL https://claude.ai/install | sh
  → Install Claude Code CLI

$ claude "Explain this codebase to me"
  → Run in your project root today

$ # Share your first win in #claude-wins
  → Help the team learn faster together

$ █  ← (blinking cursor)
```

**Goal cards:**
- **Week 1 goal:** Every dev uses Claude on at least one real task. Share what worked.
- **Month 1 goal:** Team skill library in source control. Measure PR cycle time delta.

**Speaker notes:**
> Here's the ask: starting Monday, use Claude on one real task per day. Don't wait for a perfect use case — just try it on whatever you're working on. The learning curve is short; within a week most people have found 2–3 workflows where it saves them significant time. Share those in the Slack channel so the whole team benefits. We'll review progress at the next all-hands. Questions?

---

## Tech Stack

| Component | Version / Detail |
|---|---|
| **Reveal.js** | 5.1.0 via `cdn.jsdelivr.net/npm/reveal.js@5.1.0` |
| **Reveal Highlight plugin** | Bundled with Reveal.js 5.1.0 |
| **Reveal Notes plugin** | Bundled with Reveal.js 5.1.0 |
| **Reveal Zoom plugin** | Bundled with Reveal.js 5.1.0 |
| **highlight.js theme** | Monokai (`plugin/highlight/monokai.css`) |
| **Inter font** | Google Fonts CDN (`fonts.googleapis.com`) |
| **JetBrains Mono font** | Google Fonts CDN (`fonts.googleapis.com`) |

**CDN base URL:**
```
https://cdn.jsdelivr.net/npm/reveal.js@5.1.0/
```

---

## Design-to-Product Workflow

This is the PM→Eng→Designer→Claude→Code flow shown on slide 11:

```
┌─────────────────┐     ┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────┐     ┌──────────────┐
│  PM + Engineers  │ →   │    Designers     │ →   │  Claude + Figma MCP  │ →   │ Frontend Devs   │ →   │ Live Product │
│                 │     │                 │     │                      │     │                 │     │              │
│ Initial UI      │     │ Polish, UX,     │     │ Design URL →         │     │ Review,         │     │ User &       │
│ concept &       │     │ design system   │     │ production code      │     │ integrate,      │     │ dev friendly │
│ requirements    │     │ tokens          │     │                      │     │ ship            │     │              │
└─────────────────┘     └─────────────────┘     └──────────────────────┘     └─────────────────┘     └──────────────┘
```

**Key principle:** PM and engineers own the initial concept and requirements. Designers own UX polish and the design system. Claude (with the Figma MCP server) removes the translation gap between design files and production code — paste a Figma URL, get React components back.

---

## Role-by-Role Claude Usage

### Product Team — `/pm` skill

| Use Case | What Claude Does |
|---|---|
| PRDs & feature specs | Takes a rough idea or bullet list and generates a structured Product Requirements Document |
| User stories | Converts epics into granular user stories with acceptance criteria |
| Sprint planning | Prioritises backlog, estimates effort, writes sprint goals |
| Competitor research | Researches and summarises competitor features and positioning |

### Sr. / Lead Engineers — `/plan` skill

| Use Case | What Claude Does |
|---|---|
| Architecture design | Maps out service boundaries, data flows, and system diagrams from requirements |
| Implementation planning | Breaks features into sequenced dev tasks with explicit dependencies |
| Tech debt evaluation | Scores refactoring candidates by risk and engineering effort |
| ADR drafting | Writes Architecture Decision Records for team review in ~2 minutes |

### Frontend Team — `/frontend-design` skill + `react-doctor`

| Use Case | What Claude Does |
|---|---|
| UI component generation | Generates React components from design specs or natural language descriptions |
| Design system compliance | Enforces design tokens, spacing rules, and style consistency |
| React diagnostics | Via `react-doctor`: surfaces perf issues, accessibility gaps, anti-patterns |
| Figma-to-code | Translates Figma designs (via MCP) into production React components |

### Designers — Figma MCP Server

| Use Case | What Claude Does |
|---|---|
| Design URL → code | Paste a Figma URL; Claude generates production-ready code from the design |
| Design token extraction | Pulls colors, typography, and spacing tokens directly into the codebase |
| Code Connect mapping | Links Figma components to real codebase components so devs get accurate snippets in Figma |
| Component documentation | Auto-generates component specs, usage guidelines, and design system docs from Figma files |

### Jr. Engineers — Claude as a learning accelerator

> Claude is a 24/7 senior pair partner that never makes you feel judged for asking a "basic" question.

| Use Case | Benefit |
|---|---|
| "Explain this code" | On-demand answers without waiting for a senior to be free |
| Unfamiliar patterns | Understand libraries, architecture decisions, and idioms instantly |
| Pre-review | Get code reviewed by Claude before asking a senior — arrive with better PRs |
| Codebase ramp-up | Ramp up 2× faster on new codebases — junior-to-mid gap closes faster |

---

## Key CSS Components

```css
/* Design tokens */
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
}

/* Stat card */
.stat-card {
  border-top: 3px solid var(--cyan);
  background: var(--surface);
}

/* Two-column code compare */
.code-compare {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}
.panel-before { border-left: 3px solid var(--warning); }
.panel-after  { border-left: 3px solid var(--success); }

/* Terminal block (slide 12 CTA) */
.terminal-block {
  font-family: 'JetBrains Mono', monospace;
  color: #7EE787;
  background: #0A0E14;
}
.cursor::after {
  content: '█';
  animation: blink 1s step-end infinite;
}

/* Role cards (slide 11) */
.role-badge { font-size: 0.6rem; font-weight: 700; border-radius: 4px; }
.badge-pm       { background: rgba(6,182,212,0.15);  color: var(--cyan); }
.badge-eng      { background: rgba(124,58,237,0.15); color: var(--violet); }
.badge-frontend { background: rgba(16,185,129,0.15); color: var(--success); }
.badge-design   { background: rgba(245,158,11,0.15); color: var(--warning); }

/* Jr. callout */
.jr-callout {
  background: rgba(245,158,11,0.08);
  border: 1px solid rgba(245,158,11,0.3);
  grid-template-columns: auto 1fr;
}
```
# claude-presentation
