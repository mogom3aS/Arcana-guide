---
title: 222 Shuffle Dance
description: "Emperor Arcana 222 (Shuffle Dance) build: codes, Ark Passive, Ark Grid, skills, runes, gems, DPS cycle and damage distribution."
---

# 222 (Shuffle Dance) 🃏

<div class="build-card-row" markdown>
<div class="build-card" markdown>

**The idea:**{: .best-for } Use the absurd draw rate to proc Destiny right after using a long base cooldown skill (T, Spine, Shuffle).

**Needs:**{: .tradeoff } Mana food or Azena's Blessing, and nonstop uptime.

- **Stack Hold** activates the **Normal Enhancement** Destiny effect when you use 2 identity cards.
- That Destiny effect instantly cuts the current cooldown of all skills (including T skill, but not awakening/hyper) by 10%.

</div>
</div>

## Skill Codes

'Just give me the build'? Ok. Set your unbound gems manually, and make sure all skill points are being used.

=== "Shuffle Dance Raid"

    ```
    A3AEB1340027BFD9AEBB077810237FA62A7EB3AF97B3D941C239BB3FD2C3DDA862BAF32266E116925143CEA1FF7D25CB9F542E1E3AF42AF663C1585853A6B57C
    ```

Paradise and Card Farm codes are on [Additional Resources](resources.md#other-builds).

## Ark Setup

<div class="setup-panel" data-accent="purple" markdown>

<div class="ark-passives" data-family="arcana" markdown>
<script type="application/json">
[{"id": "evolution", "nodes": [{"id": "crit", "level": 10}, {"id": "swiftness", "level": 30}, {"id": "boundlessmana", "level": 2}, {"id": "optimizedtraining", "level": 1}, {"id": "limitlessmagick", "level": 2}, {"id": "critical", "level": 1}, {"id": "pulverize", "level": 1}, {"id": "bluntthorn", "level": 2}]}, {"id": "enlightenment", "nodes": [{"id": "emperor1", "level": 3}, {"id": "emperor2", "level": 2}, {"id": "emperor3", "level": 3}, {"id": "mercy", "level": 1}, {"id": "emperor4", "level": 3}, {"id": "knight", "level": 1}]}, {"id": "leap", "nodes": [{"id": "unleashedpower", "level": 5}, {"id": "releasepotential", "level": 4}, {"id": "instantspell", "level": 2}, {"id": "hiddencard", "level": 3}]}]
</script>
</div>

<div class="ark-cores" data-family="arcana" markdown>
<script type="application/json">
[{"core": "sun", "label": "Normal Enhancement", "points": 3}, {"core": "moon", "label": "Stack Hold", "points": 3}, {"core": "star", "label": "Shuffle Dance", "points": 3}]
</script>
</div>

<div class="ark-cores" data-family="arcana" markdown>
<script type="application/json">
[{"core": "sun", "label": "Flashy Attack", "points": 3}, {"core": "moon", "label": "Smoldering Strike", "points": 3}, {"core": "star", "label": "Attack", "points": 3}]
</script>
</div>

<div class="setup-notes" markdown>

<details class="setup-note" data-kind="tip" open markdown>
<summary><span class="setup-note-tag">Tip</span>Ark Passive<span class="setup-note-arrow"></span></summary>

There is very little flexibility or guesswork in the Emperor Arcana Ark Passive compared to other classes.

</details>

<details class="setup-note" data-kind="note" open markdown>
<summary><span class="setup-note-tag">Note</span>Evolution<span class="setup-note-arrow"></span></summary>

If you strongly dislike **Blunt Thorn**, the primary alternative is **Standing Striker**. Standing Striker provides smaller burst windows but gains more value from Return's powerful Critical Damage buff. (If you solely play with a Bard who has strong uptime on their Heavenly Tune and Serenade of Courage, Supersonic Breakthrough is playable for up to 3% evolution dmg bonus.)

**Do not replace Optimized Training with Limit Break or Keen Sense.**

</details>

<details class="setup-note" data-kind="note" open markdown>
<summary><span class="setup-note-tag">Note</span>Enlightenment<span class="setup-note-arrow"></span></summary>

The current meta setup is to maximize all vertical class nodes, with one point invested in **Knight of the Empress** and one point in **Mercy of the Emperor**.

Mercy of the Emperor reduces your Spacebar cooldown by 1 second whenever you use a card. Combined with Emperor's high card generation, this effectively gives you near-constant access to your Spacebar. Take advantage of this by using Spacebar aggressively to avoid knockdowns and minimize movement time spent clicking.

</details>

<details class="setup-note" data-kind="note" open markdown>
<summary><span class="setup-note-tag">Note</span>Leap<span class="setup-note-arrow"></span></summary>

**Always take Hidden Card as your T2 Leap node.**

**Release Potential** is not particularly impactful, as Normal Enhancement Ark Grid procs quickly reduce the cooldown of our T Skill. If you frequently encounter mana issues due to weak support uptime, you can move one point out of **Release Potential** and fully invest into **Instant Spell**, primarily for its mana cost reduction. In this case, place the remaining two points into **Awakening Amplifier**.

</details>

<details class="setup-note" data-kind="example" markdown>
<summary><span class="setup-note-tag">Ref</span>In-game screenshots<span class="setup-note-arrow"></span></summary>

![Evolution tree](assets/guide/evolution.png){ .setup-note-image .zoomable-image loading=lazy }

![Enlightenment tree](assets/guide/enlightenment.png){ .setup-note-image .zoomable-image loading=lazy }

![Leap tree](assets/guide/leap.png){ .setup-note-image .zoomable-image loading=lazy }

</details>

</div>

</div>

### Ark Grid

This is the current meta Ark Grid setup for the **Shuffle Dance** build, which utilizes the **Normal Enhancement** + **Stack Hold** core combination effectively as a cooldown reduction engine. The **Shuffle Dance** core allows us to run **Spineflower** in place of Rain as a higher damage skill with a decently long cooldown that also has a pseudo Quick Draw tripod with 33% chance to proc upon the hit from the recast landing. The 17p effect of the core also changes **Shuffle** by giving it 90%/100% more damage while adding 20s to the base cooldown of the skill. This essentially means that when you cast **Shuffle**, you are getting around ~2x cast's worth of damage from one cast's worth of animation time compared to not having the 17p effect activated.

The addition and changing of these skills into long base cooldown skills are perfect to run with the CDR engine that is **Normal Enhancement** + **Stack Hold**, as they will gain significant value from being able to be cast many times more often than they would normally be at base.

The Chaos (Blue) cores are just the generic highest %dps increase cores for most classes. Feel free to use Ancient **Swift Attack** over Relic **Flashy Attack** if you have it and can gain damage through the increased astrogem willpower budget. I would also recommend using [this site](https://airplaner.github.io/lostark-arkgrid-gem-locator-v2/) to calculate which setup to use as far as your Chaos cores go, but do not swap any of the Order cores above out for any other even if you have the Ancient grade of another core.

#### Core progression

| Stage | Priority |
|---|---|
| **All** 0p → 10p | Order doesn't matter; prioritize **Shuffle Dance** 10p first if you want **Spineflower** early, however there may be little to no damage increase from it |
| **All** 10p | Upgrade **Shuffle Dance** to 14p first |
| **2x** 10p, **1x** 14p | Upgrade so that both **Normal Enhancement** and **Stack Hold** have their 14p effects activated, even if it means **Shuffle Dance** is 10p |
| **2x** 14p, **1x** 10p | Upgrade all cores to 14p |
| **All** 14p | Upgrade **Shuffle Dance** to 17p |
| **2x** 14p, **1x** 17p | Upgrade remaining cores to 17p, the order no longer matters |

<div class="setup-panel" data-accent="purple" markdown>
<div class="setup-notes" markdown>

<details class="setup-note" data-kind="tip" open markdown>
<summary><span class="setup-note-tag">Tip</span>Relic Core Selection chests<span class="setup-note-arrow"></span></summary>

As the first core that we want to upgrade to 17p is **Shuffle Dance**, it will be the priority core to use any Relic Core Selection chests on. Normal Enhancement and Stack Hold's 17p effects are both simple damage increases and do not affect the gameplay of the build whatsoever, so you do not need to rush to get them as Relic grade.

</details>

</div>
</div>

## Skill Setup

<div class="setup-panel" data-accent="purple" markdown>

<div class="skill-setup" data-family="arcana" markdown>
<script type="application/json">
[{"id": "evoke", "level": 14, "tripods": [3, 2, 2], "rune": {"tier": "legendary", "name": "Wealth"}}, {"id": "darkresurrection", "level": 14, "tripods": [2, 1, 1], "rune": {"tier": "epic", "name": "Wealth"}}, {"id": "unlimitedshuffle", "level": 14, "tripods": [1, 2, 2], "rune": {"tier": "legendary", "name": "Galewind"}}, {"id": "lightstream", "level": 10, "tripods": [3, 3, 2], "rune": {"tier": "legendary", "name": "Bleed"}}, {"id": "callofdestiny", "level": 10, "tripods": [3, 1, 1], "rune": {"tier": "legendary", "name": "Galewind"}}, {"id": "spineflower", "level": 12, "tripods": [2, 3, 2], "rune": {"tier": "legendary", "name": "Poison"}}, {"id": "stampede", "level": 10, "tripods": [3, 2, 1], "rune": {"tier": "legendary", "name": "Quick Recharge"}}, {"id": "returnskill", "level": 10, "tripods": [1, 3, 2], "rune": {"tier": "epic", "name": "Quick Recharge"}}]
</script>
</div>

<div class="setup-notes" markdown>

<details class="setup-note" data-kind="tip" open markdown>
<summary><span class="setup-note-tag">Tip</span>Skills & Tripods<span class="setup-note-arrow"></span></summary>

The skills that the **Shuffle Dance** build uses are set in stone, there are not any skills that you can swap out without suffering considerable damage loss. The tripod options focus on taking lots of **Quick Draw** tripods to increase the overall identity card draws per minute.

The most popular tripod setting for **Unlimited Shuffle** forgoes the **Quick Draw** tripod in favor of **Shuffle of Destruction**, which combined with the **Star Core 17p** effect greatly increases the damage of the skill when used at melee range. **If you do not yet have the Star Core 17p effect unlocked you should take Quick Draw instead.**

</details>

<details class="setup-note" data-kind="note" open markdown>
<summary><span class="setup-note-tag">Note</span>Runes<span class="setup-note-arrow"></span></summary>

The runes shown above are what I recommend, but there is some flexibility. First, the static options:

- **Evoke** and **Dark Resurrection** always go Legendary and Epic Wealth respectively.
- **Unlimited Shuffle** should always be Legendary Galewind.
- While not strictly required, it is heavily recommended to take Epic or Legendary Galewind on **Call of Destiny** due to its animation time and high cast per minute consuming a chunk of your casting budget.

For the rest of the rune slots we want to prioritize Quick Recharge runes on high cast per minute skills, and try to fit Bleed and Poison runes in, as their damage gets buffed by all of our self-buffs (i.e. Return's Crit Dmg., Cull, Twisted Fate, Corrosion) which makes their damage more efficient.

Either Bleed or Poison commonly goes on **Lightstream** because it easily applies the effect with 100% uptime while commonly being in an awful spot in our cycle for Quick Recharge to proc, and other skills with higher cast per minute would rather occupy the stronger Quick Recharge runes.

The cast per minute of **Mysterious Stampede** is very high and the skill holds up to two charges, while the placement of **Return** in our damage cycles causes them both to be extremely high value Quick Recharge skills.

</details>

<details class="setup-note" data-kind="example" markdown>
<summary><span class="setup-note-tag">Alt</span>Spineflower rune<span class="setup-note-arrow"></span></summary>

The most popular rune for **Spineflower** is contrary to my recommendation: Epic Galewind. When Ark Grid and the Shuffle Dance build came into the meta most people, including myself, initially thought that Galewind would be the obvious option, so everyone used it and never really tested the effect that it actually has. The actual casting time reduction of Epic Galewind vs. Bleed or Poison is pretty small. If you take Galewind here, you will have to lose one of your high efficiency Quick Recharge, Bleed, or Poison runes.

</details>

</div>

</div>

## Gems

The gem setup is static. **Emperor** takes a **Damage** gem. Do not move the **Cooldown** gem that is on **Mysterious Stampede** to any other skill.

<div class="setup-panel" data-accent="purple" markdown>

<div class="gem-priority" markdown>
<script type="application/json">
[{"col": "dmg", "items": ["emperor", "unlimitedshuffle", "spineflower", "evoke", "darkresurrection"]}, {"col": "cd", "items": ["unlimitedshuffle", "spineflower", "evoke", "darkresurrection", "lightstream", "stampede"]}]
</script>
</div>

</div>

<div class="setup-panel" data-accent="purple" markdown>
<div class="setup-notes" markdown>

<details class="setup-note" data-kind="tip" open markdown>
<summary><span class="setup-note-tag">Tip</span>Upgrade rule<span class="setup-note-arrow"></span></summary>

Priority in each column is top to bottom. Upgrade your DMG gems to be one level ahead of your CDR gems before upgrading CDR gems, following the priority order within each category. For example, if you can only have one gem at a higher level than the rest, prioritize **Emperor DMG**.

</details>

</div>
</div>

## DPS Cycle

The DPS cycle aims to make the most of our Ark Grid CDR engine, **Normal Enhancement** + **Stack Hold**, by sequencing skills so you can fit 1-2 long-cooldown skills into draw burst windows that proc Destiny many times. There is already a well-known opening cycle:

Opener
{ .rotation-stage }

<div class="rotation-line" markdown>
<script type="application/json">
["lightstream", "evoke", "darkresurrection", "returnskill", "tskill", "spineflower", "callofdestiny", "unlimitedshuffle", "stampede"]
</script>
</div>

[Trixion cycle examples (video)](https://youtu.be/YCwdAQ1sVFs){ .video-chip }

Looking at what this cycle accomplishes helps with sequencing later cycles, where cooldowns often won't align for an exact repeat. It also shows why you should follow it, or a slight variation, when entering a DPS phase (start of encounter, after mechanics/cutscenes):

<div class="rotation-notes" markdown>

1. Applies Stream early, allowing time for it to tick up to the maximum 27.6% Crit Rate self-buff.
2. Uses back-loaded skills early into the cycle to allow time to use other skills to stack adrenaline.
3. Follows a skill priority system that accounts for the damage of the skill proportionally to the casting animation time of each skill.
4. Applies our party synergy & Crit Damage self-buff before our skills begin doing damage.
5. Sandwiches 2 of our long cooldown skills within a draw burst window (Quick Draws + Meter Draws from Evoke, Dark Resurrection, T Leap node, Spineflower, and CoD), meaning a large amount of Destiny procs will instantly apply to them while they are at the highest value per proc.
    - Note that Spineflower is casted before Shuffle, this is due to casting animation time of Spineflower being significantly shorter than Shuffle, and having an extra chance to draw an identity card to help further reduce the cooldowns of Evoke, Dark Resurrection, T Skill, and Spineflower itself.
6. Uses Shuffle after a draw burst, meaning a slew of identity card buffs will be applied.
    - You can weave in a cast of Stampede before Shuffle to have it regenerate a stack during shuffle animation + any residual draws Destiny proc.
7. Uses Stampede to fill the remaining time before you can cycle main damage & draw skills again, either as a recovery skill where you aim to draw off it and proc Destiny, or as a preparation skill where you aim to draw something to enhance the damage of your upcoming cycle.

</div>

If you remove the Adrenaline stacking from the equation, as you should never need to think about its upkeep (as long as you are always hitting the boss whenever possible), then the order of **Evoke** and **Dark Resurrection** becomes flexible. Generally, use what comes up first, otherwise use **Evoke** first if both are up at the same time (assuming boss movement/pattern allows it).

Keeping these points in mind will allow you to maximize your damage output even though the skill order will vary beyond the opener cycle.

### What to delay

**Evoke** and **Dark Resurrection** are technically lower raw skill damage than **Shuffle** (without accounting for draw contribution), however, you could easily cast both of them in less time than it would take to fully channel **Shuffle**. Because of their low animation time cost they are extremely efficient and more worth prioritizing as soon as they become available. Accounting for their draws, even **Evoke** by itself surpasses **Shuffle** in damage contribution when you redistribute the **Emperor** card damage.

Pressing every skill the moment it becomes available yields 100% cast efficiency; delaying one eats into the next cast. If you have to choose between delaying a short skill (**Evoke**, **Dark Resurrection**, **Spineflower**) by the animation of **Shuffle**, or delaying **Shuffle** by the animation of **Evoke**, **Dark Resurrection**, **Spineflower**, or even **Call of Destiny**, delay **Shuffle**.

| Situation | Efficiency lost on the next cast |
|---|---|
| **Evoke** is up when you start channeling **Shuffle**, even if cast immediately after | ~20% on **Evoke** |
| **Evoke** comes up midway through **Shuffle** | ~10% on **Evoke** |
| **Evoke**, **Dark Resurrection** and **Shuffle** all up, and you cast the first two before **Shuffle** | ~8% on **Shuffle** |

<div class="setup-panel" data-accent="purple" markdown>
<div class="setup-notes" markdown>

<details class="setup-note" data-kind="tip" open markdown>
<summary><span class="setup-note-tag">Main</span>Main idea<span class="setup-note-arrow"></span></summary>

Losing ~8% efficiency on a 15.1% skill is better than losing ~10% or ~20% efficiency on a 15.6%+ / 13.4%+ skill (using Emperor Redistributed Damage Distribution).

</details>

</div>
</div>

## Damage Distribution

There is some room for deviation, but these percentages should roughly show the average case. A higher or lower **Emperor** proc rate than the expected ~20% could make your log look much different, as could **Wheel of Fortune** causing abnormal cast rates.

<div class="dps-showcase" markdown>
<div class="dps-showcase-frame" markdown>
<p class="dps-showcase-caption">Average damage distribution</p>
<div class="dps-chart" data-show-icons data-values="24.5,19.9,14.3,12.4,10,9.6,4.5,2.6,2.1" data-ids="emperor,tskill,unlimitedshuffle,spineflower,evoke,darkresurrection,other,stampedecod,knight"></div>

</div>
</div>

The second view redistributes **Emperor** card damage back into the skills whose draws contributed to it. It helps show each skill's real contribution, but the totals differ because it does not account for the CDR from **Normal Enhancement** Destiny procs or the identity card buffs.

<div class="dps-showcase" markdown>
<div class="dps-showcase-frame" markdown>
<p class="dps-showcase-caption">Emperor redistributed damage distribution</p>
<div class="dps-chart" data-show-icons data-values="23.1,15.6,15.1,13.4,13.4,11.3,4.1,4" data-ids="tskill,evoke,unlimitedshuffle,spineflower,darkresurrection,stampedecod,knight,other"></div>

</div>
</div>

<div class="setup-panel" data-accent="purple" markdown>
<div class="setup-notes" markdown>

<details class="setup-note" data-kind="example" markdown>
<summary><span class="setup-note-tag">Ref</span>Original pie charts<span class="setup-note-arrow"></span></summary>

![Average damage distribution pie chart](assets/guide/dps-average.png){ .setup-note-image .zoomable-image loading=lazy }

![Emperor redistributed pie chart](assets/guide/dps-redistributed.png){ .setup-note-image .zoomable-image loading=lazy }

</details>

</div>
</div>
