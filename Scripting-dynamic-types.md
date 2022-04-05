## Types

Knights Province supports not only basic types like strings or integers, but also custom types.

TKMHouseType

      htNone,
      htFoundry,        htWeaponSmithy,   htCoalMaker,      htIronMine,       htGoldMine, 
      htFisherHut,      htBakery,         htFarm,           htWoodcutters,    htArmorSmithy, 
      htCamp,           htStables,        htSchool,         htStonecutters,   htMint, 
      htSwine,          htTowerArrow,     htRangerShop,     htWeaponWorkshop, htArmorWorkshop, 
      htBarracks,       htMill,           htSiegeWorkshop,  htButchers,       htTannery, 
      htStore,          htTavern,         htBrewery,        htMarketplace,    htFort, 
      htTowerBolt,      htCiderMaker,     htSawmill,        htSheepFarm,      htClothMaker, 
      htCampfire,       htCottage,        htWolfsDen,       htBearsDen

TKMUnitType

      utNone, 
      utSerf,          utBuilder, 
      utWoodcutter,    utMiner,         utBreeder,       utFarmer, 
      utCarpenter,     utBaker,         utButcher,       utTailor, 
      utBrewer,        utFisher,        utStoneCutter,   utSmith, 
      utMetallurgist,  utRecruit, 
      utMilitia,       utAxeFighter,    utSwordsman,     utBowman, 
      utArbaletman,    utPikeman,       utHallebardman,  utHorseScout, 
      utCavalry,       utBarbarian, 
      utPeasant,       utSlingshot,     utMetalBarbarian,utHorseman, 
      utWagon,         utWagon2,        utCatapult,      utBallista, 
      utWolf,          utFish,          utWatersnake,    utSeastar, 
      utCrab,          utWaterflower,   utWaterleaf,     utDuck, 
      utDeer,          utBoar,          utBear,          utDuck2,
      utHorse,         utSheep

TKMWareType

      wtNone, 
      wtTrunk,   wtStone,   wtWood,        wtIronOre,   wtGoldOre, 
      wtCoal,    wtSteel,   wtGold,        wtAle,       wtGrain, 
      wtBread,   wtFlour,   wtLeather,     wtSausages,  wtPig, 
      wtSkin,    wtShield,  wtMetalShield, wtArmor,     wtMetalArmor, 
      wtAxe,     wtSword,   wtPike,        wtHallebard, wtBow, 
      wtArbalet, wtHorse,   wtFish,        wtMace,      wtCider, 
      wtLongBow, wtWool,    wtCloth,       wtGambeson

TKMGroupType

    gtNone, gtMelee, gtAntiHorse, gtRanged, gtMounted

TKMHouseFace

    toSouth, toWest, toNorth, toEast

TKMObjectiveType

    otMain, otAdditional

TKMObjectiveStatus

    osHidden, osActive, osFailed, osCompleted

And some handy data types:

TKMPoint

    record X,Y: Integer; end;

TIntegerArray

    array of Integer

TKMPointArray

    array of TKMPoint
