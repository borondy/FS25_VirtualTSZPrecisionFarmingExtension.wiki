🇭🇺 [Magyar változat](HU-08-Technikai-reszletek)

> [!WARNING]
> **In development (v0.1, testing).** The mod is unstable: expect bugs, and expect changes that may reset the nutrient maps in your savegame. Do not use it on a savegame you cannot afford to lose.

# Technical details

This page explains **why the mod behaves the way you see it**: why neighbouring pixels differ, why a spread sometimes seems to do nothing, when a harvest factor counts, when organic matter disappears. You do not need it to play. It helps map makers and anyone reading the log.

Developer internals (hooks, function names) appear only where a player or map maker can act on them.

## Map size, bit depth, value range

The size of the three nutrient maps **always follows the size of the Precision Farming soil map**; it is not hard-coded. On Szalók (with `FS25_0_TRPFConfigurator`) that is 2048 × 2048 pixels. If the soil map has a different size, the mod writes a warning to the log and follows it.

| | Phosphorus (P₂O₅) | Potassium (K₂O) | Organic matter (OM) |
|---|---|---|---|
| Unit | kg P₂O₅/ha | kg K₂O/ha | percentage points from the soil type target (**relative**) |
| Bit depth, step | 5 bit, 25 kg | 5 bit, 40 kg | 8 bit, 0.0243 % |
| Range | 0 – 775 | 0 – 1240 | −4.01 … +2.19 from the target |
| Legend window | 300 – 700 | 400 – 1000 | −1.4 … +0.2 |
| Save file | `vtsz_pMap.grle` | `vtsz_kMap.grle` | `vtsz_omMap8.grle` |

- The range is a **hard cap**. Anything above it is lost: nutrient spread above the cap is wasted. This is a game rule, not reality (in reality phosphorus stays in the soil).
- A pixel always holds a multiple of the step. That is why a soil sample can be off by 25 kg (P) or 40 kg (K) from the "true" value.
- The legend window only affects display. Inside the window the map colour is a smooth gradient (red, yellow, green). The 8 legend bands exist for the filter and the colour swatches. A value outside the window gets the end colour. In colour-blind mode the gradient runs orange, white, blue.
- The OM map is relative so that the same colour means the same thing on all four soil types (green = at or above the target). Details on the [Organic matter](EN-04-Organic-Matter) page.
- At startup the log says: `[VTSZ-NUT] P map 2048 x 2048, 5 bit, step 25, new`. On a loaded savegame the line ends with `loaded from savegame`.

## Application

- **Only the server calculates.** Clients just see the result. In single player, your own game is the server.
- Every spreader and sprayer that has the `sprayer` specialization writes to the maps based on the **litres** applied. The amount is: product content per 1000 litres × l/ha ÷ 1000. Product contents are on the [Products and application](EN-05-Products-and-Application) page.
- Application is **skipped below 0.5 km/h or with an empty tank**.

### The product lock

A pixel changes **only once per product in one pass**. That is what stops a double application when you drive the same row twice.

- A pixel is locked if the ground has a spray type (the spray type layer) **and** the last product applied there was the same one.
- The lock is released by **tillage, sowing or harvest** (tested in game). Until then the same product does not change the P, K and OM maps a second time.
- Two **different** products one after the other both count on the mod's own (P, K, OM) maps.
- The base game marks every shop product with the same `FERTILIZER` spray type, so the mod also stores the last product per pixel, in a 5-bit map (`vtsz_productMap.grle`, saved with the savegame, server only). It can tell **31 products** apart; more than that writes an error line to the log.
- **Adding or removing a product shifts the product IDs** (the rank of the product names, sorted by name). The saved map holds the old IDs, so for one pass the lock can be wrong: a pixel may get one application too many or too few. Do not mistake this for a bug after you add a product.

> [!NOTE]
> **Known limitation (deliberate): the Precision Farming nitrogen map locks by a different rule.** The PF N map locks by the ground spray type, and the shop products all use the same `FERTILIZER` type. If you spread two different products that contain nitrogen one after the other **without tilling in between**, the second product's nitrogen is expected not to reach the PF N map. P, K and OM still count correctly for both. A separate spray type per product would cost a lot of performance, so we did not solve it. According to the description of the [FS25_FertilizerStateCleaner](https://github.com/borondy/FS25_FertilizerStateCleaner) mod, its admin command `clearFertilizerState [fieldId]` clears the field's fertiliser spray type and also releases this mod's lock (in multiplayer only an admin can use it). This page has not tested the cleaner mod itself.

## Random rounding (why pixels differ)

Most changes are smaller than one map level. Example: 25,000 l/ha slurry adds +42.5 kg P₂O₅ = 1.7 levels (the step is 25 kg).

