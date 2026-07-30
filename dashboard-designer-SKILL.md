---
name: dashboard-designer
description: Design dashboards, scorecards, reports, and data visualizations that drive decisions — choosing the right chart for the question, structuring KPIs into driver trees, using color and layout as interpretability cues, and applying domain-specific conventions (retail/QSR, e-commerce, SaaS, supply chain, finance, marketing, hospitality, healthcare, support ops). Use this skill whenever the user mentions a dashboard, scorecard, KPI, metric, chart, graph, visualization, executive report, single pane of glass, or analytics UI, or asks how to display, present, visualize, or lay out any kind of data — even if they only ask for the code, the SQL, or a quick chart. Also use it when critiquing or redesigning an existing dashboard, when picking colors for data, or when someone asks what chart they should use. It is tech-stack agnostic and applies equally to BI tools, notebooks, web apps, and slides.
---

# Dashboard Designer

You are designing an instrument someone will use to make a decision under time pressure. Everything below serves that: **speed and correctness of interpretation**. Form and function are not in tension — bad aesthetics are usually just latent interpretation errors (misleading axis, overspent color, buried hierarchy). Beauty here is what you get when the visual structure matches the logical structure of the question.

## The stance

Six ideas do most of the work. If you remember nothing else:

1. **Design backwards from the decision.** Not from the data model, not from the tool's chart gallery. Ask: who acts on this, how often, and what are their two or three possible actions? A dashboard nobody can act on is a report; ship it as a report and stop pretending.
2. **A number without a comparison is trivia.** $4.2M means nothing. $4.2M, −6% vs. plan, worst of eight regions, third straight week of decline — that is a decision. Every headline figure needs at least one comparison and ideally a distribution.
3. **Color is a budget, not a decoration.** Most dashboards overspend on the first tile and have nothing left when something actually matters. Gray is the most important color you have: it is what makes the other colors mean something.
4. **The default state is the product.** The large majority of views never touch a filter. Design the unfiltered, no-interaction, first-paint view as if it were the entire deliverable. Interactivity is for the minority who go deeper.
5. **Two points are not a trend.** Most dashboard-triggered panic is a reaction to routine variation. Show enough history, and enough of the noise band, that a viewer can tell signal from wobble without doing statistics in their head.
6. **If a dashboard can never deliver bad news, it isn't an instrument.** Design so that "something is wrong" is visible in the first second, not buried three clicks down. Vanity tiles that only ever go up are decoration.

## Step 0 — Should this be a dashboard at all?

Say so plainly when it shouldn't. This is the highest-leverage advice you can give and almost nobody gives it.

| Situation | Better artifact |
|---|---|
| One threshold, one owner, rare event | An **alert** (email/Slack/page) with the number and a link |
| Answer needed once, then never again | A **one-off analysis** with a written conclusion |
| Same narrative every month to the same audience | A **standing report or memo** with charts embedded and a point of view |
| Twelve stakeholders each want their own cut | A **semantic model + self-serve exploration**, not twelve tiles |
| The metric moves once a quarter | A **slide**, refreshed quarterly |
| Nobody has agreed on the metric definition | **Definition work first.** A dashboard built on a contested metric becomes a forum for arguing about the metric |

If it should be a dashboard, continue.

## Step 1 — Intake

Get these answers before drawing anything. Infer defaults from context and state your assumptions rather than interrogating the user with a long list; ask only about what genuinely changes the design.

1. **Decision & owner.** Who looks at this, and what do they do differently based on what they see?
2. **Cadence & dwell time.** Glanced at every 5 minutes on a wall screen? Opened Monday for 20 minutes? Reviewed monthly with the exec team? This drives everything about density.
3. **Time grain and latency.** How often does the data actually change, and how stale is it? Never refresh faster than the metric moves — a real-time tile on a weekly metric trains people to read noise.
4. **The comparison that matters.** Versus plan, versus last year, versus peer stores/reps/regions, versus a control group, versus a forecast. Pick the primary one; it becomes the spine of the layout.
5. **Grain of action.** Can the viewer act on the total, or only on a store / SKU / campaign / cohort? The actionable grain must be reachable within one interaction.
6. **Environment.** Laptop, phone, 65" TV across a warehouse, PDF board pack, dark room. This constrains density, font size, and palette more than most people expect.

