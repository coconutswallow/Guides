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
* **Forgoing Loot:** DMs have the option to forgo rolling DM loot for a session to earn **1 additional GG** (2 GG total).
* **Spending GG:** You can spend your earned GG on any of the items listed below:

### Guild Goods Catalog

| Cost | Reward | Restrictions / Conditions |
|---|---|---|
| 1 GG | Replace loot roll with a Pet | — |
| 1 GG | Gain a Trinket | — |
| 1 GG | Add up to 2 official Minor Properties to DM Loot obtained from this session or redeemed from this shop | Maximum of 2 Minor Properties per item. Excludes Guardian and Unbreakable. Choices for properties such as Language or Sentinel must be declared immediately. |
| 1 GG | Gain 2 Renown with a Faction | Must already have at least 1 Renown with the Faction. |
| 1 GG | 1 hour of DM EXP | — |
| 2 GG | Gain a seasonal T0 award | Must be from an ongoing event. |
| 2 GG | 1 free A La Carte Rework Token | This is equal to one change. |
| 5 GG | Learn 1 Language | Must be from the Standard list. |
| 5 GG | Gain a Parcel of Land | Must be in a major city outside of Hawthorne, as described in the Allowed Content. |
| 8 GG | 25% off the total cost of a Story Rework | — |
| 10 GG | New Level 11 PC | Starts with 2 T0, 3 T1, and 1 T2. |
| 30 GG | New Level 17 PC | Starts with 2 T0, 4 T1, 3 T2, and 1 T3. Redeemable once per calendar year. |
| 6 GG | Replace loot roll with a choice of T1/T2/T3/T4 Consumable, Charm, or Mount | Recipient must be of the appropriate tier. |
| 12 GG | Replace loot roll with a choice of T1/T2/T3/T4 Permanent, Dark Gift, or Supernatural Gift | Recipient must be of the appropriate tier. |
| 18 GG | Replace loot roll with a choice of T1+/T2+/T3+ Consumable, Charm, or Mount | Recipient must be of the appropriate tier. |
| 36 GG | Replace loot roll with a choice of T1+/T2+/T3+ Permanent, Dark Gift, or Supernatural Gift | Recipient must be of the appropriate tier. |
| 30 GG | Replace loot roll with a choice of T4+ Consumable, Charm, or Mount | Recipient must be of the appropriate tier. |
| 60 GG | Replace loot roll with a choice of T4+ Permanent, Dark Gift, or Supernatural Gift | Recipient must be of the appropriate tier. |
| 48 GG | Replace loot roll with a choice of TS Consumable, Charm, or Mount | Recipient must be of the appropriate tier. |
| 96 GG | Replace loot roll with a choice of TS Permanent, Dark Gift, or Supernatural Gift | Recipient must be of the appropriate tier. |
| 15 GG | Gain a Sailing Ship | Awarded to a character of your choice. |
| 30 GG | Gain a Warship | Awarded to a character of your choice. |
| 35 GG | Gain a Wasp | Awarded to a character of your choice. |
| 60 GG | Gain a Starmoth | Awarded to a character of your choice. |


### Hawthorne Bot Commands

All Guild Goods balances and transactions are tracked through the Hawthorne bot:

* **`/hggoods gain`** - Log GG for running a game.
  * **Options:** `reason` (*Ran a game +1* or *Ran a game and forgo loot +2*), `session_name`, `note` *(optional)*
  * **Allowed Channels:** `#treasure-log`

* **`/hggoods spend`** - Spend GG from your balance.
  * **Options:** `amount` *(cannot exceed your current balance)*, `note` *(what you are spending it on)*
  * **Allowed Channels:** `#downtime`

* **`/hggoods balance`** - Check your current GG balance.
  * **Allowed Channels:** `#avrae-lookup`

### Session & Treasure Log Formatting

When logging these incentives, record them in your session log using the formats below, and run the `/hggoods gain` command when posting your DM loot in `#treasure-log`.

**Standard Reward (keeping rolled loot):**
> `DM Incentives: 1xGG`
> `DM Rewards: @falconxyx as Bryce Kingsley(20) gains 2300gp, 0Exp, 15dtp, 1GG and Talisman of Ultimate Evil.`

**Forgoing Loot (+1 Bonus GG):**
> `DM Incentives: 2xGG`
> `DM Rewards: @falconxyx as Bryce Kingsley(20) gains 2300gp, 0Exp, 15dtp, and 2GG.`