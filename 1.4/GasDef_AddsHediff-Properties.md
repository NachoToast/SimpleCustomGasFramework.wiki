> [!CAUTION]
> This page is for the 1.4 version of the mod, [see latest version instead](../Gas-Actions.md).


A comprehensive documentation of all possible properties for the `<addsHediffs>` element.

Source: [GasDef_AddsHediffs.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.4/DefRelated/GasDef_AddsHediff.cs)

# Full Example

```xml
<addsHediffs>
    <li>
        <!-- give the anesthetic hediff to pawns inside this gas -->
        <hediff>Anesthetic</hediff>
        <!-- ...in their eyes -->
        <partsToAffect>
            <li>Eye</li>
        </partsToAffect>
        <!-- ...with 5% severity every second at maximum density -->
        <severityGasDensityFactor>0.05</severityGasDensityFactor>
        <!-- ...but adjust that 5% based on their toxic resistance stat -->
        <exposureStatFactor>ToxicEnvironmentResistance</exposureStatFactor>
        <!-- ...and multiply severity gains by 0.25 if they're at the max stage (sedated)  -->
        <finalStageMultiplier>0.25</finalStageMultiplier>
    </li>
    <li>
        <!-- also give the 'alcohol high' hediff to pawns inside this gas -->
        <hediffDef>AlcoholHigh</hediffDef>
        <!-- ...with 50% severity every second at maximum density -->
        <severityGasDensityFactor>0.5</severityGasDensityFactor>
        <!-- ...but adjust that 50% based on their social impact stat -->
        <exposureStatFactor>SocialImpact</exposureStatFactor>
        <!-- ...but don't increase if they're at the max stage (blackout)  -->
        <finalStageMultiplier>0</finalStageMultiplier>
    </li>
</addsHediffs>
```

***

# Required Properties

These properties **must** be defined in your `<li>` elements!

### hediff - HediffDef

Identifier of the hediff to be applied.

Note that if the hediff specified has an 'infecter' comp (e.g. chemical burn, scratch) then you are **required** to include the `<partsToAffect>` property (see below).

> (Unethical) Example
> ```xml
> <hediff>Carcinoma</hediff>
> ```

***

# Optional Properties

These don't need to be present in your `<li>` elements unless deviating from the default values.

### partsToAffect - List\<BodyPartDef\>

<table><tr><td>Default Value</td><td>None</td></tr></table>

A list of body parts this hediff will be applied to, if you specify multiple it will [randomly choose one based on their coverage](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.4/DefRelated/GasDef_AddsHediff.cs#L57-L62).

If omitted, the hediff will be applied to the whole body.

> Example
> ```xml
> <partsToAffect>
>     <li>Brain</li>
>     <li>Lung</li>
> </partsToAffect>
> ```
> _Added in [v1.1.0](https://github.com/NachoToast/SimpleCustomGasFramework/releases/tag/v1.1.0)_

***

### severityGasDensityFactor - float

<table><tr><td>Default Value</td><td>0.05</td></tr></table>

The severity of the hediff will be increased by this amount every second, multiplied by the current gas density.

For example, if this value is 0.05, and the gas density is 0.5, the hediff will gain 0.05 * 0.5 = 0.025 severity every second.

> Example
> ```xml
> <severityGasDensityFactor>0.23</severityGasDensityFactor>
> ```

***

### exposureStatFactor - StatDef

<table><tr><td>Default Value</td><td>None</td></tr></table>

The severity increase calculated by the `<severityGasDensityFactor>` will also be multiplied by the value of this stat on the pawn.

For example, if this value is the ToxicSensitivity stat, the pawn has a ToxicSensitivity of 0.25, and the calculated severity increase from `<severityGasDensityFactor>` is 0.8, the actual gain will be 0.8 * (1 - 0.25) = 0.6.

> Example
> ```xml
> <exposureStatFactor>TrapSpringChance</exposureStatFactor>
> ```

***

### finalStageMultiplier - float

<table><tr><td>Default Value</td><td>0.25</td></tr></table>

The severity increase calculated by the `<severityGasDensityFactor>` and `<exposureStatFactor>` will also be multiplied by this value if the pawn is at the maximum stage of the hediff.

For example, if the pawn is at the maximum stage of the hediff, and the calculated severity increase from `<severityGasDensityFactor>` and `<exposureStatFactor>` is 0.8, the actual gain will be 0.8 * 0.25 = 0.2.

The 0.25 default value comes from Tox Gas, which is the only vanilla gas that has something like this.

> Example
> ```xml
> <finalStageMultiplier>0.5</finalStageMultiplier>
> ```
