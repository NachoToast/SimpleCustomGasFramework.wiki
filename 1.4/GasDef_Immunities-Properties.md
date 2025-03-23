> [!CAUTION]
> This page is for the 1.4 version of the mod, [see latest version instead](../Gas-Filters.md).

A comprehensive documentation of all possible properties for the `<immunities>` element.

Source: [GasDef_Immunities.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.4/DefRelated/GasDef_Immunities.cs)

# Full Example

```xml
<immunities>
    <pawnKinds>
        <!-- sanguophages are immune, but only those that are part of the colony -->
        <li>Sanguophage_Player</li>
    </pawnKinds>
    <apparel>
        <!-- people wearing cowboy hats are somehow immune -->
        <li>Apparel_CowboyHat</li>
    </apparel>
    <apparelPresets>
        <!-- pawns wearing apparel like gas masks are immune -->
        <li>FaceCoveringThick</li>
    </apparelPresets>
    <apparelSets>
        <li>
            <!-- people wearing full flak are also immune -->
            <li>Apparel_FlakPants</li>
            <li>Apparel_FlakJacket</li>
            <li>Apparel_FlakVest</li>
        </li>
    </apparelSets>
    <hediffs>
        <!-- pawns with bionic arms or cirrhosis are immune -->
        <li>BionicArm</li>
        <li>Cirrhosis</li>
    </hediffs>
    <genes>
        <!-- pawns with the white hair gene are immune -->
        <li>Hair_SnowWhite</li>
    </genes>
    <traits>
        <!-- pawns with the bloodlust trait are immune -->
        <li>Bloodlust</li>
    </traits>
    <lifestages>
        <li>HumanlikeTeenager</li>
    </lifestages>
</immunities>
```

***

# Required Properties

_There are no required properties for this element._

***

# Optional Properties

These don't need to be present in your `<immunities>` element unless deviating from the default values (which are all `None`).

These properties are all "OR" chained, meaning a pawn is considered immune if **any** of the cases match. For example, the following `<immunities>` element:

```xml
<immunities>
    <apparel>
        <li>Apparel_BowlerHat</li>
    </apparel>
    <apparelPresets>
        <li>FaceCoveringThick</li>
    </apparelPresets>
    <apparelSets>
        <li>
            <li>Apparel_FlakPants</li>
            <li>Apparel_FlakJacket</li>
            <li>Apparel_FlakVest</li>
        </li>
    </apparelSets>
</immunities>
```

Will mark a pawn immune if they satisfy **any** of the following criteria:
- Wearing a bowler hat.
- Wearing a gas mask, or other form of apparel that is classified as a thick face covering.
- Are wearing flak pants, a flack jacket, **and** a flak vest.

***

## pawnKinds - PawnKindDef

<table><tr><td>Default Value</td><td>None</td></tr></table>

**Not Recommended** - Pawn kinds change when a pawn is enslaved or recruited, so it's not recommended to use this property.

A list of pawn kinds that are immune to the gas. Do note some races have multiple PawnKindDefs.

For example Sanguophages have `Sanguophage`, `Sanguophage_Player`, and `SanguophageThrall` (and the lack of an underscore in the latter upsets me too).

> Example
> ```xml
> <pawnKinds>
>     <li>Tribal_Archer_Fire</li>
>     <li>Mechanitor</li>
> </pawnKinds>
> ```

***

## apparel - List\<ThingDef\>

<table><tr><td>Default Value</td><td>None</td></tr></table>

A list of apparel ThingDefs that will render their wearers immune (only 1 item required for immunity, not all).

> Example
> ```xml
> <apparel>
>     <li>Apparel_CowboyHat</li>
>     <li>Apparel_TribalHeaddress</li>
> </apparel>
> ```

***

## apparelPresets - List\<[ImmunityPreset](./Immunity-Presets.md)\>

<table><tr><td>Default Value</td><td>None</td></tr></table>

A list of predefined ThingDef lists that act the same as `<apparel>`, 1 item from **every** set is required for immunity, not just 1.

> Example
> ```xml
> <apparelPresets>
>     <li>FullBodyCoveringThin</li>
>     <li>FaceCoveringThick</li>
> </apparelPresets>
> ```
> _Added in [v1.1.0](https://github.com/NachoToast/SimpleCustomGasFramework/releases/tag/v1.1.0)_

***

## apparelSets - List\<List\<ThingDef\>\>

<table><tr><td>Default Value</td><td>None</td></tr></table>

A list of ThingDef lists that act the same as `<apparel>`, if a pawn is wearing all the items in any set they are immune.

> Example
> ```xml
> <apparelSets>
>    <li>
>        <li>Apparel_FlakPants</li>
>        <li>Apparel_FlakJacket</li>
>        <li>Apparel_FlakVest</li>
>    </li>
> </apparelSets>
> ```
> _Added in [v1.1.0](https://github.com/NachoToast/SimpleCustomGasFramework/releases/tag/v1.1.0)_

***

## hediffs - List\<HediffDef\>

<table><tr><td>Default Value</td><td>None</td></tr></table>

A list of hediffs that will render pawns immune if they have them.

This includes hidden hediffs.

> Example
> ```xml
> <hediffs>
>     <li MayRequire="Ludeon.RimWorld.Royalty">Neurocalculator</li>
>     <li>DetoxifierLung</li>
> </hediffs>
> ```

***

## genes - List\<GeneDef\>

<table><tr><td>Default Value</td><td>None</td></tr></table>

A list of genes that will render pawns immune if they have them.

This includes endogenes and exogenes.

> Example
> ```xml
> <genes>
>     <li>FireSpew</li>
>     <li>LongjumpLegs</li>
> </genes>
> ```

***

## traits - List\<TraitDef\>

<table><tr><td>Default Value</td><td>None</td></tr></table>

A list of traits that will render pawns immune if they have them.

> Example
> ```xml
> <traits>
>     <li>Psychopath</li>
>     <li>Pyromaniac</li>
> </traits>
> ```

## lifestages - List\<LifeStageDef\>

<table><tr><td>Default Value</td><td>None</td></tr></table>

A list of lifestages that will render pawns immune if they are currently in that lifestage.

> Example
> ```xml
>    <lifestages>
>        <li>HumanlikeTeenager</li>
>    </lifestages>
> ```
> _Added in [v1.1.0](https://github.com/NachoToast/SimpleCustomGasFramework/releases/tag/v1.1.0)_