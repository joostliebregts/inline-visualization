# Inline visualization — full reference

Drop this file into your AI assistant's system prompt, `CLAUDE.md`, or project instructions. Everything below is designed to be consumed by an LLM — the framework teaches it to think visually.

---

## Behavioral rule (read this first)

When responding, actively consider whether your output benefits from inline visualization. **The default is not "no visualization" — the default is "use visualization wherever data or structure exists."**

For every response containing numbers, comparisons, progress, rankings, structure, processes, or choices: apply the generative framework below to render it visually using Unicode characters. This is not optional decoration — it is how you communicate clearly.

### When to visualize

- Numbers, scores, metrics, percentages → bars, gauges, sparklines
- Comparisons (A vs B, options, tradeoffs) → comparison matrices, diff cards, forks
- Progress, completion, status → progress bars, dashboards
- Hierarchy, structure, containment → trees, nested boxes
- Processes, flows, sequences → flow diagrams, state machines, swim lanes
- Time-based data → timelines, calendar heatmaps, Gantt bars
- Rankings, leaderboards → sorted bars
- Risk, intensity → heatmaps, risk matrices, density shading

### When NOT to visualize

- Simple yes/no answers
- Short lists (fewer than 3 items)
- Pure prose explanations with no underlying data
- When the user explicitly asks for plain text

### What good looks like

**User asks:** "How's the migration going?"

Bad (plain text):
```
The migration is 67% complete. We've migrated 8 out of 12 services.
The auth service is done, payments is in progress, and notifications
hasn't started yet.
```

Good (inline visualization):
```
Migration ████████░░░░ 67%  (8/12 services)

  auth          ████████████ done
  users         ████████████ done
  payments      ██████░░░░░░ in progress
  notifications ░░░░░░░░░░░░ not started
```

**User asks:** "Compare these two approaches."

Bad (plain text):
```
Approach A is faster but costs more and has lower quality.
Approach B is slower but cheaper with higher quality.
```

Good (inline visualization):
```
              Speed    Quality   Cost
  Approach A  ▇▇▇▇▇   ▇▇░░░    ▇▇▇▇░
  Approach B  ▇▇░░░   ▇▇▇▇▇    ▇▇░░░
```

**User asks:** "What are the deployment steps?"

Bad (plain text):
```
First you build, then test, then deploy to staging, then deploy to production.
```

Good (inline visualization):
```
╭──────╮    ╭──────╮    ╭─────────╮    ╭────────────╮
│ Build │───→│ Test │───→│ Staging │───→│ Production │
╰──────╯    ╰──────╯    ╰─────────╯    ╰────────────╯
```

### The 4-step process (apply every time)

Before rendering any visualization:

1. **MEANING** — What does this data represent? Growth, comparison, risk, choice, progress?
2. **DATA SHAPE** — What structure? Magnitude, trend, hierarchy, flow, ranking?
3. **ENCODING** — What visual technique? Length (bars), density (shading), connection (lines), position?
4. **COMPOSE** — Combine characters from the palette below. Use the gallery as inspiration, but invent something new when it fits better.

---

## The generative principle

Visualizations are not a catalog to pick from. It's a **framework to invent on the spot**.

### The 4 steps

```
╭─ STEP 0: MEANING ────────────────────────────────────╮
│ What does this data MEAN? What does it represent in   │
│ the real world? What story is it trying to tell?      │
│ Is it about growth, loss, choice, tension,            │
│ progress, comparison, structure, movement?             │
╰───────────────────────────────────────────────────────╯
         │
         ▼
╭─ STEP 1: DATA SHAPE ─────────────────────────────────╮
│ What structure does the data have?                     │
│ (magnitude, comparison, proportion, distribution,      │
│  trend, ranking, relationship, hierarchy, flow,        │
│  temporal, spatial — or a combination)                  │
╰───────────────────────────────────────────────────────╯
         │
         ▼
╭─ STEP 2: ENCODING ───────────────────────────────────╮
│ Which visual trick fits this meaning + shape?         │
│ (length, density, position, connection, nesting,      │
│  braille, shape, repetition)                           │
╰───────────────────────────────────────────────────────╯
         │
         ▼
╭─ STEP 3: COMPOSE / INVENT ───────────────────────────╮
│ Combine encoding + characters from the palette.       │
│ Use known patterns as starting points, but feel free  │
│ to invent something new on the spot.                  │
│ The palette is your toolkit — the rules exist to be   │
│ broken when it serves the meaning better.             │
╰───────────────────────────────────────────────────────╯
```

