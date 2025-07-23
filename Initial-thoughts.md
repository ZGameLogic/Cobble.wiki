Cobble is a city builder with emphasis on producing resources and fighting your friends. Resources are used to run buildings, upgrade buildings and build new buildings. Resources are also used to attack other towns.

# Resources
<ins>**Production**</ins> is used during construction to advance it. Building/upgrading buildings will cost a certain amount of production and depending on how many builders a player has available will progress that building that amount per game day. For example, an upgrade that costs 3 production in a town with 2 level 1 builders, which have a production of 1 each, will finish the upgrade in 2 game days with a leftover production of 1 on the last day.\
<ins>**Rations**</ins> are used to feed citizens and control a couple of mechanics. Your towns population cannot go up unless you have excess rations (more rations than current population).\
<ins>**Wood**</ins> is the most abundant resource and is used in upgrading and building. It is also used in many buildings as a consumption.\
<ins>**Stone**</ins> used in upgrading and building\
<ins>**Metal**</ins> used in upgrading and building\
<ins>**Magic**</ins> is used to power magical buildings

# Mechanics
### population
population is controlled by 2 things: Rations and housing. In order to grow your population the rations you produce per day has to be more than the current population. Rations are unable to be stockpiled. Housing is also needed for population to grow. 
### days
days are split up every 12 hours and resolve at noon and midnight. This is when buildings produce, consume and when population grows. Some resources that are produced cannot be stockpiled and anything that is not consumed that day will be lost.
### production
at the end of a day buildings can produce. the user can assign buildings a priority to produce 
### server boost
we need something for people when they server boost. Lets do like skins for buildings or something fun idk

# Buildings
| Building         | Produces           | Consumes    |
| ---------------- | ------------------ | ----------- |
| Town hall        | level cap, housing |             |
| Builder          | production         |             |
| Farm             | rations            | wood        |
| Fishery          | rations            | wood        |
| Logging camp     | wood               |             |
| Mine             | stone, metal       | wood, stone |
| House            | housing            |             |


# Military Buildings
| Building          | Produces           | Consumes     |
| ----------------- | ------------------ | ------------ |
| Archery Perch     | Range m            | wood, stone  |
| Spearmen Yard     | Melee m, Range m   | wood         |
| Knight Barracks   | Melee m            | metal        |
| Wizard Tower      | Magic m, Range m   | magic        |
| Alchemist Tent    | Magic m  Melee m   | magic, wood  |
| Beast Kennel      | Melee m, Special m | rations      |
| Summoner Crypt    | Special m          | magic        |
| Ballista Workshop | Siege m            | wood, metal  |
| Golem Foundry     | Siege m, Melee m   | magic, stone |

# Battles
Battles are simulated and fought out either in real time if clients are connected or as fast as they can be simulated if they aren't. Military force can be calculated by the productions of military buildings. Each military building that has an npc working it at the time of battles will produce x number of units depending on the level.

### Unit attributes
| Attribute        | Controls                                             |
| ---------------- | ---------------------------------------------------- |
| Movement Speed   | How fast the unit moves                              |
| Attack Speed     | How fast the unit attacks                            |
| Attack Damage    | The damage the unit does per attack                  |
| Attack Range     | The range the unit can attack                        |
| Special cooldown | How often special attacks can happen                 |
| Health           | How much damage the unit can take                    |
| Type             | The type of military this unit is                    |
| Weakness (maybe) | The military type this unit will take 2x damage from |

## PVE Battles
Sometimes randomly you can get attacked by NPCs

## PVP Battles
So I guess I have always wanted to implement some sort of match making system so we could probably do that based off a given players military power.

# Milestone features
## MVP
building
defending PVE

# Snap grid system
<img width="389" height="237" alt="image" src="https://github.com/user-attachments/assets/725f3c33-4665-46f6-8b12-19e219d3781b" />
