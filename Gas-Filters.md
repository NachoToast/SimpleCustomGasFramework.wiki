# Animals

Filter to only pawns that are animals, no properties.

Source: [Animals.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/Animals.cs)

## Full Example

```xml
<li Class="SCGF.Filters.Animals"/>
```

# Anomalies

Filter to only pawns that are Anomaly entities, no properties.

Source: [Anomalies.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/Anomalies.cs)

## Full Example

```xml
<li Class="SCGF.Filters.Anomalies"/>
```

# ApparelSets

Filter to only pawns that are wearing **any** of the provided sets of apparel.

Source: [ApparelSets.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Filters/ApparelSets.cs)

## Full Example

```xml
<li Class="SCGF.Filters.ApparelSets">
    <sets>
        <!-- Pass if a pawn is wearing (marine armour AND shield belt) OR (marine helmet AND smokepop belt). -->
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

## Required Properties

### sets - List\<List\<ThingDef\>\>

Lists of sets of apparel to check for, cannot be empty.

> Example
> ```xml
> <sets>
>     <li>
>         <li>Apparel_PowerArmor</li>
>         <li>Apparel_ShieldBelt</li>
>     </li>
>     <li>
>         <li>Apparel_PowerArmorHelmet</li>
>         <li>Apparel_SmokepopBelt</li>
>     </li>
> </sets>
> ```
