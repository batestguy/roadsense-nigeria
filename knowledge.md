# knowledge.md — RoadSense Nigeria, short version

## What it is

A measurement of change on Nigeria's 850 named federal road corridors, from 22 months of free
satellite imagery (September 2024 – June 2026), tested against recorded maintenance allocations.

The primary ranking score was 0.3901 against a threshold of 0.60. Corridors with matched
allocations tended to score as less degraded. Procurement data cannot establish pavement
condition or explain why the ranking reversed. No prediction or allocation model was built.

## Study closed on 29 December 2026

- [Illustrated README](README.md) and [final film](https://github.com/batestguy/roadsense-nigeria/releases/tag/demo-v1) published.
- Measured: 69,212 readings, 850 corridors, 22 months, every month complete.
- Weather: monthly and daily features, 18,700 corridor-months, no gaps.
- Condition measure: 18,700 corridor-months, corridor and month effects removed.
- Validation: the pre-registered test failed, and the history matters. The first attempt was
  invalid, not unlucky: its score was identically zero by construction, so it could not detect
  anything and was discarded. The primary instrument then returned AUC 0.3901 against a bar of
  0.60, and the secondary 0.4318 — both below the bar. See `docs/findings.md` F23.
- Published: report page on GitHub Pages; dataset on Hugging Face, anonymous download verified.
- Written: the article is in `docs/article.md`; the paper is published as a preprint,
  DOI 10.5281/zenodo.24081356, with its source at `docs/paper.md`.

## The three URLs

- Report: <https://batestguy.github.io/roadsense-nigeria/publish/>
- Data: <https://huggingface.co/datasets/JBZABC/roadsense-nigeria>
- Source: <https://github.com/batestguy/roadsense-nigeria>

## Read these, in this order

| File | Why |
|---|---|
| `docs/handoff.md` | Current state, decisions, traps, what to do next |
| `docs/findings.md` | Every measured fact with its date; the source of truth |
| `docs/phases.md` | What is built, what failed, what follows |
| `docs/article.md` | The argument, in prose, for a reader who will not clone the repo |
| `docs/paper.md` | The formal manuscript, published as a preprint (10.5281/zenodo.24081356) |
| `preflight-spec.md` | Agreed scope and thresholds, committed before the tests ran |

## Two warnings for anyone continuing this work

1. **A value that is centred on a corridor's own mean, then averaged over that corridor, is exactly
   zero.** The first validation score did this and produced 726 corridors with one identical value.
   It looked like a result. A gate now blocks that failure mode.
2. **A check that cannot fail is not a check.** Two guards in this project were written so that no
   input could break them. Both were found late. When writing a guard, name the input that breaks it
   and run it.

## Not usable as

- A pavement rating. It observes reflectance, not roughness or structural condition.
- A causal claim about maintenance. 66 labelled corridors, observational comparison, no control trial.
- A commercial product. The weather reanalysis is free for non-commercial use only.
