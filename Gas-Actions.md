# ApplyHediff

Gives a pawn a hediff, or increases the severity of an existing hediff.

Source: [ApplyHediff.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Actions/ApplyHediff.cs)

## Full Example

```xml
<li Class="SCGF.Actions.ApplyHediff">

    <!-- Give the Anesthetic hediff. -->
    <hediffDef>Anesthetic</hediffDef>

    <!-- Increase severity by a base value of 0.05. -->
    <severityPerTick>0.05</severityPerTick>

    <!-- Severity increase should be multiplied by 0.5 x the gas density. -->
    <densityFactor>0.5</densityFactor>

    <!-- And further multiply severity increase based on the pawn's ToxicEnvironmentResistance stat. -->
    <impactedByStat>ToxicEnvironmentResistance</impactedByStat>

    <!-- With that stat value being multiplied by 2. -->
    <statImpactFactor>2</statImpactFactor>

    <!-- If at the final stage of the hediff (sedated), severity increase should be multiplied by 0.25. -->
    <finalStageFactor>0.25</finalStageFactor>

    <!-- The hediff should be randomly given to either the torso or heart. -->
    <partsToAffect>
        <li>Torso</li>
        <li>Heart</li>
    </partsToAffect>
</li>
```

## Required Properties

These properties **must** be defined!

### hediffDef

<table>
<tr><td>Type</td><td>HediffDef</td></tr>
<tr><td>Example</td><td>

```xml
<hediffDef>Anesthetic</hediffDef>
```
</td></tr>
</table>

The hediff to apply.

## Optional Properties

### severityPerTick

<table>
<tr><td>Type</td><td>Float</td></tr>
<tr><td>Default</td><td>

```xml
<severityPerTick>0.05</severityPerTick>
```
</td></tr>
</table>

Base severity increase, cannot be 0. This value get multiplied by the severity multiplier (initially 1) just before the hediff is added.

### densityFactor

<table>
<tr><td>Type</td><td>Float</td></tr>
<tr><td>Default</td><td>

```xml
<densityFactor>1</densityFactor>
```
</td></tr>
</table>

How much of an impact the gas density (as a percentage) has on the severity increase.

A value of 1 would mean that the severity increase is multiplied by the gas density, e.g. if `severityPerTick` = 0.5, but the gas density was only 50%, the severity increase would be 0.25.

> [!TIP]
> A value of 0 would mean severity increase is not affected by the gas density at all.

### impactedByStat

<table>
<tr><td>Type</td><td>StatDef</td></tr>
<tr><td>Default</td><td>None</td></tr>
<tr><td>Example</td><td>

```xml
<impactedByStat>ToxicEnvironmentResistance</impactedByStat>
```
</td></tr>
</table>

The stat to use as a multiplier for the severity increase.

For example, if the stat is `ToxicEnvironmentResistance`, and `severityPerTick` = 0.5, a pawn with a ToxicEnvironmentResistance of 25% would only get a severity increase of 0.375, and a pawn with 75% would get 0.125.

> [!TIP]
> By default this is inverted, meaning a higher stat value will **reduce** the severity increase. If you want to have this not inverted, you can set `statImpactFactor` to -1.

### statImpactFactor

<table>
<tr><td>Type</td><td>Float</td></tr>
<tr><td>Default</td><td>

```xml
<statImpactFactor>1</statImpactFactor>
```
</td></tr>
</table>

Multiplier for the stat value, cannot be 0. Only needed if `impactedByStat` is defined.

### finalStageFactor

<table>
<tr><td>Type</td><td>Float</td></tr>
<tr><td>Default</td><td>

```xml
<finalStageFactor>1</finalStageFactor>
```
</td></tr>
</table>

Multiplier for the severity increase if the hediff is at its final (last) stage.

### partsToAffect

<table>
<tr><td>Type</td><td>List&lt;BodyPartDef&gt;</td></tr>
<tr><td>Default</td><td>Empty List</td></tr>
<tr><td>Example</td><td>

```xml
<partsToAffect>
    <li>Torso</li>
    <li>Heart</li>
</partsToAffect>
```
</td></tr>
</table>

List of body parts to apply the hediff to.

If none are specified, the whole body will be the target. If multiple are specified, a random non-missing one is chosen based on it's coverage.

# DoToxicDamage

Emulates the effects of tox gas, applying toxic buildup; no properties.

Source: [DoToxicDamage.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Actions/DoToxicDamage.cs)

```xml
<li Class="SCGF.Actions.DoToxicDamage" />
```

# TakeDamage

Applies a DamageDef to a pawn.

Source: [TakeDamage.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/Actions/TakeDamage.cs) <sup>([V2.6](https://github.com/NachoToast/SimpleCustomGasFramework/releases/tag/v2.6))</sup>

## Full Example

```xml
<li Class="SCGF.Actions.TakeDamage">

    <!-- Apply the 'Cut' DamageDef. -->
    <damageDef>Cut</damageDef>

    <!-- With a base amount of 4.5 -->
    <amount>4.5</amount>

    <!-- At 30% armour penetration. -->
    <armorPenetration>0.3</armorPenetration>

    <!-- Every 500 ticks (10 gas ticks). -->
    <tickInterval>500</tickInterval>

    <!-- Applied randomly to either the torso or heart. -->
    <partsToAffect>
        <li>Torso</li>
        <li>Heart</li>
    </partsToAffect>
</li>
```

## Required Properties

These properties **must** be defined!

### damageDef

<table>
<tr><td>Type</td><td>DamageDef</td></tr>
<tr><td>Example</td><td>

```xml
<damageDef>Cut</damageDef>
```
</td></tr>
</table>

The damage type to apply.

## Optional Properties

### amount

<table>
<tr><td>Type</td><td>Float</td></tr>
<tr><td>Default</td><td>

```xml
<amount>5</amount>
```
</td></tr>
</table>

Damage amount, cannot be less than 0.

### armorPenetration

<table>
<tr><td>Type</td><td>Float</td></tr>
<tr><td>Default</td><td>

```xml
<armorPenetration>0</armorPenetration>
```
</td></tr>
</table>

Armor penetration (%), cannot be less than 0. Generally between 0 and 1 (inclusive), although can be greater.

### partsToAffect

<table>
<tr><td>Type</td><td>List&lt;BodyPartDef&gt;</td></tr>
<tr><td>Default</td><td>Empty List</td></tr>
<tr><td>Example</td><td>

```xml
<partsToAffect>
    <li>Torso</li>
    <li>Heart</li>
</partsToAffect>
```
</td></tr>
</table>

List of body parts to apply the damage to.

If none are specified, the whole body will be the target. If multiple are specified, a random non-missing one is chosen based on it's coverage.
