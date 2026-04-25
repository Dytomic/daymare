# Daymare.me

**Action MMORPG** - concept and design materials, drafted 2021–2022.
Archived as a portfolio artifact; no longer in active development.

> The game's name is a wordplay of *"Me Hallucinating"*.

| | |
| --- | --- |
| **Game Theme** | Anime, Cute, Post-Apoc |
| **Style** | Gacha |
| **Type** | PvP |

**Also in this repo:**

- [`ui-mockup/index.html`](ui-mockup/index.html) - interactive UI mockup (2022); open in a browser and hover annotated regions. HD source at [`ui-mockup/images/ui-overview-hd.jpg`](ui-mockup/images/ui-overview-hd.jpg).
- [`figures/`](figures/) - figures used below

---

## Prologue

In a world where humans and monsters tried to coexist, a natural disaster brought the two beings to clash into a worldwide battle.

After the disaster, only a few survived, many with terrible injuries.

The famous Scientist, Doctor Rassler, for months enclosed in his laboratory, developed a technology capable of both - saving lives, preventing wars, and of course, merging the two species.

---

## Character Development

![Character emotion states - Normal, Happy, Sad, Funny - each tied to an attribute bonus](figures/emotion-states.jpg)

| Emotion | Bonus |
| --- | --- |
| Normal | Bonus to Normal-attribute attacks |
| Happy | Bonus to Fire-attribute attacks |
| Sad | Bonus to Ice-attribute attacks |
| Funny | Bonus to Thunder-attribute attacks |

### Cluster Creator

![Cluster Creator - base character, transformed form, and modular monster body parts: heads (H1–H3), arms (A1–A3), torso (T1–T3), legs (L1–L3)](figures/cluster-creator.jpg)

The Cluster Creator system allows players to merge their looks with their battle abilities.

---

## The Soul Tank

D.R., founder of the Chi-MERA project, developed a portable tool capable of allowing humans to synthesize and merge with monster Spirits and Body parts through a magical process called **Soul-Synthesis**.

### Equipment System

![Soul Tank UI - Spirits/Cluster tabs, equipment slots (4 body parts + Fashion + Emotion), character preview, attributes panel (ATK 999 / DEF 999), Apply / Reset buttons](figures/soul-tank-clusters.jpg)

Soul Tank allows players to find monster parts and contain them in a synthesized state in their inventory.

Those parts are called **Clusters**. The Soul Tank allows for "cluster-ing" together:

- 4 body parts
- 1 Fashion apparatus
- 1 Emotion apparatus *(player can select their starting emotion at character creation)*

### Fashion

- **Fashion (Soul Tank)** - gives a monster's trait to the character (stats / effect).
- **Fashion (Cluster)** - gives a monster's trait in their premium version (visual).

### Emotion

- **Emotion (Soul Tank)** - gives a human's trait to the character (status / effects).
- **Emotion (Cluster)** - gives a "morale-type" auto-buff at battle start.

> e.g. *Sadness Emotion = Normal Attack Defense + X%*

The Emotion's buff lasts only for 30 seconds after the battle starts and won't reactivate until a new battle session is started.

### Cluster Attributes

The Clusters (i.e. the game's equipment) are obtained in-game through bosses and quests, and from the in-game Cluster Gacha mechanism. They always generate with random attributes defined by a certain mechanism *(tl;dr)*.

### Cluster Ability

Each of the 6 main clusters also comes with an **Active Ability**.

- Active abilities are randomly applied in sets of **3 per Cluster**.
- Active abilities are randomly applied in **Skill Level (1–10)**.
- Active abilities are capped - only one out of 3 can have **SKLV > 6**.
- Clusters are the only way for players to get Active Skills.

> *Clusters define what you are in battle.*

---

## Spirits

![Soul Tank UI - Spirits view with empty slots and Tank Capacity 999](figures/soul-tank-spirits.jpg)

- Spirits are captured after defeating monsters or from Soul Gachas.
- Spirits are a form of energy developed on death by monster species.
- Soul Tank can synthesize Spirits into Crystals the player can use in their soul tank slots.
- Each Spirit has a specific **Cost**, and the Soul Tank a **Capacity**.

When placing a Soul in the Soul Tank, the Soul Tank Cost value is deducted from the available capacity. Otherwise, the soul cannot be installed in the tank.

The Soul Tank Capacity amount increases with the character's level.

---

## Adventure Start

Our character awakes from war's battlefield severely injured and requires immediate transplant to survive. Lost memories and without knowing wealth, our alter-ego is sent to the Chi-MERA laboratories as a guinea pig. However, that night, a big riot gives a great escape chance...

---

## Gameplay

After the story events and mini-tutorial, the character is back to its lobby - a ruined house that requires repairs. The war's results.

From the lobby, the character can:

- accept daily missions
- participate in events and PvP maps
- enter the **1v1 PvP Arena**
- play **Fast 5v5 PvP**

The rewards from PvP are **Remembrance Scrolls** that the player can use to purchase from the PvP Store, and occasionally trade-in for in-game premium currency (i.e. on holidays or special dates, like the launch of updates or events with a cap limit).

> All PvP Deaths in 1v1 and 5v5 are broadcast to the world's system chat log.

### The Dungeons

Randomly generated dungeons with randomly assembled enemies and loot. Level-selected players are also added to participate in these special maps. They're structured as an open area with treasure chests (containing consumables and, at low rate, spirit capsules - which allow trading of spirits with other players).

Players can team up in these open areas.

### Inferno

A large-scale "kill till you're dead" battle where the player is sent against packs of enemies until it perishes.

The challenge updates weekly and the prizes are sent to the player's in-game mail right after participating, a maximum of 3 times.

### Abyss

Classic map where you fight increasing-difficulty enemies and get loot at each stage. Loot is randomly sorted and leveled.

### Daily Random Quests

Automatically generated daily quests that reward a medium amount of premium currency.

> Premium currency cannot be traded.
> Items purchased with Premium Currency (free) cannot be traded.

### Auction

Players can trade their Clusters with other players. There's a fee to pay in Premium Currency to activate this system.

---

## Rank

Like every gacha game, there's a rank system. When completing quests and missions - including PvP - rank EXP is acquired.

- High-Rank levels enable an increase in the rarity of contents found in personal challenges, daily missions, etc.
- The high-Rank level also increases A.I. of PvE enemies.

---

## Monetization

### Cluster Gachas

*(The gacha also includes all previous monsters and their parts.)*

Every week a new monster is released to the game, and with it:

- Body parts (clusters)
- Abilities (trait)
- Fashion (looks)

### Soul Gachas

Every week a pool of souls is put together with rare ones, at cost of premium currency each summon - and less with **10+1 summon**.

> Top-tier prize rate: **3%**

### VIP

- VIP players have anticipated access to open areas (dungeons) not released to the public.
- VIP players can access more content than F2P.

---

## Status & License

Archived as a portfolio artifact. Issues and pull requests are not monitored.
All rights reserved © Dytomic.