- The mod applies the **whole part** of the change to every pixel, splits the **remainder** into quarters of the pixels, and rounds anything smaller than a quarter **at random**.
- So even after an even spread the pixels differ (one gets +1 level, the next +2), but the **field average is exact**. On a large field the randomness averages out; on small patches it does not.
- The same rule applies on all three maps and to every change: application, harvest, decomposition, leaching, nitrogen release, catch crops.
- The four groups are the **4 noise bands** (2-bit Perlin noise, a quarter of the pixels each). The starting values use them too, so a new savegame already has variation inside a field.

In practice: do not judge a field by one pixel in the field info box. The field average and several samples show the trend.

## Harvest

A harvest does three things: it removes from the map, it works out the **yield factor**, and it feeds that into the yield. The removal numbers are on the [Phosphorus](EN-02-Phosphorus), [Potassium](EN-03-Potassium) and [Organic matter](EN-04-Organic-Matter) pages, with worked examples on [Crop rotations](EN-06-Crop-Rotations).

**The factor comes from the pixels under the header.** In every harvest step PF reports the harvested pixels; the mod works out the yield factor per map from them (per soil type, weighted by pixel count), using **PF's own filter**. The factor comes from the difference to the pH-adjusted, crop-dependent target.

**The last harvest step's factor stays valid.** A new factor only appears after a fresh harvest step; between two steps (for example the machine stops cutting for a moment) the last value stays. Two passes on the same field can get different factors if the map differs in the two places.

**How it becomes yield:**

- **Yield = PF multiplier × min(P factor, K factor) × OM factor**, every factor at most 1.
- P and K follow the **law of the minimum**: the scarcer one limits yield and the two shortages do not multiply (P 0.95 and K 0.95 give 0.95, not 0.90). OM is not a limiting nutrient (soil structure, water), so it multiplies.
- The mod never raises yield above the PF value.

**Yield scale (removal follows the yield):**

1. The mod divides the PF yield multiplier of the harvest step by `yieldReference` (default 1.5; the PF multiplier the removal numbers are meant for). The PF multiplier already contains nitrogen, pH, weeds, tillage and the mod's own factor.
2. The result is **clamped to 0.3 – 2.0** and **rounded to steps of 0.1**.
3. P and K removal is proportional to this scale: half at a poor yield (scale 0.5), double at the upper cap (2.0).
4. **OM follows only half** (`yieldScaling` 0.5): the mass of crop residue depends only partly on yield.
5. `yieldReference="0"` switches it off: removal is fixed per harvest. If PF's multiplier is not available on a rare call path, the scale is 1.

**Mowing and forage harvesting.** When a forage harvester or a mower works, the mod treats it as a whole-crop harvest: for crops that have a `forageRemoval` value (the cereals) both the crop and the straw leave the field, and there is no straw credit. Grass, alfalfa and clover values are per cut.

## Soil pH

- **At harvest** the mod reads the pH from the PF pH map **at the machine's position** (combine, mower). It needs **no soil sampling**: the soil has a pH whether or not you have uncovered it.
- **In the field info box** it uses the pH of the pixel under the cursor.
- pH changes the phosphorus target: the target is divided by the availability share for that pH. The "(pH-adjusted)" note appears in the field info only when the availability is below 0.97. Numbers and examples are on the [Phosphorus](EN-02-Phosphorus) page.
- The adjusted target is capped at the map maximum minus one step (P: 750 kg/ha), so a fully fertilised field can always reach a yield factor of 1.0. This rule applies the same way to the yield factor, the field info box and the automatic rate.

## Field info box and soil sampling

![Screenshot coming soon: Field info box showing a P, K and OM line in green, yellow and red (the same field at three values set with vtszNutrientSet)](images/placeholder-technical-fieldinfo-colours.svg)

- The colour and text of the field info line depend on the **yield factor**, not on the raw number:

| Yield factor | Colour | Text |
|---|---|---|
| 0.99 or more | green | – |
| 0.90 to 0.99 | yellow | "low" |
| below 0.90 | red, with a warning sign | "very low" |

- In colour-blind mode the mod uses its own colours.
- The P and K lines read `value / target`. The OM line shows the **distance from the target** (`%+.2f %`, for example −0.32 %). If there is no crop or soil type under the cursor, the line shows only the current value.
- **Unsampled (uncovered) soil is only hidden in the interface**: the field info box, the map and the automatic rate see nothing of it. Application, harvest and the yield factor always use the **real value**, sampled or not.
- The mod does not write its own yield data into the PF field info box (PF handles only nitrogen data there). The factor still reaches the "expected yield" line of the info box; that line has not been checked in game yet.

## Minimap

![Screenshot coming soon: Minimap with the potassium layer shown while a Potassium chloride 60 MOP spreader works on a field, plus the Minimap layer message](images/placeholder-technical-minimap-layer.svg)

