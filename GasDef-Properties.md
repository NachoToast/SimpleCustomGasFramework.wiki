A comprehensive documentation of all possible properties for the `<Def Class="SCGF.GasDef">` element.

Source: [GasDef.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/de6138612298c69cd7997435f9fb9bcf0ea251f8/Source/SCGF1.4/DefRelated/GasDef.cs)

# Full Example

```xml
<Def Class="SCGF.GasDef">
    <defName>MyCustomGas</defName>
    <label>Custom gas</label>
    <color>(255, 0, 255)</color>
    <!-- dissipate at a rate of 2 (quite slow) -->
    <dissipationSpeed>2</dissipationSpeed>
    <!-- don't move through vents and open doors -->
    <canEqualizeThroughBuildings>false</canEqualizeThroughBuildings>
    <!-- diffuse only when >= 89 "particles" on a cell -->
    <diffusionThreshold>89<diffusionThreshold/>
    <!-- give pawns in this gas toxic buildup -->
    <isToxic>true</isToxic>
    <!-- humanlike pawns are unaffected -->
    <targetHumans>false</targetHumans>
    <!-- animals are affected -->
    <targetAnimals>true</targetAnimals>
    <!-- mechanoids are unaffected -->
    <targetMechs>false</targetMechs>
    <!-- insects are affected -->
    <targetInsects>true</targetInsects>
    <addsHediffs>
        <!-- see note -->
    </addsHediffs>
    <immunities>
        <!-- see note -->
    </immunities>
    <diffusionLossModifier>1.0</diffusionLossModifier>
    <diffusionGainModifier>1.0</diffusionGainModifier>
    <!-- custom functionality for pawn checking and affecting -->
    <workerClass>SomeNamespace.GasWorker</workerClass>
</Def>
```