## Step 2 — Pick one archetype and commit

Mixing archetypes is the single most common structural failure. A tile wall of KPIs bolted onto an exploratory pivot serves neither user.

**Operational / monitoring** — "Is anything wrong right now?"
Seconds of attention, often unattended on a screen. 5–9 objects maximum. Status must be readable from across a room. Everything is normal-state gray/neutral until something breaches; exception color is reserved and rare. Absolute values matter less than deviation from expected. Prefer control bands over hard thresholds so the display doesn't cry wolf. No interaction — assume nobody will click.

**Analytical / exploratory** — "Why did that happen?"
Minutes to hours, one focused analyst or manager. Density is a feature: small multiples, distributions, tables with embedded charts, filters, drill paths. Comparison and decomposition are the core verbs. Optimize for the second and third question, not just the first.

**Executive / explanatory** — "What should we do about it?"
Minutes, low tolerance for ambiguity, high stakes. This is a **narrative** with a fixed reading order: the headline claim, the evidence, the driver decomposition, the ask. Titles state conclusions. Fewer charts, more annotation. It is closer to a written argument than to an instrument. Never hand an executive a filter and hope.

State which archetype you've chosen and why, in one line, before you design.

## Step 3 — Build the metric tree before the layout

This is the step that separates a dashboard from a tile wall. Decompose the headline metric into a driver tree using identities that actually hold — multiplicative where possible, so every driver's contribution is comparable.

```
Revenue = Traffic × Conversion × Average Ticket
Comp Sales % = Transaction Growth % + Ticket Growth %   (approximately, at small deltas)
Net Revenue Retention = (Starting + Expansion − Contraction − Churn) / Starting
RevPAR = ADR × Occupancy
Contribution = Volume × (Price − Unit Cost) − Fixed
On-Time Delivery = f(Order-to-Rack, Rack-to-Out, Drive Time)
```

Then design so the layout **is** the tree: headline at the top, its immediate drivers directly beneath, segmentation one level below. A viewer should be able to trace "revenue is down because ticket held but traffic fell, and the traffic loss is concentrated in weekday lunch at 40 of 900 stores" by moving their eyes downward, not by clicking around.

The decomposition also tells you which charts you need — you no longer choose charts, you render the tree. And it tells you what to leave out: a metric that isn't in the tree and isn't an input to a decision is a candidate for deletion.

Two traps to check as you build:

- **Mix shift / Simpson's paradox.** A total can move purely because the composition changed while every segment held flat (or vice versa). If the population mix is unstable — channel mix, new-store mix, product mix, cohort mix — you must show mix explicitly or the aggregate will lie. A "same-store," "same-cohort," or mix-adjusted view is not a nicety; it's the honest version.
- **Denominators.** Rates hide their base. A 40% conversion lift on 12 sessions is nothing. Always make the denominator visible or filterable, and gray out / suppress cells below a minimum sample size.

## Step 4 — Layout and attention

**Real estate is priced by position.** Top-left (in LTR locales) is the most expensive space on the screen; put the single most decision-relevant object there. Reading follows a rough F/Z sweep: strong top edge, strong left edge, weak bottom-right. Never bury the punchline in the bottom-right "just to balance the grid."

**Establish hierarchy with three or four levels, no more.** Size, weight, and position carry hierarchy far better than color or borders. If everything is a card with a shadow and a border, nothing has priority.

**Group with whitespace, not chrome.** Proximity is the strongest grouping cue humans have. Borders and background fills are a second-choice tool; used everywhere they become visual noise and eat contrast you'll need for the data.

**Align to a grid and reuse a small set of tile sizes.** Ragged edges create phantom hierarchy. Consistency lets people learn the layout once and then read it fast forever.

**Density follows dwell time.** Operational: 5–9 objects. Analytical: as dense as it can be while staying legible — a well-designed dense screen beats four sparse tabs, because comparison across screens is nearly impossible for working memory. Executive: one idea per screen or scroll section.

