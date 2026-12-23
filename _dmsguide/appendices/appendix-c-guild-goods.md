---
title: Appendix C - Guild Goods
layout: doc
order: 103
toc: true
background_image: https://images.pexels.com/photos/3857508/pexels-photo-3857508.jpeg
---
## Guild Goods (GG)

Guild Goods is a DM shop system that allows Dungeon Masters to earn currency for running games and spend it on loot or other rewards for their DMPCs.

### How It Works
* **Earning GG:** DMs earn **1 Guild Good (GG)** each time they run a game.
* **Forgoing Loot:** DMs have the option to forgo rolling loot for a session to earn **1 additional GG** (2 GG total).
* **Spending GG:** You can spend your earned GG on any of the items listed in the [Guild Goods Shop Catalog](https://docs.google.com/document/d/1eeQD5ul9Tl2CB41KaamXtm2YO-rvdpNDFANuteT9rpg/edit?tab=t.0).

### Hawthorne Bot Commands

All Guild Goods balances and transactions are tracked through the Hawthorne bot:

* **`/hggoods gain`** - Log GG for running a game.
  * **Options:** `reason` (*Ran a game +1* or *Ran a game and forgo loot +2*), `session_name`, `note` *(optional)*
  * **Allowed Channels:** `#treasure-log`

* **`/hggoods spend`** - Spend GG from your balance.
  * **Options:** `amount` *(cannot exceed your current balance)*, `note` *(what you are spending it on)*
  * **Allowed Channels:** `#downtime`

* **`/hggoods balance`** - Check your current GG balance.
  * **Allowed Channels:** `#downtime`, `#treasure-log`, `#avrea-lookup`

### Session & Treasure Log Formatting

When logging these incentives, record them in your session log using the formats below, and run the `/hggoods gain` command when posting your DM loot in `#treasure-log`.

**Standard Reward (keeping rolled loot):**
> `DM Incentives: 1xGG`
> `DM Rewards: @falconxyx as Bryce Kingsley(20) gains 2300gp, 0Exp, 15dtp, 1GG and Talisman of Ultimate Evil.`

**Forgoing Loot (+1 Bonus GG):**
> `DM Incentives: 2xGG`
> `DM Rewards: @falconxyx as Bryce Kingsley(20) gains 2300gp, 0Exp, 15dtp, and 2GG.`