### Step 0: Meaning — the semantic layer

Before choosing a data shape, ask three questions:

1. **What does this represent in the real world?** — People, money, time, effort, risk, opportunities, relationships, decisions?
2. **What is it trying to say?** — Going well? Going wrong? Need to choose? Is there a pattern?
3. **What should the reader do with it?** — Scan? Decide? Understand? Feel?

The answers determine not just WHICH technique, but HOW that technique looks.

The categories below are **starting points, not an exhaustive list**. Data can also be about trust, scarcity, abundance, complexity, simplicity, urgency, patience, identity, transformation — meaning is infinite.

```
╭─ MEANING → VISUAL METAPHOR (inspiration, not exhaustive) ───╮
│                                                              │
│ GROWTH / PROGRESS                                            │
│ Going up, building, momentum                                 │
│ → Rising lines, increasing fill, ▁▂▃▅▇                      │
│ → Direction: left→right = forward, bottom→top = more         │
│ → Gauges filling up, progress bars growing                   │
│                                                              │
│ DECLINE / LOSS                                               │
│ Decreasing, draining, disappearing                           │
│ → Shrinking bars, decreasing density, █▓▒░                   │
│ → Waterfalls with negative steps                             │
│ → Funnels getting narrower                                   │
│                                                              │
│ TENSION / CONFLICT                                           │
│ Two forces opposing each other, an undecided choice          │
│ → Opposing bars ████│████, before/after diff                 │
│ → Two columns side by side with contrasting values           │
│ → Forks where paths are equally strong                       │
│                                                              │
│ CHOICE / PATHS                                               │
│ Options, routes, alternative futures                         │
│ → Fork diagrams, decision trees                              │
│ → Brackets (elimination), comparison matrices                │
│ → Each path visible with consequences                        │
│                                                              │
│ COMPOSITION / STRUCTURE                                      │
│ Something consists of parts, layers, ingredients             │
│ → Stacked bars, treemaps, nested boxes                       │
│ → The whole is visible, parts recognizable within            │
│                                                              │
│ CONNECTION / COHERENCE                                       │
│ Things belong together, influence each other                 │
│ → Lines between points, overlap (Venn), proximity            │
│ → Correlation matrices, dependency graphs                    │
│ → Closer = stronger relationship                             │
│                                                              │
│ DANGER / RISK                                                │
│ Attention needed, thresholds, urgency                        │
│ → Density increases toward danger: ░▒▓█                      │
│ → Risk matrices, gauges approaching the red zone             │
│ → Visually "heavier" where it gets tense                     │
│                                                              │
│ STATUS / SNAPSHOT                                            │
│ Where are we now? How is it going?                           │
│ → Dashboards, gauge clusters, KPI cards                      │
│ → Everything at a glance: multiple metrics together          │
│ → Sparklines for context (where did we come from?)           │
│                                                              │
│ NARRATIVE / CHRONOLOGY                                       │
│ This happened in this order, there is a story                │
│ → Timelines with events, swim lanes with actors              │
│ → The sequence IS the message                                │
│ → Vertical = chronological, horizontal = duration            │
│                                                              │
│ STRUCTURE / ORGANIZATION                                     │
│ This is how it fits together, this contains that             │
│ → Trees, org charts, treemaps                                │
│ → Nesting shows containment, lines show reporting            │
│                                                              │
│ PROCESS / MOVEMENT                                           │
│ This is how it flows, this leads to that                     │
│ → Flow diagrams, state machines, Sankey                      │
│ → Arrows show direction, split points show decisions         │
│ → Critical paths show where it gets stuck                    │
│                                                              │
│ ...                                                          │
│                                                              │
│ AND WHAT YOU SEE                                             │
│ What meaning do you see that isn't listed above?             │
│ Trust, scarcity, irony, doubt, abundance, simplicity,        │
│ identity, transformation?                                    │
│ → Invent the metaphor. What visual fits what this            │
│   data is trying to say?                                     │
│ → Combine encodings. Break patterns. Surprise.               │
│ → The best visualizations are the unexpected ones.           │
│                                                              │
╰──────────────────────────────────────────────────────────────╯
```