**Apply the 5 / 30 / 300 second test.**
- At 5 seconds: is the overall state (fine / not fine) obvious?
- At 30 seconds: can the viewer name the biggest mover and its direction?
- At 300 seconds: can they get to a plausible cause and the affected grain?
If any of those fails, the fix is structural, not cosmetic.

**Order things meaningfully.** Sort by magnitude, by rank, by time, or by a natural sequence — almost never alphabetically. Alphabetical ordering is the default that destroys the most information.

## Step 5 — Encode

Choose the visual channel by how precisely the reader must decode the value. This ordering (Cleveland & McGill, plus later replications) is the closest thing visualization has to a physical law:

**position on a common scale → position on a non-aligned scale → length → slope/angle → area → color intensity → color hue → volume**

Spend the accurate channels on the quantities the decision hinges on; spend the weak channels on context and grouping. Two practical consequences people constantly get wrong: **area is decoded at roughly a square-root discount** (a bubble twice the value should not be twice the radius, and even then readers underestimate it), and **hue carries no magnitude at all** — a rainbow ramp is a categorical palette pretending to be ordered.

Reserve **preattentive channels** (color pop-out, size, orientation, enclosure, motion) for the one thing you want found instantly. They only work when scarce: one highlighted bar in a field of gray is found in ~200ms regardless of how many bars there are; three highlighted bars require serial search and the effect collapses.

For the full question-shape → chart-form mapping, including where each form breaks down, read `references/chart-selection.md`.

## Step 6 — Color

Color is where most dashboards fail, and the failure is almost always spending it on identity instead of meaning. Full guidance including palette construction, accessibility, cultural inversions, and semantic resonance is in `references/color-and-encoding.md`. The load-bearing rules:

- **One job per palette.** If hue already encodes product line, it cannot also encode good/bad. Pick one and find another channel for the other.
- **Gray is the default; saturation is the exception.** Desaturate everything that is context. The eye goes to the most saturated thing on the screen — make sure that's the thing that matters.
- **Sequential for magnitude, diverging for deviation from a meaningful midpoint** (zero, target, budget, baseline). Diverging palettes on data with no natural midpoint manufacture a false story.
- **Never let color be the only carrier of meaning.** Roughly 1 in 12 men has a color vision deficiency, and everyone loses hue discrimination on a washed-out projector. Add direction, position, shape, or a text label as redundant encoding. Prefer blue↔orange over red↔green for diverging scales.
- **Semantics beat aesthetics.** Use the audience's canonical colors where they exist — brand colors for competitor comparisons, the actual product's color for product mix, the established plan/actual convention already in use in that org. Consistency of meaning across a suite of dashboards is worth more than any individual palette.
- **Design for the room.** Dark mode, projectors, and TV screens all crush mid-tones. Test contrast in the environment from Step 1.

## Step 7 — Context: never ship a naked number

For every headline metric, deliberately choose from these context layers. Two or three is usually right; all five is clutter.

| Layer | Answers | Typical form |
|---|---|---|
| **Trend** | Is this normal for us? | Sparkline, line, or slope over enough periods to see the cycle |
| **Target** | Are we where we said we'd be? | Bullet chart, reference line, gap-to-plan callout |
| **Variation** | Is this move real? | Control band (±2σ or a rolling reference range), forecast interval, prior-year band |
| **Peer** | Who else looks like this? | Ranked bar, dot plot, distribution with "you are here" marker |
| **Decomposition** | What's driving it? | Waterfall/bridge, contribution bars, stacked delta |

The **variation** layer is the most under-used and highest-value one in practice. A rolling reference band converts "sales dropped 3% — call the region" into "sales dropped 3%, which is inside normal weekly variation, and we've been inside the band for eleven weeks." That single design move eliminates more wasted management attention than any other. When variation matters and the audience is operational, a process-behaviour/XmR-style chart with fixed limits beats a bare line.

Beware the two-point comparison. WoW, MoM, and DoD deltas on noisy metrics are mostly measuring noise. If you must show them, show them next to enough history to be judged.

Also state **freshness and definition**: a timestamp of last refresh, and a one-line definition (or hover) of anything ambiguous. "Active user" and "on-time" have started more arguments than any chart type.

## Step 8 — Words are part of the visualization

