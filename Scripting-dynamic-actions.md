####Actions

| Ver<br>sion | Action | Description | Parameters<br>and types | Returns |
| ------- | ---- | ----------- | -------------------- | ------- |
| - | GiveGroup |  | <sub>aPlayer:<nbsp>Integer; <br> aUnitType:<&nbsp>TKMUnitType; <br> X,Y:<nbsp>Word; <br> aDir:<nbsp>Word; <br> aCount:<nbsp>Word; <br> aColumns:<nbsp>Word;</sub> | <sub>Integer //UID of the group</sub> |
| - | GiveHouse |  | <sub>aPlayer:<nbsp>Integer; <br> aHouseType:<nbsp>TKMHouseType; <br> X,Y:<nbsp>Word;</sub> | <sub>Integer //UID of the house</sub> |
| - | GiveUnit |  | <sub>aPlayer:<nbsp>Integer; <br> aUnitType:<nbsp>TKMUnitType; <br> X,Y:<nbsp>Word; <br> aDir:<nbsp>Word;</sub> | <sub>Integer //UID of the unit</sub> |
| - | GroupOrderSplit |  | <sub>aGroupID:<nbsp>Integer;</sub> | <sub>Integer //UID of the separated group</sub> |
| - | HouseBarracksEquip |  | <sub>aHouseID:<nbsp>Integer; <br> aUnitType:<nbsp>TKMUnitType; <br> aCount:<nbsp>Integer;</sub> | <sub>Integer //number of equipped units</sub> |
| - | HouseSchoolQueueAdd |  | <sub>aHouseID:<nbsp>Integer; <br> aUnitType:<nbsp>TKMUnitType; <br> aCount:<nbsp>Integer;</sub> | <sub>Integer //number of units added to the queue</sub> |
| - | PlanAddField |  | <sub>aPlayer:<nbsp>Integer; <br> X:<nbsp>Word; <br> Y:<nbsp>Word;</sub> | <sub>Boolean //success or fail</sub> |
| - | PlanAddHouse |  | <sub>aPlayer:<nbsp>Integer; <br> aHouseType:<nbsp>TKMHouseType; <br> X,Y:<nbsp>Word;</sub> | <sub>Boolean //success or fail</sub> |
| - | PlanAddOrchard |  | <sub>aPlayer:<nbsp>Integer; <br> X:<nbsp>Word; <br> Y:<nbsp>Word;</sub> | <sub>Boolean //success or fail</sub> |
| - | PlanRemove |  | <sub>aPlayer:<nbsp>Integer; <br> X:<nbsp>Word; <br> Y:<nbsp>Word;</sub> | <sub>Boolean //success or fail</sub> |
| 3026 | PlayerObjectiveAdd |  Add objective for the player | <sub>aPlayer:<nbsp>Integer; <br> aObjectiveType:<nbsp>TKMObjectiveType; <br> aPriority:<nbsp>Integer; <br> aStatus:<nbsp>TKMObjectiveStatus; <br> aCaption:<nbsp>String;</sub> | <sub>Integer //UID of the objective</sub> |
| 3026 | PlayerObjectiveUpdateStatus |  | <sub>aPlayer:<nbsp>Integer; <br> aObjectiveId:<nbsp>Integer; <br> aStatus:<nbsp>TKMObjectiveStatus;</sub> | <sub></sub> |
| - | PlayerObjectiveUpdateText |  | <sub>aPlayer:<nbsp>Integer; <br> aObjectiveId:<nbsp>Integer; <br> aText:<nbsp>String;</sub> | <sub></sub> |
| - | PlayWAV |  | <sub>aPlayer:<nbsp>Shortint; <br> aFileName:<nbsp>String; <br> Volume:<nbsp>Single;</sub> | <sub></sub> |
| - | UnitCarryTake |  | <sub>aUnitID:<nbsp>Integer; <br> aCarry:<nbsp>TKMWareType; <br> aCount:<nbsp>Integer;</sub> | <sub>Integer //number of wares taken</sub> |
| - | UnitDirectionSet |  | <sub>aUnitID:<nbsp>Integer; <br> aDirection:<nbsp>Integer;</sub> | <sub>Boolean //success or fail</sub> |
| - | UnitOrderWalk |  | <sub>aUnitID:<nbsp>Integer; <br> X:<nbsp>Word; <br> Y:<nbsp>Word;</sub> | <sub>Boolean //success or fail</sub> |
| 2944 | UnitOwnerChange |  Change units owner | <sub>aUnitID:<nbsp>Integer; <br> aPlayer:<nbsp>Integer;</sub> | <sub>Boolean //success or fail</sub> |
