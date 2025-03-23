> [!CAUTION]
> This page is for the 1.4 version of the mod, [see latest version instead](../Apparel-Tiers.md).

This framework provides several predefined lists of apparel which you can reference in your gas def to easily mark apparel as granting immunity to the gas.

Source: [ImmunityPresets.xml](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/1.4/Defs/ImmunityPresets/ImmunityPresets.xml)

These lists can be patched to add modded apparel, and automatically-applied patches currently exist for:
- [Apocrypha 2033 - Apparel](https://steamcommunity.com/sharedfiles/filedetails/?id=2970206222)
- [Astra Militarum Regimentum - Krieg](https://steamcommunity.com/sharedfiles/filedetails/?id=2890928741)
- [Great War - German Uniforms](https://steamcommunity.com/sharedfiles/filedetails/?id=2581651314)
- [Kraltech Industries](https://steamcommunity.com/sharedfiles/filedetails/?id=2968750452)
- [Rimatomics](https://steamcommunity.com/sharedfiles/filedetails/?id=1127530465)
- [[LF] Rimteska!](https://steamcommunity.com/sharedfiles/filedetails/?id=2854536595)
- [Vanilla Apparel Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=1814987817)
- [Vanilla Armour Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=1814988282)

These lists are categorised based on 2 properties:
1. Coverage - Does the apparel cover the mouth, face, head, or whole body (excluding the head)?
2. Strength - Is the apparel a soft, likely cloth-based material that will let most gases in, or is it hard/designed in a way meant to filter gases?

Lists of lower coverage inherit from those of higher coverage, for example the list of `MouthCoveringThin` also includes `FaceCoveringThin`, `HeadCoveringThin`, and `FullBodyCoveringThin`.

# MouthCoveringThin

Cloth masks, war veils, N95 masks, etc...

<img src="https://s.hdnux.com/photos/01/30/61/57/23272414/3/rawImage.jpg" width="400" />

***

# MouthCoveringThick

E.g. hi-tech face masks.

<img src="https://xupermask.com/wp-content/uploads/2021/04/hero-shot-lights-1-1024x640.png" width="400" />

***

# FaceCoveringThin

No known examples, just here for consistency.

Notably this does not include balaclavas, since they have eye-holes.

***

# FaceCoveringThick

E.g. gas masks, this is most likely the preset you want to have for your gas.

<img src="https://rimworldwiki.com/images/1/18/GasMask.png" />

***

# HeadCoveringThin

Similar to `FaceCoveringThin`, no known examples.

It also doesn't include balaclavas for the same reason.

***

# HeadCoveringThick

Hazmat masks, hi-tech helmets that cover the entire head like cataphract helmets, etc...

<img src="https://static.wikia.nocookie.net/last-day-on-earth-survival/images/d/d9/Hazmat_Helmet.png/revision/latest?cb=20211109110433" width="50" />
<img src="https://rimworldwiki.com/images/b/b5/CataphractHelmet.png" />

***

# FullBodyCoveringThin

E.g. burkas, doesn't have to include the head though.

<img src="https://rimworldwiki.com/images/3/35/Burka.png" />

***

# FullBodyCoveringThick

Cataphract armour - or just any armour that seems to protect the entire body in an airtight way, hazmat suits, etc...

Does not have to include the head.

<img src="https://www.mirasafety.com/cdn/shop/products/IMG_2960_960x.jpg?v=1557542362" width="80" />
<img src="https://play-lh.googleusercontent.com/8ddL1kuoNUB5vUvgDVjYY3_6HwQcrg1K2fd_R8soD-e2QYj8fT9cfhfh3G0hnSruLKec" width="80" />
<img src="https://rimworldwiki.com/images/1/1c/CataphractArmor.png" />


