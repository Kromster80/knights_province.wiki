####Actions

| Ver<br>sion | Action Description | Parameters<br>and types | Returns |
| ------- | --------------- | -------------------- | ------- |
| -5360 | AIArmyEquipRate<br><sub> Change the rate at which AI should equip new warriors (in game ticks)</sub> | <sub>aPlayer: Integer; <br> aRate: Word;</sub> | <sub></sub> |
| -4922 | AIEquipRate<br><sub> Replaced with AISoldiersEquipRate</sub> | <sub>aPlayer: Integer; <br> aRate: Word;</sub> | <sub></sub> |
| -4922 | AIRecruitLimit<br><sub> Deprecated</sub> | <sub>aPlayer: Integer; <br> aLimit: Byte;</sub> | <sub></sub> |
| -5352 | AISoldiersEquipRate<br><sub> Replaced with AIArmyEquipRate</sub> | <sub>aPlayer: Integer; <br> aRate: Word;</sub> | <sub></sub> |
| - | FogCoverAll<br><sub> Cover whole map with fog</sub> | <sub>aPlayer: Integer;</sub> | <sub></sub> |
| - | FogCoverCircle<br><sub> Cover circle with fog</sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word; <br> aRadius: Word;</sub> | <sub></sub> |
| - | FogCoverRect<br><sub> Cover rectangle with fog</sub> | <sub>aPlayer: Integer; <br> X1: Word; <br> Y1: Word; <br> X2: Word; <br> Y2: Word;</sub> | <sub></sub> |
| - | FogRevealAll<br><sub> Reveal whole map</sub> | <sub>aPlayer: Integer;</sub> | <sub></sub> |
| - | FogRevealCircle<br><sub> Reveal circle</sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word; <br> aRadius: Word;</sub> | <sub></sub> |
| - | FogRevealRect<br><sub> Reveal rectangle</sub> | <sub>aPlayer: Integer; <br> X1: Word; <br> Y1: Word; <br> X2: Word; <br> Y2: Word;</sub> | <sub></sub> |
| - | GiveGroup<br><sub></sub> | <sub>aPlayer: Integer; <br> aUnitType: TKMUnitType; <br> X,Y: Word; <br> aDir: Word; <br> aCount: Word; <br> aColumns: Word;</sub> | <sub>Integer // UID of the group</sub> |
| 4433 | GiveHouse<br><sub> Places house on terrain, removing removable objects below it (trees and such)</sub> | <sub>aPlayer: Integer; <br> aHouseType: TKMHouseType; <br> X,Y: Word; <br> aFace: TKMHouseFace;</sub> | <sub>Integer // UID of the house</sub> |
| - | GiveUnit<br><sub></sub> | <sub>aPlayer: Integer; <br> aUnitType: TKMUnitType; <br> X,Y: Word; <br> aDir: Word;</sub> | <sub>Integer // UID of the unit</sub> |
| - | GiveWares<br><sub> Wares are added to first Camp</sub> | <sub>aPlayer: Integer; <br> aWareType: TKMWareType; <br> aCount: Word;</sub> | <sub></sub> |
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
| - | HouseAddDamage<br><sub></sub> | <sub>aHouseID: Integer; <br> aDamage: Word; // number of hitpoints to take</sub> | <sub></sub> |
| - | HouseAddRepair<br><sub></sub> | <sub>aHouseID: Integer; <br> aRepair: Word; // number of hitpoints to give</sub> | <sub></sub> |
| - | HouseAddWaresTo<br><sub></sub> | <sub>aHouseID: Integer; <br> aWareType: TKMWareType; <br> aCount: Word;</sub> | <sub></sub> |
| - | HouseAllow<br><sub> Allow or block the house from being built</sub> | <sub>aPlayer: Integer; <br> aHouseType: TKMHouseType; <br> aAllowed: Boolean;</sub> | <sub></sub> |
| -4820 | HouseBarracksEquip<br><sub></sub> | <sub>aHouseID: Integer; <br> aUnitType: TKMUnitType; <br> aCount: Integer;</sub> | <sub>Integer</sub> |
| - | HouseDestroy<br><sub></sub> | <sub>aHouseID: Integer; <br> aSilent: Boolean; // Wherever to play the sound and leave rubble on terrain or not</sub> | <sub></sub> |
| 5194 | HouseOwnerChange<br><sub> Change owner of the House. Technically it is kills old House and creates a new one with the same basic props (type, position, direction, hp, ..). All the advanced props and states do not get copied over. Wares do not get copied over yet.</sub> | <sub>aHouseID: Integer; <br> aPlayer: Integer;</sub> | <sub>Integer // UID of new House</sub> |
| - | HouseRepairEnable<br><sub></sub> | <sub>aHouseID: Integer; <br> aRepairEnabled: Boolean;</sub> | <sub></sub> |
| -4820 | HouseSchoolQueueAdd<br><sub></sub> | <sub>aHouseID: Integer; <br> aUnitType: TKMUnitType; <br> aCount: Integer;</sub> | <sub>Integer // number of units added to the queue</sub> |
| -4820 | HouseSchoolQueueRemove<br><sub></sub> | <sub>aHouseID: Integer; <br> QueueIndex: Integer;</sub> | <sub></sub> |
| 4820 | HouseTrainQueueAdd<br><sub> Train units in the house (School/Fort/Barracks)</sub> | <sub>aHouseID: Integer; <br> aUnitType: TKMUnitType; <br> aCount: Integer;</sub> | <sub>Integer // number of units added to the queue</sub> |
| 4820 | HouseTrainQueueRemove<br><sub> Try to remove units from training queue in the house (School/Fort/Barracks)</sub> | <sub>aHouseID: Integer; <br> QueueIndex: Integer;</sub> | <sub></sub> |
| - | HouseUnlock<br><sub> Allow the house to be built irregardless of preceeding houses availability</sub> | <sub>aPlayer: Integer; <br> aHouseType: TKMHouseType;</sub> | <sub></sub> |
| - | HouseWareInBlock<br><sub></sub> | <sub>aHouseID: Integer; <br> aWareType: TKMWareType; <br> aBlocked: Boolean;</sub> | <sub></sub> |
| - | HouseWeaponsOrderSet<br><sub></sub> | <sub>aHouseID: Integer; <br> aWareType: TKMWareType; <br> aAmount: Integer;</sub> | <sub></sub> |
| - | HouseWoodcutterChopOnly<br><sub></sub> | <sub>aHouseID: Integer; <br> aChopOnly: Boolean;</sub> | <sub></sub> |
| -4943 | OverlayTextAppend<br><sub> Replaced with PlayerOverlayAppend</sub> | <sub>aPlayer: Shortint; <br> aText: String;</sub> | <sub></sub> |
| -4943 | OverlayTextAppendFormatted<br><sub> Replaced with PlayerOverlayAppendFormatted</sub> | <sub>aPlayer: Shortint; <br> aText: String; <br> Params: array of const;</sub> | <sub></sub> |
| -4943 | OverlayTextSet<br><sub> Replaced with PlayerOverlaySet</sub> | <sub>aPlayer: Shortint; <br> aText: String;</sub> | <sub></sub> |
| -4943 | OverlayTextSetFormatted<br><sub> Replaced with PlayerOverlaySetFormatted</sub> | <sub>aPlayer: Shortint; <br> aText: String; <br> Params: array of const;</sub> | <sub></sub> |
| - | PlanAddField<br><sub></sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean // success or fail</sub> |
| 4433 | PlanAddHouse<br><sub> Places house plan on terrain, removing removable objects below it (trees and such)</sub> | <sub>aPlayer: Integer; <br> aHouseType: TKMHouseType; <br> X,Y: Word; <br> aFace: TKMHouseFace;</sub> | <sub>Boolean // success or fail</sub> |
| - | PlanAddOrchard<br><sub></sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean // success or fail</sub> |
| - | PlanAddRoad<br><sub></sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean</sub> |
| - | PlanRemove<br><sub></sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean // success or fail</sub> |
| 5374 | PlayerAIArmyCompositionReset<br><sub> Reset the rate at which AI should equip new warriors to 0</sub> | <sub>aPlayer: Integer;</sub> | <sub></sub> |
| 5374 | PlayerAIArmyCompositionSet<br><sub> Change the rate at which AI should equip new warriors (units per hour)</sub> | <sub>aPlayer: Integer; <br> aUnitType: TKMUnitType; <br> aWarriorsPerHour: Word;</sub> | <sub></sub> |
| 5735 | PlayerAIDispositionAdd<br><sub> Add disposition for players AI</sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word; <br> aDir: Word; <br> aGroupType: Word; <br> TKMGroupType: Word; <br> aGuardRadius: Word; <br> aNumUnits: Word; <br> aUnitsPerRow: Word;</sub> | <sub>Boolean // Success or fail (due to bad parameters or already existing position)</sub> |
| 5735 | PlayerAIDispositionRemove<br><sub> Remove disposition</sub> | <sub>aPlayer: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub> // Success or fail</sub> |
| 4053 | PlayerAllianceChange<br><sub> Change alliance between players. Always symmetrical</sub> | <sub>aPlayer1: Integer; <br> aPlayer2: Integer; <br> aAllied: Boolean; // Ally or enemy <br> aShareFOW: Boolean; // Start sharing FOW between players</sub> | <sub></sub> |
| 5422 | PlayerColorChange<br><sub> Change players color</sub> | <sub>aPlayer: Integer; // Player index (0..N-1) <br> aColor: Integer; // New color</sub> | <sub></sub> |
| - | PlayerDefeat<br><sub> Set player defeated</sub> | <sub>aPlayer: Integer;</sub> | <sub></sub> |
| - | PlayerGoalsSetDefault<br><sub> Add default multiplayer goals for a player - to kill all enemies.</sub> | <sub>aPlayer: Integer; // Player index (0..N-1) <br> aBuildings: Boolean; // destroy core houses too</sub> | <sub></sub> |
| 4943 | PlayerMessage<br><sub> Input text with libx codes to substitute</sub> | <sub>aPlayer: Integer; <br> aText: String;</sub> | <sub></sub> |
| 4943 | PlayerMessageFormatted<br><sub> Input text with libx codes to substitute</sub> | <sub>aPlayer: Integer; <br> aText: String; <br> Params: array of const;</sub> | <sub></sub> |
| 4943 | PlayerMessageGoto<br><sub> Input text with libx codes to substitute</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word; <br> aText: String;</sub> | <sub></sub> |
| 4943 | PlayerMessageGotoFormatted<br><sub> Input text with libx codes to substitute</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word; <br> aText: String; <br> Params: array of const;</sub> | <sub></sub> |
| 4994 | PlayerMessageOpen<br><sub> Send a message to the player, opening it at once (and setting the game on pause after current tick is done)</sub> | <sub>aPlayer: Integer; <br> aText: String;</sub> | <sub></sub> |
| 5027 | PlayerNameSet<br><sub> Rename a player (works only in Singleplayer and for AIs in Multiplayer) Note: renaming a player updates texts for all affected objectives created from goals</sub> | <sub>aPlayer: Integer; <br> aName: String;</sub> | <sub></sub> |
| 3026 | PlayerObjectiveAdd<br><sub> Add objective for the player</sub> | <sub>aPlayer: Integer; <br> aObjectiveType: TKMObjectiveType; // type of the objective (see TKMObjectiveType for details) <br> aPriority: Integer; // Affects objective position in the list. Smaller numbers come first. Otherwise objectives keep order in which they were added <br> aStatus: TKMObjectiveStatus; // status of the objective (see TKMObjectiveStatus for details) <br> aCaption: String; // text displayed</sub> | <sub>Integer // UID of the objective</sub> |
| 3026 | PlayerObjectiveUpdateStatus<br><sub> Update objective status</sub> | <sub>aPlayer: Integer; <br> aObjectiveId: Integer; <br> aStatus: TKMObjectiveStatus;</sub> | <sub></sub> |
| - | PlayerObjectiveUpdateText<br><sub> Update objective text displayed in GUI. Color-coding is supported.</sub> | <sub>aPlayer: Integer; <br> aObjectiveId: Integer; <br> aText: String;</sub> | <sub></sub> |
| 4947 | PlayerOverlayAppend<br><sub></sub> | <sub>aPlayer: Integer; <br> aText: String;</sub> | <sub></sub> |
| 4947 | PlayerOverlayAppendFormatted<br><sub></sub> | <sub>aPlayer: Integer; <br> aText: String; <br> Params: array of const;</sub> | <sub></sub> |
| 4947 | PlayerOverlaySet<br><sub></sub> | <sub>aPlayer: Integer; <br> aText: String;</sub> | <sub></sub> |
| 4947 | PlayerOverlaySetFormatted<br><sub></sub> | <sub>aPlayer: Integer; <br> aText: String; <br> Params: array of const;</sub> | <sub></sub> |
| - | PlayerShareFog<br><sub> Start or stop sharing FOW between players. This can be done assymetrically True means that aPlayer1 shares his FOW with aPlayer2 (in other words, P1 allows P2 to see his FOW</sub> | <sub>aPlayer1: Integer; <br> aPlayer2: Integer; <br> aShare: Boolean;</sub> | <sub></sub> |
| - | PlayerWareDistribution<br><sub> Change ware distribution between players houses</sub> | <sub>aPlayer: Integer; <br> aWareType: TKMWareType; <br> aHouseType: TKMHouseType; <br> aAmount: Byte; // New value (0..5)</sub> | <sub></sub> |
| - | PlayerWin<br><sub> Sets all player IDs in aVictors to victorious. All other players are set to defeated.</sub> | <sub>aVictors: array of Integer; <br> aTeamVictory: Boolean; // If all teammates win too</sub> | <sub></sub> |
| - | PlayWAV<br><sub> Play WAV file</sub> | <sub>aPlayer: Integer; <br> aFileName: String; <br> aVolume: Single;</sub> | <sub></sub> |
| - | PlayWAVAtLocation<br><sub></sub> | <sub>aPlayer: Integer; <br> aFileName: String; <br> aVolume: Single; <br> X: Word; <br> Y: Word;</sub> | <sub></sub> |
| - | SetTradeAllowed<br><sub> Allows or forbids trading of certain ware in Market</sub> | <sub>aPlayer: Integer; <br> aWareType: TKMWareType; <br> aAllowed: Boolean;</sub> | <sub></sub> |
| -4943 | ShowMsg<br><sub> Input text is ANSI with libx codes to substitute Replaced with PlayerMessage</sub> | <sub>aPlayer: Integer; <br> aText: String;</sub> | <sub></sub> |
| -4943 | ShowMsgFormatted<br><sub> Input text is ANSI with libx codes to substitute Replaced with PlayerMessageFormatted</sub> | <sub></sub> | <sub></sub> |
| -4943 | ShowMsgGoto<br><sub> Input text is ANSI with libx codes to substitute Replaced with PlayerMessageGoto</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word; <br> aText: String;</sub> | <sub></sub> |
| -4943 | ShowMsgGotoFormatted<br><sub> Input text is ANSI with libx codes to substitute Replaced with PlayerMessageGotoFormatted</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word; <br> aText: String; <br> Params: array of const;</sub> | <sub></sub> |
| 4586 | StockpileAdd<br><sub> Add stockpile on the map</sub> | <sub>aWareType: TKMWareType; // Ware type <br> aX: Word; <br> aY: Word; <br> aCount: Word; // Ware count. Must be positive</sub> | <sub>Integer // UID of the stockpile in case of success</sub> |
| 4586 | StockpileSetCount<br><sub> Change number of wares in a stockpile</sub> | <sub>aStockpileID: Integer; // UID of the stockpile <br> aCount: Word; // New ware count. If zero, stockpile will be removed</sub> | <sub></sub> |
| 6620 | TerrainParticleEmitterAdd<br><sub> Adds particle emitter on to terrain. Replaces any existing emitter on the spot</sub> | <sub>aX: Word; <br> aY: Word; <br> aType: Integer;</sub> | <sub></sub> |
| 6620 | TerrainParticleEmitterDelete<br><sub> Remove particle emitter from terrain</sub> | <sub>aX: Word; <br> aY: Word;</sub> | <sub></sub> |
| 5094 | TerrainTriggerAdd<br><sub> Adds rectangle trigger area on to terrain</sub> | <sub>aLeft: Word; <br> aTop: Word; <br> aRight: Word; <br> aBottom: Word;</sub> | <sub>Integer // Id of trigger in case of success. Otherwise -1.</sub> |
| 5094 | TerrainTriggerDelete<br><sub> Remove trigger area from terrain</sub> | <sub>aId: Integer;</sub> | <sub></sub> |
| 2732 | UnitCarryTake<br><sub> Take wares from the unit (only Wagons supported yet)</sub> | <sub>aUnitID: Integer; <br> aCarry: TKMWareType; <br> aCount: Integer;</sub> | <sub>Integer // number of wares taken (0 if unsuccessfull)</sub> |
| - | UnitDirectionSet<br><sub> Make idle unit face specified direction</sub> | <sub>aUnitID: Integer; <br> aDirection: Integer;</sub> | <sub>Boolean // success or fail</sub> |
| 6692 | UnitHungerSet<br><sub> Set unit hunger level.</sub> | <sub>aUnitID: Integer; // ID of the unit <br> aHungerSec: Integer; // Hunger level in seconds of unit life. Should be within 0 and 2700 (45min)</sub> | <sub></sub> |
| - | UnitKill<br><sub> Kills a unit Actual death could still take up to a couple of ticks, until all internal interactions are resolved Units in training can not die until they are trained.</sub> | <sub>aUnitID: Integer; <br> aSilent: Boolean; // Makes unit die without exiting house, death animation and sound</sub> | <sub></sub> |
| - | UnitOrderWalk<br><sub> Order a unit to walk to location. Can not order to animals. Only idle units can be ordered to walk.</sub> | <sub>aUnitID: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean // success or fail</sub> |
| 5128 | UnitOwnerChange<br><sub> Change owner of the unit. Technically it is kills old unit and creates a new one with the same basic props (type, position, direction, hp, condition, wares). All the advanced props and states do not get copied over.</sub> | <sub>aUnitID: Integer; <br> aPlayer: Integer;</sub> | <sub>Integer // UID of new unit</sub> |
