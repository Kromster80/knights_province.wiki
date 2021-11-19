### States

States are queried in a form `States.STATE_NAME(STATE_PARAMETERS)` like so:
```pascal
    if States.StatPlayerCount > 5 then
      unitCnt := States.StatUnitCount(1);
```

Version column description:  
<sub>"-" Means this state was added from the start.</sub>  
<sub>"5678" Means this state was introduced in revision 5678.</sub>  
<sub>"-5678" Means this state was removed in revision 5678.</sub>

| Ver<br/>sion | State description | Parameters<br/>and types | Returns |
| ------- | ------------------------------------ | -------------- | ------- |
| 8721 | <a id="CampaignMissionCount">CampaignMissionCount</a><sub><br/>Get total number of missions in the current campaign. Campaign-only action!</sub> | <sub></sub> | <sub>Integer</sub> |
| 8723 | <a id="CampaignMissionWon">CampaignMissionWon</a><sub><br/>See if the mission was won. Campaign-only action!</sub> | <sub>**aMission**: Integer; //_mission index to check_</sub> | <sub>Boolean</sub> |
| 7969 | <a id="EntityType">EntityType</a><sub><br/>Get the entity type by its UID (0 - unknown or none, 1 - Unit, 2 - House, 3 - UnitGroup, 4 - Stockpile)</sub> | <sub>**aEntityID**: Integer;</sub> | <sub>Integer</sub> |
| -8743 | <a id="FogRevealed">FogRevealed</a><br/>&#x274C;`Removed`<br/><sub>*Method was removed, use <a href="#PlayerFogRevealed">PlayerFogRevealed</a> instead*</sub><sub></sub> | <sub>**aPlayer**: Integer; <br/> **aX**: Word; <br/> **aY**: Word;</sub> | <sub>Boolean</sub> |
| - | <a id="GameTime">GameTime</a><sub><br/>Deprecated. Please use the time provided by OnTick event</sub> | <sub></sub> | <sub>Cardinal</sub> |
| - | <a id="GroupAt">GroupAt</a><sub><br/>Return UID of a group at requested coordinates</sub> | <sub>**aX**: Word; <br/> **aY**: Word;</sub> | <sub>Integer</sub> |
| - | <a id="GroupColumnCount">GroupColumnCount</a><sub></sub> | <sub>**aGroupID**: Integer;</sub> | <sub>Integer</sub> |
| - | <a id="GroupDead">GroupDead</a><sub><br/>See if the group is dead (all members are dead)</sub> | <sub>**aGroupID**: Integer;</sub> | <sub>Boolean</sub> |
| 5632 | <a id="GroupIsIdle">GroupIsIdle</a><sub><br/>See if the group is idle (ready to take orders)</sub> | <sub>**aGroupID**: Integer;</sub> | <sub>Boolean</sub> |
| - | <a id="GroupMember">GroupMember</a><sub><br/>Get N-th group member</sub> | <sub>**aGroupID**: Integer; <br/> **aMemberIndex**: Integer;</sub> | <sub>Integer</sub> |
| - | <a id="GroupMemberCount">GroupMemberCount</a><sub><br/>Returns how many member there are in this group</sub> | <sub>**aGroupID**: Integer;</sub> | <sub>Integer</sub> |
| - | <a id="GroupOwner">GroupOwner</a><sub><br/>Returns to which Hand this group belongs</sub> | <sub>**aGroupID**: Integer;</sub> | <sub>Integer</sub> |
| - | <a id="HouseAt">HouseAt</a><sub><br/>Get the house at coordinates</sub> | <sub>**aX**: Word; <br/> **aY**: Word;</sub> | <sub>Integer</sub> |
| - | <a id="HouseDamage">HouseDamage</a><sub><br/>Check house damage</sub> | <sub>**aHouseID**: Integer;</sub> | <sub>Integer</sub> |
| -7015 | <a id="HouseDeliveryBlocked">HouseDeliveryBlocked</a><br/>&#x274C;`Removed`<br/><sub>*Method was removed, use <a href="#HouseWareBlock">HouseWareBlock</a> instead*</sub><sub></sub> | <sub>**aHouseID**: Integer; <br/> **aWareType**: TKMWareType;</sub> | <sub>Boolean</sub> |
| - | <a id="HouseDestroyed">HouseDestroyed</a><sub></sub> | <sub>**aHouseID**: Integer;</sub> | <sub>Boolean</sub> |
| -6102 | <a id="HouseHasOccupant">HouseHasOccupant</a><br/>&#x274C;`Removed`<br/><sub>*Method was removed, use <a href="#HouseHasWorker">HouseHasWorker</a> instead*</sub><sub></sub> | <sub>**aHouseID**: Integer;</sub> | <sub></sub> |
| 6102 | <a id="HouseHasWorker">HouseHasWorker</a><sub><br/>Check if the house has a worker assigned to it</sub> | <sub>**aHouseID**: Integer;</sub> | <sub>Boolean</sub> |
| - | <a id="HouseIsComplete">HouseIsComplete</a><sub><br/>Check if house is complete</sub> | <sub>**aHouseID**: Integer;</sub> | <sub>Boolean</sub> |
| - | <a id="HouseOwner">HouseOwner</a><sub><br/>See to which player the house belongs</sub> | <sub>**aHouseID**: Integer;</sub> | <sub>Integer</sub> |
| - | <a id="HousePositionX">HousePositionX</a><sub></sub> | <sub>**aHouseID**: Integer;</sub> | <sub>Integer</sub> |
| - | <a id="HousePositionY">HousePositionY</a><sub></sub> | <sub>**aHouseID**: Integer;</sub> | <sub>Integer</sub> |
| - | <a id="HouseRepair">HouseRepair</a><sub><br/>Check if house repair is enabled</sub> | <sub>**aHouseID**: Integer;</sub> | <sub>Boolean</sub> |
| 4820 | <a id="HouseTrainQueuePeek">HouseTrainQueuePeek</a><sub><br/>Get the unit type in the houses training queue (School/Fort/Barracks)</sub> | <sub>**aHouseID**: Integer; <br/> **QueueIndex**: Integer;</sub> | <sub>TKMUnitType</sub> |
| - | <a id="HouseType">HouseType</a><sub><br/>Get the house type</sub> | <sub>**aHouseID**: Integer;</sub> | <sub>TKMHouseType</sub> |
| 7021 | <a id="HouseWareBlock">HouseWareBlock</a><sub><br/>Lookup spacious house ware delivery policy. Works only for spacious houses (Camp, Fort, Store, Barracks)</sub> | <sub>**aHouseID**: Integer; <br/> **aWareType**: TKMWareType;</sub> | <sub>Integer //0 - allow, 1 - block, 2 - evacuate</sub> |
| - | <a id="HouseWareInside">HouseWareInside</a><sub></sub> | <sub>**aHouseID**: Integer; <br/> **aWareType**: TKMWareType;</sub> | <sub>Integer</sub> |
| 10399 | <a id="HouseWaresBlock">HouseWaresBlock</a><sub><br/>Lookup common ware delivery policy. Works only for common houses</sub> | <sub>**aHouseID**: Integer;</sub> | <sub>Integer //0 - allow, 1 - block</sub> |
| - | <a id="HouseWeaponsOrdered">HouseWeaponsOrdered</a><sub><br/>Get the amount of weapons ordered in the house</sub> | <sub>**aHouseID**: Integer; <br/> **aWareType**: TKMWareType;</sub> | <sub>Integer</sub> |
| - | <a id="HouseWoodcutterChopOnly">HouseWoodcutterChopOnly</a><sub></sub> | <sub>**aHouseID**: Integer;</sub> | <sub>Boolean</sub> |
| - | <a id="IsFieldAt">IsFieldAt</a><sub><br/>Check if there is a field owned by player at coordinates</sub> | <sub>**aPlayer**: Integer; //_Player - player to whom field must belong. -1 stands for any player_ <br/> **aX**: Word; <br/> **aY**: Word;</sub> | <sub>Boolean</sub> |
| - | <a id="IsOrchardAt">IsOrchardAt</a><sub><br/>Check if there is a orchard owned by player at coordinates</sub> | <sub>**aPlayer**: Integer; //_Player - player to whom orchard must belong. -1 stands for any player_ <br/> **aX**: Word; <br/> **aY**: Word;</sub> | <sub>Boolean</sub> |
| - | <a id="IsRoadAt">IsRoadAt</a><sub><br/>Check if there is a road owned by player at coordinates</sub> | <sub>**aPlayer**: Integer; //_Player - player to whom road must belong. -1 stands for any player_ <br/> **aX**: Word; <br/> **aY**: Word;</sub> | <sub>Boolean</sub> |
| - | <a id="PeaceTime">PeaceTime</a><sub><br/>Get the peacetime (in game ticks)</sub> | <sub></sub> | <sub>Cardinal</sub> |
| - | <a id="PlayerAllianceCheck">PlayerAllianceCheck</a><sub></sub> | <sub>**aPlayer1**: Integer; <br/> **aPlayer2**: Integer;</sub> | <sub>Boolean</sub> |
| - | <a id="PlayerColorText">PlayerColorText</a><sub><br/>Get the string with color code of the player (adjusted brighter for text display)</sub> | <sub>**aPlayer**: Integer;</sub> | <sub>UnicodeString</sub> |
| - | <a id="PlayerDefeated">PlayerDefeated</a><sub></sub> | <sub>**aPlayer**: Integer;</sub> | <sub>Boolean</sub> |
| - | <a id="PlayerEnabled">PlayerEnabled</a><sub><br/>Check if hand is enabled (chosen to be played by anyone on mission start)</sub> | <sub>**aPlayer**: Integer;</sub> | <sub>Boolean</sub> |
| 8743 | <a id="PlayerFogRevealed">PlayerFogRevealed</a><sub><br/>See if tile is revealed to the player (known or live)</sub> | <sub>**aPlayer**: Integer; <br/> **aX**: Word; <br/> **aY**: Word;</sub> | <sub>Boolean</sub> |
| - | <a id="PlayerGetAllGroups">PlayerGetAllGroups</a><sub><br/>Get list of all players groups</sub> | <sub>**aPlayer**: Integer;</sub> | <sub>array of Integer</sub> |
| - | <a id="PlayerGetAllHouses">PlayerGetAllHouses</a><sub><br/>Return all players houses that are not destroyed</sub> | <sub>**aPlayer**: Integer;</sub> | <sub>array of Integer</sub> |
| - | <a id="PlayerGetAllRoads">PlayerGetAllRoads</a><sub><br/>Get list of all players roads</sub> | <sub>**aPlayer**: Integer; //_Player - player to whom roads must belong. 0..N-1_</sub> | <sub>TKMPointArray</sub> |
| - | <a id="PlayerGetAllUnits">PlayerGetAllUnits</a><sub><br/>Return all players units that are not dead and not in training</sub> | <sub>**aPlayer**: Integer;</sub> | <sub>array of Integer</sub> |
| 10697 | <a id="PlayerHouseBlocked">PlayerHouseBlocked</a><sub><br/>Check if Player has the house type explicitly blocked from being built</sub> | <sub>**aPlayer**: Integer; <br/> **aHouseType**: TKMHouseType;</sub> | <sub>Boolean</sub> |
| - | <a id="PlayerHouseCanBuild">PlayerHouseCanBuild</a><sub><br/>Check if Player can build certain house type</sub> | <sub>**aPlayer**: Integer; <br/> **aHouseType**: TKMHouseType;</sub> | <sub>Boolean</sub> |
| 10697 | <a id="PlayerHouseGranted">PlayerHouseGranted</a><sub><br/>Check if Player has the house explicitly granted (allowed to be built<br/>If house is both granted and blocked - it will be blocked</sub> | <sub>**aPlayer**: Integer; <br/> **aHouseType**: TKMHouseType;</sub> | <sub>Boolean</sub> |
| 10470 | <a id="PlayerIsNeutral">PlayerIsNeutral</a><sub><br/>Check if the player is neutral (animals)</sub> | <sub>**aPlayer**: Integer;</sub> | <sub>Boolean</sub> |
| - | <a id="PlayerName">PlayerName</a><sub><br/>Get the players name</sub> | <sub>**aPlayer**: Integer;</sub> | <sub>UnicodeString</sub> |
| - | <a id="PlayerVictorious">PlayerVictorious</a><sub></sub> | <sub>**aPlayer**: Integer;</sub> | <sub>Boolean</sub> |
| - | <a id="PlayerWareDistribution">PlayerWareDistribution</a><sub></sub> | <sub>**aPlayer**: Integer; <br/> **aWareType**: TKMWareType; <br/> **aHouseType**: TKMHouseType;</sub> | <sub>Byte</sub> |
| - | <a id="StatArmyCount">StatArmyCount</a><sub></sub> | <sub>**aPlayer**: Integer;</sub> | <sub>Integer</sub> |
| - | <a id="StatCitizenCount">StatCitizenCount</a><sub></sub> | <sub>**aPlayer**: Integer;</sub> | <sub>Integer</sub> |
| - | <a id="StatHouseTypeCount">StatHouseTypeCount</a><sub></sub> | <sub>**aPlayer**: Integer; <br/> **aHouseType**: TKMHouseType;</sub> | <sub>Integer</sub> |
| - | <a id="StatPlayerCount">StatPlayerCount</a><sub><br/>See how many enabled players there are in the mission (chosen to be played by anyone on mission start)</sub> | <sub></sub> | <sub>Integer</sub> |
| - | <a id="StatUnitCount">StatUnitCount</a><sub><br/>See how many units player has alive</sub> | <sub>**aPlayer**: Integer;</sub> | <sub>Integer</sub> |
| - | <a id="StatUnitKilledCount">StatUnitKilledCount</a><sub><br/>See how many units player has killed</sub> | <sub>**aPlayer**: Integer; <br/> **aUnitType**: TKMUnitType;</sub> | <sub>Integer</sub> |
| - | <a id="StatUnitLostCount">StatUnitLostCount</a><sub><br/>See how many units player has lost</sub> | <sub>**aPlayer**: Integer; <br/> **aUnitType**: TKMUnitType;</sub> | <sub>Integer</sub> |
| - | <a id="StatUnitTypeCount">StatUnitTypeCount</a><sub><br/>See how many units of certain type player has alive</sub> | <sub>**aPlayer**: Integer; <br/> **aUnitType**: TKMUnitType;</sub> | <sub>Integer</sub> |
| 5606 | <a id="StatWaresBalance">StatWaresBalance</a><sub><br/>See how many wares player has at the moment</sub> | <sub>**aPlayer**: Integer; <br/> **aWareType**: TKMWareType;</sub> | <sub>Integer</sub> |
| 5606 | <a id="StatWaresProduced">StatWaresProduced</a><sub><br/>See how many wares were produced by the player</sub> | <sub>**aPlayer**: Integer; <br/> **aWareType**: TKMWareType;</sub> | <sub>Integer</sub> |
| 8785 | <a id="StatWaresProducedValue">StatWaresProducedValue</a><sub><br/>Get total value of all wares produced by player</sub> | <sub>**aPlayer**: Integer;</sub> | <sub>Integer</sub> |
| -6683 | <a id="SysRandom">SysRandom</a><br/>&#x274C;`Removed`<br/><sub>*Method was removed, use <a href="#Utils.Random">Utils.Random</a> instead*</sub><sub></sub> | <sub></sub> | <sub>Single</sub> |
| -6683 | <a id="SysRandomI">SysRandomI</a><br/>&#x274C;`Removed`<br/><sub>*Method was removed, use <a href="#Utils.RandomI">Utils.RandomI</a> instead*</sub><sub></sub> | <sub>**aMax**: Integer;</sub> | <sub>Integer</sub> |
| - | <a id="UnitAt">UnitAt</a><sub><br/>Return UID of the unit on requested coordinates</sub> | <sub>**aX**: Word; <br/> **aY**: Word;</sub> | <sub>Integer</sub> |
| - | <a id="UnitCarryCount">UnitCarryCount</a><sub><br/>See how many wares that unit is carrying</sub> | <sub>**aUnitID**: Integer; <br/> **aWareType**: TKMWareType;</sub> | <sub>Integer</sub> |
| - | <a id="UnitCarryType">UnitCarryType</a><sub><br/>See ware type that unit is carrying</sub> | <sub>**aUnitID**: Integer;</sub> | <sub>TKMWareType</sub> |
| - | <a id="UnitDead">UnitDead</a><sub><br/>Check if unit is dead</sub> | <sub>**aUnitID**: Integer;</sub> | <sub>Boolean</sub> |
| - | <a id="UnitDirection">UnitDirection</a><sub><br/>See unit facing direction (0 .. 7)<br/>-1 if direction is uninitialized</sub> | <sub>**aUnitID**: Integer;</sub> | <sub>Integer</sub> |
| 4829 | <a id="UnitGroup">UnitGroup</a><sub><br/>Return UID of a group to which requested Unit belongs</sub> | <sub>**aUnitID**: Integer;</sub> | <sub>Integer</sub> |
| 6692 | <a id="UnitHunger">UnitHunger</a><sub><br/>See unit hunger condition in seconds remaining till death<br/>Result within 0 and 2700 (45min)</sub> | <sub>**aUnitID**: Integer;</sub> | <sub>Integer</sub> |
| 6692 | <a id="UnitHungerLow">UnitHungerLow</a><sub><br/>Return fullness level of a unit when it becomes hungry, in seconds</sub> | <sub></sub> | <sub>Integer</sub> |
| 6692 | <a id="UnitHungerMax">UnitHungerMax</a><sub><br/>Return maximum fullness level of a unit, in seconds</sub> | <sub></sub> | <sub>Integer</sub> |
| - | <a id="UnitOwner">UnitOwner</a><sub><br/>See unit owner hand</sub> | <sub>**aUnitID**: Integer;</sub> | <sub>Integer</sub> |
| - | <a id="UnitPositionX">UnitPositionX</a><sub><br/>Get rounded unit position X</sub> | <sub>**aUnitID**: Integer;</sub> | <sub>Integer</sub> |
| - | <a id="UnitPositionY">UnitPositionY</a><sub><br/>Get rounded unit position Y</sub> | <sub>**aUnitID**: Integer;</sub> | <sub>Integer</sub> |
| - | <a id="UnitType">UnitType</a><sub><br/>See unit type</sub> | <sub>**aUnitID**: Integer;</sub> | <sub>TKMUnitType</sub> |