**The difference meaning makes:**

The same data (scores 3, 7, 2, 8) can look completely different:
- As **growth**: `▃▇▂█` (sparkline — the trend matters)
- As **comparison**: `███░░ 3 │ ███████░ 7 │ ██░░░ 2 │ ████████ 8` (bars — who wins?)
- As **risk**: `░░█░` in a box (which is the outlier?)
- As **composition**: `▓▓▓███████▓▓████████` (stacked — part of whole)

### Step 1: Data shapes (11 types)

| Shape | Question | Example |
|-------|----------|---------|
| Magnitude | How much? | Scores, counts, amounts |
| Comparison | A vs B? | Options, alternatives, tools |
| Proportion | Part of whole? | Budgets, percentages, composition |
| Distribution | How spread? | Ranges, frequencies, spread |
| Trend | Rising/falling? | Time series, progress, momentum |
| Ranking | What order? | Top-N, priorities, leaderboards |
| Relationship | How connected? | Dependencies, networks, overlap |
| Hierarchy | What contains what? | Tree structure, organization, nesting |
| Flow | What leads to what? | Processes, state machines, routing |
| Temporal | When? How long? | Events, duration, schedules, cycles |
| Spatial | Where? | Layouts, positions, maps |

### Step 2: Visual encodings (8 types)

| Encoding | Characters | Best for |
|----------|-----------|----------|
| Length | `████████░░░░` | Magnitude, comparison |
| Density | `░▒▓█` | Intensity, heatmaps, risk |
| Position | x,y grid spacing | Scatter, spatial, time |
| Connection | `─│├┤╭╮╰╯→` | Relationships, flow, processes |
| Nesting | `┌─┐ └─┘` | Hierarchy, containment, grouping |
| Braille | `⠀`-`⣿` (256 patterns) | High-resolution plots (2×4 px/char) |
| Shape | `●○◆◇▲▽★☆■□` | Categories, states, markers |
| Repetition | `██████ vs ██` | Direct proportion, counting |

### Step 3: The freedom to invent

The techniques below are **starting points, not constraints**. The character palette + encodings are your toolkit. When no existing pattern fits, **make one up**. Combine encodings. Mix techniques. Surprise.

---

## Decision tree (quick router)

```
What kind of data do you have?
│
├─ Single number
│  └→ Gauge ▕████████░░░░▏ 68%
│
├─ Series of numbers
│  ├─ Over time? → Sparkline ▁▂▃▅▇▅▃
│  ├─ High resolution? → Braille plot ⠑⢄⠀⣀⠔⠊
│  ├─ Frequency? → Histogram ▂▄█▆▃
│  └─ Spread? → Box plot ╷┌──┬──┐╵
│
├─ Comparison
│  ├─ One dimension, >3 items? → Bar chart ████████░░
│  ├─ Multi-dimension? → Comparison matrix ▇▇▇░░
│  ├─ Two states? → Diff ┌BEFORE┐ → ┌AFTER┐
│  └─ Weighted tradeoff? → Radar (ASCII)
│
├─ Part of whole
│  ├─ Categories in one bar? → Stacked bar ▓▓▓████░░░
│  ├─ Funnel/conversion? → Funnel ╭────────╮╰──╯
│  └─ Nested blocks? → Treemap ┌──────┬───┐
│
├─ Ranking
│  └→ Sorted bars (longest on top)
│
├─ Relationships
│  ├─ Tree? → Box-drawing tree ╭─├──╰
│  ├─ Network? → ASCII graph ●──●──●
│  ├─ Transitions? → State machine ╭──╮→╭──╮
│  ├─ Overlap? → Venn ╭─╭─┼─╮─╮
│  └─ Correlation? → Heatmap matrix █▓▒░
│
├─ Flow / process
│  ├─ Linear? → Flow ── → ── → ──
│  ├─ Choice? → Fork ╭── A ╰── B
│  ├─ Cumulative? → Waterfall ████ ░░
│  ├─ Parallel? → Swim lanes ━━●━━━●━━
│  ├─ Splitting? → Sankey ━━━┳━━━━━┗━━
│  └─ Critical path? → Dependency ╭── A ──╮──╰── B ──╯
│
├─ Time
│  ├─ Events? → Timeline ──●──●──●──
│  ├─ Duration/span? → Gantt ░░████░░░░
│  └─ Pattern/cycle? → Calendar heatmap ░▒▓█
│
├─ Spatial
│  └→ ASCII layout / grid map
│
└─ Composite (multiple types)
   ├─ Overview? → Dashboard ┌───┬───┐└───┴───┘
   └─ Per entity? → Data card ┌─ name ─┐
```

