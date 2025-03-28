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
