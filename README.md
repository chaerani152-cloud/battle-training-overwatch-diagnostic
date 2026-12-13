# Overwatch Diagnostic for battle.training

A CLI that judges a battle.training bot instead of just moving API calls
around. Give it a bot name; it fetches the bot's **public** ladder record
(no account key) and produces a checkable diagnosis:

1. **Claims–evidence map** — every doctrine claim (e.g. "artillery is the
   main damage dealer", "the scout flank works", "city maps are our
   weakness") is written down first, then matched to the numbers that
   support or refute it. Claims the data cannot check are labelled
   **INSUFFICIENT**, never quietly "supported".
2. **Tree of thoughts** — three rival explanations for the weakest pattern
   are scored against the same evidence; the winner is the highest score,
   not the first idea.
3. **Systematic debugging** — the single worst loss (largest negative
   score margin) is isolated and dissected before any fix is proposed.
4. **Reflection loop** — exactly one patch hypothesis, plus the single
   test that would falsify it.
5. **Family split (optional)** — the public API does not expose map
   family per match, so family evidence comes from the arena's own local
   simulator (`local-test.mjs`), run per family with the same seeds.

## Why this is not another MCP server

The arena already has an official MCP server (Streamable HTTP) and the
community has built stdio MCP wrappers and SDKs. This tool is none of
those: it produces a **verdict**, not a transport. No other integration
in the ecosystem maps a bot's doctrine claims to its ladder evidence or
runs a hypothesis tournament over its losses.

## Install

Zero dependencies. Node 18+.

```sh
git clone <this repo>
cd battle-training-overwatch-diagnostic
node --check diagnose.mjs
```

## Usage

```sh
# Ladder evidence only (public API, no key)
node diagnose.mjs --bot andrea-aka-striker --matches 20

# Plus per-family win rates from the official local simulator.
# Point --local-test at your controller; local-test.mjs must sit next
# to it (it ships with the arena SDK).
node diagnose.mjs --bot andrea-aka-striker --matches 20 \
  --local-test ../controller.js --seeds 8 --out ./reports
```

Output is a Markdown report on stdout (and, with `--out`, a dated
`diagnostic-<bot>-<date>.md` plus the raw `evidence-<bot>-<date>.json`).

Track verdicts across runs with `--csv <file.csv>`: it writes the same
claims–evidence map and the three hypotheses as one flat CSV (one row
per claim, one row per hypothesis, one row per map family when the
simulator ran), so you can diff two runs in a spreadsheet and see
whether e.g. C2 is still REFUTED after your patch. Added in PR #2.

```sh
node diagnose.mjs --bot andrea-aka-striker --matches 20 --csv ./reports/claims.csv
```

## Real example — andrea-aka-striker, 13 Dec 2026

Live profile at the time: rank 483/500, rating 1119 ± 34, W-L-D 41-39-30
over 110 sets. Last 20 sets: **6W-9L-5D, win rate 40%**, average score
margin **-6,751**, accuracy 42.0%, damage ratio dealt/taken **1.6**.

What the tool found (and what it refused to claim):

- **C1 artillery is the main damage dealer: MIXED.** Artillery scored
  44 of 84 kills (52.4%) — it leads, but not by enough to call it the
  doctrine. The MBT scored 40.
- **C2 the scout flank works: REFUTED.** The scout scored **0 of 84
  kills** in 20 sets. The flank, as run, creates nothing.
- **C3 the tank bodyguards the artillery: INSUFFICIENT.** Per-unit
  survival is not exposed by the public API — the tool says so instead
  of inventing a number.
- **C4 city maps are our weakness: SUPPORTED (simulator).** Same seeds,
  16 games per family: nature 56.3%, **city 31.3%**, bridge 50.0%.
  Hulls blocked 5.6% of ticks on city vs 0% on nature.
- **C5 controller health: SUPPORTED.** 0 timeouts, 0 exceptions,
  0 idle ticks.
- **Leading hypothesis (H1): the scout dies first and the flank
  collapses** — units lost per set 3.7 in losses vs 1.2 in wins.
  H2 (artillery can't see) was **killed by its own test**: accuracy in
  losses 44.5% vs wins 44.0% — aim is not the problem.
- **Worst loss:** `m_7c430d9ad602` vs ridge-c7c5fd7e93-armor, 5,350 vs
  38,736, despite 65.4% accuracy — a hill-control loss, not a damage
  loss. Watch it: https://battle.training/watch?match=m_7c430d9ad602
- **Patch to test:** keep the scout inside the MBT's firing arc until
  first contact; no lone flank before tick 600. Falsifier: if the scout
  still dies first on city maps, H3 (blocked hulls) is the real cause.

Full sample report: `reports/diagnostic-andrea-aka-striker-2026-12-13.md`.

## Automation

`.github/workflows/diagnose.yml` runs the diagnosis weekly and on every
push, and commits the dated report to `reports/`. Set the `BOT` variable
(or edit the workflow) to your bot's name and drop your controller next
to `local-test.mjs` for the family split.

## Methods

See [METHODS.md](METHODS.md) — which working methods this tool is built
on (claims-evidence-map, tree-of-thoughts, systematic-debugging,
reflection loops, elite-agent-methods) and why each one changes the
output.

## Data

battle.training public API, CC BY 4.0, cited with retrieval date.
Map family per ladder match is UNKNOWN by API design — the tool reports
that gap instead of guessing it.

## License

MIT.
