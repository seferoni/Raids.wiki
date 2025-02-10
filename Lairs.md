# Overview

The base game internally tracks different kinds of hostile locations, segregated by types which include unique locations (e.g., Black Monolith), passive locations (hideouts and caves), and lairs (bandit fortresses, nomad and barbarian camps, and most other hostile locations). Each of these locations have assigned to them a "resources" property, which (somewhat inconsistently) acts as a catch-all restraint on many other location properties, such as troop and loot composition.

With Raids active, lairs (and only lairs) now reflect new information on their tooltip, which now displays resource count and a new property called 'Agitation'.

| ![Primer](https://staticdelivery.nexusmods.com/mods/1688/images/643/643-1700276528-568654247.png) | 
|:--:| 
| *The second and third entries here are the lair's resources and current Agitation, respectively.* |

A lair's Agitation is increased as successive roaming faction parties within the territory of a lair are defeated by the player. If multiple eligible lairs are within proximity of the player, all lairs have their Agitation appropriately incremented if other conditions obtain.

As of v4.0.0, the primary mechanism by which a lair's Agitation is increased is through Edicts (more in the Edicts section).

As Agitation increases, lairs gain additional resources - the factor by which a lair's base resources are multiplied per agitation interval is (partly) user-configurable. Increases in Agitation allow for lairs to muster a larger number of more powerful troops in its garrison, and also to store more valuable loot in greater proportion within the lair's inventory. 

# Agitation

Agitation, as its name suggests, is an abstracted representation of the collective mental states of a lair's denizens/leader - more specifically, it denotes their perception of how much of the surrounding territories are within their control, and the degree to which they feel threatened by a persistent and hostile presence within their territory.

Agitation may occupy four states:

1. Relaxed, the default state, at which the actual resources of a lair is exactly its base resource count,
2. Cautious, an intermediate state,
3. Vigilant, an intermediate state,
4. Militant, the state occupied by lairs at maximum Agitation.

| ![Militant Lair](https://staticdelivery.nexusmods.com/mods/1688/images/643/643-1724132659-1004549317.png) | 
|:--:| 
| *The maximally Agitated state.* |

Agitation has a natural tendency towards stabilization - every in-game week that passes without further Agitation leads to a decrement of the total Agitation value. 

# Scaling

All lairs in the base game possess their own intrinsic resources values - for instance, barbarian sanctuaries have 325 resources, whereas hidden nomad camps have 180 resources. Raids does not directly modify these intrinsic values, but instead opts to scale them up as their Agitation value increases. The degree to which a lair's resources are scaled up is highly contingent upon its base resource value, but as a general rule of thumb, a lair's actual resource count will be roughly twice its base resource count when its Agitation is at its maximum value.

A lair's resources can never exceed 700 (as of v4.0.0), and lairs with higher base resource counts gain fewer resources per Agitation interval than lairs with lower base resource counts.
 
As a lair's resources scale in accordance with its Agitation, roaming parties spawned from the lair grow stronger accordingly. The degree by which such parties become stronger is user-configurable. 

As of v4.0.0, lairs also spawn parties more frequently as Agitation increases, more than halving its base spawn cool-down at maximum Agitation. The higher the Agitation, the tougher and more frequent the spawns.

Higher Agitation lairs contain increasingly rarer and more powerful troop types with late-game gear, a greater quantity and diversity of valuable loot, and significantly higher chances of having named weapons and armor. This is intended to provide the core motivation for players to engage with Agitation as a game mechanic. 

# Decay

Lairs do not remain Agitated forever - each lair loses one level of Agitation per in-game week, all other things being equal. This loss of Agitation is accompanied by a recalculation of the lair's resource count, named loot chance and garrisoned troop composition. In addition, the loss of Agitation triggers an appropriate depopulation of named items in the lair's inventory, which prevents undue accumulation of named items due to successive shifts in Agitation.

The tooltip also reflects new information pertaining to the number of days remaining before Agitation decay, only visible when a lair becomes Agitated. This information is crucial for the use of Edicts (see below).

| ![Decay](https://staticdelivery.nexusmods.com/mods/1688/images/643/643-1724132552-253003210.png) | 
|:--:| 
| *The number of days shown here correspond to the time remaining until the next Agitation decay.* |

To prevent Decay, a lair must be continually Agitated. Each increase in Agitation resets a lair's decay timer.

# Eligibility

Enemy camps that are not considered lairs by Raids will be entirely excluded from Agitation tracking and related procedures. These excluded camps typically include temporary bandit hideouts, small-scale nomad camps, orc-infested caves, etc. - locations that also tend to possess lower resource counts than lairs proper. While these locations are nominally unaffected by Raids' Agitation and Edicts systems, they do often carry Official Documents in their inventories, which are necessary for the production of Edicts.

# Named Loot

In the base game (barring contracts), the inventories of eligible lairs are populated with (generally faction-specific - Raids offers a configurable chance to decouple this relationship) named loot upon spawning, the chance of which is calculated by considering the lair's distance from settlements and its base resources. This inventory is essentially static - the named items held by a lair are permanent fixtures, unless cleared by appropriate contracts.

Raids adds upon this base chance by considering its Agitation. Further increases in Resources have no effect on a lair's named loot chance - the base chance is calculated on lair spawn and is therefore a static value. At maximum Agitation, all lairs gain a flat 40% (v4.0.0) chance to gain (or lose) named items. This ensures that all lairs, if the effort is taken to drive them to maximum Agitation, can feasibly drop named items.

A lair's eligibility to store (new) named items is evaluated once every Agitation cycle. Agitation decays trigger a depopulation of named loot. Increases in Agitation trigger a repopulation of named loot. The greater the Agitation, the greater the potential gain - but also the greater the potential loss.

Optimal use of new functionality brought about by Raids can lead to more named items in general for a given playthrough. To compensate for this, Raids offers a user-configurable setting to depopulate all lairs of their named loot (based on its named loot chance) on spawn, which ensures that all named items acquired thereafter are the direct result of engagement with Raids' systems. 

# Proximity

Proximity information is not conveyed explicitly. Players can check if they are within proximity of a lair (<6 tiles) by examining the lair's tool-tip and checking if Agitation information is displayed.

| ![Proximity](https://staticdelivery.nexusmods.com/mods/1688/images/643/643-1724132557-1067698717.png) | 
|:--:| 
| *This proximity threshold also applies to Edicts.* |

# Technical

Agitation updates do not occur as background processes, but are rather triggered by tool-tip events (hovering the cursor over a lair's sprite) or by combat events while within the proximity of a lair.

If a lair becomes the target of an active contract, Raids resets the lair's Agitation (and resources), depopulates its named loot pool appropriately, and exempts the lair from Raids' functionality until the contract is completed or aborted. In addition, Raids will not handle spawns that are the explicit target of an active contract, regardless of whether or not Raids is configured to scale roaming parties.

***
