---
layout: post
title: "Insurance Simulation: Living an Insurance Market Inside The Sims 4"
date: 2026-12-06
permalink: /blog/insurance-simulation/
description: Local Codex agents navigate everyday life, a kitchen fire, and an insurance claim in The Sims 4. Watch the damage assessment, claim review, and a confirmed $275 payout with original game audio and a live decision journal.
tags: [LLM Agents, AI4Finance, Simulation, Game Playing]
---

What if you could watch an insurance market play out as a story — households going about their lives, a kitchen fire breaking out, a claim being filed — instead of reading it off a spreadsheet?

**Insurance Simulation** connects everyday life in **The Sims 4** with a custom insurance system. Residents balance food, rest, social life, and household maintenance while agents handle insurance inquiries, claims, and review. The game supplies the physical events and object conditions; the insurance system applies policy terms and transfers approved payouts into the household's actual in-game funds.

<figure class="video-embed">
  <div style="position:relative;width:100%;max-width:960px;margin:0 auto;aspect-ratio:16/9;">
    <iframe style="position:absolute;top:0;left:0;width:100%;height:100%;border:0;border-radius:4px;" src="https://www.youtube.com/embed/lMPqs-VF5eo" title="An AI Agent Lives in The Sims 4 — From a Kitchen Fire to an Insurance Payout" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen loading="lazy"></iframe>
  </div>
  <figcaption>A 12-minute, 56-second run with original game audio: everyday life, a kitchen fire, and a confirmed $275 insurance payout. The sidebar tracks needs, world events, and the resident's decision summaries. The household begins with an active policy. <a href="https://youtu.be/lMPqs-VF5eo">Watch on YouTube</a>.</figcaption>
</figure>

This recording uses local Codex agents powered by **GPT-6.1 Sol (medium)** for the residents, insurer, and claims adjuster. The scenario triggers a native kitchen fire, and the game records the stove and refrigerator as burnt. Their assessed values total **$775**; after the policy's **$500 deductible**, the claim pays **$275**. The game confirms the transfer with a household balance change from $19,199 to $19,474.

Key moments in the recording:

- [06:05 — Fire alert](https://youtu.be/lMPqs-VF5eo?t=365); flames and a firefighter are visible around 06:10.
- [06:20 — Damage recorded](https://youtu.be/lMPqs-VF5eo?t=380): burnt appliances and a $775 assessed property loss.
- [08:43 — Claim submitted](https://youtu.be/lMPqs-VF5eo?t=523), followed by evidence exchange and review.
- [10:34 — Claim approved](https://youtu.be/lMPqs-VF5eo?t=634) for $275.
- [11:54 — Payment received](https://youtu.be/lMPqs-VF5eo?t=714), visible in the world-event feed and household funds.
- [12:25 — The resident acknowledges the payout](https://youtu.be/lMPqs-VF5eo?t=745) while continuing daily life.

The fire is brief at the accelerated game speed, and claim processing is most visible in the sidebar. This run uses payment on the next simulation day: approval on Day 1 and payment on Day 2. The current scheduler advances by day boundaries, so this does not represent a full 24-hour wait after approval.

## Real game, real perils, real claims

The left side shows the actual game: a scenario-triggered stove fire, a firefighter responding, and residents reacting. Damage is measured from native object states. Claim submission, review, and settlement run through the project's insurance system rather than a built-in Sims 4 insurance feature. On the right, the observer records:

- **Who and what:** the resident, their household funds, and their active policy.
- **Now:** the resident's current action, and whether the agent or the game's own autonomy is driving it.
- **Condition:** hunger, energy, comfort and the other needs that shape decisions.
- **World events:** the active policy, damaged and restored appliances, the fire, and claim milestones through payment.
- **Journal:** the resident's recent *think → act* pairs, scrolling as new decisions arrive. These are model-generated decision summaries, not private internal reasoning.

## Why build it

Insurance involves decisions about risk, evidence, spending, and recovery over time. Placing those decisions in a game world lets us study how agents handle household needs alongside unexpected damage and financial obligations. This demonstration follows one claim from a documented fire loss to payment, with an audit trail linking decisions, events, and in-game funds.

The environment runs the game in a reproducible, self-contained setup with a unified world API, so residents and insurers can be driven by rule-based policies or LLM agents — the same observer tells the story either way.
