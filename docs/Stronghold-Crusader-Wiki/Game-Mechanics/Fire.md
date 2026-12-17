# Fire

Which buildings can burn, what sets them on fire, what a burning building suffers and how a fire is put out - read from the decompiled code of the vanilla game (Stronghold Crusader Extreme, Steam). Each rule names the function, its address and the lines it was read from. Building names are the game's own texts.

## Which buildings burn

| Factor | Buildings | What it means |
|---|---|---|
| 1 | Hovel, Woodcutter, Ox Tether, Iron Mine, Hunter's Post, Mercenary post, Barracks, Armory, Fletcher's Workshop, Poleturner's Workshop, Armorer’s Workshop, Tanner's Workshop, Brewery, Granary, Quarry, Apothecary, Engineer's Guild, Tunneler's Guild, Marketplace, Wheat Farm, Hops Farm, Apple Orchard, Dairy Farm, Mill, Stables, Chapel, Church, Cathedral, Gallows, Stocks, Maypole, Burning stake, Gibbet, Stretching Rack, Chopping Block, Dancing Bear, Outpost, Outpost Arab | burns; counts once when an event picks buildings to set on fire |
| 5 | Blacksmith's Workshop, Bakery, Inn, Oil Smelter | burns; counts five times when an event picks buildings to set on fire |
| 4 | Parade Ground, Campground | burns from any fire - also the owner's own - except fire from a fire thrower (fireIntensity 1); never picked by events; can burn again at once (no cooldown); goes out by itself (see below) |
| 0 | - | never burns (build-menu buildings below), also walls, gatehouses, BT_CAMPFIRE (type 51) and the siege tents |

<sub>Source: getBuildingFlammabilityFactor @ 00410920 lines 7-61. Building type 59 (the fifth parade ground) has only a placeholder name in the game's texts.</sub>

## What starts a fire

* A fire reaches a field with a building of another player: the building catches fire (lightUpBuilding). A player's own fire never lights his own buildings - only his own parade grounds and campground (factor 4). A building in its cooldown does not catch fire, and a fire on a flammable building that is not burning goes out at once.  
  <sub>Source: lightUpBuilding @ 0041c810 lines 24-50; called from IgniteFireAtMiniTile @ 004052e0 line 46, AFireSpreadFunction @ 004054e0 line 39, SomeFireSpreadFunction @ 00405130 line 35; UpdateFireEntity @ 00405680 lines 119-128</sub>
* Map-editor event 'fire' (single player): always hits the player at this computer, and only if he has a campground. It lights up to the given number of random buildings that do not burn yet and are not in their cooldown; blacksmith, bakery, inn and oil smelter are picked five times as often. The number is only an upper limit: after each fire the code takes the weight of building 2000 instead of the lit one, so later rounds can light nothing.  
  <sub>Source: spreadFireRandomlyToBuildings @ 00422c60 lines 21-83 (line 68 getBuildingFlammabilityFactor(2000)); called from MenuItemActionHandler_General_CreateEventCallbackFunction @ 004c1770 lines 28 and 434 and processSingleplayerEvents @ 004c31a0 line 1863</sub>
* Burning trees: a fire on a tree field lights the tree. Tree kinds 1 to 4 burn only when grown (stage 3 or more) and while at most 19 trees burn on the map (field3176 counts the burning trees, without kind 15); they then light their own field and the 8 around it with fire of level 2. Kind 15 (TT_APPLEUnk) lights only its own field. All other kinds do not burn: they are removed at once.  
  <sub>Source: lightUpTree @ 004f2280 lines 12-62; igniteFireAtTilesDistanceAway @ 004a2dd0 lines 36-48 and 138-147; updateTrees @ 004f3d60 lines 15, 83-87, 94-95</sub>

## A burning building

* A burning building takes damage every 20th pass (gameTicksLoadBalancer % 20 == 5): 4 for hovel, woodcutter, hunter's post and the four farms, 1 for all others. It burns until it is destroyed or put out; its fire counter (fireDuration, 16 bit, +1 per pass) only comes back to 0 after 65,536 passes - whether a building lasts that long is not measured.  
  <sub>Source: updateBuildings @ 00422e20 lines 120-140 and 153-154</sub>
* Parade grounds and the campground do not take the normal fire damage (they have no health of their own). Every 20th pass they lose 1; below 490 they are set back to 500 and the fire goes out by itself.  
  <sub>Source: updateBuildings @ 00422e20 lines 121, 141-150; DAT_BuildingTypeHasHealth at 0x5b9458 = 0 for types 53, 55-59 (base exe, 17.12.2026; no range in daten_abgleich.txt); processDamageToBuilding @ 00516b80 lines 126-128</sub>
* Once put out, a building cannot catch fire again for 2000 passes (cooldownTimer, counted down by 1 per building update). Parade grounds and the campground skip this check.  
  <sub>Source: extinguishBuildingFire @ 004109f0 line 23; lightUpBuilding @ 0041c810 lines 24-37; updateBuildings @ 00422e20 lines 169-172</sub>
* When your own building catches fire the warning sound General_Warning16.wav plays (code comment 'Buildings are on fire') - only when more than 800 passes lie since the last time.  
  <sub>Source: lightUpBuilding @ 0041c810 lines 65-71</sub>
* The AI's fire ballista aims only at buildings that do not burn yet and can burn (not factor 0 or 4), within its search radius (52, Team-Liga 37).  
  <sub>Source: aiFindBuildingToAttack @ 00419eb0 lines 27-35, called only from UpdateFireBallista @ 00577cc0 line 80; Liga: code_abgleich PUSH 0x34 -> 0x25 at 00577e01</sub>
* A field fire burns out by itself: its counter goes up by 2 per step and it goes out after the 5th step. Its level stays until then - the check 'at 6 drop to level 2' never hits, because the counter is odd when it is checked. On a burning building it is kept alive at level 3 or more for as long as the building burns.  
  <sub>Source: UpdateFireEntity @ 00405680 lines 107-137</sub>

## Putting it out

* Only the fire watch puts out burning buildings (parade grounds and the campground go out by themselves, see above). He belongs to a well or water pot - the water pot has 3 of them - and looks for the nearest burning building of his own team that he can walk to (allies' buildings too); there is no range beyond that. He walks to its entrance and throws water.  
  <sub>Source: UpdateFireWatch @ 00543340 lines 75-92 and 151-206; findClosestReachableAlliedBuilding @ 00410b10 lines 17-49 (distance limit 1000, reachability check); workers of the water pot: 0040f9d0 lines 77-94 (the well: not read)</sub>
* One throw puts the whole building out at once, and every building placed together with it (same uidWhenPlaced) too.  
  <sub>Source: UpdateFireWatch @ 00543340 lines 256-279; extinguishBuildingFire @ 004109f0 lines 17-57</sub>
* Fire on open ground and on pitch ditches is not put out by anyone; it burns out by itself.  
  <sub>Source: extinguishBuildingFire is called only from UpdateFireWatch @ 00543340 lines 261, 275 and updateBuildings @ 00422e20 line 148</sub>
* In fire from a fire thrower the fire watch takes no damage at all: his 1 is halved and rounded down to 0 (the 1 itself is in the table of part 3).  
  <sub>Source: processFireDamageToUnit @ 00532460 lines 25-27 and 32-34</sub>

---

*Read from the game code by the SamurAI project; the same rules with the Team-Liga values are on its wiki page.*
