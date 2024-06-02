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