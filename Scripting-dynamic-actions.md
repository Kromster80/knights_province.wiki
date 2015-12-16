####Actions

| Ver<br>sion | Action | Description | Parameters<br>and types | Returns |
| ------- | ---- | ----------- | -------------------- | ------- |
| - | GiveGroup |  | <sub>aPlayer: Integer; <br> aUnitType: TKMUnitType; <br> X,Y: Word; <br> aDir: Word; <br> aCount: Word; <br> aColumns: Word;</sub> | Integer //UID of the group |
| - | GiveHouse |  | <sub>aPlayer: Integer; <br> aHouseType: TKMHouseType; <br> X,Y: Word;</sub> | Integer //UID of the house |
| - | GiveUnit |  | <sub>aPlayer: Integer; <br> aUnitType: TKMUnitType; <br> X,Y: Word; <br> aDir: Word;</sub> | Integer //UID of the unit |
| - | GroupOrderSplit |  | <sub>aGroupID: Integer;</sub> | Integer //UID of the separated group |
| - | HouseBarracksEquip |  | <sub>aHouseID: Integer; <br> aUnitType: TKMUnitType; <br> aCount: Integer;</sub> | Integer //number of equipped units |
| - | HouseSchoolQueueAdd |  | <sub>aHouseID: Integer; <br> aUnitType: TKMUnitType; <br> aCount: Integer;</sub> | Integer //number of units added to the queue |
| - | PlanAddField |  | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | Boolean //success or fail |
| - | PlanAddHouse |  | <sub>aPlayer: Integer; <br> aHouseType: TKMHouseType; <br> X,Y: Word;</sub> | Boolean //success or fail |
| - | PlanAddOrchard |  | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | Boolean //success or fail |
| - | PlanRemove |  | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | Boolean //success or fail |
| 3026 | PlayerObjectiveAdd |  Add objective for the player | <sub>aPlayer: Integer; <br> aObjectiveType: TKMObjectiveType; <br> aPriority: Integer; <br> aStatus: TKMObjectiveStatus; <br> aCaption: String;</sub> | Integer //UID of the objective |
| 3026 | PlayerObjectiveUpdateStatus |  | <sub>aPlayer: Integer; <br> aObjectiveId: Integer; <br> aStatus: TKMObjectiveStatus;</sub> |  |
| - | PlayerObjectiveUpdateText |  | <sub>aPlayer: Integer; <br> aObjectiveId: Integer; <br> aText: String;</sub> |  |
| - | PlayWAV |  | <sub>aPlayer: Shortint; <br> aFileName: String; <br> Volume: Single;</sub> |  |
| - | UnitCarryTake |  | <sub>aUnitID: Integer; <br> aCarry: TKMWareType; <br> aCount: Integer;</sub> | Integer //number of wares taken |
| - | UnitDirectionSet |  | <sub>aUnitID: Integer; <br> aDirection: Integer;</sub> | Boolean //success or fail |
| - | UnitOrderWalk |  | <sub>aUnitID: Integer; <br> X: Word; <br> Y: Word;</sub> | Boolean //success or fail |
| 2944 | UnitOwnerChange |  Change units owner | <sub>aUnitID: Integer; <br> aPlayer: Integer;</sub> | Boolean //success or fail |
