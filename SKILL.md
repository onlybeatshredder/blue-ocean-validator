---
name: blue-ocean-validator
description: Find Blue Ocean app/SaaS ideas nobody built, then validate them like an investor. Combines nobodybuilt's virgin-territory hunt and viral scoring with claude-startup-validator's 6-dimension scoring and failure-pattern checks. Money is the only lane: score pain, budget, distribution, and speed to revenue with zero founder-fit bias. Trigger on "find me a blue ocean app", "app ideas nobody built", "validate this idea", "what should I build", or any idea hunt.
---

# Blue Ocean Validator

Two skills fused into one pipeline: **nobodybuilt** finds virgin territory, **claude-startup-validator** decides if it's worth money. Hunt first, validate second, never skip either.

**The money lane rule:** score purely on money. Pain severity, buyer budget, reachable distribution, solo buildability, speed to the revenue floor. No founder-fit bonus, no "perfect for you" lane. Whatever gets to revenue is the lane.

## Phase 1: The Hunt (nobodybuilt)

Name the exact job, not the category. "Compliance software for janitors" is a category. "Keep a California janitorial employer legal under the Property Service Workers Protection Act: registration renewal, per-worker training clocks, proof packet" is a job.

Virgin-territory test, all four required:
1. Search the web, app stores, and GitHub for the exact job. Record what you searched.
2. Name the closest incumbent and why it misses the job (wrong buyer, bundled inside a suite, human service, another country's law).
3. Name the DIY incumbent: the spreadsheet, clipboard, paper form, or one person's memory. That is the real competitor.
4. If a platform owner gives the job away free, or three funded products sell it, kill it and move on.

Anti-patterns, reject on sight: dashboard-for-X, AI wrapper on a commodity, behavior-change traps (product dies if users skip a daily ritual), episodic use billed weekly (churn death), downloads mistaken for payers.

Where virgin territory hides: fresh statutes with deadlines, public buyer lists (registries, licensee lists, directories), narrow control points where an auditor/customer/invoice forces the work, enterprise suites charging five figures for a checkbox, conflicted incumbents who work for the other side.

## Phase 2: Dual Scoring

Score every survivor on both systems. Full rubrics in `references/scoring.md`.

**Nobodybuilt viral score /190:** Pain, Blue Ocean, Need (x3); Instant, Name, Trend, Share (x2); Moat, Build (x1). Each 1-10. Blue Ocean 8+ means the exact job has no seller.

**Validator composite /10:** Pain x.25 + Budget x.20 + Automation x.20 + MVP x.15 + Distribution x.10 + Differentiation x.10. 7.5+ is Strong, 8.0+ is rare and means the buyer already loses money on a schedule.

Then run the failure-pattern check (`references/failure-patterns.md`): name the single pattern most likely to kill it and the mitigation. Accuracy dependency, integration complexity, regulatory blindside, market timing, and team-market mismatch kill most niche SaaS.

## Phase 3: The Money Math

Every candidate ships with:
- Price and customers needed to hit the revenue floor (state the floor; default $1,500/mo net)
- Build time for a solo builder
- First-10-customers path with named channels or public lists
- Top failure pattern and mitigation
- Kill criterion: the observable result that ends it

Verify live: competitor prices, buyer counts, statute dates. Label every estimate. Check store listings directly, never vendor FAQs. A search snippet is not a price.

## Output

Ranked candidates, best money first. Lead with the headline finding (what territory is dead and why), then each candidate with both scores, virgin proof, money math, and failure pattern. End with an honest read: which one you would build and what validation (5-10 buyer conversations, a free audit offer, a landing page) comes before code.

Demand-first, always: if the evidence says saturated, say so plainly and bring a better opening. Never agree an idea is good when the evidence says it isn't.

## Attribution

Fused from two MIT-licensed skills: nobodybuilt (KeWang0622/nobodybuilt) and claude-startup-validator (nmsavaliya/claude-startup-validator), with the money-lane directive and pipeline structure by Beatshredder Digital.
