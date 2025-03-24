All possible properties for you GasDefs.

Source: [GasDef.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/GasDef.cs)

# Full Example

```xml
<SCGF.GasDef ParentName="GasBase">
    <defName>MyCustomGas</defName>
    <label>my custom gas</label>

    <!-- RGB colour values. -->
    <color>(0, 123, 234)</color>

    <!-- Density decreases by 3 (~1%) every gas tick. -->
    <dissipationRate>3</dissipationRate>

    <!-- Can diffuse into surrounding cells. -->
    <diffuses>true</diffuses>

    <appliesTo>
        <!-- Apply to pawns with 'organic' flesh... -->
        <li Class="SCGF.Filters.Organic" />

        <!-- That also have the kind or psychopath traits. -->
        <li Class="SCGF.Filters.Traits">
            <traits>
                <li>Kind</li>
                <li>Psychopath</li>
            </traits>
        </li>
    </appliesTo>

    <immunityWhen>
        <!-- Mouth-covering protective apparel (like gas masks) mean immunity for this gas. -->
        <li Class="SCGF.Filters.ProtectiveApparel">
            <types>
                <li>Mouth</li>
            </types>
        </li>

        <!-- Alternatively, pawns with red eyes are also immune.  -->
        <li Class="SCGF.Filters.Genes">
            <genes>
                <li>Eyes_Red
            </genes>
        </li>
    </immunityWhen>

    <actions>
        <!-- Give the Carcinoma hediff. -->
        <li Class="SCGF.Actions.ApplyHediff">
            <hediffDef>Carcinoma</hediffDef>
        </li>

        <!-- As well as toxic buildup. -->
        <li Class="SCGF.Actions.DoToxicDamage" />
    </actions>

    <immuneActions>
        <!-- Immune pawns get sand in their eyes lol. -->
        <li Class="SCGF.Actions.ApplyHediff">
            <hediffDef>SandInEyes</hediffDef>
        </li>
    </immuneActions>

    <texPath>Things/Gas/GasCloudThickA</texPath>

    <shaderPath>Map/GasRotating</shaderPath>
</SCGF.GasDef>
```

# Required Properties

These properties **must** be defined!

## defName

<table>
<tr><td>Type</td><td>string</td></tr>
<tr><td>Example</td><td>

```xml
<defName>MyCustomGasWow</defName>
```
</td></tr>
</table>

Unique identifier for this gas.

## label

<table>
<tr><td>Type</td><td>string</td></tr>
<tr><td>Example</td><td>

```xml
<label>tox gas 2: electric boogaloo</label>
```
</td></tr>
</table>

Display name for this gas.

<table>
<tr><th colspan="2">Vanilla Values</th></tr>
<tr><td>Blind Smoke</td><td>blind smoke</td></tr>
<tr><td>Tox Gas</td><td>tox gas</td></tr>
<tr><td>Rot Stink</td><td>rot stink</td></tr>
<tr><td>Deadlife Dust</td><td>deadlife dust</td></tr>
</table>

## color

<table>
<tr><td>Type</td><td>color</td></tr>
<tr><td>Example</td><td>

```xml
<color>(255, 255, 255)</color>
```
</td></tr>
</table>

