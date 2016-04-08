####Actions

| Ver<br>sion | Action Description | Parameters<br>and types | Returns |
| ------- | --------------- | -------------------- | ------- |
| - | AIEquipRate<br><sub></sub> | <sub>aPlayer: Integer; <br> aRate: Word;</sub> | <sub></sub> |
| - | AIRecruitLimit<br><sub></sub> | <sub>aPlayer: Integer; <br> aLimit: Byte;</sub> | <sub></sub> |
| - | FogCoverAll<br><sub></sub> | <sub>aPlayer: Integer;</sub> | <sub></sub> |
| - | FogCoverCircle<br><sub></sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word; <br> aRadius: Word;</sub> | <sub></sub> |
| - | FogCoverRect<br><sub></sub> | <sub>aPlayer: Integer; <br> X1: Word; <br> Y1: Word; <br> X2: Word; <br> Y2: Word;</sub> | <sub></sub> |
| - | FogRevealAll<br><sub></sub> | <sub>aPlayer: Integer;</sub> | <sub></sub> |
| - | FogRevealCircle<br><sub></sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word; <br> aRadius: Word;</sub> | <sub></sub> |
| - | FogRevealRect<br><sub></sub> | <sub>aPlayer: Integer; <br> X1: Word; <br> Y1: Word; <br> X2: Word; <br> Y2: Word;</sub> | <sub></sub> |
| - | GiveGroup<br><sub></sub> | <sub>aPlayer: Integer; <br> aUnitType: TKMUnitType; <br> X,Y: Word; <br> aDir: Word; <br> aCount: Word; <br> aColumns: Word;</sub> | <sub>Integer // UID of the group</sub> |
| - | GiveHouse<br><sub></sub> | <sub>aPlayer: Integer; <br> aHouseType: TKMHouseType; <br> X,Y: Word;</sub> | <sub>Integer // UID of the house</sub> |
| - | GiveUnit<br><sub></sub> | <sub>aPlayer: Integer; <br> aUnitType: TKMUnitType; <br> X,Y: Word; <br> aDir: Word;</sub> | <sub>Integer // UID of the unit</sub> |
| - | GiveWares<br><sub> Wares are added to first Store</sub> | <sub>aPlayer: Integer; <br> aWareType: TKMWareType; <br> aCount: Word;</sub> | <sub></sub> |
| - | GiveWeapons<br><sub> Weapons are added to first Barracks</sub> | <sub>aPlayer: Integer; <br> aWareType: TKMWareType; <br> aCount: Word;</sub> | <sub></sub> |
| - | GroupOrderAttackHouse<br><sub></sub> | <sub>aGroupID: Integer; <br> aHouseID: Integer;</sub> | <sub></sub> |
| - | GroupOrderAttackUnit<br><sub></sub> | <sub>aGroupID: Integer; <br> aUnitID: Integer;</sub> | <sub></sub> |
| - | GroupOrderFood<br><sub></sub> | <sub>aGroupID: Integer;</sub> | <sub></sub> |
| - | GroupOrderHalt<br><sub></sub> | <sub>aGroupID: Integer;</sub> | <sub></sub> |
| - | GroupOrderLink<br><sub></sub> | <sub>aGroupID: Integer; <br> aDestGroupID: Integer;</sub> | <sub></sub> |
| - | GroupOrderSplit<br><sub></sub> | <sub>aGroupID: Integer;</sub> | <sub>Integer // UID of the separated group</sub> |
| - | GroupOrderStorm<br><sub></sub> | <sub>aGroupID: Integer;</sub> | <sub></sub> |
| - | GroupOrderWalk<br><sub></sub> | <sub>aGroupID: Integer; <br> X: Word; <br> Y: Word; <br> aDirection: Word;</sub> | <sub></sub> |
| - | GroupSetFormation<br><sub></sub> | <sub>aGroupID: Integer; <br> aNumColumns: Byte;</sub> | <sub></sub> |
| - | HouseAddDamage<br><sub></sub> | <sub>aHouseID: Integer; <br> aDamage: Word;</sub> | <sub></sub> |
| - | HouseAddRepair<br><sub></sub> | <sub>aHouseID: Integer; <br> aRepair: Word;</sub> | <sub></sub> |
| - | HouseAddWaresTo<br><sub></sub> | <sub>aHouseID: Integer; <br> aWareType: TKMWareType; <br> aCount: Word;</sub> | <sub></sub> |
| - | HouseAllow<br><sub></sub> | <sub>aPlayer: Integer; <br> aHouseType: TKMHouseType; <br> aAllowed: Boolean;</sub> | <sub></sub> |
| - | HouseBarracksEquip<br><sub></sub> | <sub>aHouseID: Integer; <br> aUnitType: TKMUnitType; <br> aCount: Integer;</sub> | <sub>Integer // number of equipped units</sub> |
| - | HouseDestroy<br><sub></sub> | <sub>aHouseID: Integer; <br> aSilent: Boolean;</sub> | <sub></sub> |
| - | HouseOccupantReminderDisable<br><sub></sub> | <sub>aHouseID: Integer; <br> aDisable: Boolean;</sub> | <sub></sub> |
| - | HouseRepairEnable<br><sub></sub> | <sub>aHouseID: Integer; <br> aRepairEnabled: Boolean;</sub> | <sub></sub> |
| - | HouseSchoolQueueAdd<br><sub></sub> | <sub>aHouseID: Integer; <br> aUnitType: TKMUnitType; <br> aCount: Integer;</sub> | <sub>Integer // number of units added to the queue</sub> |
| - | HouseSchoolQueueRemove<br><sub></sub> | <sub>aHouseID: Integer; <br> QueueIndex: Integer;</sub> | <sub></sub> |
| - | HouseUnlock<br><sub></sub> | <sub>aPlayer: Integer; <br> aHouseType: TKMHouseType;</sub> | <sub></sub> |
| - | HouseWareInBlock<br><sub></sub> | <sub>aHouseID: Integer; <br> aWareType: TKMWareType; <br> aBlocked: Boolean;</sub> | <sub></sub> |
| - | HouseWeaponsOrderSet<br><sub></sub> | <sub>aHouseID: Integer; <br> aWareType: TKMWareType; <br> aAmount: Integer;</sub> | <sub></sub> |
| - | HouseWoodcutterChopOnly<br><sub></sub> | <sub>aHouseID: Integer; <br> aChopOnly: Boolean;</sub> | <sub></sub> |
| - | OverlayTextAppend<br><sub></sub> | <sub>aPlayer: Shortint; <br> aText: String;</sub> | <sub></sub> |
| - | OverlayTextAppendFormatted<br><sub></sub> | <sub>aPlayer: Shortint; <br> aText: String; <br> Params: array of const;</sub> | <sub></sub> |
| - | OverlayTextSet<br><sub></sub> | <sub>aPlayer: Shortint; <br> aText: String;</sub> | <sub></sub> |
| - | OverlayTextSetFormatted<br><sub></sub> | <sub>aPlayer: Shortint; <br> aText: String; <br> Params: array of const;</sub> | <sub></sub> |
| - | PlanAddField<br><sub></sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean // success or fail</sub> |
| - | PlanAddHouse<br><sub></sub> | <sub>aPlayer: Integer; <br> aHouseType: TKMHouseType; <br> X,Y: Word;</sub> | <sub>Boolean // success or fail</sub> |
| - | PlanAddOrchard<br><sub></sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean // success or fail</sub> |
| - | PlanAddRoad<br><sub></sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean</sub> |
| - | PlanRemove<br><sub></sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean // success or fail</sub> |
| - | PlayerAllianceChange<br><sub> Change alliance between players. Note if aCompliment is used, that order of players is important.</sub> | <sub>aPlayer1: Integer; <br> aPlayer2: Integer; <br> aCompliment: Boolean; // Change in both directions <br> aAllied: Boolean; // Ally or enemy</sub> | <sub></sub> |
| - | PlayerDefeat<br><sub> Set player defeated</sub> | <sub>aPlayer: Integer;</sub> | <sub></sub> |
| 3435 | PlayerGoalsSetDefault<br><sub> Add default multiplayer goals for a player - to kill all enemies.</sub> | <sub>aPlayer: Integer; <br> aBuildings: Boolean; // destroy core houses too</sub> | <sub></sub> |
| 3026 | PlayerObjectiveAdd<br><sub> Add objective for the player</sub> | <sub>aPlayer: Integer; <br> aObjectiveType: TKMObjectiveType; <br> aPriority: Integer; <br> aStatus: TKMObjectiveStatus; <br> aCaption: String;</sub> | <sub>Integer // UID of the objective</sub> |
| 3026 | PlayerObjectiveUpdateStatus<br><sub> Update objective status</sub> | <sub>aPlayer: Integer; <br> aObjectiveId: Integer; <br> aStatus: TKMObjectiveStatus;</sub> | <sub></sub> |
| - | PlayerObjectiveUpdateText<br><sub> Update objective text displayed in GUI. Color-coding is supported.</sub> | <sub>aPlayer: Integer; <br> aObjectiveId: Integer; <br> aText: String;</sub> | <sub></sub> |
| - | PlayerShareFog<br><sub> Start or stop sharing FOW between players True means that aPlayer1 allows aPlayer2 to see his FOW</sub> | <sub>aPlayer1: Integer; <br> aPlayer2: Integer; <br> aShare: Boolean;</sub> | <sub></sub> |
| - | PlayerWareDistribution<br><sub></sub> | <sub>aPlayer: Integer; <br> aWareType: TKMWareType; <br> aHouseType: TKMHouseType; <br> aAmount: Byte;</sub> | <sub></sub> |
| - | PlayerWin<br><sub> Sets all player IDs in aVictors to victorious. All other players are set to defeated.</sub> | <sub>aVictors: array of Integer; <br> aTeamVictory: Boolean; // If all teammates win too</sub> | <sub></sub> |
| - | PlayWAV<br><sub> Play WAV file</sub> | <sub>aPlayer: Shortint; <br> aFileName: String; <br> Volume: Single;</sub> | <sub></sub> |
| - | PlayWAVAtLocation<br><sub></sub> | <sub>aPlayer: Shortint; <br> aFileName: String; <br> Volume: Single; <br> X: Word; <br> Y: Word;</sub> | <sub></sub> |
| - | SetTradeAllowed<br><sub></sub> | <sub>aPlayer: Integer; <br> aWareType: TKMWareType; <br> aAllowed: Boolean;</sub> | <sub></sub> |
| - | ShowMsg<br><sub> Input text is ANSI with libx codes to substitute</sub> | <sub>aPlayer: Integer; <br> aText: String;</sub> | <sub></sub> |
| - | ShowMsgFormatted<br><sub> Input text is ANSI with libx codes to substitute</sub> | <sub>aPlayer: Integer; <br> aText: String; <br> Params: array of const;</sub> | <sub></sub> |
| - | ShowMsgGoto<br><sub> Input text is ANSI with libx codes to substitute</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word; <br> aText: String;</sub> | <sub></sub> |
| - | ShowMsgGotoFormatted<br><sub> Input text is ANSI with libx codes to substitute</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word; <br> aText: String; <br> Params: array of const;</sub> | <sub></sub> |
| - | UnitCarryTake<br><sub></sub> | <sub>aUnitID: Integer; <br> aCarry: TKMWareType; <br> aCount: Integer;</sub> | <sub>Integer // number of wares taken</sub> |
| - | UnitDirectionSet<br><sub></sub> | <sub>aUnitID: Integer; <br> aDirection: Integer;</sub> | <sub>Boolean // success or fail</sub> |
| - | UnitHungerSet<br><sub> Set unit hunger level.</sub> | <sub>aUnitID: Integer; // ID of the unit <br> aHungerLevel: Integer; // Hunger level in ticks of unit life. Must be within 0 and 27000 (45 * 60 * 10)</sub> | <sub></sub> |
| - | UnitKill<br><sub> Kill a unit</sub> | <sub>aUnitID: Integer; <br> aSilent: Boolean; // Without sound and death animation</sub> | <sub></sub> |
| - | UnitOrderWalk<br><sub> Order a unit to walk to location. Can not order to animals. Only idle units can be ordered to walk.</sub> | <sub>aUnitID: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean // success or fail</sub> |
| 2944 | UnitOwnerChange<br><sub> Change owner of the unit.</sub> | <sub>aUnitID: Integer; <br> aPlayer: Integer;</sub> | <sub>Boolean // success or fail</sub> |
