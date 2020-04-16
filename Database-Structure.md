Here to help keep track of the madness that is the database and its relations...

## Key
```
.
├── Model
├── Parent Model
│   ├── [Child Model]
│   ├─< [Reverse Reference]
│   └─> [Referenced Model]
# Comment
└── [Model]
```

# Structure
```
PolyMorphicModel
├── RollConfiguration
├── ModifierBase
|   ├── ModifierAttribute
|   ├── ModifierAbility
|   └── ModifierStatic
├── CharacterBase
|   ├── CharacterMortal
|   └── CharacterExaltBase
|       ├── CharacterExaltSolar
|       └── CharacterExaltLunar
├── ItemBase
|   ├── Item
|   ├── ItemWeaponBase
|   |   ├── ItemWeaponMelee
|   |   └── ItemWeaponRanged
|   └── ItemArmor
├── EffectBase
```