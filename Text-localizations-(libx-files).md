Knights Province features new text localization format (libx files).

New features include:

 - `#` - optional comments
 - `abc123:` - alphanumeric keys
 - `[domain.system.etc]` - optional hierarchical categories

Allowed characters for keys are `'0'..'9'`, `'a'..'z'`, `'A'..'Z'` and `'_'`

Example with tree-like categories and keys:
```
#Knights Province localization file
#Padding is purely visual thing. Format does not care about it
[category]
    [category.subcategory]
        desc:Blacksmith forges iron armor elements for your army
        name:Armor smithy
    [category.subcategory]
        desc:In here a carpenter will make wooden shields for your warriors
        name:Armory workshop
```
Alt style with plain keys:
```
[category.subcategory]
  desc:In here a carpenter will make wooden shields for your warriors
  name:Armory workshop
```