> [!CAUTION]
> This page is for the 1.4 version of the mod, [see latest version instead](../Adding-a-New-Gas.md).

This page will guide you through adding your own custom gas to the game.

You only need XML to do this, the framework does all the C# heavy lifting behind the scenes for you.

The gas being implemented in example code snippets and screenshots is knockout gas, from my [knockout gas mod](https://github.com/NachoToast/RimWorldKnockoutGas).

# 1. Adding The Framework

Obviously your mod requires this framework in order for the custom gas to work. So be sure to include the packageId (`NachoToast.SCGF`) in the `<loadAfter` and `<modDependencies>` elements of your `About.xml`:

```xml
<!-- About/About.xml -->
<?xml version="1.0" encoding="utf-8" ?>
<ModMetaData>
	<name>Knockout Gas</name>
	<author>NachoToast</author>
	<supportedVersions>
		<li>1.4</li>
	</supportedVersions>
	<packageId>NachoToast.KnockoutGas</packageId>
	<loadAfter>
		<li>NachoToast.SCGF</li>
	</loadAfter>
	<description>Create knockout gas, which causes biological lifeforms to slowly become unconscious.</description>
    <modDependencies>
        <li>
            <packageId>NachoToast.SCGF</packageId>
            <displayName>Simple Custom Gas Framework</displayName>
            <steamWorkshopUrl>steam://url/CommunityFilePage/2999444522</steamWorkshopUrl>
            <downloadUrl>https://github.com/NachoToast/SimpleCustomGasFramework/releases/latest</downloadUrl>
        </li>
    </modDependencies>
</ModMetaData>
```

# 2. Creating the GasDef

Now you can make any number of defs that have the class "SCGF.GasDef", these will be detected by the framework when the game launches.

The def should contain a label and color at the very minimum. Other useful things to include are `<addsHediffs>` and `<immunities>`, as shown below:

```xml
<!-- 1.4/Defs/GasDefs/KnockoutGas.xml -->
<?xml version="1.0" encoding="utf-8" ?>
<Defs>

    <Def Class="SCGF.GasDef">
        <defName>KnockoutGas</defName>
        <label>knockout gas</label>
        <color>(0, 140, 142)</color>
        <addsHediffs>
            <li>
                <hediff>NachoToast_KnockoutGas</hediff>
            </li>
        </addsHediffs>
        <immunities>
            <apparelPresets>
                <li>FaceCoveringThick</li>
            </apparelPresets>
        </immunities>
    </Def>

</Defs>
```

A full list of the properties you can give your GasDef can be found on the [GasDef Properties](./GasDef-Properties.md) wiki page. I recommended that you have at least a brief look at it.

You can test to make sure your custom gas has been found by the framework simply by launching RimWorld, the debug log should include a message indicating how many custom gases it found:

![image](https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/e9e74154-c09a-44ba-9161-9a759d10a51d)

You can also see how the gas looks and behaves by using the "Add gas..." debug action on a map:

<p float="left">
<img src="https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/2f1aa600-a2be-4712-ad11-92a5f65d51bc" />
<img src="https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/d9bdef42-1d46-4dcc-b802-19eb098fffd1" />
<img src="https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/91e0a1d9-e334-49a2-be49-df7d1d908e75" />
</p>

# 3. Utilizing the Gas

Now that your gas exists, it's time to do something with it! In order for your gas to actually appear outside of using the dev tool, you need to attach a `<modExtension>` element to `ThingDef`s that produce gas:

```xml
<modExtensions>
    <li Class="SCGF.CustomGasExtension">
        <gasDef>KnockoutGas</gasDef>
    </li>
</modExtensions>
```

As of version 1.0.1, you can use the vanilla gas names here as well.

You also need to use 'Unused' as the 'postExplosionGasType' when applicable:

```xml
<postExplosionGasType>Unused</postExplosionGasType>
```

Some examples of such things are below:

## 1. IED Trap

<p float="left">
<img src="https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/874e2bbf-b22d-4c3c-b129-6e57a802a609" />
<img src="https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/24ec34a5-8933-450e-ab47-3ca768fb84c8" />
</p>

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>

    <!-- IED knockout gas trap -->

    <!-- based on TrapIED_Smoke -->
    <ThingDef ParentName="TrapIEDBase">
        <defName>NachoToast_TrapIED_KnockoutGas</defName>
        <label>IED Knockout gas trap</label>
        <description>A pair of knockout gas shells connected to a trigger which detonates on touch or bullet impact. Since it is hidden in the surrounding terrain, it cannot be placed adjacent to other traps. Animals can sense these when calm.</description>
        <descriptionHyperlinks>
            <HediffDef>NachoToast_KnockoutGas</HediffDef>
        </descriptionHyperlinks>
        <graphicData>
            <texPath>Things/Building/Security/IEDKnockoutGas</texPath>
        </graphicData>
        <uiOrder>47</uiOrder>
        <costList>
            <NachoToast_Shell_KnockoutGas>2</NachoToast_Shell_KnockoutGas>
        </costList>
        <comps>
            <li Class="CompProperties_Explosive">
                <explosiveRadius>8.6</explosiveRadius>
                <explosiveDamageType>Smoke</explosiveDamageType>
                <startWickHitPointsPercent>0.2</startWickHitPointsPercent>
                <postExplosionGasType>Unused</postExplosionGasType>
                <wickTicks>15</wickTicks>
                <startWickOnDamageTaken>
                    <li>Bullet</li>
                    <li>Arrow</li>
                    <li>ArrowHighVelocity</li>
                </startWickOnDamageTaken>
            </li>
        </comps>
        <specialDisplayRadius>8.6</specialDisplayRadius>
        <modExtensions>
            <li Class="SCGF.CustomGasExtension">
                <gasDef>KnockoutGas</gasDef>
            </li>
        </modExtensions>
    </ThingDef>

</Defs>
```

> Pro tip: You can test the IED explosion using the "T: 300 damage" debug action!

<img src="https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/cd29524a-7cc5-42e2-bfa7-653f4f091ece" width="200" />

## 2. Mortar Shell

<p float="left">
<img src="https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/ad62de59-dcd1-48d7-85a5-6700d33b3d6c" />
<img src="https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/608a30ad-40c2-4dbf-b702-daf0226be0f3" />
<img src="https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/a5937970-5acd-42ee-89c0-6b7af74fe417" />
<img src="https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/70ae621c-78ad-40b2-bd93-4bc4664bc29c" />
</p>

The `<modExtensions>` element is actually added to 2 defs here, the mortar shell in item form and the mortar shell in projectile form, since both of them can produce gas.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>

    <!-- knockout gas shell -->

    <!-- based on Shell_Smoke -->
    <ThingDef ParentName="MakeableShellBase">
        <defName>NachoToast_Shell_KnockoutGas</defName>
        <label>knockout gas shell</label>
        <description>A shell that releases a cloud of knockout gas when detonated. Can be fired from mortars or installed as a trap. Explodes when damaged.</description>
        <descriptionHyperlinks>
            <HediffDef>NachoToast_KnockoutGas</HediffDef>
        </descriptionHyperlinks>
        <possessionCount>2</possessionCount>
        <graphicData>
            <texPath>Things/Item/Resource/Shell/Shell_KnockoutGas</texPath>
            <graphicClass>Graphic_StackCount</graphicClass>
        </graphicData>
        <comps>
            <li Class="CompProperties_Explosive">
                <explosiveDamageType>Smoke</explosiveDamageType>
                <explosiveRadius>11</explosiveRadius>
                <postExplosionGasType>Unused</postExplosionGasType>
                <wickTicks>30~60</wickTicks>
            </li>
        </comps>
        <projectileWhenLoaded>NachoToast_Bullet_Shell_KnockoutGas</projectileWhenLoaded>
        <costList>
            <Steel>10</Steel>
            <MedicineHerbal>5</MedicineHerbal>
        </costList>
        <costListForDifficulty>
            <difficultyVar>classicMortars</difficultyVar>
            <costList>
                <Steel>30</Steel>
                <MedicineHerbal>5</MedicineHerbal>
            </costList>
        </costListForDifficulty>
        <recipeMaker>
            <researchPrerequisites>
                <li>Mortars</li>
                <li>GasOperation</li>
            </researchPrerequisites>
            <displayPriority>130</displayPriority>
        </recipeMaker>
        <modExtensions>
            <li Class="SCGF.CustomGasExtension">
                <gasDef>KnockoutGas</gasDef>
            </li>
        </modExtensions>
    </ThingDef>

    <!-- based on Bullet_Shell_Smoke -->
    <ThingDef ParentName="BaseBullet">
        <defName>NachoToast_Bullet_Shell_KnockoutGas</defName>
        <label>knockout gas shell</label>
        <graphicData>
            <texPath>Things/Projectile/ShellKnockoutGas</texPath>
            <graphicClass>Graphic_Single</graphicClass>
            <shaderType>TransparentPostLight</shaderType>
        </graphicData>
        <thingClass>Projectile_Explosive</thingClass>
        <projectile>
            <damageDef>Smoke</damageDef>
            <speed>41</speed>
            <explosionRadius>7.2</explosionRadius>
            <flyOverhead>true</flyOverhead>
            <soundHitThickRoof>Artillery_HitThickRoof</soundHitThickRoof>
            <soundExplode>Explosion_Smoke</soundExplode>
            <soundImpactAnticipate>MortarRound_PreImpact</soundImpactAnticipate>
            <soundAmbient>MortarRound_Ambient</soundAmbient>
            <postExplosionGasType>Unused</postExplosionGasType>
        </projectile>
        <modExtensions>
            <li Class="SCGF.CustomGasExtension">
                <gasDef>KnockoutGas</gasDef>
            </li>
        </modExtensions>
    </ThingDef>

</Defs>
```

## 3. Launcher

<p float="left">
<img src="https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/dfd1fab4-c69d-4067-aff3-c566feb20ac5" />
<img src="https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/680f617e-7908-4b3d-8b50-a0a967928663" />
<img src="https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/83b6b2f2-c5c6-46c1-aa6c-35f6bd78ad27" />
</p>

This is also where you would put grenades.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>

    <!-- knockout gas launcher -->

    <!-- based on Gun_SmokeLauncher -->
    <ThingDef ParentName="BaseHumanMakeableGun">
        <defName>NachoToast_Gun_KnockoutGasLauncher</defName>
        <label>knockout gas launcher</label>
        <description>A wide-barreled knockout gas shell launcher. The shell will upon impact release a cloud of knockout gas.</description>
        <descriptionHyperlinks>
            <HediffDef>NachoToast_KnockoutGas</HediffDef>
        </descriptionHyperlinks>
        <graphicData>
            <texPath>Things/Item/Equipment/WeaponRanged/KnockoutGasLauncher</texPath>
            <graphicClass>Graphic_Single</graphicClass>
        </graphicData>
        <soundInteract>Interact_Rifle</soundInteract>
        <generateCommonality>0.3</generateCommonality>
        <weaponClasses>
            <li>RangedHeavy</li>
        </weaponClasses>
        <statBases>
            <WorkToMake>30000</WorkToMake>
            <Mass>3.4</Mass>
            <RangedWeapon_Cooldown>4.5</RangedWeapon_Cooldown>
        </statBases>
        <costList>
            <Steel>75</Steel>
            <ComponentIndustrial>4</ComponentIndustrial>
            <MedicineHerbal>20</MedicineHerbal>
        </costList>
        <weaponTags Inherit="False">
            <li>GrenadeSmoke</li>
        </weaponTags>
        <recipeMaker>
            <skillRequirements>
                <Crafting>4</Crafting>
            </skillRequirements>
            <researchPrerequisite>GasOperation</researchPrerequisite>
            <displayPriority>471</displayPriority>
        </recipeMaker>
        <verbs>
            <li>
            <verbClass>Verb_Shoot</verbClass>
            <hasStandardCommand>true</hasStandardCommand>
            <defaultProjectile>NachoToast_Bullet_KnockoutGasLauncher</defaultProjectile>
            <warmupTime>3.5</warmupTime>
            <range>23.9</range>
            <forcedMissRadius>1.9</forcedMissRadius>
            <burstShotCount>1</burstShotCount>
            <soundCast>Shot_IncendiaryLauncher</soundCast>
            <soundCastTail>GunTail_Medium</soundCastTail>
            <muzzleFlashScale>14</muzzleFlashScale>
            <targetParams>
                <canTargetLocations>true</canTargetLocations>
            </targetParams>
            </li>
        </verbs>
        <tools>
            <li>
                <label>stock</label>
                <capacities>
                    <li>Blunt</li>
                </capacities>
                <power>9</power>
                <cooldownTime>2</cooldownTime>
            </li>
            <li>
                <label>barrel</label>
                <capacities>
                    <li>Blunt</li>
                    <li>Poke</li>
                </capacities>
                <power>9</power>
                <cooldownTime>2</cooldownTime>
            </li>
        </tools>
    </ThingDef>

    <!-- based on Bullet_SmokeLauncher -->
    <ThingDef ParentName="BaseBullet">
        <defName>NachoToast_Bullet_KnockoutGasLauncher</defName>
        <label>knockout gas launcher shell</label>
        <graphicData>
            <texPath>Things/Projectile/LauncherShot</texPath>
            <graphicClass>Graphic_Single</graphicClass>
            <shaderType>TransparentPostLight</shaderType>
            <color>(84,135,113)</color>
        </graphicData>
        <thingClass>Projectile_Explosive</thingClass>
        <projectile>
            <speed>40</speed>
            <damageDef>Smoke</damageDef>
            <!-- Use default damage from explosion def -->
            <explosionRadius>2.4</explosionRadius>
            <postExplosionGasType>Unused</postExplosionGasType>
            <ai_IsIncendiary>true</ai_IsIncendiary>
            <arcHeightFactor>0.2</arcHeightFactor>
            <shadowSize>0.6</shadowSize>
            <screenShakeFactor>0.5</screenShakeFactor>
        </projectile>
        <modExtensions>
            <li Class="SCGF.CustomGasExtension">
                <gasDef>KnockoutGas</gasDef>
            </li>
        </modExtensions>
    </ThingDef>

</Defs>
```

# Done

That's it, your gas should now work!