- While spreading, the minimap switches to the layer of the nutrient the product contains most of. For organic fertilisers (manure, slurry, digestate) the default is nitrogen. `Left Alt + .` pages through Auto, N, P, K, OM. Changing the product resets it to Auto.
- The layer is chosen by the **first sprayer in the controlled vehicle chain that holds a product**, **on a field**. After paging, a "Minimap layer: …" message shows for 3 seconds.
- While you spread, the minimap keeps the mod's layer instead of flickering back to PF's N or pH layer. The layers are released when you leave the field or detach the sprayer.
- This is client side: the minimap and the HUD work on your own machine.
- Status: the layer follows the product (tested in game while spreading slurry). The rest of the minimap behaviour, including the known issue (when spreading NPK 8-24-24 or Yeast vinasse the map should not switch back and forth between N and another layer), have not been run yet.

## Monthly processes: decomposition, leaching, nitrogen release

These run **once per game period (month)**, at the period change, **on the server only**. Clients see the result in the synced map. Period 1 is March (northern hemisphere).

| Process | Map | What it does |
|---|---|---|
| Decomposition (mineralisation) | OM | Removes a yearly fraction of the soil type target, with seasonal weights: almost nothing in winter, most in midsummer. |
| Leaching | K | Only the content **above the soil type target** leaches, per soil type (kg K₂O/ha/year), more in wet months. A field short of potassium loses nothing. |
| Nitrogen release | OM → PF N map | Decomposing organic matter adds nitrogen to the PF N map, with the same seasonal pattern. |

- All three use the [random rounding](#random-rounding-why-pixels-differ) rule, so the field average is exact.
- The **nitrogen** is rounded to PF's 5 kg N state steps when it goes into the PF map, and it never pushes past PF's visible maximum. The mod does not touch PF's own nitrogen calculation: it only raises the map pixels, so PF's automatic rate sees the higher level and applies less nitrogen. If the N map size differs from the OM map size, the mod skips this step and writes a warning to the log.
- Decomposition, leaching and nitrogen release are scaled by `balance removalScale`; decomposition is also scaled by the OM `timeScale` (default 6, because about 6 game years pass per real year on the VirtualTSZ server). Nitrogen is counted per game year and is not scaled by `timeScale`.
- Numbers and background are on the [Organic matter](EN-04-Organic-Matter) and [Potassium](EN-03-Potassium) pages.
- Log lines to look for: `OM mineralisation period N: …`, `K leaching period N: …`, `OM nitrogen release into the N map: …`.
- Status: the self-test (`vtszSelfTest mineral`) confirms the calculation of decomposition and nitrogen release. The in-game timing (the log lines, the yearly drop, the growth of the N map) has not been fully tested yet.

## Multiplayer and sync

> [!WARNING]
> **Multiplayer is not tested yet** (see `TESTS.md`). The mod is written to work, but there is no in-game proof. What follows is behaviour read from the code.

- **Calculated on the server:** application, harvest, catch crop incorporation, decomposition, leaching and nitrogen release run on the server only. The product lock map exists only on the server.
- **Map sync:** the P, K and OM maps are sent to clients by PF's own map syncer. A late-joining client should see the same map; this is untested.
- **Sprayer settings:** two of the mod's own messages sync. `VtszSprayerRateEvent` carries the application rate (l/ha) for products without nitrogen. `VtszSprayerAutoEvent` carries the automatic rate on/off state and the base nutrient. For a late joiner they travel with the sprayer's state.
- **Stays on the client:** the HUD and the minimap layer.
- **The rate is not saved:** after saving and loading, a sprayer returns to the product's default rate (deliberate).
- The console commands only exist where a server runs: [Console commands](EN-09-Console-Commands).

## Save files

In the savegame folder (the `.grle` files):

| File | Content |
|---|---|
| `vtsz_pMap.grle` | phosphorus map |
| `vtsz_kMap.grle` | potassium map |
| `vtsz_omMap8.grle` | organic matter map (the `8` is the bit depth) |
| `vtsz_productMap.grle` | last product applied per pixel (5 bit, server only) |

- Any map that is not 5 bit has its bit depth in the file name. If a map's bit depth is changed (a map maker setting), **a new map starts from the starting values** and the old file is ignored. See [For map makers](EN-07-For-Map-Makers).
- If the saved map has a different size from the PF soil map, the mod warns and rebuilds it from the starting values.
- On a new savegame (or when the mod is added to an existing one) the map starts from the starting values, with 4 noise levels per soil type.
- Removing the mod, and damaged or missing files, have not been tested yet.

## See also

- [Console commands](EN-09-Console-Commands)
- [For map makers](EN-07-For-Map-Makers)
- [Organic matter](EN-04-Organic-Matter)
- [Products and application](EN-05-Products-and-Application)
