🇭🇺 [Magyar változat](HU-00-Kezdolap)

> [!WARNING]
> **In development (v0.1, testing).** The mod is unstable: expect bugs, and expect changes that may reset the nutrient maps in your savegame. Do not use it on a savegame you cannot afford to lose.

> [!NOTE]
> **AI disclaimer.** Both the mod and this documentation were made with heavy involvement of AI (Claude). The numbers are agronomic estimates; mistakes are possible, so double-check them and report any discrepancy.

# VirtualTSZ Precision Farming Extension

Precision Farming tracks nitrogen and pH. This mod adds the rest of the soil: phosphorus, potassium and organic matter.

## Why this mod?

We play fairly realistically on the VirtualTSZ server (Szalók map). Our dairy farm harvests organic-rich material, silage, from the same fields twice a year, every year. With Precision Farming alone, nothing punished that: the soil never got poorer, however much biomass left the field. Real fields do not work that way. Silage takes most of the plant, and phosphorus, potassium and humus leave with it. So we built the part that was missing, using real agronomy data (German VDLUFA humus balance, LfL Bavaria tables, Hungarian soil data), simplified for the game.

## Organic matter on a dairy rotation

<img src="images/om-rotation-d-en.svg" width="800" alt="Organic matter (%) over 6 game years on a dairy silage rotation on loam: it falls from 3.25 % to 2.84 %.">

This is rotation D from the [Crop rotations](EN-06-Crop-Rotations) page (dairy farm, silage maize twice, manure after every silage harvest), simulated with the mod's own config. Organic matter falls even with manure, because nitrogen limits how much manure you can spread. To see how to turn it around, read the [Organic matter](EN-04-Organic-Matter) page and the alfalfa break in rotation E. This is a simulation with typical yields, not an in-game measurement.

## Three things the mod adds

You reveal all three layers by soil sampling. They show up in the Precision Farming map menu and the field info box, and they are part of the yield. The mod never raises yield above what Precision Farming would give: it only takes yield away when the soil is short of something.

### Phosphorus (P₂O₅)

Every harvest removes it, and only fertiliser and manure bring it back. Soil pH decides how much of it the crop can use. Below the target value, the yield drops.

![Screenshot coming soon: PF map menu, phosphorus layer on a sampled field (legend visible)](images/placeholder-home-phosphorus.svg)

Details: [Phosphorus](EN-02-Phosphorus)

### Potassium (K₂O)

Removal follows the crop: silage, potatoes and sugar beet take a lot, grain takes little. Each crop has its own target. Above the soil type's target, potassium slowly leaches out, especially on light soils.

![Screenshot coming soon: PF map menu, potassium layer on a sampled field (legend visible)](images/placeholder-home-potassium.svg)

Details: [Potassium](EN-03-Potassium)

### Organic matter (OM)

It decomposes every month, fastest in summer, and releases nitrogen into the Precision Farming nitrogen map. Whole-crop harvesting and baling straw lower it. Chopped straw, manure, legumes, alfalfa and catch crops raise it. Low organic matter lowers the yield.

![Screenshot coming soon: Field info box with the organic matter line, next to the OM layer](images/placeholder-home-om.svg)

Details: [Organic matter](EN-04-Organic-Matter)

## Also in the mod

- 11 shop products with realistic NPK contents: [Products and application](EN-05-Products-and-Application)
- Automatic application rate for phosphorus and potassium (Precision Farming's own automatic rate only handles nitrogen).
- A HUD that shows the N, P₂O₅ and K₂O you apply per hectare.
- A minimap layer that follows the product in the sprayer.
- An in-game help page with the nutrient needs of every crop.
- Five worked example crop rotations: [Crop rotations](EN-06-Crop-Rotations)

## Built for VirtualTSZ

The mod is made for the gameplay of the VirtualTSZ community on the Szalók map, and that is where it is tested and balanced. Rules that are specific to the VirtualTSZ server are labelled as such on the pages.

[![YouTube](https://img.shields.io/badge/YouTube-VirtualTSZ-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@VirtualTSZ-f3g)

## Other maps

In principle the mod works on any map that meets the requirements. Map makers can override targets, starting values, crop removal and products in their `map.xml`, and products that only exist on Szalók are skipped on other maps. Other maps are **not tested**. See [For map makers](EN-07-For-Map-Makers).

## Requirements

| What you need | Note |
|---|---|
| Precision Farming DLC (`FS25_precisionFarming`) | |
| [TR] Precision Farming Configurator (`FS25_0_TRPFConfigurator`) | 2048 × 2048 maps |

On a dedicated server the mod must be installed on the server and on every client.

## Download and status

Download (GitHub releases): {{RELEASES_URL}}

What works and what does not:
- **Tried in game, in single player:** the mod loads, the three layers appear in the PF map selector, soil sampling and the legends, the field info lines, the console commands, the spreading rules (once per product and pass), mulching catch crops, and, with slurry, the minimap layer following the product and the auto N line of the HUD. Incorporating catch crops with plough, subsoiler, disc harrow, cultivator or direct seeding is read from code, not tested in game.
- **Checked at calculation level (self-test), not yet in game:** the nutrient content of the products, the yield factors, decomposition, nitrogen release.
- **Not tested yet:** multiplayer and dedicated server, saving and loading, the shop products, the application rate keys, and the rest of the HUD and the minimap (only the minimap layer following the product and the auto N line were tried, with slurry).

The full list and the limits are on [Known limitations](EN-10-Known-Limitations). Report bugs here: {{REPO_URL}}/issues

## Start here

- [Getting started](EN-01-Getting-Started)
- [Organic matter](EN-04-Organic-Matter)
- [Crop rotations](EN-06-Crop-Rotations)
