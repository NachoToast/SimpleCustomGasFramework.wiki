# Animals

Filter to only pawns that are animals.

Source: [Animals.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/Animals.cs)

```xml
<li Class="SCGF.Filters.Animals" />
```

# Anomalies

Filter to only pawns that are Anomaly entities.

Source: [Anomalies.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/Anomalies.cs)

```xml
<li Class="SCGF.Filters.Animals" />
```

# ApparelSets

Filter to only pawns that are wearing **any** of the provided sets of apparel ThingDefs.

Source: [ApparelSets.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/ApparelSets.cs)

```xml
<!-- Pass if a pawn is wearing (marine armour AND shield belt) OR (marine helmet AND smokepop belt). -->
<li Class="SCGF.Filters.ApparelSets">
    <sets>
        <li>
            <li>Apparel_PowerArmor</li>
            <li>Apparel_ShieldBelt</li>
        </li>
        <li>
            <li>Apparel_PowerArmorHelmet</li>
            <li>Apparel_SmokepopBelt</li>
        </li>
    </sets>
</li>
```

# Genders

Filter to only pawns of a certain gender. Possible enum values are `None`, `Male`, and `Female`.

Source: [Genders.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/Genders.cs)

```xml
<!-- Pass if a pawn is male or genderless. -->
<li Class="SCGF.Filters.Genders">
    <genders>
        <li>None</li>
        <li>Male</li>
    </genders>
</li>
```

# Genes

Filter to only pawns with certain GeneDefs.

Source: [Genes.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/Genes.cs)

```xml
<!-- Pass if a pawn has the kind instinct or red eyes gene. -->
<li Class="SCGF.Filters.Genes">
    <genes>
        <li>KindInstinct</li>
        <li>Eyes_Red</li>
    </genes>
</li>
```

# Hediffs

Filter to only pawns with certain HediffDefs.

Source: [Hediffs.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/Hediffs.cs)

```xml
<!-- Pass if a pawn has the DEV_Unburnable or anesthetic hediff. -->
<li Class="SCGF.Filters.Hediffs">
    <hediffs>
        <li>DEV_Unburnable</li>
        <li>Anesthetic</li>
    </hediffs>
</li>
```

# Humanlikes

Filter to only pawns that are humanlike.

Source: [Humanlikes.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/Humanlikes.cs)

```xml
<li Class="SCGF.Filters.Humanlikes" />
```

# Insects

Filter to only pawns that are insects.

Source: [Insects.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/Insects.cs)

```xml
<li Class="SCGF.Filters.Insects" />
```

# LifeStages

Filter to only pawns of a certain LifeStageDef.

Source: [LifeStages.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/LifeStages.cs)

```xml
<!-- Pass if a pawn is a baby or adult. -->
<li Class="SCGF.Filters.LifeStages">
    <lifeStages>
        <li>HumanlikeBaby</li>
        <li>HumanlikeAdult</li>
    </lifeStages>
</li>
```

# Mechanoids

Filter to only pawns that are mechanoids.

Source: [Mechanoids.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/Mechanoids.cs)

```xml
<li Class="SCGF.Filters.Mechanoids"
```

# Organic

Filter to only pawns that have organic FleshTypeDefs.

Source: [Organic.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/Organic.cs)

```xml
<li Class="SCGF.Filters.Organic" />
```

# PawnKinds

Filter to only pawns of certain PawnKindDefs.

Source: [PawnKinds.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/PawnKinds.cs)

```xml
<!-- Pass if a pawn is a drifter or scavenger (pirate pawn kinds). -->
<li Class="SCGF.Filters.PawnKinds">
    <pawnKinds>
        <li>Drifter</li>
        <li>Scavenger</li>
    </pawnKinds>
</li>
```

# ProtectiveApparel

Filter to only pawns that are wearing protective apparel.

Source: [ProtectiveApparel.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/ProtectiveApparel.cs)

```xml
<!-- Pass if a pawn is wearing protective face covering and protective body covering. -->
<li Class="SCGF.Filters.ProtectiveApparel">
    <types>
        <li>Face</li>
        <li>Body</li>
    </types>
</li>
```

> [!TIP]
> See the [[protective apparel wiki page|Protective-Apparel]] for more information on the different types of protective apparel.

> [!IMPORTANT]
> This is used by GasBase, so you might not need to define it yourself ([[learn more|GasBase]]).

# Traits

Filter to only pawns with certain TraitDefs.

Source: [Traits.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/Traits.cs)

```xml
<!-- Pass if a pawn is kind or a psychopath. -->
<li Class="SCGF.Filters.Traits">
    <traits>
        <li>Kind</li>
        <li>Psychopath</li>
    </traits>
</li>
