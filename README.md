# Engagement Delivery Console

A small, dependency-free product surface for running enterprise AI engagements with
fail-closed discipline. Built by Shrish Manglik as a working demonstration of how I
manage AI delivery: every phase has a gate, every gate has evidence, and cost-to-deliver
is visible across the whole portfolio at all times.

All partner names and figures are invented samples and labeled SAMPLE in the UI.

## What it shows

1. **Portfolio Board.** Engagements move through five delivery phases: Discovery,
   Scoping, Deployment, Adoption, Sustained Value. A card cannot advance until every
   gate item in its current phase is checked. There is no override control by design.
2. **Cost-to-Deliver.** Per-phase and portfolio cost roll-ups computed from typed data,
   with a deterministic GO, WATCH, or NO-GO signal against budget. Go or no-go
   conversations start from shared numbers, not opinions.
3. **Playbook Library.** The same data that renders the playbooks also generates the
   phase gates on the board, so the framework and its enforcement cannot drift apart.

## Run it

Open `index.html` in any browser. No build step, no dependencies, no network calls,
no secrets. State is in-memory and resets on reload.

## Design notes

- One data source (`PLAYBOOKS`) drives both documentation and enforcement.
- Plain JavaScript render functions; every view derives from a single state.
- The control model mirrors how I run real AI pipelines: machine-checked gates,
  fail-closed states, and human approval before anything irreversible.

## About

Shrish Manglik, Toronto. Founder of Million Dollar AI Studio, where deterministic-first
AI systems ship behind executable quality gates.

- milliondollarstudio.ai
- linkedin.com/in/shrishmanglik
