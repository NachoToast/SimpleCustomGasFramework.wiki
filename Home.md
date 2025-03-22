Welcome to the Simple Custom Gas Framework wiki!

![image](https://raw.githubusercontent.com/NachoToast/SimpleCustomGasFramework/main/About/Preview.png)

The simple custom gas framework is a RimWorld mod that modifies the vanilla gas grid and provides a framework for adding custom gases to the game using only XML. You can find it [here](https://steamcommunity.com/sharedfiles/filedetails/?id=2999444522) on the Steam workshop.

> [!CAUTION]
> This wiki is for the 1.4 version of the mod. I'm still writing the 1.5 version!

Gases added using this framework behave almost identically to the vanilla gases, with behaviour such as diffusion, dissipation, and even going through vents with minimal performance impact.

You can easily configure gasses to apply hediffs to pawns, and include apparels, genes, traits, and other things that are immune to a gas.

See the [Adding a New Gas](https://github.com/NachoToast/SimpleCustomGasFramework/wiki/Adding-a-New-Gas) wiki page to get started adding a custom gas!

# FAQ

Can this be added/removed from existing saves?

> Yes, this mod can be added and removed from existing saves without any major issues. See the [Saving](https://github.com/NachoToast/SimpleCustomGasFramework/wiki/Saving) wiki page for more details.

How much does this impact performance?

> Minimally, see the [Performance](https://github.com/NachoToast/SimpleCustomGasFramework/wiki/Performance) wiki page for more details.

Why does this require the Biotech DLC?

> RimWorld's `GasUtility.PawnGasEffectsTick()` method, which handles gas applying hediffs logic, only runs when Biotech is active.
