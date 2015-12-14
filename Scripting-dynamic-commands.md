####Actions

This is largely incomplete list of available methods.

| Ver<br>sion | Action | Description | Parameters<br>and types | Returns |
| ------- | ---- | ----------- | -------------------- | ------- |
| 3026 | PlayerObjectiveAdd | Add objective for the player | aPlayer: Byte; <br> aObjectiveType: TKMObjectiveType; <br> aPriority: Integer; <br> aStatus: TKMObjectiveStatus; <br> aCaption: String; | Integer |
| 3026 | PlayerObjectiveUpdateStatus | | aPlayer: Byte; <br> aObjectiveId: Integer; <br> aStatus: TKMObjectiveStatus; | |
|  | PlayerObjectiveUpdateText | | aPlayer: Byte; <br> aObjectiveId: Integer; <br> aText: String; | |
|  | PlayWAV | | aPlayer: Shortint; <br> aFileName: String; <br> Volume: Single; | |
| 2944 | UnitOwnerChange | Change units owner | aUnitID: Integer; <br> aPlayer: Byte; | Boolean |

