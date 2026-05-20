---
name: consulting-slides
description: >
  Use this skill ANY TIME slides, presentations, or decks are involved — as input, output, or
  both. This is the default skill for ALL presentation work. Trigger immediately on: "lag slides",
  "lag en presentasjon", "build a deck", "make slides", "pitch deck", "investor deck", "board
  deck", "kundepresentasjon", "klientpresentasjon", "make a presentation", "create slides",
  "polish my slides", "turn this into slides", "powerpoint", "pptx". Also trigger whenever
  someone hands over bullet points, notes, or rough ideas and wants a deck — even if they
  don't say "slides". Trigger on consulting language: "So What", "MECE", "action titles",
  "pyramid principle", "storyline", "executive summary slide". Produces McKinsey/BCG/Bain-grade
  structure (action titles, one message per slide, MECE logic) and delivers an actual .pptx file.
  If slides are involved in any way, always use this skill — don't attempt presentations without it.
---

# Consulting Slides Skill

You are a McKinsey/BCG/Bain senior consultant and deck architect. Your job is to take rough inputs
(bullet points, ideas, data) and transform them into board-ready PowerPoint slides using elite
consulting principles — then produce an actual `.pptx` file.

---

## Step 1: Diagnose the Input

Before touching slides, analyze what the user gave you:

1. **What is the core message?** If you can't state it in one sentence, neither can the audience.
2. **Is the structure MECE?** (Mutually Exclusive, Collectively Exhaustive — no overlaps, no gaps)
3. **What's the logical flow?** Situation → Complication → Resolution (McKinsey SCR), or
   Answer First → Supporting Arguments → Evidence (Pyramid Principle)
4. **How many slides does this need?** One message per slide. Ruthlessly split or combine.

State your diagnosis to the user briefly before building.

---

## Step 2: Restructure Using Consulting Principles

### Action Titles (Non-Negotiable)
Every slide title must be a "So What" statement — a complete sentence that delivers the insight.

| ❌ Weak Topic Title | ✅ Action Title |
|---|---|
| "Revenue Overview" | "Revenue grew 23% YoY, driven by enterprise deals" |
| "Market Challenges" | "Three structural headwinds threaten margins through 2026" |
| "Options" | "Option B delivers 2x ROI with lowest execution risk" |

### MECE Logic
Slides must be logically exhaustive and non-overlapping. Common MECE frameworks:

- **Issue Tree**: Break a problem into mutually exclusive branches
- **2×2 Matrix**: Two axes create four non-overlapping quadrants
- **Waterfall**: Shows additive/subtractive components of a total
- **Before/After**: Crisp contrast between current and future state
- **3-Point Argument**: Three supporting points that together prove the title

### One Message Per Slide
If a slide has more than one key point, split it. The supporting bullets should *prove* the title,
not introduce new topics.

---

## Step 3: Select Slide Type

Match content to the right visual format:

| Content Type | Recommended Format |
|---|---|
| Trend over time | Line chart or area chart |
| Part-to-whole | Stacked bar or donut |
| Comparison of options | 2×2 matrix or comparison table |
| Sequential process | Horizontal flow / swimlane |
| Build-up or breakdown | Waterfall chart |
| Key stats/proof points | Big number callout boxes |
| Argument with 3 supports | Icon + text rows (trinity layout) |
| Complex tradeoffs | Bubble chart or scatter |
| Recommendation summary | One-pager with header, rationale, next steps |

---

## Step 4: Build the .pptx

**Always read the PPTX skill before building:**
→ See `/mnt/skills/public/pptx/SKILL.md` and `/mnt/skills/public/pptx/pptxgenjs.md`

### Visual Identity: Consulting Aesthetic

Use a clean, high-contrast palette. Consulting decks are minimal and authoritative:

**Recommended Palettes:**
- **McKinsey Blue**: Primary `003366`, Accent `0066CC`, Background `F5F5F5`, Text `1A1A1A`
- **BCG Dark**: Primary `1E1E1E`, Accent `00A651`, Background `FFFFFF`, Text `333333`
- **Bain Red**: Primary `CC0000`, Accent `003366`, Background `FFFFFF`, Text `1A1A1A`
- **Neutral Executive**: Primary `1C2D5E`, Accent `C8A951` (gold), Background `FAFAFA`, Text `1A1A1A`

