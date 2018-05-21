####States

| Ver<br>sion | State Description | Parameters<br>and types | Returns |
| ------- | --------------- | -------------------- | ------- |
| - | FogRevealed<br><sub></sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> | <sub>Boolean</sub> |
| - | GameTime<br><sub></sub> | <sub></sub> | <sub>Cardinal</sub> |
| - | GroupAt<br><sub> Return UID of a group at requested coordinates</sub> | <sub>aX: Word; <br> aY: Word;</sub> | <sub>Integer</sub> |
| - | GroupColumnCount<br><sub></sub> | <sub>aGroupID: Integer;</sub> | <sub>Integer</sub> |
| - | GroupDead<br><sub> See if the group is dead (all members are dead)</sub> | <sub>aGroupID: Integer;</sub> | <sub>Boolean</sub> |
| 5632 | GroupIsIdle<br><sub> See if the group is idle (ready to take orders)</sub> | <sub>aGroupID: Integer;</sub> | <sub>Boolean</sub> |
| - | GroupMember<br><sub></sub> | <sub>aGroupID: Integer; <br> aMemberIndex: Integer;</sub> | <sub>Integer</sub> |
| - | GroupMemberCount<br><sub> Returns how many member there are in this group</sub> | <sub>aGroupID: Integer;</sub> | <sub>Integer</sub> |
| - | GroupOwner<br><sub> Returns to which Hand this group belongs</sub> | <sub>aGroupID: Integer;</sub> | <sub>Integer</sub> |
| - | HouseAt<br><sub></sub> | <sub>aX: Word; <br> aY: Word;</sub> | <sub>Integer</sub> |
| - | HouseDamage<br><sub></sub> | <sub>aHouseID: Integer;</sub> | <sub>Integer</sub> |
| - | HouseDeliveryBlocked<br><sub></sub> | <sub>aHouseID: Integer; <br> aWareType: TKMWareType;</sub> | <sub>Boolean</sub> |
| - | HouseDestroyed<br><sub></sub> | <sub>aHouseID: Integer;</sub> | <sub>Boolean</sub> |
| -6102 | HouseHasOccupant<br><sub> Replaced with HouseHasWorker</sub> | <sub>aHouseID: Integer;</sub> | <sub></sub> |
| 6102 | HouseHasWorker<br><sub></sub> | <sub>aHouseID: Integer;</sub> | <sub>Boolean</sub> |
| - | HouseIsComplete<br><sub></sub> | <sub>aHouseID: Integer;</sub> | <sub>Boolean</sub> |
| - | HouseOwner<br><sub></sub> | <sub>aHouseID: Integer;</sub> | <sub>Integer</sub> |
| - | HousePositionX<br><sub></sub> | <sub>aHouseID: Integer;</sub> | <sub>Integer</sub> |
| - | HousePositionY<br><sub></sub> | <sub>aHouseID: Integer;</sub> | <sub>Integer</sub> |
| - | HouseRepair<br><sub></sub> | <sub>aHouseID: Integer;</sub> | <sub>Boolean</sub> |
| 4820 | HouseTrainQueuePeek<br><sub> Get the unit type in the houses queue (School/Fort/Barracks)</sub> | <sub>aHouseID: Integer; <br> QueueIndex: Integer;</sub> | <sub>TKMUnitType</sub> |
| - | HouseType<br><sub></sub> | <sub>aHouseID: Integer;</sub> | <sub>TKMHouseType</sub> |
| - | HouseWareBlocked<br><sub></sub> | <sub>aHouseID: Integer; <br> aWareType: TKMWareType;</sub> | <sub>Boolean</sub> |
| - | HouseWareInside<br><sub></sub> | <sub>aHouseID: Integer; <br> aWareType: TKMWareType;</sub> | <sub>Integer</sub> |
| - | HouseWeaponsOrdered<br><sub></sub> | <sub>aHouseID: Integer; <br> aWareType: TKMWareType;</sub> | <sub>Integer</sub> |
| - | HouseWoodcutterChopOnly<br><sub></sub> | <sub>aHouseID: Integer;</sub> | <sub>Boolean</sub> |
| - | IsFieldAt<br><sub> Check if there is a field owned by player at coordinates</sub> | <sub>aPlayer: Integer; // Player - player to whom field must belong. -1 stands for any player <br> aX: Word; <br> aY: Word;</sub> | <sub>Boolean</sub> |
| - | IsOrchardAt<br><sub> Check if there is a orchard owned by player at coordinates</sub> | <sub>aPlayer: Integer; // Player - player to whom orchard must belong. -1 stands for any player <br> aX: Word; <br> aY: Word;</sub> | <sub>Boolean</sub> |
| - | IsRoadAt<br><sub> Check if there is a road owned by player at coordinates</sub> | <sub>aPlayer: Integer; // Player - player to whom road must belong. -1 stands for any player <br> aX: Word; <br> aY: Word;</sub> | <sub>Boolean</sub> |
| - | PeaceTime<br><sub></sub> | <sub></sub> | <sub>Cardinal</sub> |
| - | PlayerAllianceCheck<br><sub></sub> | <sub>aPlayer1: Integer; <br> aPlayer2: Integer;</sub> | <sub>Boolean</sub> |
| - | PlayerColorText<br><sub></sub> | <sub>aPlayer: Integer;</sub> | <sub>UnicodeString</sub> |
| - | PlayerDefeated<br><sub></sub> | <sub>aPlayer: Integer;</sub> | <sub>Boolean</sub> |
| - | PlayerEnabled<br><sub></sub> | <sub>aPlayer: Integer;</sub> | <sub>Boolean</sub> |
| - | PlayerGetAllGroups<br><sub></sub> | <sub>aPlayer: Integer;</sub> | <sub>array of Integer</sub> |
| - | PlayerGetAllHouses<br><sub></sub> | <sub>aPlayer: Integer;</sub> | <sub>array of Integer</sub> |
| - | PlayerGetAllUnits<br><sub></sub> | <sub>aPlayer: Integer;</sub> | <sub>array of Integer</sub> |
| - | PlayerHouseCanBuild<br><sub></sub> | <sub>aPlayer: Integer; <br> aHouseType: TKMHouseType;</sub> | <sub>Boolean</sub> |
| - | PlayerName<br><sub></sub> | <sub>aPlayer: Integer;</sub> | <sub>UnicodeString</sub> |
| - | PlayerVictorious<br><sub></sub> | <sub>aPlayer: Integer;</sub> | <sub>Boolean</sub> |
| - | PlayerWareDistribution<br><sub></sub> | <sub>aPlayer: Integer; <br> aWareType: TKMWareType; <br> aHouseType: TKMHouseType;</sub> | <sub>Byte</sub> |
| - | StatArmyCount<br><sub></sub> | <sub>aPlayer: Integer;</sub> | <sub>Integer</sub> |
| - | StatCitizenCount<br><sub></sub> | <sub>aPlayer: Integer;</sub> | <sub>Integer</sub> |
| - | StatHouseTypeCount<br><sub></sub> | <sub>aPlayer: Integer; <br> aHouseType: TKMHouseType;</sub> | <sub>Integer</sub> |
| - | StatPlayerCount<br><sub></sub> | <sub></sub> | <sub>Integer</sub> |
| - | StatUnitCount<br><sub></sub> | <sub>aPlayer: Integer;</sub> | <sub>Integer</sub> |
| - | StatUnitKilledCount<br><sub></sub> | <sub>aPlayer: Integer; <br> aUnitType: TKMUnitType;</sub> | <sub>Integer</sub> |
| - | StatUnitLostCount<br><sub></sub> | <sub>aPlayer: Integer; <br> aUnitType: TKMUnitType;</sub> | <sub>Integer</sub> |
| - | StatUnitTypeCount<br><sub></sub> | <sub>aPlayer: Integer; <br> aUnitType: TKMUnitType;</sub> | <sub>Integer</sub> |
| 5606 | StatWaresBalance<br><sub> See how many wares player has at the moment</sub> | <sub>aPlayer: Integer; <br> aWareType: TKMWareType;</sub> | <sub>Integer</sub> |
| 5606 | StatWaresProduced<br><sub> See how many wares were produced by the player</sub> | <sub>aPlayer: Integer; <br> aWareType: TKMWareType;</sub> | <sub>Integer</sub> |
| -5606 | StatWaresProducedCount<br><sub> Replaced with StatWaresProduced</sub> | <sub>aPlayer: Integer; <br> aWareType: TKMWareType;</sub> | <sub></sub> |
| - | SysRandom<br><sub></sub> | <sub></sub> | <sub>Single</sub> |
| - | SysRandomI<br><sub></sub> | <sub>aMax: Integer;</sub> | <sub>Integer</sub> |
| - | UnitAt<br><sub> Return UID of the unit on requested coordinates</sub> | <sub>aX: Word; <br> aY: Word;</sub> | <sub>Integer</sub> |
| - | UnitCarryCount<br><sub> See how many wares that unit is carrying</sub> | <sub>aUnitID: Integer; <br> aWareType: TKMWareType;</sub> | <sub>Integer</sub> |
| - | UnitCarryType<br><sub> See ware type that unit is carrying</sub> | <sub>aUnitID: Integer;</sub> | <sub>TKMWareType</sub> |
| - | UnitDead<br><sub></sub> | <sub>aUnitID: Integer;</sub> | <sub>Boolean</sub> |
| - | UnitDirection<br><sub></sub> | <sub>aUnitID: Integer;</sub> | <sub>Integer</sub> |
| 4829 | UnitGroup<br><sub> Return UID of a group to which requested Unit belongs</sub> | <sub>aUnitID: Integer;</sub> | <sub>Integer</sub> |
| - | UnitHunger<br><sub> See unit hunger condition in ticks remaining till death. Result within 0 and 27000 (45 * MIN_TO_TICK)</sub> | <sub>aUnitID: Integer;</sub> | <sub>Integer</sub> |
| 4829 | UnitHungerLow<br><sub> Return fullness level of a unit when it becomes hungry, in game ticks</sub> | <sub></sub> | <sub>Integer</sub> |
| 4829 | UnitHungerMax<br><sub> Return maximum fullness level of a unit, in game ticks</sub> | <sub></sub> | <sub>Integer</sub> |
| - | UnitOwner<br><sub></sub> | <sub>aUnitID: Integer;</sub> | <sub>Integer</sub> |
| - | UnitPositionX<br><sub></sub> | <sub>aUnitID: Integer;</sub> | <sub>Integer</sub> |
| - | UnitPositionY<br><sub></sub> | <sub>aUnitID: Integer;</sub> | <sub>Integer</sub> |
| - | UnitType<br><sub></sub> | <sub>aUnitID: Integer;</sub> | <sub>TKMUnitType</sub> |
