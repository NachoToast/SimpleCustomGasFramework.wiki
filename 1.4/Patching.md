> [!CAUTION]
> This page is for the 1.4 version of the mod, [see latest version instead](../Patching.md).

You can leverage XML patches to define how other modded things interact with gases.

For example, the following file makes the hazmat mask from [Vanilla Armour Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=1814988282) nullify the effects of knockout gas, as well as add it to the hyperlinks of the hediff description:

```xml
<!-- 1.4/Patches/VanillaArmourExpanded.xml -->
<?xml version="1.0" encoding="utf-8"?>
<Patch>

    <Operation Class="PatchOperationFindMod">
        <mods>
            <li>Vanilla Armour Expanded</li>
        </mods>
        <match Class="PatchOperationAdd">
            <xpath>Defs/Def[defName="TearGas"]/immunities/apparel</xpath>
            <value>
                <li>VAE_Headgear_HAZMATMask</li>
            </value>
        </match>
    </Operation>

    <Operation Class="PatchOperationFindMod">
        <mods>
            <li>Vanilla Armour Expanded</li>
        </mods>
        <match Class="PatchOperationAdd">
            <xpath>Defs/HediffDef[defName="NachoToast_TearGas"]/descriptionHyperlinks</xpath>
            <value>
                <ThingDef>VAE_Headgear_HAZMATMask</ThingDef>
            </value>
        </match>
    </Operation>

</Patch>
```

You shouldn't really need to do fine-tuned patching like this for modded apparels, as the [predefined apparel immunity sets](./Immunity-Presets.md) provided by this framework should hopefully cover them.