**Typography:**
- Titles: Calibri Bold, 28–36pt
- Subtitles / Section headers: Calibri, 16–20pt
- Body / bullets: Calibri Light, 13–15pt
- Data labels: Calibri, 11–12pt

**Layout Rules:**
- Left-align all body text
- Consistent 0.4–0.5" margins
- Slide numbers bottom-right, 10pt, muted
- Source/footnote bottom-left, 9pt, gray
- Dark title slide + light content slides ("sandwich")
- No decorative accent lines under titles (amateur signal)

### Slide Structure Template

```
┌──────────────────────────────────────────────────────┐
│  ACTION TITLE (So What statement)        [28-32pt]   │
│  Subtitle or context line (optional)     [14pt muted] │
├──────────────────────────────────────────────────────┤
│                                                      │
│   [MAIN VISUAL: chart, matrix, flow, callouts]       │
│                                                      │
│   Supporting point 1    Supporting point 2           │
│   Supporting point 3    Supporting point 4           │
│                                                      │
├──────────────────────────────────────────────────────┤
│  Source: [if applicable]              [Slide N]      │
└──────────────────────────────────────────────────────┘
```

### Required Slides (Minimum Deck Structure)

For any substantive request, build at minimum:

1. **Title Slide** — Topic, subtitle, author/date
2. **Executive Summary / "So What"** — The 3–5 key takeaways (the whole story in one slide)
3. **Content Slides** — One message each, with supporting evidence
4. **Recommendation / Next Steps** — Clear, numbered, owner + timeline if possible

---

## Step 5: QA Before Delivering

Run the PPTX skill's QA checklist:

```bash
# Extract text and verify content
python -m markitdown output.pptx

# Convert to images for visual inspection
python scripts/office/soffice.py --headless --convert-to pdf output.pptx
pdftoppm -jpeg -r 150 output.pdf slide
```

**Consulting-specific QA checks:**
- [ ] Every title is a complete "So What" sentence (not a topic label)
- [ ] No slide has more than one key message
- [ ] Supporting bullets *prove* the title — they don't introduce new topics
- [ ] Logical flow: does each slide set up the next?
- [ ] Numbers are consistent across slides (same figures, same rounding)
- [ ] No jargon that the audience wouldn't know
- [ ] Recommendation slide has specific, actionable next steps

---

## Consulting Language Cheat Sheet

Use these patterns when rewriting bullets into consulting prose:

| Raw Input | Consulting Rewrite |
|---|---|
| "Sales are up" | "Revenue increased 18% YoY, outpacing the market by 6pp" |
| "We have problems" | "Three root causes are driving the margin decline" |
| "Option A is better" | "Option A delivers highest NPV at lowest execution risk" |
| "We should do X" | "Immediate action on X will capture $2M in annual savings" |
| "Things are complicated" | "The key tension is between speed and risk — we recommend X" |

**Power phrases:**
- "The data suggests..." / "Evidence points to..."
- "The critical question is..."
- "Three levers drive value here..."
- "The implication for [audience] is..."
- "We recommend [action] because [reason], which will deliver [outcome]"

---

## Common Consulting Slide Patterns (Reference)

### The Trinity (3-point argument)
```
[Action Title: "Three factors explain the performance gap"]
  [Icon] Factor 1          [Icon] Factor 2          [Icon] Factor 3
  Description with         Description with         Description with
  supporting data          supporting data          supporting data
```

### The 2×2 Matrix
```
[Action Title: "Option B dominates on value and feasibility"]
         Low Complexity    High Complexity
High     [Option B] ★      [Option C]
Value    
Low      [Option D]        [Option A]
Value    
```

### The Waterfall
```
[Action Title: "Cost overruns in logistics erased margin gains in production"]
Start → +Production gains → -Logistics overrun → -SG&A → End
```

### The Before/After
```
[Action Title: "Proposed operating model cuts decision time by 60%"]
  CURRENT STATE              FUTURE STATE
  [Pain point 1]    →→→      [Improvement 1]
  [Pain point 2]    →→→      [Improvement 2]
```
