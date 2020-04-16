Here to help keep track of the madness that is the database and its relations...

## Key
```
.
├── [Model]
├── [Parent Model]
│   ├── (Field)
│   ├── (Field) -> (Constant)
│   ├── [Child Model]
│   ├── {Method} # Comment
│   └─> [Referenced Model]
# Comment
└── (Constant)
```

# Structure
```
# Statics
├── (ATTRIBUTES)
├── (ABILITIES)
├── (STATICS)
├── (CATEGORIES)
├── (TAGS_WEAPONS)
├── (TAGS_ARMOR)
├── (INTENSITIES)
├── (DIE_TYPES)
├── (CHARM_TYPES)
├── (CHARM_DURATIONS)
├── (CHARM_KEYWORDS)
├── (CASTES_SOLAR)
├── (CASTES_LUNAR)
├── (SHAPE_SIZES)
├── (SHAPE_TYPES)
|
# Roll Configuration
├── [RollConfiguration]
|
# Modifiers
├── [ModifierBase]
|   ├── (value)
|   ├── [ModifierAttribute]
|   |   └── (keyword) -> (ATTRIBUTES)
|   ├── [ModifierAbility]
|   |   └── (keyword) -> (ABILITIES)
|   └── [ModifierAbility]
|       └── (keyword) -> (STATICS)
|
# Characters
├── [CharacterBase]
|   ├── {__str__}
|   ├── {effectModifier}
|   ├── (name)
|   ├── (player)
|   ├── (concept)
|   |
|   # Attributes
|   ├── (strength)
|   ├── {attributeStrength}
|   ├── {dotsStrength}
|   ├── ...etc...
|   ├── (wits)
|   ├── {attributeWits}
|   ├── {dotsWits}
|   |
|   # Abilities
|   ├── (archery)
|   ├── {attributeArchery}
|   ├── {dotsArchery}
|   ├── ...etc...
|   ├── (wits)
|   ├── {attributeWar}
|   ├── {dotsWar}
|   |
|   # Merits
|   ├── {meritSet}
|   ├── {specialitySet}
|   |
|   # Willpower
|   ├── (willpowerMax)
|   ├── (willpower)
|   ├── {dostTriWillpower}
|   |
|   # Experience
|   ├── (experienceTotal)
|   ├── (experience)
|   |
|   # Weapons
|   ├── {itemWeaponSet} <- [ItemWeapon]
|   |
|   # Armor
|   ├── {itemArmorSet} <- [ItemArmor]
|   ├── {armorSoak}
|   ├── {armorHardness}
|   ├── {armorMobilityPenalty}
|   |
|   # Items
|   ├── {itemSet} <- [Item]
|   |
|   # Essence
|   ├── (essence)
|   ├── {dotsEssence}
|   |
|   # Health
|   ├── (health0)
|   ├── (health1)
|   ├── (health2)
|   ├── (healthIndex)
|   ├── {healthTrack}
|   ├── {healthLevel}
|   ├── {healthDots}
|   |
|   # Statics
|   ├── {resolve}
|   ├── {guile}
|   ├── {soakNatural}
|   ├── {soakArmored}
|   ├── {soakTotal}
|   ├── {hardness}
|   ├── {joinBattle}
|   ├── {evasion}
|   ├── {rush}
|   ├── {disengage}
|   |
|   # Children
|   ├── [CharacterMortal]
|   |   └── {type}
|   ├── [CharacterExaltBase]

```