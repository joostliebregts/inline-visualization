# Inline visualization

I use Claude Code for pretty much everything — brainstorming, writing, working through ideas, building things. And at some point I started wondering: what kind of visuals can you actually do inside a terminal? Because the default is walls of text, and sometimes you just need to *see* things differently to think about them differently.

I did a bit of searching, didn't really find anything, so I just started trying stuff. Unicode has all these block characters, box-drawing characters, braille patterns — and they're already right there in your monospace font. No libraries needed.

What came out of weeks of iteration is something I didn't expect. It started as "how do I make charts in a terminal" and turned into something closer to: **how do you encounter something alive and translate it into form?**

## What it does

You drop [`REFERENCE.md`](REFERENCE.md) into your `CLAUDE.md` or system prompt, and the AI starts communicating differently. Instead of `Score: 7/10` you get `Score ▕███████░░░▏ 7/10`. Instead of a list of options you get a fork diagram. Instead of a paragraph explaining a decline you get:

```
Q1  ████████████        $120K
Q2  ████████             $80K
Q3  ██████████████      $140K
Q4  ████████████████    $160K

         ╰── What happened here?
```

Fourteen words instead of a paragraph. The silence says more than the explanation would.

## The approach

The interesting discovery was that the trick isn't in the characters — it's in asking what the data *means* first. The framework has three steps, but really it's one question asked three ways:

**Step 0: Write the first sentence.** Before any technique, describe in one sentence what this thing is *doing*. Use a verb. Use a metaphor. "This data is a herd scattering." That sentence becomes your compass — everything that follows serves it.

**Step 1: The verb picks the shape.** "Scattering" → SCATTER shape (positions in 2D). "Eroding" → EROSION shape (loss as emptiness). The verb *generates* the form. It's not a lookup table.

**Step 2: Choose an encoding, with effort.** The same shape can be rendered as blocks `████░░`, shades `░▒▓█`, curves `╭╮╰╯`, symbols `●○◆`, or patterns `■□■□□■`. Pick one that's *different from last time*. And consider the weight of the delivery — an alarm and a gentle observation need different effort even if the data is the same.

### What changed since V1

The first version had a flat scoring table — 22 techniques rated on 5 dimensions. It worked, but the AI kept picking the same 14 techniques regardless of context. The scoring table was a convergence machine.

V2 replaced the table with a generative architecture: **verb → shape → encoding**. Instead of scoring fixed techniques, you compose them from primitives. 9 shapes times 7 encodings = 63 possible techniques from the same building blocks.

V2.1 (current) broadened the scope. The framework isn't just for data anymore — it's for anything that can be encountered: a user experience, a group dynamic, a feeling, a material. It added:

- **Effort** — not *what* you show but *how*. Light and drifting vs. heavy and urgent. From Laban dance notation, surprisingly applicable to text.
- **Silence** as an encoding — gaps, abrupt ends, trailing ellipses. What you don't say is a form too.
- **Four primitives** beneath everything: compare, position, density, rhythm. These aren't visual operations — they're how anything alive relates to its environment.
- **An interpretant check** — "would someone without my context understand this?" If no, the visualization fails.

## Some examples

**Sparkwords** — micro-visualizations inside prose
```
Revenue is up ▲12%, while margin █▓▒░ shrinks and morale ▁▃▅▇ climbs.
```

**Rhythm strip** — pattern encoding (new in V2)
```
Deploy days:  ■□■□■□□□■■□■□□□□■■■□□□□■□□□■□□
              regular    burst    crunch   recovery
```

**Constellation map** — 2D scatter with relationships (new in V2)
```
  depth
    │         ◆ Sara
    │        ╱
    │   ● Jan        ◆ Ahmed
    │    ╲          ╱
    │     ● Eva ── ◆ Lisa
    │
    │  ○ Tom
    └──────────────────── experience
  ◆ senior  ● mid  ○ junior  ─ mentorship
```

**Effort dial** — same data, different delivery (new in V2.1)
```
light + sustained:    ·  ·  ··  ···  ····    something drifting...

strong + quick:       MORALE: 8.1 ━━━┃▼60%━━━ 3.2
                      This is not a trend. This is a crisis.

light + quick:        morale 8→3  ↓60% — hm.
```

**Counterpoint** — same data, two readings (new in V2)
```
As magnitude (what):          As momentum (how):
Q1  ████████████████  $82K    Q1  ─────────────── baseline
Q2  ██████████████████ $91K   Q2  ──────────╮ ▲+11%
Q3  ████████████  $63K        Q3         ╭──╯ ▼-31% cliff
Q4  ████████████████████ $104K Q4 ───────╯ ▲+65% recovery
```

**Silence** — what you don't show (new in V2.1)
```
Code coverage over 6 months:

Jan  ████████████████████  98%  pristine
Feb  ███████████████████░  95%
Mar  ██████████████████░░  90%
Apr  ████████████████░░░░  82%  ← refactor skipped
May  █████████████░░░░░░░  68%
Jun  █████████░░░░░░░░░░░  47%  ← crisis

The erosion tells the story.
```

## Try it yourself

Copy [`REFERENCE.md`](REFERENCE.md) into your `CLAUDE.md` or system prompt. That's it — no dependencies, no build step. Should work with any LLM that supports Unicode output, not just Claude.

The reference file is self-contained: the four prohibitions, the visual grammar, the encoding table, thinking shapes, sparkwords, composition operators, and the full character palette. 242 lines.

If you improve on this or take it in a different direction, I'd love to see it.

## The deeper thing

I spent way more time on this than I expected. Ran evaluation suites, creative exploration sessions, even a four-agent council debate about technique selection. What kept surprising me was that the framework works beyond data.

When you write "this interface is a door that hides its handle" and then ask "what shape does that take?" — you end up thinking about UX differently. When you write "this group is a tide turning" — you see the facilitation moment differently. The verb-first approach isn't a visualization technique. It's a way of paying attention.

I started calling it an "encounter protocol" internally. Not sure if that name sticks. The point is: the same question — *what is this thing doing?* — works everywhere. And asking it before you start building or analyzing or visualizing makes the result more alive.

The map is not the territory. But a good map makes you want to walk.

## Version history

- **V1** (March 2026) — Flat scoring table, 22 techniques, 750 lines. Worked but converged on same ~14 techniques.
- **V1.1** (March 16) — "Verboden" approach. Three prohibitions replaced instructions. 156 lines, same quality as 750.
- **V2** (March 17) — Visual Grammar + Shape-Encoding Split. Verb → shape → encoding. 9 new techniques. 188 lines.
- **V2.1** (March 17) — Encounter protocol recognition. Effort, silence, four primitives, interpretant check. 242 lines.

## Built with

Built together with [Claude Code](https://claude.ai/code) — through a process that was itself an encounter-to-form practice. The framework shaped how we worked on the framework.
