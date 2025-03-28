> [!CAUTION]
> This page is for the 1.4 version of the mod, described behaviours are not applicable to the latest version.

# Performance

A valid concern is how this framework impacts the performance, does having lots of custom gases reduce TPS/FPS?

The short answer is **no**, until you start spawning in large amounts of custom gases (we're talking **thousands** of cells) the performace impact will be unnoticeable.

Even when lots of custom gases are loaded, they only have an impact when actually spawned in.

## The Long Answer

The performance impact of this mod becomes measurable when almost all 5625 cells of a 75x75 map are filled in with every gas possible:

![image](https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/f3d2efe0-64cb-46ee-a2fb-6924e796298c)

> Remember this is assuming upwards of **5600** cells filled in with every single gas type.

In practice this still results in full TPS and FPS, and to start seeing a more noticeable impact we have to look at bigger map sizes, upwards of 390,000 cells:

![image](https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/7e63abfc-3333-4d37-92b1-aa2255ecb602)

> Same patterns as with the 75x75 graph, but notice the increased y-axis values.

Where vanilla would be reduced to 27FPS and 648TPS in such a scenario, the framework results in 20FPS and 350TPS (1 custom gas), or 19FPS and 78TPS (10 custom gases).

## Data

All of this data comes from testing using the amazing [Dubs Performance Analyzer](https://github.com/Dubwise56/Dubs-Performance-Analyzer), the data has been compiled in [this excel spreadsheet](https://github.com/NachoToast/SimpleCustomGasFramework/blob/e3241c31a86cf7bf519d2c6618c251758c7eb03d/Source/Testing/Performance%20Metrics.xlsx).

Here's the main table from it:

![image](https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/586a885f-c916-41cb-9c45-430f23dce7a0)

> Filled = whether or not the gases loaded were actually spawned in to every cell of the map. Pawns = number of waste rats on map.

The test gases used are designed to be as computationally expensive as possible, you can see them [here](https://github.com/NachoToast/SimpleCustomGasFramework/tree/e3241c31a86cf7bf519d2c6618c251758c7eb03d/Source/Testing).

## Updates

[Release 1.1.0](https://github.com/NachoToast/SimpleCustomGasFramework/releases/tag/v1.1.0) included a few performance optimizations, which is not accounted for in the data here.