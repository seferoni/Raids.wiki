# Overview

| ![Primer](https://staticdelivery.nexusmods.com/mods/1688/images/643/643-1724132548-2012345319.png) | 
|:--:| 
| *Edict functionality is handled largely through item events.* |

Raids conceives of a system of modifiers to lair behaviour through Edicts, which are consumable items with an array of different effects. These effects can range from simply incrementing a lair's Agitation or tuning its loot distribution to significantly altering the strength of parties spawned by the lair. These effects can be temporary or permanent, and can be combined and used sequentially to achieve desired behaviours. 

Edicts are designed to reward thoughtful and meticulous play, and to add a rich and complex layer of strategy to lairs as a game mechanic.

# Function

Edicts, when used, affect all lairs within proximity. Each lair has a maximum of three Edict slots.

Edicts can have effects that are either temporary or permanent. Permanent Edicts persist (irrespective of Agitation changes) until the affected lair becomes the target of an active contract. Permanent Edicts can also be removed by a unique Edict known as the Edict of Nullification.

The effects of temporary Edicts persist until the affected lair undergoes an Agitation decay, or becomes the target of an active contract. Increases in Agitation trigger a refresh of the effects of all temporary Edicts, extending their durations until the next Agitation decay.

Temporary Edicts have the unique property of vacating their occupied slot once in effect, allowing players to apply multiple temporary Edicts in succession, all active at once (until the next Agitation update). Permanent Edicts occupy an Edict slot indefinitely (unless removed), independent of Agitation.

Edicts always occupy one of two states:

* Active, which is the default state and signifies an edict in operation, and
* Discovery, which is the initial, inoperative state occupied by a recently dispatched Edict.

| ![Edict States](https://staticdelivery.nexusmods.com/mods/1688/images/643/643-1724133126-285749360.png) | 
|:--:| 
| *Edicts enter different states after a specified number of days have elapsed.* |

Active temporary Edicts (displayed in the History entry of the tooltip) will be cleared when a lair's Agitation decays, but temporary Edicts in Discovery will not. Permanent Edicts are never cleared.

If all three Edict slots of a lair are occupied by permanent Edicts, no further Edicts can be applied to that lair.

# Acquisition

Edicts are acquired through the use of official documents. Official documents can be found in the inventories of lairs, passive locations (hideouts, smaller camps, non-lair, non-unique locations), and caravans.

When used, all other things being equal, official documents produce a random Edict, chosen from 9 types (v4.0.0). The outcome of any Edict generation can be modulated through the use of writing instruments, which are sold in the marketplaces of large cities and citadels. Through writing instruments, players can also consistently acquire Edicts of Agitation, which constitute the primary mechanism by which Agitation is raised.

Lairs carry up to four official documents, scaling linearly with their current Agitation. At baseline Agitation (Relaxed), lairs still carry a minimum of one official document. Passives carry a random number of official documents, but never greater than two at any given time.

Each caravan will also carry no more than two of these items at a time. The base chance for acquiring an official document from a caravan is user-configurable. Supply caravans have an added +35% (v4.0.0) chance to carry an official document within their inventories. The chance to carry official documents is influenced by a caravan's Wealth.When acquired and present in the player's inventory, right-clicking on the Official Document item icon will produce a random Edict.

# Types

As of v4.0.0, there are 9 Edicts in Raids, each with varying effects and persistence conditions, all of them designed to be highly impactful. A full list has been provided in the Articles section.

Each Edict, besides having either permanent or temporary effects, has its own Discovery period, which also behaves as an indirect constraint on the maximum number of concurrent edicts that can be activated within a particular Agitation decay interval. Temporary Edicts tend to have significantly shorter Discovery periods than permanent Edicts.

The effects of different Edicts can scale with respect to a lair's Agitation, Resources, or they may not scale at all (Static). As lairs come with widely varying base resource values, some Edicts may prove much more effective on particular lairs than others. Edicts that possess non-static scaling modalities tend to scale very strongly with their associated properties. Players looking to maximize the utility of a particular Edict should pay close attention to this.

# Factions
﻿
By default, only the lairs of brigands, nomads, zombies, and barbarians can be targeted by Edicts.

All other factions (goblins, orcs, and ancient undead) will require a special Edict (an Edict of Legibility) to be able to be targeted by other Edicts. This Edict is permanent, and will therefore leave only two vacant slots for other Edicts to take effect. This restriction exists owing to the fact that lairs occupied by these factions tend to have very high resource values, and can possess garrisons strong enough to rival that of legendary locations.

Lairs with hidden banners can never targeted by Edicts, regardless of the inhabiting faction.

# History

As stated above, Raids cycles out temporary Edicts from their occupied slot the moment they come into operation. To ascertain which temporary Edicts have been applied, Raids keeps a record of the same and displays this list at the bottom of a lair's tool-tip. 

| ![History](https://staticdelivery.nexusmods.com/mods/1688/images/643/643-1724133187-5574901.png) | 
|:--:| 
| *The final entry in this tool-tip lists all of the temporary Edicts in effect.* |

This allows players to keep track of what edicts are active for a lair within a given Agitation cycle.

# Technical

Edicts cannot be applied to lairs that are active contract targets. Upon becoming the target of a contract, a lair clears its active Edicts and purges its Edict History. This is done to ensure contract balancing and type distribution (globally) is preserved.

Edict effects are applied only when an active Edict exits the Discovery period, and upon refresh (IE, upon Agitation increment). Edict timers are tracked only through tool-tip events (as with Agitation). 

***