RGB colour values, can either be from 0 to 255 or 0 to 1, alpha supported. I like to use [this colour mixing tool](https://www.csfieldguide.org.nz/en/interactives/rgb-mixer/).

<table>
<tr><th colspan="2">Vanilla Values</th></tr>
<tr><td>Blind Smoke</td><td>(200, 200, 200)</td></tr>
<tr><td>Tox Gas</td><td>(180, 214, 24)</td></tr>
<tr><td>Rot Stink</td><td>(214, 90, 24)</td></tr>
<tr><td>Deadlife Dust</td><td>(3, 13, 51)</td></tr>
</table>

# Optional Properties

## dissipationRate

<table>
<tr><td>Type</td><td>int</td></tr>
<tr><td>Default</td><td>

```xml
<dissipationRate>0</dissipationRate>
```
</td></tr>
</table>

How many "particles" of the gas are lost every gas tick. Goes from 0 to 255, with 0 meaning the gas will last forever, and 255 meaning the gas will almost instantly disappear.

<table>
<tr><th colspan="2">Vanilla Values</th></tr>
<tr><td>Blind Smoke</td><td>4</td></tr>
<tr><td>Tox Gas</td><td>3</td></tr>
<tr><td>Rot Stink</td><td>4</td></tr>
<tr><td>Deadlife Dust</td><td>3</td></tr>
</table>

## diffuses

<table>
<tr><td>Type</td><td>bool</td></tr>
<tr><td>Default</td><td>

```xml
<diffuses>false</diffuses>
```
</td></tr>
</table>

Whether this gas can spread into adjacent cells when possible.

<table>
<tr><th colspan="2">Vanilla Values</th></tr>
<tr><td>Blind Smoke</td><td>false</td></tr>
<tr><td>Tox Gas</td><td>true</td></tr>
<tr><td>Rot Stink</td><td>true</td></tr>
<tr><td>Deadlife Dust</td><td>true</td></tr>
</table>

## appliesTo

<table>
<tr><td>Type</td><td>List&lt;[[GasFilter|Gas-Filters]]&gt;</td></tr>
<tr><td>Default</td><td>Empty List</td></tr>
<tr><td>Example</td><td>

```xml
<appliesTo>
    <!-- Apply to pawns with 'organic' flesh... -->
    <li Class="SCGF.Filters.Organic" />

    <!-- That also have the kind or psychopath traits. -->
    <li Class="SCGF.Filters.Traits">
        <traits>
            <li>Kind</li>
            <li>Psychopath</li>
        </traits>
    </li>
</appliesTo>
```
</td></tr>
</table>

List of [[Gas Filters|Gas-Filters]] that determine which pawns this gas can affect. A pawn must pass **all** of the filters to be affected.

## immunityWhen

<table>
<tr><td>Type</td><td>List&lt;[[GasFilter|Gas-Filters]]&gt;</td></tr>
<tr><td>Default</td><td>Empty List</td></tr>
<tr><td>Example</td><td>

```xml
<immunityWhen>
    <!-- Mouth-covering protective apparel (like gas masks) mean immunity for this gas. -->
    <li Class="SCGF.Filters.ProtectiveApparel">
        <types>
            <li>Mouth</li>
        </types>
    </li>

    <!-- Alternatively, pawns with red eyes are also immune.  -->
    <li Class="SCGF.Filters.Genes">
        <genes>
            <li>Eyes_Red
        </genes>
    </li>
</immunityWhen>
```
</td></tr>
</table>

List of [[Gas Filters|Gas-Filters]] that filter pawns that the gas would otherwise apply to. If a pawn passes **any** of the filters they are counted as immune to the gas.

## actions

<table>
<tr><td>Type</td><td>List&lt;[[GasAction|Gas-Actions]]&gt;</td></tr>
<tr><td>Default</td><td>Empty List</td></tr>
<tr><td>Example</td><td>

```xml
<actions>
    <!-- Give the Carcinoma hediff. -->
    <li Class="SCGF.Actions.ApplyHediff">
        <hediffDef>Carcinoma</hediffDef>
    </li>

    <!-- As well as toxic buildup. -->
    <li Class="SCGF.Actions.DoToxicDamage" />
</actions>
```
</td></tr>
</table>

List of [[Gas Actions|Gas-Actions]] that run for every pawn that is affected by this gas and **not considered** immune.

## immuneActions

<table>
<tr><td>Type</td><td>List&lt;[[GasAction|Gas-Actions]]&gt;</td></tr>
<tr><td>Default</td><td>Empty List</td></tr>
<tr><td>Example</td><td>

```xml
<immuneActions>
    <!-- Immune pawns get sand in their eyes lol. -->
    <li Class="SCGF.Actions.ApplyHediff">
        <hediffDef>SandInEyes</hediffDef>
    </li>
</immuneActions>
```
</td></tr>
</table>

List of [[Gas Actions|Gas-Actions]] that run for every pawn that is affected by this gas and **considered** immune.

## texPath

<table>
<tr><td>Type</td><td>string</td></tr>
<tr><td>Default</td><td>Things/Gas/GasCloudThickA</td></tr>
<tr><td>Example</td><td>

```xml
<texPath>Things/Item/Skull/Skull_a</texPath>
```
</td></tr>
</table>

Path to the texture to use for the gas cloud, you shouldn't change this unless you know what you're doing.

## shaderPath

<table>
<tr><td>Type</td><td>string</td></tr>
<tr><td>Default</td><td>Map/GasRotating</td></tr>
<tr><td>Example</td><td>

```xml
<shaderPath>Map/SolidColor</shaderPath>
```
</td></tr>
</table>

Path to the shader to use for rendering this gas, you shouldn't change this unless you know what you're doing.
