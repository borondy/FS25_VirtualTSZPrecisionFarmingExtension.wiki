🇭🇺 [Magyar változat](HU-01-Elso-lepesek)

> [!WARNING]
> **In development (v0.1, testing).** The mod is unstable: expect bugs, and expect changes that may reset the nutrient maps in your savegame. Do not use it on a savegame you cannot afford to lose.

# Getting started

This page shows how to install the mod, what happens the first time you start it, and how to read phosphorus, potassium and organic matter on your own fields.

## Install

1. Download the mod: {{RELEASES_URL}}
2. Put the zip file into the game's `mods` folder. Do not unzip it.
3. In your savegame's mod list, enable the mod **and its two requirements**:
   - Precision Farming DLC (`FS25_precisionFarming`)
   - [TR] Precision Farming Configurator (`FS25_0_TRPFConfigurator`)
4. On a dedicated server, the zip must be installed on the server **and on every client**, the same as for Precision Farming itself.

In principle the mod works on other maps, but that is not tested. See [For map makers](EN-07-For-Map-Makers).

## First start

The mod creates three new maps (phosphorus, potassium, organic matter) at the size of Precision Farming's soil map. The starting values come from the soil type: each soil type has a small range of values, spread over the pixels of a field like noise, so even within one field some spots are a little better or poorer.

- **On a new savegame**, the three maps start from the starting values.
- **On an existing savegame the mod has never been in**, the same happens: the mod finds no saved maps, so it builds them from the starting values. The earlier history of your save (past harvests, manure) does not count. The field starts as if the mod began now.
- **On a savegame that already used the mod**, the mod loads the saved maps (`vtsz_pMap.grle`, `vtsz_kMap.grle`, `vtsz_omMap8.grle`). Saving and loading is **not yet tested** in game (neither in single player nor in multiplayer).

How do you know the mod loaded? Look for `[VTSZ-NUT]` lines in `log.txt` (in the game's user folder):

```
[VTSZ-NUT] P map 2048 x 2048, 5 bit, step 25, new
```

`new` at the end means a fresh map, `loaded from savegame` means it was read from the save. All three maps (P, K, OM) write a line like this. If there is no `[VTSZ-NUT]` line, or an `Error` next to it, the mod did not load properly: check that both requirements are enabled.

## Soil sampling

The three layers stay hidden until you take soil samples, the same as the Precision Farming nitrogen and pH layers. Take samples with Precision Farming's soil sampler on the parts of the field you want to see. Without a sample the map is empty.

> [!NOTE]
> Sampling only unlocks the **display**. Application, harvest and the yield factor always use the real value, even when you have not sampled yet. A field without a sample is not "protected": you just cannot see what is in its soil. On an unsampled field the mod's own automatic P/K rate also gives no value, and the machine uses the rate you set by hand.

## Reading the layers

### In the map menu

Open the Map page of the ESC menu and pick **Phosphorus**, **Potassium** or **Organic matter** in the Precision Farming layer selector. The three entries come after the seed rate layer.

![Screenshot coming soon: PF map menu with the Phosphorus, Potassium and Organic matter entries in the layer selector](images/placeholder-getting-started-map-menu.svg)

Colours run from red through yellow to green: red is low, green is high. In colour-blind mode the game uses Precision Farming's own colour-blind gradient. The legend window covers this range for each layer:

| Layer | Legend range |
|---|---|
| Phosphorus | 300 – 700 kg/ha P₂O₅ |
| Potassium | 400 – 1000 kg/ha K₂O |
| Organic matter | −1.4 … +0.2 percentage points from the target (not yet checked in game on all four soil types) |

The **organic matter map is relative**: it does not show the percentage itself, but how far the soil is from the target value of its soil type. Green means "at or above target" on every soil type, red means far below. (The yellow at about −0.6 and red at about −1.2 are not yet checked in game.) More on this on the [Organic matter](EN-04-Organic-Matter) page.

### In the field info box

When you stand on a sampled field, the field info box shows three new lines. Example for phosphorus:

```
Phosphorus (P2O5): 525 kg/ha P2O5 / 706 kg/ha P2O5
```

The first number is the current value in the soil. The second is the target value for the crop on the field and the soil type. When the mod raises the target because of soil pH, the line ends with " (pH-adjusted)" (see [Phosphorus](EN-02-Phosphorus)). The potassium line looks the same (`Potassium (K2O)`).

Organic matter has no "current / target" pair, only the distance from the target, for example `Organic matter (vs. target): -0.32 %`.

The colour of the line and the word after it show the **yield factor**, meaning how much this nutrient holds back the crop:

| Colour | Yield factor | Text |
|---|---|---|
| Green (blue in colour-blind mode) | 0.99 or more | none |
| Yellow | 0.90 – 0.99 | low |
| Red (orange in colour-blind mode) | below 0.90 | very low, with a warning icon |

When there is no crop or soil type under the cursor, the line shows only the current value, without a target.

![Screenshot coming soon: Field info box on a sampled field: the three nutrient lines with colours and the 'low' label](images/placeholder-getting-started-fieldinfo.svg)

### While spreading

On a sprayer or spreader, the HUD shows the application rate and how much N, P₂O₅ and K₂O goes out per hectare. The minimap shows the layer that fits the product in the machine. All of this is described on [Products and application](EN-05-Products-and-Application).

![Screenshot coming soon: Sprayer HUD with the application rate and the N / P2O5 / K2O line](images/placeholder-getting-started-hud.svg)

## Your first season

1. **Take soil samples** on the field and look at all three layers in the map menu.
2. **Read the field info box** in the middle of the field: which line is yellow or red? The scarcer of phosphorus and potassium limits the yield, and organic matter is a separate multiplier on top.
3. **Pick a product.** Phosphorus shortage needs a product with phosphorus, potassium shortage one with potassium. Mineral fertiliser does not raise organic matter: that takes manure, straw, legumes or catch crops. [Products and application](EN-05-Products-and-Application) lists the products.
4. **Use the automatic rate.** For P and K products the mod has its own automatic application rate (Precision Farming's own automatic rate only handles nitrogen).
5. **Harvest**, and see how much the crop took. Harvest lowers phosphorus and potassium, and organic matter as well.
6. **Sample again next season** and compare with the last values. That shows whether your replacement was enough.

The mod only ever lowers yield: it never raises it above what Precision Farming gives.

## See also

- [Phosphorus](EN-02-Phosphorus), [Potassium](EN-03-Potassium) and [Organic matter](EN-04-Organic-Matter)
- [Products and application](EN-05-Products-and-Application)
- [Known limitations](EN-10-Known-Limitations)
