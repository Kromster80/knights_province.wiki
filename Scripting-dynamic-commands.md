####Actions

This is largely incomplete list of available methods.

| Ver<br>sion | Action | Description | Parameters<br>and types | Returns |
| ------- | ---- | ----------- | -------------------- | ------- |
| 3026 | PlayerObjectiveAdd | Add objective for the player | <sub>aPlayer: Byte; <br> aObjectiveType: TKMObjectiveType; <br> aPriority: Integer; <br> aStatus: TKMObjectiveStatus; <br> aCaption: String; </sub> | Integer |
| 3026 | PlayerObjectiveUpdateStatus | | <sub>aPlayer: Byte; <br> aObjectiveId: Integer; <br> aStatus: TKMObjectiveStatus; </sub> | |
|  | PlayerObjectiveUpdateText | | <sub>aPlayer: Byte; <br> aObjectiveId: Integer; <br> aText: String; </sub> | |
|  | PlayWAV | | <sub>aPlayer: Shortint; <br> aFileName: String; <br> Volume: Single; </sub> | |
| 2944 | UnitOwnerChange | Change units owner | <sub>aUnitID: Integer; <br> aPlayer: Byte; </sub> | Boolean |

