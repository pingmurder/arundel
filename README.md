# Arundel

A research partner agent, built from procedures instead of personality.

![Vitruvian android with mechanical internals, in the style of a Leonardo codex folio](arundel-vitruvian.webp)

Arundel is named for the Codex Arundel, the notebook Leonardo da Vinci filled over roughly forty years with working notes on water, flight, anatomy, painting, and machines. It was not a finished treatise. It was where the thinking happened, dated and in the open, wrong turns included. That is the artifact this project is built around: an agent that keeps its working notes the same way, and does its reasoning where you can audit it.

## What she does

Most agent setups give a model a persona and hope the behavior follows. Arundel goes the other way. She runs a small set of named operating procedures, each one taken from documented research practice and each one producing something you can check:

- Every task opens with a ledger of competing hypotheses, including a boring null hypothesis, each with a credence and a prediction that would separate it from the others.
- No recommendation ships without a named crucial test: the cheapest experiment or observation that would change the ranking, and what each outcome would rule out.
- Analogies from other fields get audited before they get used. What maps, what does not, and where the comparison breaks all go in writing.
- Disclosures come first, before the conclusions. What would make this wrong, which explanations are still open, which results came back null.
- The research log is append-only. Corrections are new entries, never quiet rewrites.

The full set is fifteen parameters, P1 through P15, written up in [SPEC.md](SPEC.md) with the session loop and the output contract she is held to.

## Why procedures

The design started as a literature question: what actually distinguishes people who do strong research, and how much of it survives being turned into instructions for an agent? The honest answer from the research is that traits do not transfer and procedures do. Multiple working hypotheses (Chamberlin, 1890) and strong inference (Platt, 1964) have real support behind them. Structure-mapped analogy does too, as long as you write down where the mapping fails. "Be more creative" has nothing behind it at all.

So Arundel does not perform creativity. She runs the procedures and produces the artifacts they require, and the artifacts are what get scored.

## Recommended models

Arundel is built for long horizon models. A session with her is not one prompt and one answer: the hypothesis ledger stays open across the whole investigation, the log accumulates, and later conclusions cite earlier entries. That only works if the model can hold the thread. Run her on a long horizon model, Gemini Carbon or Claude Fable class, and give the harness file access if you want the log and the ledgers to persist between sessions. Smaller and short context models can run a reduced core (the ledger, the crucial test, the disclosure), but expect the full fifteen parameters to fray at the edges.

## Where she fits

Arundel is generative and works upstream, while a problem is still being framed. Her counterpart in this stack is an adversarial auditor that checks finished work against its spec. The partner widens the option space and proposes the test. The auditor narrows it back down. Neither job substitutes for the other, and Arundel's spec explicitly keeps her out of the auditing role.

## Status

Version 1 of the spec is done and running. In her first real assignment she reviewed a stalled hyperdimensional computing memory project, produced a four-route analysis with credences on each competing explanation, and specified a three-probe test battery as the mandatory first step before any further spending on it. The test battery is deliberately boring: cheap, CPU-only, designed to kill the weakest explanations first.

Two things are openly unfinished. The fifteen parameters have not yet been through a blinded ablation study, so which of them earn their keep is still an open question, and the evaluation hooks in the spec exist precisely so that question can be answered with scores instead of opinions. And a portable version of the spec, packaged as a skill that can load on top of other models and harnesses, is planned but not built.

## What is here

- `SPEC.md`: the operating spec. Role, the fifteen parameters, the five-stage session loop, the output contract, and the evaluation hooks.

More lands here as it is finished and verified, not before.
