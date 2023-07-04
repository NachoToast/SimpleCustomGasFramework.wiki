A comprehensive documentation of all possible properties for the `<immunities>` element.

Source: [GasDef_Immunities.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/4071bab209a79d263343a6faa8d3cd04df747fac/1.4/Source/Simple%20Custom%20Gas%20Framework/DefRelated/GasDef_Immunities.cs)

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
</immunities>
```

***

# Required Properties

_There are no required properties for this element._

***

# Optional Properties

These don't need to be present in you `<immunities>` element unless deviating from the default values (which are all `None`).

These properties, as well as their items within, are all "OR" chained, meaning a pawn is considered immune if **any** of the cases match.

If you wish immunity to require combinations of certain things (e.g. a hazmat suit AND a gas mask), you will need to delve into C# and write your own [gas worker class](https://github.com/NachoToast/SimpleCustomGasFramework/wiki/GasDef-Properties#workerclass---gasworker).

## pawnKinds - PawnKindDef

<table><tr><td>Default Value</td><td>None</td></tr></table>

A list of pawn kinds that are immune to the gas. Do note some races have multiple PawnKindDefs.

For example Sanguophages have `Sanguophage`, `Sanguophage_Player`, and `SanguophageThrall` (and the lack of an underscore in the latter upsets me too).

> Example
> ```xml
> <pawnKinds>
>     <li>Tribal_Archer_Fire</li>
>     <li>Mechanitor</li>
> </pawnKinds>

***

## apparel - ThingDef

<table><tr><td>Default Value</td><td>None</td></tr></table>

A list of apparel ThingDefs that will render their wearers immune.

> Example
> ```xml
> <apparel>
>     <li>Apparel_CowboyHat</li>
>     <li>Apparel_TribalHeaddress</li>
> </apparel>

***

## hediffs - HediffDef

<table><tr><td>Default Value</td><td>None</td></tr></table>

A list of hediffs that will render pawns immune if they have them.

This includes hidden hediffs.

> Example
> ```xml
> <hediffs>
>     <li MayRequire="Ludeon.RimWorld.Royalty">Neurocalculator</li>
>     <li>DetoxifierLung</li>
> </hediffs>

***

## genes - GeneDef

<table><tr><td>Default Value</td><td>None</td></tr></table>

A list of genes that will render pawns immune if they have them.

This includes endogenes and exogenes.

> Example
> ```xml
> <genes>
>     <li>FireSpew</li>
>     <li>LongjumpLegs</li>
> </genes>

***

## traits - TraitDef

<table><tr><td>Default Value</td><td>None</td></tr></table>

A list of traits that will render pawns immune if they have them.

> Example
> ```xml
> <traits>
>     <li>Psychopath</li>
>     <li>Pyromaniac</li>
> </traits>
