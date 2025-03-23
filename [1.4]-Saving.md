> [!CAUTION]
> This page is for the 1.4 version of the mod, described behaviours are not applicable to the latest version.

This page talks about the behaviour of the framework when removing gas mods (and/or the entire framework) from saves.

As with all XML mods, its recommended that you deconstruct or destroy any things related to them on the map before removing them.

<img src="https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/2fc2bea5-9ab1-4e2a-b6a5-953e6fc7f3f0" width="500" />

There are now a 3 possible cases:

- [Adding the Framework](#adding-the-framework) and any number of accompanying gas mods (including 0).
- [Removing the Framework](#removing-the-framework) and any of the custom gas mods that were previously loaded.
- [Adding & Removing Gases](#adding--removing-gases), for when the framework was already loaded.

# Adding the Framework

When adding the framework to a save, it will generate a gas grid for each map. This will overwrite the vanilla gas grid, so any vanilla gases that were spawned in before saving will be cleared.

# Removing the Framework

When removing the framework, RimWorld will detect that the gas grid is not the vanilla one and replace it. This will clear any custom gases that were spawned in before saving, while vanilla ones will remain unaffected.

![image](https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/7fb9dfb2-fbfa-43f4-92dd-2c9e01a88873)

# Adding & Removing Gases

When adding and removing gases, the framework will only regenerate the custom gas grid if the **total** number of gases has changed.

It will tell you when it is doing this (for each map) in the debug log:

![image](https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/412ebd0b-409c-404e-9c7e-ec5aabcf40e4)

As a result of this regeneration, any custom gases that were spawned in before saving will be cleared, vanilla gases will remain unaffected.

If the total number of gases remained the same (e.g. adding 2 gases but also removing 2), then the framework will not regenerate the grid. This can result in spawned-in custom gases being replaced with different custom gases, vanilla gases will remain unaffected.

Because of this it is recommended that when planning to add and remove an equal number of gas mods, clear the gas grid before saving.

<img src="https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/a5083731-4173-493f-bf61-c2ace87f4180" width="200" />