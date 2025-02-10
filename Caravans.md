# Overview

Neither trade nor supply caravans are especially attractive beyond the early-mid game for a number of reasons. Although Raids alone is not intended to dramatically change that, it is designed with the intent to give significantly greater depth to caravan raids for those inclined to go outlaw.

Raids attempts to accomplish this by tracking caravan Cargo and Wealth, two new properties derived directly from that of their origin settlement.

| ![Cargo & Wealth](https://staticdelivery.nexusmods.com/mods/1688/images/643/643-1700276534-514170197.png) | 
|:--:| 
| *The fourth entry from the top down displays a caravan's Cargo, and the succeeding entry its Wealth.* |

## Wealth

Like the Agitation property of lairs, caravan Wealth can occupy four values, (1–4). Wealth primarily controls two things - the total number of items of a particular Cargo type in a caravan's inventory, and the total number of reinforced troops for a given caravan's troop composition.

Wealth is determined by the state of affairs of the caravan's originating settlement, taking into account its size, ownership, and ongoing situations.

As of v1.1.0, attacking caravans now incurs the "Ambushed Trade Routes" situation on the originating settlement. If the situation is already present, its duration is extended by an additional 4 days, up to a maximum of 16 days. This situation alone is very often enough to reduce the Wealth of outgoing caravans, so players are encouraged to remain mobile and cycle between different settlement targets regularly.

Military settlements and southern city-states provide a flat +1 to the wealth of their own caravans. Settlements of the largest size provide an additional +1. Settlements with more positive situations than negative also provide an additional +1 (conversely, settlements with more negative situations incur -1 to Wealth). Finally, there is a base random offset that provides either +1 or +2 to the overall Wealth value of a caravan. This does effectively mean that smaller, non-military settlements can never produce a caravan of the highest Wealth value (4), whereas southern city-states can never produce caravans with a Wealth value below 3, making them the most consistently lucrative targets for caravan raiders.

## Cargo

Caravan cargo can be either of the type Supplies or Trade. These categories mimic vanilla nomenclature and therefore mostly separates food produce (along with tools, meds, and ammo) from trade goods.

Caravans with Supplies or Trade cargo will have their inventory populated by items directly drawn from the produce of their origin settlement, just as in the base game. This can dramatically change the value of a caravan's inventory - a lowly village with only a Mushroom Grove produces far less valuable caravans than an equivalent settlement with an Amber Collector. Paying attention to the attached buildings of a settlement is key to rewarding caravan raids.

Conversely, some rarer caravans spawn as wildcards, not drawing their inventories from their origin settlement's produce - these caravans have the Assorted cargo type and will have (mostly) random cargo, drawn from both Supplies and Trade items. This should ensure that all settlements have the capacity to produce caravans with worthwhile loot, albeit with varying frequency. 

The final cargo type is Unassorted, which essentially follows base game goods distribution mechanisms, but scaled by Wealth. The Assorted and Unassorted cargo types are the types Raids defaults to when a caravan's origin settlement is not eligible to produce caravans with Supplies or Trade cargo types. 


| ![Cargo](https://staticdelivery.nexusmods.com/mods/1688/images/643/643-1724132896-651726453.png) | 
|:--:| 
| *The Assorted and Unassorted cargo types are, by design, relatively uncommon.* |

## Troop Composition

The nature of a caravan's Cargo and Wealth also now dictates its troop composition. While no changes have been directly made to the vanilla spawn list or spawning procedures, Raids dynamically reinforces caravan troop composition upon spawn in accordance with assigned parameters.

For non-military caravans, reinforcement draws from mercenary troop pools, whereas military caravans draw further from their own troops - for the caravans with high caravan Wealth and Cargo, the strongest troops in the game make an appearance, including Hedge Knights, Swordmasters, and Master Archers (and more).

Southern caravans will also make use of their own faction-specific elite troop types. As southern city-states tend to much more consistently produce wealthier caravans, caravan raiders can expect southern caravans to be more consistently guarded by stronger troops.

The appearance of stronger troop types is tethered to the passage of time in the game world. Raids will not spawn caravans bearing named loot or powerful troops until a certain number of days have elapsed within the current playthrough.

## Named Loot

Past the 50th day of a campaign, caravans that spawn with the highest possible Wealth value (4) have a chance to carry named items (in addition to their ordinary Cargo). This chance is, by default, 5% (v4.0.0) per spawn, if conditions obtain. These restrictions ensure that such caravans are quite rare - and when they do occur, they will never carry more than one named item at a time, and will always be fiercely guarded by the strongest enemies in the game.

| ![Named Loot](https://staticdelivery.nexusmods.com/mods/1688/images/643/643-1700276584-847238544.png) | 
|:--:| 
| *Caravans like the one pictured are exceedingly rare.* |

### Technical


Raids intercepts caravan spawn orders, calculates and applies the Cargo and Wealth flags to the caravan, reinforces its troops as appropriate, and then ceases operation.

Raids does not remove items added to Caravans from the base game, but instead only adds upon it. If a caravan's Cargo is flagged as Trade but the attached buildings of a settlement do not produce trade goods, Raids reassigns the caravan to have either the Assorted or Unassorted cargo types.

Raids is written to ignore caravans that spawn as part of an active contract. Therefore, escort caravan contracts function identically to the base-game, as do contracts that involve intercepting and destroying hostile caravans.

***
