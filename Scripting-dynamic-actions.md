####Actions

| Ver<br>sion | Action Description | Parameters<br>and types | Returns |
| ------- | --------------- | -------------------- | ------- |
| - | GiveGroup<br><sub></sub> | <sub>aPlayer: Integer; <br> aUnitType: TKMUnitType; <br> X,Y: Word; <br> aDir: Word; <br> aCount: Word; <br> aColumns: Word;</sub> | <sub>Integer //UID of the group</sub> |
| - | GiveHouse<br><sub></sub> | <sub>aPlayer: Integer; <br> aHouseType: TKMHouseType; <br> X,Y: Word;</sub> | <sub>Integer //UID of the house</sub> |
| - | GiveUnit<br><sub></sub> | <sub>aPlayer: Integer; <br> aUnitType: TKMUnitType; <br> X,Y: Word; <br> aDir: Word;</sub> | <sub>Integer //UID of the unit</sub> |
| - | GroupOrderSplit<br><sub></sub> | <sub>aGroupID: Integer;</sub> | <sub>Integer //UID of the separated group</sub> |
| - | HouseBarracksEquip<br><sub></sub> | <sub>aHouseID: Integer; <br> aUnitType: TKMUnitType; <br> aCount: Integer;</sub> | <sub>Integer //number of equipped units</sub> |
| - | HouseSchoolQueueAdd<br><sub></sub> | <sub>aHouseID: Integer; <br> aUnitType: TKMUnitType; <br> aCount: Integer;</sub> | <sub>Integer //number of units added to the queue</sub> |
| - | PlanAddField<br><sub></sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean //success or fail</sub> |
| - | PlanAddHouse<br><sub></sub> | <sub>aPlayer: Integer; <br> aHouseType: TKMHouseType; <br> X,Y: Word;</sub> | <sub>Boolean //success or fail</sub> |
| - | PlanAddOrchard<br><sub></sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean //success or fail</sub> |
| - | PlanRemove<br><sub></sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean //success or fail</sub> |
| - | PlayerAddDefaultGoals<br><sub> Add default multiplayer goals for a player - to kill all enemies.</sub> | <sub>aPlayer: Integer; <br> aBuildings: Boolean; <br> destroy core houses too</sub> | <sub></sub> |
| - | PlayerAllianceChange<br><sub> Change alliance between players. Note if aCompliment is used, that order of players is important.</sub> | <sub>aPlayer1: Integer; <br> aPlayer2: Integer; <br> aCompliment: Boolean; <br> Change in both directions <br> aAllied: Boolean; <br> Ally or enemy</sub> | <sub></sub> |
| - | PlayerDefeat<br><sub> Set player defeated</sub> | <sub>aPlayer: Integer;</sub> | <sub></sub> |
| 3026 | PlayerObjectiveAdd<br><sub> Add objective for the player</sub> | <sub>aPlayer: Integer; <br> aObjectiveType: TKMObjectiveType; <br> aPriority: Integer; <br> aStatus: TKMObjectiveStatus; <br> aCaption: String;</sub> | <sub>Integer //UID of the objective</sub> |
| 3026 | PlayerObjectiveUpdateStatus<br><sub></sub> | <sub>aPlayer: Integer; <br> aObjectiveId: Integer; <br> aStatus: TKMObjectiveStatus;</sub> | <sub></sub> |
| - | PlayerObjectiveUpdateText<br><sub></sub> | <sub>aPlayer: Integer; <br> aObjectiveId: Integer; <br> aText: String;</sub> | <sub></sub> |
| - | PlayerShareFog<br><sub> Start or stop sharing FOW between players</sub> | <sub>aPlayer1: Integer; <br> aPlayer2: Integer; <br> aShare: Boolean;</sub> | <sub></sub> |
| - | PlayerWin<br><sub> Sets all player IDs in aVictors to victorious. All other players are set to defeated.</sub> | <sub>aVictors: Boolean; <br> array of TKMHandIndex: Boolean; <br> aTeamVictory: Boolean; <br> All teammates win too</sub> | <sub></sub> |
| - | PlayWAV<br><sub></sub> | <sub>aPlayer: Shortint; <br> aFileName: String; <br> Volume: Single;</sub> | <sub></sub> |
| - | UnitCarryTake<br><sub></sub> | <sub>aUnitID: Integer; <br> aCarry: TKMWareType; <br> aCount: Integer;</sub> | <sub>Integer //number of wares taken</sub> |
| - | UnitDirectionSet<br><sub></sub> | <sub>aUnitID: Integer; <br> aDirection: Integer;</sub> | <sub>Boolean //success or fail</sub> |
| - | UnitKill<br><sub> Kill a unit</sub> | <sub>aUnitID: Integer; <br> aSilent: Boolean; <br> Without sound and death animation</sub> | <sub></sub> |
| - | UnitOrderWalk<br><sub> Order a unit to walk to location. Can not order to animals. Only idle units can be ordered to walk.</sub> | <sub>aUnitID: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean //success or fail</sub> |
| 2944 | UnitOwnerChange<br><sub> Change owner of the unit.</sub> | <sub>aUnitID: Integer; <br> aPlayer: Integer;</sub> | <sub>Boolean //success or fail</sub> |