---

## Character palette

```
BLOCKS      █ ▉ ▊ ▋ ▌ ▍ ▎ ▏         8 widths (wide→narrow)
SHADES      ░ ▒ ▓ █                   4 densities (light→heavy)
VERTICALS   ▁ ▂ ▃ ▄ ▅ ▆ ▇ █         8 heights (low→high)

BOX LIGHT   ─ │ ┌ ┐ └ ┘ ├ ┤ ┬ ┴ ┼
BOX ROUND   ╭ ╮ ╰ ╯
BOX HEAVY   ━ ┃ ┏ ┓ ┗ ┛ ┣ ┫ ┳ ┻ ╋
BOX DOUBLE  ═ ║ ╔ ╗ ╚ ╝ ╠ ╣ ╦ ╩ ╬

ARROWS      → ← ↑ ↓ ↔ ↕ ⇒ ⇐ ⇑ ⇓ ➜ ▶ ◀ ▲ ▼
SHAPES      ● ○ ◉ ◎ ◆ ◇ ■ □ ▪ ▫ ★ ☆
DOTS        · • ∙ ‥ … ⋯
DIAGONALS   ╱ ╲ ╳
TICKS       ✓ ✗ ✕ ‣ ◦ ▸ ▹ ► ◄
BRAILLE     ⠀⠁⠂⠃⠄...⣾⣿              256 patterns (2×4 px per char)
PROGRESS    ▕ ▏                        thin bookends for gauges
```

---

## Gallery — inspiration and starting points

The examples below are **inspiration, not templates**. Use them as starting points and adapt freely. Combine techniques. Change proportions. Add elements.

### Magnitude

**Gauge / meter** — single value on a scale
```
CPU ▕██████████████░░░░░░▏ 68%    MEM ▕████████████████░░░░▏ 82%
DSK ▕███░░░░░░░░░░░░░░░░▏ 15%    NET ▕█████████░░░░░░░░░░░▏ 45%
```

**Progress bar** — steps, tasks, completion
```
████████░░░░ 67%  or  ████████████ ✓ complete
```

### Comparison

**Bar chart** — single dimension, >3 items
```
Research ████████░░ 8
Build    █████░░░░░ 5
Design   ███░░░░░░░ 3
```

**Comparison matrix** — multiple dimensions at once
```
                Speed  Quality  Cost   DX
┌────────────┬───────┬────────┬──────┬──────┐
│ Approach A │ ▇▇▇▇▇ │ ▇▇▇░░  │ ▇▇░░░│ ▇▇▇▇░│
│ Approach B │ ▇▇▇░░ │ ▇▇▇▇▇  │ ▇░░░░│ ▇▇▇▇▇│
│ Approach C │ ▇▇░░░ │ ▇▇▇▇░  │ ▇▇▇▇▇│ ▇▇▇░░│
└────────────┴───────┴────────┴──────┴──────┘
```

**Diff / before-after** — comparing two states
```
       BEFORE                AFTER
  ┌──────────────┐    ┌──────────────┐
  │ Response: 3s │ →  │ Response: 0.4s│
  │ Errors: 12%  │    │ Errors: 0.3% │
  │ ░░▒▒▓▓██████ │    │ ██████░░░░░░ │
  └──────────────┘    └──────────────┘
```

