🇭🇺 [Magyar változat](HU-03-Kalium)

> [!WARNING]
> **In development (v0.1, testing).** The mod is unstable: expect bugs, and expect changes that may reset the nutrient maps in your savegame. Do not use it on a savegame you cannot afford to lose.

# Potassium (K₂O)

## In one paragraph

Potassium is the nutrient of big, green crops: silage, sugar beet and potatoes take a lot of it, grain takes little. The mod keeps a separate K₂O map for your fields (kg K₂O/ha). Every harvest takes some out, manure and potassium fertiliser put some back, and the part above the target slowly leaches away. If the soil holds too little potassium for the crop, the yield drops. That is why the map is worth watching: after silage maize, potassium falls faster than anything else.

## What it does to your yield

The mod only takes yield away when the soil is short. It never raises yield above what Precision Farming (PF) gives. Of phosphorus and potassium, the **scarcer** one counts (Liebig's law of the minimum): if both give a factor of 0.95, the result is 0.95, not 0.90. Organic matter is a separate multiplier (see [Organic matter](EN-04-Organic-Matter)).

### Targets per soil type

The table shows the **base target** of each soil type and the range of starting values (kg K₂O/ha). On a new savegame the starting value varies within a field, in four noise steps.

| Soil type | K₂O target | Starting range |
|---|--:|---|
| Loamy Sand | 500 | 360 – 560 |
| Sandy Loam | 700 | 520 – 800 |
| Loam | 740 | 560 – 840 |
| Silty Clay | 820 | 640 – 920 |

### The target depends on the crop

K-hungry crops need a higher soil level than cereals. So the mod adds **half of the crop's K removal** to the soil type target. Examples (kg K₂O/ha):

| Crop | Loamy Sand | Sandy Loam | Loam | Silty Clay |
|---|--:|--:|--:|--:|
| (soil type base target) | 500 | 700 | 740 | 820 |
| Winter wheat | 522 | 722 | 762 | 842 |
| Canola | 515 | 715 | 755 | 835 |
| Sugar beet | ≈ 588 | ≈ 788 | ≈ 828 | ≈ 908 |
| Silage maize | 595 | 795 | 835 | 915 |
| Potato | 620 | 820 | 860 | 940 |

The yield is calculated against this crop target: the same K level can be enough for wheat and too little for potatoes.

### The yield factor

The factor depends on the difference between the actual K and the crop target. The mod interpolates linearly between the points.

| Difference from target | Yield factor |
|---|--:|
| −600 kg or lower | 0.65 |
| −400 kg | 0.80 |
| −250 kg | 0.88 |
| −100 kg | 0.95 |
| on target | 1.00 |
| +200 kg | 1.00 |
| +400 kg | 0.97 |
| +600 kg or more | 0.95 |

Example: on loam under silage maize the target is 835 and the map shows 700. The difference is −135 kg, so the factor is about 0.93.

The mild penalty above the target (0.97 at +400 kg, 0.95 at +600 kg) is a game-balance rule with a small real basis (a lot of K hinders magnesium uptake). The size is an estimate; there is no measured data behind it. The factors are checked at calculation level (`vtszSelfTest`); the harvest yield factor has not been tried in game yet.

## What lowers it

### Harvest

A harvest (or a mowing, per cut) takes K out, and the removal **follows the actual yield**: the typical-yield value is scaled with PF's yield multiplier (less for a poor yield, more for an excellent one). The values below are for a typical yield.

| Crop | K₂O removal (kg/ha) | + baled straw |
|---|--:|--:|
| Winter wheat | 44 | +90 |
| Winter barley | 42 | +120 |
| Corn | 55 | |
| Canola | 30 | |
| Sunflowers | 84 | |
| Sugar beet | 175 | |
| Potato | 240 | |
| Silage maize | 190 | |
| Green rye | 150 | |
| Vetch rye | 155 | |
| Grass (per cut) | 87 | |
| Alfalfa (per cut) | 93 | |

Grass and alfalfa are given **per cut**, based on 3 cuts a year as on the VirtualTSZ server (about 260–280 kg a year in total).

The full list, with the cereals and pulses:

<details>
<summary>K₂O removal of all crops (kg/ha, typical yield)</summary>

| Crop | K₂O | + straw |
|---|--:|--:|
| Other crops (DEFAULT) | 50 | +80 |
| Winter wheat | 44 | +90 |
| Winter barley | 42 | +120 |
| Oat | 31 | +62 |
| Rye | 33 | +67 |
| Triticale | 36 | +73 |
| Spelt | 28 | +56 |
| Corn | 55 | |
| Silage maize | 190 | |
| Sorghum (estimate) | 170 | |
| Green rye | 150 | |
| Vetch rye | 155 | |
| Canola | 30 | |
| Sunflowers | 84 | |
| Sugar beet | 175 | |
| Potato | 240 | |
| Soybean | 55 | |
| Pea, fodder pea | 40 | |
| Faba beans | 56 | |
| Grass, field grass, meadow grass (per cut) | 87 | |
| Alfalfa (per cut) | 93 | |
| Clover (per cut) | 100 | |

</details>

Sources and accuracy: LfL Bavaria Basisdaten (2025), IPNI and Ohio State (soybean), Embrapa (sorghum), alfalfa and clover derived from hay values. The numbers are estimates, about ±20–30 %.

### Straw

For cereals, the "+ baled straw" value is only taken out when you remove the straw (no chopping). If the combine **chops** it, the straw's potassium stays on the field: 90 kg K₂O/ha for wheat and 120 for barley are saved. Cereals cut with a forage harvester header or a mower leave the field with the straw, so the straw part is removed there too.

### Leaching

K **above the soil type target** slowly leaches away, more on light soils. Anything at or below the target does not leach. The yearly loss (estimates):

| Soil type | Yearly loss (kg K₂O/ha) |
|---|--:|
| Loamy Sand | 40 |
| Sandy Loam | 25 |
| Loam | 15 |
| Silty Clay | 10 |

The loss is spread over the seasons: more in the wet, cool months (early spring, late autumn, winter), least in July and August. The yearly value is per game year and `timeScale` does not multiply it (that only applies to organic matter). With about 6 game years per real-time year on the VirtualTSZ server, the soil loses K 6 times as fast per real-time year.

The leaching calculation is checked (`vtszSelfTest`) but not yet tried in game. Phosphorus does not leach.

## How can I improve it

Amounts are per 1000 l of product (K₂O). The mod calculates the nutrient from the litres you apply.

| Product | kg K₂O / 1000 l | Note |
|---|--:|---|
| Potassium chloride 60 MOP (0-0-60) | 660 | most K, cheap (game price about 3.5 per kg K₂O) |
| Patentkali (0-0-30) | 357 | sulphate, no chloride |
| NPK (8-24-24) | 252 | also gives P |
| NPK (15-15-15) | 157.5 | also gives N and P |
| Yeast vinasse (3-0.5-5) | 37.8 | by-product |
| Slurry | 5.0 | |
| Digestate | 5.0 | |
| Manure | 4.2 | |
| Carbolime (sugar factory lime sludge, Szalók's own product) | 1.2 | practically zero |

The base-game solid fertiliser (FERTILIZER) gives **nitrogen only** by default, as in PF. The K comes from this mod's products. A map can change this with the `baseFertilizer` setting.

Per hectare: 25,000 l of slurry gives about +125 kg K₂O, 20,000 l of manure about +84 kg. The default rate of potassium chloride is 230 l/ha (about 152 kg K₂O). Prices, rates and the automatic rate are on [Products and application](EN-05-Products-and-Application).

> [!NOTE]
> PF's own automatic rate only handles nitrogen. The mod can calculate an automatic rate for K (and P) too, described on [Products and application](EN-05-Products-and-Application). The rate keys have not been tested in game yet.

## How to see it

1. **Soil sampling.** Like the PF nitrogen and pH layers, the K layer is hidden until you sample the field. Without a sample the layer is empty.
2. **Map layer.** ESC › Map › PF selector › **Potassium**. Red-yellow-green legend, from 400 to 1000 kg K₂O/ha.
3. **Field info box.** Standing on a field you see `Potassium (K2O): X kg/ha K2O / target`, with "low" or "very low" next to it when it is short.

![Screenshot coming soon: PF map menu, potassium layer on a sampled field (legend 400-1000 visible)](images/placeholder-potassium-map-layer.svg)

![Screenshot coming soon: field info box with the Potassium (K2O) line](images/placeholder-potassium-fieldinfo.svg)

Tried in game (single player): the layer in the PF selector, soil sampling, the legend and the field info lines. The K effect in the "expected yield" line of the field info box has not been checked yet.

## Special rules

### Crop-dependent target

See above. In practice: before silage maize or potatoes, look at the crop's target, not the soil type's, because the yield is measured against it. The mod's help page lists it too (ESC › Help › VirtualTSZ nutrients › Crop nutrient requirements; the help page has not been checked in game yet).

### Chloride in potassium chloride

Potassium chloride 60 MOP is KCl, so it brings chloride into the soil. Chloride-sensitive crops (potatoes, vegetables) tolerate about 675 kg Cl/ha a season, and usual crops show no harm up to about 140 kg Cl/ha (APNI, K+S). So the mod allows **at most 450 l/ha** per pass (about 495 kg of product, 297 kg K₂O, about 230 kg chloride). No source gives a hard single-dose limit, so the cap is a lenient estimate, not a real-world rule. Split a larger need into two passes, or use Patentkali (sulphate). The mod does not model chloride sensitivity per crop. The cap also applies to the automatic rate.

## Map limits

The K map stores at most **1240 kg K₂O/ha**. Anything above that is lost, so building up far beyond the target is a waste: on loam the cap is 500 kg above the soil type target, and above the potato target (860) only 380 kg of headroom is left. This is a game rule. In reality, building up K is normal practice and the potassium does not disappear like this. On top of that, K above the target leaches slowly, and at very high levels the yield drops slightly.

## Tips

- After silage maize, count: a typical harvest takes 190 kg K₂O, about 290 l/ha of potassium chloride. 25,000 l/ha of slurry gives back only about 125 kg.
- If you do not need to bale the straw, chop it: 90 kg K₂O/ha stays in the field with wheat, 120 with barley.
- On light soils (Loamy Sand, Sandy Loam) do not build up above the target: that is where the most leaches out.
- Before a K-hungry crop (potato, sugar beet, silage maize), raise the level to the crop's target, not just the soil type's.
- If the 450 l/ha cap of potassium chloride is too tight, split it into two passes or use Patentkali.

## See also

- [Products and application](EN-05-Products-and-Application)
- [Crop rotations](EN-06-Crop-Rotations)
- [Technical details](EN-08-Technical-Details)
- [Phosphorus](EN-02-Phosphorus)
