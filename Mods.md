# Preface

KP Alpha 13 wip has mod engine in place, but it has been tested and checked only for mapobjects. Other areas may work, but there's no guarantee or proper design for them yet.

The game has a working game mod example - mods\GeometryMapObjects and a working map mod example - \mapsdev\MapWithMods\mods\ModWithBoats. They can be referred to in case of any uncertainties.

Knights Province mods come in 3 flavors:
- global game mods that can modify whole can in some way
- campaign mods that will affect all the campaign maps (yet untested, but planned for)
- mission mods that will affect just one mission

Every time the structure is the same - a mods folder where each mod lives in his own folder.

# Mod structure:

mods have to have a certain structure:
- `mapobjects\` folder with map objects assets (other folders for other assets will be allowed for later)
- `text\` folder with texts for the mod localization
- `modinfo.xml` description of the mod for the game engine
- `preview.png` is a mod preview image, preferably 400x240 pixels
- `readme.txt` describing the mod, license, author contact and everything else in plain text format

Examplar `modinfo.xml:`
```
<?xml version="1.0" encoding="UTF-8"?>
<Root>
  <ModInfo EngName="geometry_map_objects" Version="0.0.1" Title="title" Author="Krom" GameVersion="0.13.0" Description="description">
</Root>
```
- `<?xml version="1.0" encoding="UTF-8"?>` should be kept as is, it's for parsing the mod correctly
- `<Root> / </Root>` is also a standard structural element that should be kept as is
- `ModInfo` contains all the good stuff:
- `EngName` is a string with EngineName of the mod, it should be alphanumeric English and unique
- `Version` is a mod version and should follow the Semantic Versioning format (https://semver.org/). Currently it is not used in meaningful way, but later on it can help players and KP to distinguish between mod versions. Typically not very important for campaign and mission mods, as those always come in "one package", but for game mods this is highly recommended to keep correct.
- `Title` alphanumeric reference to the LIBX line (in the text\ folder. Yep, now LIBX use alphanumeric keys
- `A-uthor` authors name (not localized)
- `GameVersion` game version this mod needs. Not checked at the moment, but will be important later on
- `Description` alphanumeric reference to the LIBX line (in the text\ folder

## Game specs and assets 

The game has everything split into big separate resource chunks. Mapobjects is just one of them and as said earlier - mapobjects mods are checked and tested and given examples of, other resources will follow in the future. Example of: Alerts, Atmosphere, Emitters, Fences, Fonts, Houses, Projectiles, Stockpiles, TerrainSurfaces, TerrainDecals, Units, Wares, Waterfalls, Workplans, and many more.