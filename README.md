# Blue Ocean Validator

An Agent Skill that finds Blue Ocean app/SaaS ideas nobody built, then validates them like an investor.

It fuses two MIT-licensed skills into one pipeline:

- **nobodybuilt** (KeWang0622/nobodybuilt) — virgin-territory hunting and viral scoring /190
- **claude-startup-validator** (nmsavaliya/claude-startup-validator) — 6-dimension scoring /10 and failure-pattern checks

Plus one rule from Beatshredder Digital: **money is the only lane.** Score pain, budget, distribution, and speed to revenue with zero founder-fit bias.

## How it works

1. **Hunt.** Name the exact job, prove nobody sells it (web, app stores, GitHub), name the spreadsheet incumbent.
2. **Dual-score.** Nobodybuilt /190 for virgin territory and virality, validator /10 for money.
3. **Failure check.** Name the pattern most likely to kill it and the mitigation.
4. **Money math.** Price, customers to the revenue floor, build time, first-10 path, kill criterion.

## Install

Drop `SKILL.md` and `references/` into your agent's skills directory, or point your agent at this repo and say: "Use the blue-ocean-validator skill. Find me three winners."

## License

MIT. Attribution to the original skill authors above; pipeline and money-lane directive by Beatshredder Digital. Be Unique, Be You.
