# Eval Forge

> Status: spec only. No code yet. This repository records the design before implementation begins.

Eval Forge is a tool for developing and improving your own evals in a governed loop, instead of trusting a single score.

It builds on lessons from [frontier-eval-research](https://github.com/vrondelli/frontier-eval-research) — grader defects, hidden assumptions, score inconsistency, and checking the checker — and on [CyberAlchemy Lab](https://github.com/cyberAlchemyAI/CyberAlchemy-lab) governance: definitions, provenance, authority, and supersede-never-silently-edit.

## The loop

1. Define the claim and its boundary.
2. Build cases: visible, held-out, and adversarial.
3. Audit the grader itself: hidden assumptions, invariance, and gaming.
4. Propose a candidate revision.
5. Retest against held-out cases.
6. Accept or reject, with an evidence ledger recording why.

Failures found along the way become *candidate* checks for the meta-eval. They are not auto-accepted rules: improving the meta-eval is itself a governed decision.

## What "perfect" means here

A perfect score is not a number to chase. It means:

- visible, held-out, adversarial, and invariance checks all pass, and
- no unresolved grader defects remain.

Anti-Goodhart measures are part of the design, not an afterthought: rotate held-out cases, use mutation cases, and keep provenance for every case, revision, and decision.

## Planned MVP

A small CLI:

```text
eval-forge init eval.yaml   # scaffold an eval definition
eval-forge audit            # audit the grader for defects and hidden assumptions
eval-forge run              # run visible + held-out + adversarial cases
eval-forge report           # emit the evidence ledger
```

## Non-claims

- No implementation exists yet; the CLI above is a sketch.
- No claim that a passing meta-eval proves an eval is valid for a real deployment. It proves conformance to the stated claim, boundary, and cases — nothing more.