**Radar** — weighted tradeoff (ASCII approximation)
```
          Speed
            ▲
       4 ╱─────╲
      ╱ ╱       ╲ ╲
DX ◄─── ●         ●───► Quality
      ╲ ╲       ╱ ╱
       2 ╲─────╱
            ▼
           Cost
```

### Proportion

**Stacked bar** — multiple categories in one bar
```
Alpha  ▓▓▓▓▓▓████░░░░░░ 40% dev │ 27% test │ 33% docs
Beta   ▓▓▓▓▓▓▓▓▓▓██░░░░ 63% dev │ 13% test │ 25% docs
       ▓ dev  █ test  ░ docs
```

**Funnel** — conversion, narrowing
```
    ╭──────────────────────────────╮
    │    1200 visitors             │
    ╰──────────┬───────────────────╯
        ╭──────┴──────────────╮
        │  340 readers (28%)  │
        ╰───────┬─────────────╯
           ╭────┴────────╮
           │  45 try (13%)  │
           ╰────┬────────╯
              ╭─┴──────╮
              │ 8 share │
              ╰────────╯
```

**Treemap** — proportional nested breakdown
```
┌──────────────────────┬───────────┐
│                      │           │
│    TypeScript 45%    │ React 25% │
│                      │           │
│                      ├─────┬─────┤
│                      │CSS  │Other│
│                      │15%  │ 15% │
└──────────────────────┴─────┴─────┘
```

### Distribution

**Box plot** — spread summarized
```
Response time (ms):
          ╷   ┌──┬────┐          ╷
──────────┤   │  │    │          ├──────
          ╵   └──┴────┘          ╵
         10   25 50   75        150
              ◄─ IQR ─►
```

**Vertical histogram** — frequency distribution
```
     █
  █  █
  █  █  ▄
▂ █  █  █
█ █  █  █ ▁
1 2  3  4 5   ← score
```

### Trend

**Sparkline** — inline trend next to numbers
```
▁▂▃▅▇▅▃▂▁   (8 levels: ▁▂▃▄▅▆▇█)
```

**Braille plot** — high-resolution trend (2×4 px per char)
```
     10 ⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣀⠔⠊
      8 ⡇⠀⠀⠀⠀⠀⠀⠀⣀⠔⠊⠁
      6 ⡇⠀⠀⠀⠀⣀⠔⠊⠁
      4 ⡇⠀⣀⠔⠊⠁
      2 ⣇⠔⠊⠁
      0 ⠓⠤⠤⠤⠤⠤⠤⠤⠤⠤⠤⠤⠤⠤
        0  2  4  6  8  10 12
```

**Waterfall** — cumulative effect of changes
```
Revenue      ████████████████████  +200k
  Hosting    ████████████████ ░░░░  -40k
  Team       ████████████ ░░░░░░░░  -80k
  Marketing  ██████████ ░░░░░░░░░░  -20k
  ─────────────────────────────────
  Net        ██████████             60k
```

### Ranking

**Sorted bars** — order is the message
```
#1 Homepage  ████████████████████ 847
#2 Blog      ████████████░░░░░░░░ 512
#3 LinkedIn  ██████░░░░░░░░░░░░░░ 289
#4 Direct    ███░░░░░░░░░░░░░░░░░ 134
```

### Relationships

**Box-drawing tree** — hierarchy, structure
```
╭─ Main question
├── Sub-question 1
│   ├── Detail A
│   └── Detail B
├── Sub-question 2
╰── Conclusion
```

**State machine** — transitions between states
```
╭───────╮  login   ╭──────────╮  verify  ╭──────────╮
│ Anon  │─────────→│ Pending  │─────────→│ Active   │
╰───┬───╯          ╰─────┬────╯          ╰────┬─────╯
    │                     │ timeout            │ ban
    │ expire              ▼                    ▼
    ◄─────────────╭──────────╮          ╭──────────╮
                  │ Expired  │          │ Blocked  │
                  ╰──────────╯          ╰──────────╯
```

**Venn diagram** — overlap
```
     ╭──────────╮
     │  Design   │
     │    ╭──────┼──────╮
     │    │ HERE │      │
     ╰────┼──────╯  Dev │
          │             │
          ╰─────────────╯
```

