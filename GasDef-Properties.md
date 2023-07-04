A comprehensive documentation of all properties for a GasDef, these properties are located [here](https://github.com/NachoToast/SimpleCustomGasFramework/blob/4071bab209a79d263343a6faa8d3cd04df747fac/1.4/Source/Simple%20Custom%20Gas%20Framework/DefRelated) in the code.

# Required Properties

These properties **must** be defined in your gas def!

### defName - string

Identifier for this gas, this must be unique.

> Example
> ```xml
> <defName>KnockoutGas</defName>
> ```

***

### color - Color

Colour of the smoke particles of this gas, you can use absolute RGB values (each number is from 0 - 255) or fractional ones (each number is from 0.0 to 1.0).

I recommend using this [RGB mixer](https://www.csfieldguide.org.nz/en/interactives/rgb-mixer/) tool to find the colour you want.

The vanilla gasses have colour values of:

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

These properties have default values.

### workerClass - GasWorker

<table><tr><td>Default Value</td><td>SCGF.GasWorker</td></tr></table>

The class that handles detection and effection logic for this gas. In other words, this class contains 2 methods, 1 for determining whether the gas should be applied to a pawn, and another for applying it to the pawn.

You can create your own class that inherits from SCGF.GasWorker and use that instead, this is useful if you want to add custom logic to the gas.

> Example
> ```xml
> <workerClass>SomeNamespace.GasWorker</workerClass>
> ```

***

### dissipationSpeed - int

<table><tr><td>Default Value</td><td>4</td></tr></table>

How quickly this gas fades away (NOT spreads out).

The vanilla gasses have dissipation speeds of:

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

All of the vanilla gasses can do this, and it doesn't make much sense to have it as false, but the option is here if you so desire.

> Example
> ```xml
> <canEqualizeThroughBuildings>false</canEqualizeThroughBuildings>
> ```

***

### diffusionThreshold - int

<table><tr><td>Default Value</td><td>51</td></tr></table>

The minimum density a cell of this gas must have before trying to spread out (i.e. diffuse) to surrounding cells.

This mainly impacts the speed at which this gas spreads out, since cells have to build up to this threshold before expanding.

Tox Gas and Rot Stink use 17 (≈6.7%), however due to implementation differences a value of 51 (20%) is recommended for behaviour similar to that of vanilla gasses.

If you don't want the gas to diffuse (like Blind Smoke) you can set it to 256.

> Example
> ```xml
> <diffusionThreshold>89<diffusionThreshold/>
> ```

***

### isToxic - bool

<table><tr><td>Default Value</td><td>false</td></tr></table>

If true, this gas will behave like Tox Gas in terms of exposure, applying the 'toxic buildup' hediff the same way tox gas does.

Note that this will not apply the 'tox gas exposure' hediff.

> Example
> ```xml
> <isToxic>true</isToxic>
> ```

***

### targetHumans - bool

<table><tr><td>Default Value</td><td>true</td></tr></table>

Whether or not humans are affected by this gas, this is done by checking `pawn.RaceProps.Humanlike`.

> Example
> ```xml
> <targetHumans>false</targetHumans>
> ```

***

### targetAnimals - bool

<table><tr><td>Default Value</td><td>true</td></tr></table>

Whether or not animals are affected by this gas, this is done by checking if `pawn.RaceProps.Animal`.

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

### addsHediffs - GasDef_AddsHediffs

<table><tr><td>Default Value</td><td>null</td></tr></table>

A list of elements, where each element contains information about a hediff this gas should add to affected pawns.

> Example
> ```xml
> <addsHediffs>
>     <li>
>         <hediff>NachoToast_KnockoutGas</hediff>
>         <severityGasDensityFactor>0.05</severityGasDensityFactor>
>         <finalStageMultiplier>0.25</finalStageMultiplier>
>     </li>
> </addsHediffs>
> ```

***

### immunities - GasDef_Immunities

<table><tr><td>Default Value</td><td>null</td></tr></table>

Sets of immunity definitions, pawns that match **any** of these will be immune to the effects of the gas.

> Example
```xml
<immunities>
    <apparel>
        <li>Apparel_GasMask</li>
    </apparel>
</immunities>
````

***

# Diffusion-Related Properties (Advanced)

Changing these from their default values means you are now violating the laws of physics! :)

These properties modify how many gas "particles" a cell loses/gains when a diffusion takes place, they only affect cells where diffusion happens, so a gas inside a small sealed room will not behave any different.

### diffusionLossModifier - float

<table><tr><td>Default Value</td><td>1</td></tr></table>

Modifies how much density a cell of gas loses when diffusing to neighbouring cells.

If > 1.0: The gas will diffuse slower and dissipate faster in open areas, since it loses more "particles" per diffusion.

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

If > 1.0: The gas will diffuse faster and dissipate slower in open areas, since it gains more "particles" per diffusion.

If < 1.0: The gas will diffuse slower and dissipate faster in open areas, since it gains less particles per diffusion.

If 0.0: The gas will not diffuse at all and will dissipate much faster in open areas, since it doesn't gain any particles per diffusion.

If < 0.0: Same behaviour as if diffusionLossModifier was < 0.0, but not for the same reasons.
Because you're now adding negative amounts, the density of the gas becomes negative, however gas density is stored as an unsigned 8 bit integer, so the negative value (in 2's complement) gets interpreted as a positive one.

E.g. 0 - 127 = 129, because 00000000 + 10000001 (-127 in 2's complement) = 10000001 = 129 in unsigned binary.

> Example
> ```xml
> <diffusionGainModifier>0.5</diffusionGainModifier>
> ```