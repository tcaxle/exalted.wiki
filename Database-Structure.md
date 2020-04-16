Here to help keep track of the madness that is the database and its relations...

## Key
```
.
├─── [Model]
├─── [Parent]
│    ├─── [Child]
│    ├=>─ Reference (X:1)
│    ├─<= Reverse Reference (1:X)
│    ├=>= Reference (X:X)
│    ├=<= Reverse Reference (X:X)
│    ├─>─ Reference (1:1)
│    └─<─ Reverse Reference (1:1)
└─── [Model]
```

# Structure
```
[PolyMorphicModel]
├─── [RollConfiguration]
|    ├=<= EffectBase
├─── [ModifierBase]
|    ├=<= EffectBase
|    ├─── [ModifierAttribute]
|    ├─── [ModifierAbility]
|    └─── [ModifierStatic]
├─── CharacterBase
|    ├─<= IntimacyBase
|    ├─<= OwnershipItem
|    ├─<= OwnershipItemWeapon
|    ├─<= OwnershipItemArmor
|    ├─<= OwnershipMerit
|    ├─<= OwnershipSpeciality
|    ├─── [CharacterMortal]
|    └─── [CharacterExaltBase]
|         ├─<= OwnershipEvocation
|         ├─<= OwnershipMartialArt
|         ├─── [CharacterExaltSolar]
|         |    └─<= OwnershipCharmSolar
|         └─── [CharacterExaltLunar]
|              ├─<= OwnershipCharmLunar
|              └─<= OwnershipCharmShape
├─── [ItemBase]
|    ├─── [Item]
|    |    ├─<= CharmEvocation
|    |    └─<= OwnershipItem
|    ├─── [ItemWeaponBase]
|    |    ├─<= OwnershipItemWeapon
|    |    ├─── [ItemWeaponMelee]
|    |    └─── [ItemWeaponRanged]
|    └─── [ItemArmor]
|         └─<= OwnershipItemArmor
├─── [EffectBase]
|    ├=>= RollConfiguration
|    ├=>= ModifierBase
|    ├─── [CharmBase]
|    |    ├─── [CharmMartialArt]
|    |    |    └─<= OwnershipCharmMartialArt
|    |    ├─── [CharmEvocation]
|    |    |    ├=>─ ItemBase
|    |    |    └─<= OwnershipCharmEvocation
|    |    ├─── [CharmSolar]
|    |    |    └─<= OwnershipCharmSolar
|    |    ├─── [CharmLunar]
|    |    |    └─<= OwnershipCharmLunar
|    |    └─── [CharmLunarShape]
|    |         └─<= OwnershipCharmLunarShape
|    ├─── [Merit]
|    |    └─<= OwnershipMerit
|    └─── [Speciality]
|         └─<= OwnershipSpeciality
├─── [IntimacyBase]
|    ├=>─ CharacterBase
|    ├─── [IntimacyTie]
|    └─── ]IntimacyPrincipal]
└─── [OwnershipBase]
     ├─── [OwnershipItem]
     |    ├=>─ Item
     |    └=>─ CharacterBase
     ├─── [OwnershipItemWeapon]
     |    ├=>─ ItemWeapon
     |    └=>─ CharacterBase
     ├─── [OwnershipItemArmor]
     |    ├=>─ ItemArmor
     |    └=>─ CharacterBase
     ├─── [OwnershipCharmMartialArt]
     |    ├=>─ CharmMartialArt
     |    └=>─ CharacterExaltBase
     ├─── [OwnershipCharmEvocation]
     |    ├=>─ CharmEvocation
     |    └=>─ CharacterExaltBase
     ├─── [OwnershipCharmSolar]
     |    ├=>─ CharmSolar
     |    └=>─ CharacterExaltSolar
     ├─── [OwnershipCharmLunar]
     |    ├=>─ CharmLunar
     |    └=>─ CharacterExaltLunar
     ├─── [OwnershipCharmLunarShape]
     |    ├=>─ CharmLunarShape
     |    └=>─ CharacterExaltLunarShape
     ├─── [OwnershipMerit]
     |    ├=>─ Merit
     |    └=>─ CharacterBase
     └─── [OwnershipSpeciality]
          ├=>─ Speciality
          └=>─ CharacterBase
```