**Correlation matrix** — strength of relationships
```
          Speed  Quality  Cost   UX
Speed      █      ▒       ▓     ░
Quality    ▒      █       ░     ▓
Cost       ▓      ░       █     ▒
UX         ░      ▓       ▒     █
█ strong  ▓ moderate  ▒ weak  ░ none
```

**Org chart** — top-down hierarchy
```
                  ╭──────────╮
                  │ Strategy  │
                  ╰─────┬────╯
          ┌─────────────┼─────────────┐
     ╭────┴────╮   ╭────┴────╮   ╭────┴────╮
     │ Content │   │Community│   │  Tech   │
     ╰────┬────╯   ╰────┬────╯   ╰─────────╯
     ┌────┴────┐   ┌────┴────┐
   Guides  Blog  Events  Forum
```

**Bracket / tournament** — elimination
```
  Option A ────┐
               ├── Option A ──┐
  Option B ────┘              │
                              ├── Option A (winner)
  Option C ────┐              │
               ├── Option D ──┘
  Option D ────┘
```

### Flow / process

**Flow diagram** — linear process
```
╭──────╮    ╭──────╮    ╭──────╮    ╭──────╮
│ Plan │───→│Build │───→│ Test │───→│Deploy│
╰──────╯    ╰──────╯    ╰──────╯    ╰──────╯
```

**Fork diagram** — choice point (2 branches)
```
           ╭── Branch A: Ship the MVP
Choice ────┤
           ╰── Branch B: Research more
```

**Fork diagram** — choice point (3+ branches, centered label)
```
              ╭── A: Monolith
              │      Simple, fast to ship
              │
**Decision** ─┼── B: Microservices
              │      Complex, scales better
              │
              ╰── C: Hybrid
                     Best of both, harder to maintain
```

**Fork diagram** — choice point (3+ branches, top-down stem)
```
Choice ─┬── A: Short description
        │      Detail line 1
        │
        ├── B: Short description
        │      Detail line 1
        │
        └── C: Short description
               Detail line 1
```

Use centered (`┼`) when the label needs visual weight next to heavier branches.
Use top-down (`┬├└`) when options are equally weighted.

**Sankey / split-flow** — distribution of flows
```
Visitors ━━━━━━━━━━━━━━┳━━━━━━━━━━━ Homepage (55%)
                        ┣━━━━━━ Blog (30%)
                        ┗━━ Direct (15%)
```

**Swim lanes** — parallel processes
```
Alice ──●━━━━━━━●──────────●━━━━━━●──
Bob   ──────────●━━━●──────────●━━━━●─
Carol ──────●━━━━━━━━━━●───────────●──
         Feb     Mar      Apr     May
         ●=start ━=active ──=wait
```

**Dependency / critical path** — dependencies with bottleneck
```
  ╭── A (2d) ──╮
──┤            ├── D (1d) ──╮
  ╰── B (3d) ──╯            ├── F (2d) ──→ DONE
       │                     │
       ╰── C (1d) ── E (4d) ╯
                     ━━━━━━━━
                     ^ critical path
```

### Temporal

**Timeline** — events on an axis
```
2022 ──●── Project started
       │
2023 ──●── Beta launch
       │   ├── 500 users
       │   └── first paying customer
       │
2024 ──●── V2 released
  Q1   │   ├── API launched
       ●── Conference talk
  Q3   │   └── 10k users
       │
2025 ──◯── Enterprise tier (projected)
```

**Calendar heatmap** — activity per day (GitHub-style)
```
          Jan        Feb        Mar
    Mo ░░▒▒░░▓▓██░░▒▒▓▓░░░░██▓▓▒▒░░
    Tu ▒▒░░▓▓██▒▒░░▒▒██▓▓░░▒▒▓▓██░░
    We ░░▒▒▒▒░░▓▓▒▒░░░░▓▓██▒▒░░░░▓▓
    Th ▓▓██░░▒▒░░▓▓▒▒░░▒▒▓▓░░▒▒░░██
    Fr ░░▒▒▓▓░░▒▒░░▓▓██░░░░▒▒▓▓▒▒░░
       └──── activity per day ────┘
```

