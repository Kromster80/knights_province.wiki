####Actions

| Ver<br>sion | Action | Description | Parameters<br>and types | Returns |
| ------- | ---- | ----------- | -------------------- | ------- |
| - | GiveGroup |  | <sub>aPlayer: Integer; <br> aUnitType: TKMUnitType; <br> X,Y: Word; <br> aDir: Word; <br> aCount: Word; <br> aColumns: Word;</sub> | <sub>Integer //UID of the group</sub> |
| - | GiveHouse |  | <sub>aPlayer: Integer; <br> aHouseType: TKMHouseType; <br> X,Y: Word;</sub> | <sub>Integer //UID of the house</sub> |
| - | GiveUnit |  | <sub>aPlayer: Integer; <br> aUnitType: TKMUnitType; <br> X,Y: Word; <br> aDir: Word;</sub> | <sub>Integer //UID of the unit</sub> |
| - | GroupOrderSplit |  | <sub>aGroupID: Integer;</sub> | <sub>Integer //UID of the separated group</sub> |
| - | HouseBarracksEquip |  | <sub>aHouseID: Integer; <br> aUnitType: TKMUnitType; <br> aCount: Integer;</sub> | <sub>Integer //number of equipped units</sub> |
| - | HouseSchoolQueueAdd |  | <sub>aHouseID: Integer; <br> aUnitType: TKMUnitType; <br> aCount: Integer;</sub> | <sub>Integer //number of units added to the queue</sub> |
| - | PlanAddField |  | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean //success or fail</sub> |
| - | PlanAddHouse |  | <sub>aPlayer: Integer; <br> aHouseType: TKMHouseType; <br> X,Y: Word;</sub> | <sub>Boolean //success or fail</sub> |
| - | PlanAddOrchard |  | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean //success or fail</sub> |
| - | PlanRemove |  | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean //success or fail</sub> |
| 3026 | PlayerObjectiveAdd |  Add objective for the player | <sub>aPlayer: Integer; <br> aObjectiveType: TKMObjectiveType; <br> aPriority: Integer; <br> aStatus: TKMObjectiveStatus; <br> aCaption: String;</sub> | <sub>Integer //UID of the objective</sub> |
| 3026 | PlayerObjectiveUpdateStatus |  | <sub>aPlayer: Integer; <br> aObjectiveId: Integer; <br> aStatus: TKMObjectiveStatus;</sub> | <sub></sub> |
| - | PlayerObjectiveUpdateText |  | <sub>aPlayer: Integer; <br> aObjectiveId: Integer; <br> aText: String;</sub> | <sub></sub> |
| - | PlayWAV |  | <sub>aPlayer: Shortint; <br> aFileName: String; <br> Volume: Single;</sub> | <sub></sub> |
| - | UnitCarryTake |  | <sub>aUnitID: Integer; <br> aCarry: TKMWareType; <br> aCount: Integer;</sub> | <sub>Integer //number of wares taken</sub> |
| - | UnitDirectionSet |  | <sub>aUnitID: Integer; <br> aDirection: Integer;</sub> | <sub>Boolean //success or fail</sub> |
| - | UnitOrderWalk |  | <sub>aUnitID: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean //success or fail</sub> |
| 2944 | UnitOwnerChange |  Change units owner | <sub>aUnitID: Integer; <br> aPlayer: Integer;</sub> | <sub>Boolean //success or fail</sub> |
