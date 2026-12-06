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

<figure class="video-embed">
  <div style="position:relative;width:100%;max-width:960px;margin:0 auto;aspect-ratio:16/9;">
    <iframe style="position:absolute;top:0;left:0;width:100%;height:100%;border:0;border-radius:4px;" src="https://www.youtube.com/embed/5llfeMWKt9M" title="AI Agents Handle a Fire Insurance Claim in The Sims 4 — From Coverage to Payout" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen loading="lazy"></iframe>
  </div>
  <figcaption>A full run with original game audio: the resident lives in The Sims 4 (left) while the observer tracks coverage, needs, world events, and a scrolling think → act journal (right) — from purchasing coverage through a kitchen fire to a $275 payout in the household's in-game account. <a href="https://youtu.be/5llfeMWKt9M">Watch on YouTube</a>.</figcaption>
</figure>

The 28-minute, 45-second recording uses local Codex agents powered by GPT 6.1 Sol (medium). During the run, the payment delay was explicitly amended from five game days after approval to one; the amendment and payout are visible at approximately 28:30.

## Real game, real perils, real claims

Everything on the left of that screen is the actual game. A fire starts at the stove, the fire brigade arrives, and the resident reacts — the simulation never fakes the event or the damage. On the right, the observer records the parts a story needs:

- **Who and what:** the resident, their household funds, and their active policy.
- **Now:** the resident's current action, and whether the agent or the game's own autonomy is driving it.
- **Condition:** hunger, energy, comfort and the other needs that shape decisions.
- **World events:** the policy they bought, the appliance that broke, the fire that started.
- **Journal:** the resident's recent *think → act* pairs, scrolling as the run goes on.

## Why build it

Insurance is about how people behave under risk over time — exactly the kind of long-horizon, messy decision-making that simple benchmarks miss. By letting agents *live* in a game world and meet perils as events rather than numbers, we get a reproducible place to study coverage choices, moral hazard, and claims behavior, and to watch agent reasoning unfold scene by scene.

The environment runs the game in a reproducible, self-contained setup with a unified world API, so residents and insurers can be driven by rule-based policies or LLM agents — the same observer tells the story either way.
