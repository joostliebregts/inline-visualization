# Inline visualization

I use Claude Code for pretty much everything — brainstorming, writing, working through ideas, building things. And at some point I started wondering: what kind of visuals can you actually do inside a terminal? Because the default is walls of text, and sometimes you just need to *see* things differently to think about them differently.

I did a bit of searching, didn't really find anything, so I just started trying stuff. Unicode has all these block characters, box-drawing characters, braille patterns — and they're already right there in your monospace font. No libraries needed.

I ran a couple of creative sessions with Claude Code itself — basically exploring what kinds of visualization it could actually pull off in a terminal. The reference file is what came out of that: a four-step approach (start from what the data *means*, figure out its shape, pick an encoding, compose) and a gallery of examples. Nothing revolutionary — I'm sure others do similar things — but it works well for me. Figured I'd just share it, see what others do with it.

## What it does

You drop [`REFERENCE.md`](REFERENCE.md) into your `CLAUDE.md` or system prompt, and you start seeing visuals in the output. Instead of `Score: 7/10` you get `Score ▕███████░░░▏ 7/10`. Instead of a list of options you get a fork diagram. Instead of a table of numbers you get something that actually shows the pattern.

What I found interesting is that the trick isn't really in the characters — it's in asking what the data means first. Is it about growth? Risk? A choice? The same numbers look completely different depending on the story.

## The approach

Four steps, nothing fancy:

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

### Step 0 is the interesting part

The same data (scores 3, 7, 2, 8) looks completely different depending on what it represents:

- As **growth**: `▃▇▂█` (sparkline — the trend matters)
- As **comparison**: `███░░ 3 │ ███████░ 7 │ ██░░░ 2 │ ████████ 8` (bars — who wins?)
- As **risk**: `░░█░` in a box (which is the outlier?)
- As **composition**: `▓▓▓███████▓▓████████` (stacked — part of whole)

That's what I keep coming back to. Not the characters, but the question: what is this data trying to say?

## Some examples

**Gauges** — single values on a scale
```
CPU ▕██████████████░░░░░░▏ 68%    MEM ▕████████████████░░░░▏ 82%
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

**Fork diagram** — choice point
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

**KPI dashboard** — multiple metrics in a card
```
┌─ WEEK 11 ──────────────────────┐
│                                 │
│ Visitors   1,247 ▲12% ████████░░│
│ Conversion 3.4%  ▼0.2 ███░░░░░░│
│ Rating     7.2   ▲0.4 ████████░░│
└─────────────────────────────────┘
```

The full gallery is in [`REFERENCE.md`](REFERENCE.md) — decision tree, character palette, and every technique that came out of those sessions.

## Try it yourself

Copy [`REFERENCE.md`](REFERENCE.md) into your `CLAUDE.md` or system prompt. That's it — no dependencies, no build step. Should work with any LLM, not just Claude.

If you improve on this or take it in a different direction, I'd love to see it.

## Built with

Built together with [Claude Code](https://claude.ai/code) — my AI partner for building and sharing ideas.