> Note: See the [GasDef_AddsHediff](https://github.com/NachoToast/SimpleCustomGasFramework/wiki/GasDef_AddsHediff-Properties) and [GasDef_Immunities](https://github.com/NachoToast/SimpleCustomGasFramework/wiki/GasDef_Immunities-Properties) wiki pages for more information on the `<addsHediffs>` and `<immunities>` elements respectively.

***

# Required Properties

These properties **must** be defined in your `<Def>` element!

### defName - string

Identifier for this gas, this must be unique.

> Example
> ```xml
> <defName>MustardGas</defName>
> ```

***

### label - string

Pretty self-explanatory, this is the name that will be displayed in-game for this gas.

This is relevant in the debug actions menu, as well as the UI inspector (show below).

![image](https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/3f65a81b-7e07-4215-a37d-7106226afced)

It will get capitalized automatically, so you don't need to worry about that.

> Example
> ```xml
> <label>knockout gas</label>
> ```

***


### color - Color

Colour of the smoke particles of this gas.

Can be absolute RGB values (each number is from 0 - 255), or fractional ones (each number is from 0.0 to 1.0).

I recommend using this [RGB mixer](https://www.csfieldguide.org.nz/en/interactives/rgb-mixer/) tool to find the colour you want.

For reference, the vanilla gases colour values are:

<table>
    <tr>
        <td>Blind Smoke</td>
        <td>(200, 200, 200)</td>
    </tr>
    <tr>
        <td>Tox Gas</td>
        <td>(180, 214, 24)</td>
    </tr>
    <tr>
        <td>Rot Stink</td>
        <td>(214, 90, 24)</td>
    </tr>
</table>

> Example
> ```xml
> <color>(0, 140, 142)</color>
> ```

***

# Optional Properties

These don't need to be present in you `<Def>` element unless deviating from the default values.

### workerClass - [GasWorker](https://github.com/NachoToast/SimpleCustomGasFramework/blob/4071bab209a79d263343a6faa8d3cd04df747fac/1.4/Source/Simple%20Custom%20Gas%20Framework/DefRelated/GasWorker.cs)

<table><tr><td>Default Value</td><td>SCGF.GasWorker</td></tr></table>

Name of the class that handles logic for this gas. This class contains 2 methods, 1 for determining whether the gas should be applied to a pawn, and another for applying it to the pawn.

This is used for when you want to add custom logic to your gas beyond the standard checks done by the default one (which checks race, apparel, etc...).

When extending, be sure to call the parent method if you want to keep the default behaviour.

> Example
> ```xml
> <workerClass>SomeNamespace.CustomGasWorker</workerClass>
> ```

***

### dissipationSpeed - int

<table><tr><td>Default Value</td><td>4</td></tr></table>

How quickly this gas fades away (NOT spreads out).

The vanilla gases have dissipation speeds of:

<table>
    <tr>
        <td>Blind Smoke</td>
        <td>4</td>
    </tr>
    <tr>
        <td>Tox Gas</td>
        <td>3</td>
    </tr>
    <tr>
        <td>Rot Stink</td>
        <td>4</td>
    </tr>
</table>

A value of 0 would mean the gas lasts forever (does not dissipate).

A value of 255 would mean the gas goes away after a single tick (dissipates instantly).

Any value above 255 has the same effect as 255, since the maximum amount of a gas on any given cell is 255.

> Example
> ```xml
> <dissipationSpeed>2</dissipationSpeed>
> ```

***

### canEqualizeThroughBuildings - bool

<table><tr><td>Default Value</td><td>true</td></tr></table>

Whether this gas can travel through gas-permeable buildings, such as vents and open doors.

All of the vanilla gases can do this, and it doesn't make much sense to have it as false, but the option is here if you so desire.

> Example
> ```xml
> <canEqualizeThroughBuildings>false</canEqualizeThroughBuildings>
> ```

***

### diffusionThreshold - int

<table><tr><td>Default Value</td><td>51</td></tr></table>

The minimum density a cell of this gas must have before trying to spread out (i.e. diffuse) to surrounding cells.

Not that this is **not** a percentage, but rather the actual amount of this gas on a cell (ranges from 0 to 255 inclusive).

This mainly impacts the speed at which this gas spreads out, since cells have to build up to this threshold before expanding.

Tox Gas and Rot Stink use 17 (≈6.7%), however due to implementation differences a value of 51 (20%) is recommended for behaviour similar to that of vanilla gases.

If you don't want the gas to diffuse (like Blind Smoke) you can set it to 256.

> Example
> ```xml
> <diffusionThreshold>105<diffusionThreshold/>
> ```

***

### isToxic - bool

<table><tr><td>Default Value</td><td>false</td></tr></table>

If true, this gas will apply the 'toxic buildup' hediff the same way Tox Gas does.

Note that this will not apply the 'tox gas exposure' hediff.

> Example
> ```xml
> <isToxic>true</isToxic>
> ```

***

### targetHumans - bool

<table><tr><td>Default Value</td><td>true</td></tr></table>

Whether or not humanlike pawns are affected by this gas, this is done by checking `pawn.RaceProps.Humanlike`.

> Example
> ```xml
> <targetHumans>false</targetHumans>
> ```

***

### targetAnimals - bool

<table><tr><td>Default Value</td><td>true</td></tr></table>

Whether or not animals are affected by this gas, this is done by checking `pawn.RaceProps.Animal`.

> Example
> ```xml
> <targetAnimals>false</targetAnimals>
> ```

***

### targetMechs - bool

<table><tr><td>Default Value</td><td>false</td></tr></table>

Whether or not mechanoids (both hostile and friendly) are affected by this gas, this is done by checking `pawn.RaceProps.IsMechanoid`.

> Example
> ```xml
> <targetMechs>true</targetMechs>
> ```

***

### targetInsects - bool

<table><tr><td>Default Value</td><td>true</td></tr></table>

Whether or not insects are affected by this gas, this is done by checking `pawn.RaceProps.Insect`.

> Example
> ```xml
> <targetInsects>false</targetInsects>
> ```
> _Added in [v1.1.0](https://github.com/NachoToast/SimpleCustomGasFramework/releases/tag/v1.1.0)_

***

### addsHediffs - List\<[GasDef_AddsHediffs](https://github.com/NachoToast/SimpleCustomGasFramework/wiki/GasDef_AddsHediff-Properties)\>

<table><tr><td>Default Value</td><td>None</td></tr></table>

A list of elements, where each element contains information about a hediff this gas should add to affected pawns.

***

### immunities - [GasDef_Immunities](https://github.com/NachoToast/SimpleCustomGasFramework/wiki/GasDef_Immunities-Properties)

<table><tr><td>Default Value</td><td>None</td></tr></table>

Sets of immunity definitions, pawns that match **any** of these will be unaffected by this gas.

***

### realGasType - GasType

<table><tr><td>Default Value</td><td>None</td></tr></table>

If this property is present, this gas wont be loaded as a valid custom gas by the framework. This is used so modders can reference the [vanilla gas defs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/c18d3938ba8a304e2484787bda40b9b93f06bed0/1.4/Defs/GasDefs/VanillaGases.xml) as "custom" gases in their code using [GasDefOf.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/e23685afb39e357d198249c07f86bc4f98f16cd2/Source/SCGF1.4/DefRelated/GasDefOf.cs).

If this property is present, no other properties besides `<defName>` are required.

> Example
> ```xml
> <Def Class="SCGF.GasDef">
>     <defName>BlindSmoke</defName>
>     <realGasType>BlindSmoke</realGasType>
> </Def>
> ```

> _Added in [v1.0.1](https://github.com/NachoToast/SimpleCustomGasFramework/releases/tag/v1.0.1)_

***

# Diffusion-Related Properties (Advanced)

Changing these from their default values means you are now violating the laws of physics! :)

These properties modify how many gas "particles" a cell loses/gains when diffusion takes place, they only affect cells where diffusion happens, so a gas inside a small sealed room will not behave differently.

### diffusionLossModifier - float

<table><tr><td>Default Value</td><td>1</td></tr></table>

Modifies how much density a cell of gas loses when diffusing to neighbouring cells.

If > 1.0: The gas will diffuse slower and dissipate faster in open areas, since it loses more particles per diffusion.

If < 1.0: The gas will diffuse faster and dissipate slower in open areas, since it loses less particles per diffusion.

If 0.0: The gas will diffuse faster and dissipate at the same rate as it would in an enclosed room, since it doesn't lose any particles per diffusion.

If < 0.0: Diffusion now INCREASES the density of a gas.
You have broken the laws of physics to such a degree where the gas not only never dissipates, but also expands to fill every. possible. space. You really shouldn't do this, but it is cool to watch.

> Example
> ```xml
> <diffusionLossModifier>12.4</diffusionLossModifier>
> ```

***

### diffusionGainModifier - float

<table><tr><td>Default Value</td><td>1</td></tr></table>

Modifies how much density a cell of gas gains when being diffused into by neighbouring cells.

If > 1.0: The gas will diffuse faster and dissipate slower in open areas, since it gains more particles per diffusion.

If < 1.0: The gas will diffuse slower and dissipate faster in open areas, since it gains less particles per diffusion.

If 0.0: The gas will not diffuse at all and will dissipate much faster in open areas, since it doesn't gain any particles per diffusion.

If < 0.0: Same behaviour as if `diffusionLossModifier` was < 0.0, but not for the same reasons.
<details>
<summary>So why does this happen?</summary>
<p>Because you're now adding negative amounts of gas to the tile, the density of the gas becomes negative, however gas density is stored as an **unsigned** 8 bit integer, so the negative value gets interpreted as a positive one.<br />E.g. 0 - 127 = 129, because 00000000 + 10000001 (-127 in 2's complement) = 10000001 = 129 in unsigned binary.
</p>
</details>

> Example
> ```xml
> <diffusionGainModifier>0.5</diffusionGainModifier>
> ```