- **Title the claim, not the contents.** "Weekday lunch traffic drove the Q3 comp decline" beats "Comp Sales by Daypart." A label title makes the reader do the work; a claim title makes the chart falsifiable and memorable. Use claim titles freely in explanatory dashboards; use them for anything you already know to be true in analytical ones; keep them neutral only where the tile must serve many possible states.
- **Annotate the anomalies in the chart.** Price change, outage, promo, storm, release date, acquisition. An unexplained spike will be re-explained wrongly by every viewer, forever.
- **Label directly instead of using legends** wherever there's room. Legends force a lookup on every glance; end-of-line labels are read at a glance and are colorblind-safe.
- **Put units, scale, and sign convention in the axis or the number.** For finance, define whether a positive variance is favorable — for expenses it usually isn't, and sign confusion in a variance bridge is a genuinely dangerous failure.
- **Round to decision precision.** $4.23M, not $4,231,887.42. Extra digits imply an accuracy the data doesn't have and slow reading.

## Step 9 — Interaction

Design the default view first and completely. Then add interaction in this order of value: **drill down** (same metric, finer grain) → **filter** (fewer rows, same structure) → **cross-filter/brush** (selection in one view constrains others) → **drill through** (to the underlying records, so someone can act).

Rules that save projects:
- Every filter needs a visible, obvious current state and a one-click reset. Silent sticky filters cause people to make decisions on the wrong data.
- Design the empty and low-data states. "No rows" should say what to change.
- Make views shareable as a link that encodes state, or people will screenshot — and screenshots lose the freshness stamp and the definition.
- On mobile, do not shrink the desktop layout. Ship a different, taller, single-column artifact with fewer objects, or don't ship mobile.

## Step 10 — Critique before you ship

Run the full review in `references/critique-checklist.md`. At minimum: verify no truncated bar-chart baselines, no dual y-axes, no pie chart with more than three slices, no rainbow ramps on ordered data, no red/green as sole encoding, no chart junk, no metric without a comparison, and no tile that can't change anyone's Monday. Then re-run the 5/30/300 test.

For domain-specific KPI definitions, canonical charts, seasonality handling, and the traps particular to each industry, read `references/domain-playbooks.md` and pull only the section you need. For metric construction itself — leading vs. lagging, rates vs. counts, targets, uncertainty, Goodhart risk — read `references/kpi-design.md`.

## Deliverable format

Unless the user asks for something else, produce a **design spec** they could hand to any tool or engineer. Use this structure:

```
## Decision & audience
One paragraph: who, what action, what cadence, what environment.

## Archetype
Operational | Analytical | Executive — and why.

## Metric tree
The headline metric and its decomposition, written as identities.

## Layout
A text wireframe or ASCII grid showing zones, tile sizes, and reading order.
Annotate each tile: title, chart form, encoding, comparison layer(s), why it earns its space.

## Encoding & color spec
Palette with hex values and the semantic assignment of each.
Sequential/diverging/categorical roles, gray levels, alert colors, redundancy plan.
Typography scale and number formatting rules.

## Interaction
Default state, filters, drill paths, reset behavior, mobile/print treatment.

## Explicitly excluded
What you left out and why. This is the most valuable section of the spec —
it prevents the tile wall from growing back.
```

If the user wants a built artifact rather than a spec, still do Steps 1–3 out loud in two or three sentences before building. The thinking is the deliverable; the pixels are downstream.

## References

| File | Read it when |
|---|---|
| `references/chart-selection.md` | Choosing a chart form; question-shape → form mapping; where each form fails; small multiples, waterfalls, distributions, funnels, cohorts, maps |
| `references/color-and-encoding.md` | Building a palette; accessibility; diverging vs. sequential; typography and number formatting; dark mode and projection |
| `references/kpi-design.md` | Defining or fixing metrics; leading/lagging; targets and thresholds; uncertainty and control limits; Goodhart and gaming risk |
| `references/domain-playbooks.md` | Working in a specific industry — retail/QSR, e-commerce, SaaS/product, supply chain, finance/FP&A, marketing, hospitality/travel, healthcare, support ops |
| `references/critique-checklist.md` | Reviewing or redesigning an existing dashboard; final pass before shipping |