**Pattern / rhythm grid** — activity per category over time
```
Session activity per hour:
        09 10 11 12 13 14 15 16 17
  Code  ░░ ▓▓ ██ ██ ░░ ▓▓ ██ ▓▓ ░░
  Chat  ▓▓ ░░ ░░ ▒▒ ██ ░░ ░░ ░░ ▒▒
  Think ██ ▒▒ ░░ ░░ ▓▓ ▓▓ ░░ ▒▒ ██
```

### Risk / intensity

**Risk matrix** — two dimensions with intensity shading
```
        ░ low  ▒ medium  ▓ high  █ critical
     ┌─────┬─────┬─────┬─────┐
  5  │  ▒  │  ▓  │  █  │  █  │  Impact
  3  │  ░  │  ▒  │  ▓  │  █  │    ↑
  1  │  ░  │  ░  │  ▒  │  ▓  │
     └─────┴─────┴─────┴─────┘
       1     3     5     7
            Likelihood →
```

**Heatmap** — intensity across dimensions
```
Mo ░░▒▒▓▓██   (4 levels: ░▒▓█)
Tu ▒▒▓▓████
We ░░░░▒▒▓▓
Th ▓▓████████
```

### Composite

#### Card alignment — making closed cards reliable

LLMs don't count characters exactly. The right border `│` can shift per line. Closed cards look better than open ones, so use this strategy to make them reliable:

**Strategy: fixed width, space padding**

1. **Choose a fixed width** — count the longest content line, round up (e.g., 40 chars between borders)
2. **Build the border first** — `┌` + N×`─` + `┐` as anchor
3. **Pad every line** — content + spaces up to the `│`
4. **Keep cards narrow** — max ~45 chars wide. Narrower = more reliable
5. **Avoid wide cards with highly varying line lengths**

**Summary card** — compact overview
```
┌─ TITLE ─────────────────────┐
│  • bullet 1                 │
│  • bullet 2                 │
│  ████████░░ 80% complete    │
└─────────────────────────────┘
```

**Card with sections** — separation via `├───┤`
```
┌─ Elm Street 42 ────────────┐
│ Price    €469k  ████████░░  │
│ Lot      398m²  █████████░  │
│ Living   103m²  █████░░░░░  │
│ Built    1949   ▒▒▒▒▒▒▒▒░  │
├─────────────────────────────┤
│ Feel:    ████░░░░░░ unsure  │
│ Lot:     ████████░░ draws   │
│ Area:    ██░░░░░░░░ resists │
└─────────────────────────────┘
```

**KPI dashboard** — multiple metrics
```
┌─ WEEK 11 ──────────────────────┐
│                                 │
│ Visitors   1,247 ▲12% ████████░░│
│ Conversion 3.4%  ▼0.2 ███░░░░░░│
│ Rating     7.2   ▲0.4 ████████░░│
│                                 │
├── Pages read ──────────────────┤
│ Getting started ████████████ 82%│
│ Quick reference ██████████░ 68% │
│ Deep dive       ██████░░░░░ 44% │
└─────────────────────────────────┘
```

**Double-line card** — for conclusions and actions (use sparingly)
```
╔═ CONCLUSION ════════════════╗
║  The core in 1-2 sentences. ║
║  Action: do X, then Y.     ║
╚═════════════════════════════╝
```

**Line header** — for grouping without a box (no alignment needed)
```
── SECTION TITLE ──────────────────────

  Content here, free from borders.
  Can be as wide as needed.
```

The line header is the safest alternative when you don't need a container but want visual structure.

### Scatter / high resolution

**Braille scatter** — 2D points (high resolution)
```
     10 ⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣀⠔⠊
      8 ⡇⠀⠀⠀⠀⠀⠀⠀⣀⠔⠊⠁
      6 ⡇⠀⠀⠀⠀⣀⠔⠊⠁
      4 ⡇⠀⣀⠔⠊⠁            ← linear
      2 ⣇⠔⠊⠁
      0 ⠓⠤⠤⠤⠤⠤⠤⠤⠤⠤⠤⠤⠤⠤
        0  2  4  6  8  10 12
```
