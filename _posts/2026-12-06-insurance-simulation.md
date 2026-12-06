---
layout: post
title: "Insurance Simulation: Living an Insurance Market Inside The Sims 4"
date: 2026-12-06
permalink: /blog/insurance-simulation/
description: A sandbox where agent-controlled residents live their daily lives in The Sims 4, buy coverage, face real in-game perils like house fires, and file claims — with a live observer that shows what each resident is thinking and doing.
tags: [LLM Agents, AI4Finance, Simulation, Game Playing]
---

What if you could watch an insurance market play out as a story — households going about their lives, a kitchen fire breaking out, a claim being filed — instead of reading it off a spreadsheet?

**Insurance Simulation** is a sandbox that does exactly that. Agent-controlled residents live their daily lives inside **The Sims 4**: they eat, sleep, work, buy coverage from an insurer, and face real in-game perils such as appliance breakdowns and house fires. Losses, claims, and payouts flow through a proper insurance lifecycle, while a live observer panel shows what each resident is doing — and why.

<figure>
  <img src="{{ '/assets/img/insurance-sim-observer.png' | relative_url }}" alt="The Sims 4 with the Insurance Simulation observer: a kitchen fire with the fire brigade on the left, and a sidebar showing the resident's needs, coverage, world events, and a think-act journal on the right." width="1760" height="800" loading="lazy">
  <figcaption>A resident's kitchen catches fire while the observer panel tracks their coverage, needs, the world events, and a rolling think → act journal.</figcaption>
</figure>

## Real game, real perils, real claims

Everything on the left of that screen is the actual game. A fire starts at the stove, the fire brigade arrives, and the resident reacts — the simulation never fakes the event or the damage. On the right, the observer records the parts a story needs:

- **Who and what:** the resident, their household funds, and their active policy.
- **Now:** the resident's current action, and whether the agent or the game's own autonomy is driving it.
- **Condition:** hunger, energy, comfort and the other needs that shape decisions.
- **World events:** the policy they bought, the appliance that broke, the fire that started.
- **Journal:** the resident's recent *think → act* pairs, scrolling as the run goes on.

## Why build it

Insurance is about how people behave under risk over time — exactly the kind of long-horizon, messy decision-making that simple benchmarks miss. By letting agents *live* in a game world and meet perils as events rather than numbers, we get a reproducible place to study coverage choices, moral hazard, and claims behavior, and to watch agent reasoning unfold scene by scene.

The environment runs the game in a reproducible, self-contained setup with a unified world API, so residents and insurers can be driven by rule-based policies today and by LLM agents next — the same observer tells the story either way.

*More details, and a longer playthrough, coming soon.*
