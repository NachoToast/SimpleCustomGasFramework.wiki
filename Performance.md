# Performance

A valid concern is how this framework impacts the performance, does having lots of custom gasses reduce TPS/FPS?

The short answer is **no**, until you start spawning in large amounts of custom gasses (we're talking **thousands** of tiles) the performace impact will be unnoticeable.

Even when lots of custom gasses are loaded, they only have an impact when actually spawned in.

## The Long Answer

The performance impact of this mod becomes measurable when almost all 5625 cells of a 75x75 map are filled in with every gas possible:

![image](https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/97525571-4621-4daf-b68b-adb4ca7af6f6)

> Remember this is assuming upwards of **5600** tiles filled in with every single gas type.

In practice this still results in full TPS and FPS, and to start seeing a more noticeable impact we have to look at bigger map sizes:

![image](https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/4ca62f73-7b86-4e1e-945c-25f34a13a183)

> Same patterns as with the 75x75 graph, but notice the increased y-axis values.

Where vanilla would be reduced to 27FPS and 648TPS in such a scenario, the framework results in 20FPS and 350TPS (1 custom gas), or 19FPS and 78TPS (10 custom gasses).

## Data

All of this data comes from testing using the amazing [Dubs Performance Analyzer](https://github.com/Dubwise56/Dubs-Performance-Analyzer), the data has been compiled in [this excel spreadsheet](https://github.com/NachoToast/SimpleCustomGasFramework/blob/main/1.4/Source/Performance%20Metrics.xlsx).

Here's the main table from it:

![image](https://github.com/NachoToast/SimpleCustomGasFramework/assets/32235595/dca58460-7489-46b0-8c1b-1f8af9c2f39e)

> Filled = whether or not the gasses loaded were actually spawned in to every tile of the map. Pawns = number of waste rats on map.

The test gasses used are designed to be as computationally expensive as possible, you can see them [here](https://github.com/NachoToast/SimpleCustomGasFramework/tree/main/1.4/Source/Testing).