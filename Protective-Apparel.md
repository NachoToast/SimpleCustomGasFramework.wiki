> Source: [ProtectiveApparelDef.cs](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/Source/SCGF1.5/ProtectiveApparelDef.cs) and [ProtectiveApparelDefs.xml](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/1.5/Defs/ProtectiveApparelDefs.xml)


ProtectiveApparelDefs are special defs added by this framework, each one defines a list of apparel ThingDefs that provide immunity to gases.

There are 4 total ProtectiveApparelDefs, each one denoting a different level of coverage: Mouth, Face, Head, and Body.

The Mouth, Face, and Head ProtectiveApparelDefs also utilise XML inheritance, i.e. apparel that covers the head will also be considered as covering the face, and apparel that covers the face will also be considered as covering the mouth. The Body ProtectiveApparelDef is different, it denotes apparel that covers the whole body (ignoring the head). These groupings allow for easy defining of a gas that requires full-body protection by using them in the [[ProtectiveApparel filter|Gas-Filters#ProtectiveApparel]] like so:

```xml
<SCGF.GasDef ParentName="GasBase">
    <!-- ... -->
    <immunityWhen Inherit="False">
        <li Class="SCGF.Filters.ProtectiveApparel">
            <types>
                <!-- A pawn must have protective apparel on their body AND head in order to be immune to this GasDef. -->
                <li>Body</li>
                <li>Head</li>
            </types>
        </li>
    </immunityWhen>
    <!-- ... -->
</SCGF.GasDef>
```

# Mouth

Protective apparel that covers the mouth, such as hi-tech face masks. Use for gases that target the respiratory system.

![image](images/ProtectiveApparelTypes/Mouth.png)

<!-- TODO: GasBase article link -->
> [!IMPORTANT]
> This is the `<immunityWhen>` value of `GasBase`, so don't need to include it in your GasDef unless you aren't inheriting from `GasBase`

# Face

Protective apparel that covers the whole face, such as gas masks. Use for gases that also target the eyes, mouth, or nose.

![image](images/ProtectiveApparelTypes/Face.png)

# Head

Protective apparel that covers the whole head, such as hazmat masks and hi-tech helmets. Use for gases that also target the ears.

![image](images/ProtectiveApparelTypes/Head.png)

# Body

Protective apparel that covers the whole body (excluding the head), such as hazmat suits and advanced armours. Use (in combination with Head) for gases that target the skin.

![image](images/ProtectiveApparelTypes/Body.png)
