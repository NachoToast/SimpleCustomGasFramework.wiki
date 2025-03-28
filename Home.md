![image](images/WikiPreview.png)

The Simple Custom Gas Framework is a RimWorld mod that allows modders to add custom gases to the game using only XML. You can find it [here on the Steam workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2999444522).

Gases added using this framework behave identically to the vanilla gases, including behaviours like diffusion and dissipation.

You can easily configure gases to apply hediffs to pawns, and customise which apparels, genes, traits, and many other things can make pawns immune to them.

To get started, select the link that best matches what you want to do:

- I want to make my own custom gas, and...
  - [[Have little to no previous experience with XML.|Adding-a-New-Gas]]
  - [[Know what I'm doing, just give me the def fields.||GasDef-Properties]]
- [[I want to patch some apparel to give immunity to a gas.|Patching]]

See the [[adding a new gas page|Adding-a-New-Gas]] to get started, or jump 

# FAQ

Can this be added/removed from existing saves?

> Yes, this mod can be added and removed from existing saves without any major issues. You might get a few one-time errors appearing in the console about missing/unknown Defs, but these can be safely ignored.

How much does this impact performance?

> In normal gameplay, performance should actually be better than in vanilla, thanks to the gas grid optimisations in [Performance Fish](https://github.com/bbradson/Performance-Fish).

Why does this require the Biotech DLC?

> RimWorld's `GasUtility.PawnGasEffectsTick()` method, which handles gas applying hediffs logic, only runs when Biotech is active.

# Mods Using This Framework

A list of mods that use this framework, let me know if you want yours on here!

- [Knockout Gas](https://github.com/NachoToast/RimWorldKnockoutGas)
- [Tear Gas](https://github.com/NachoToast/RimWorldTearGas)
- [Gas Vents](https://github.com/NachoToast/RimWorldGasVents)
- [Mustard Gas](https://github.com/NachoToast/RimWorldMustardGas)
