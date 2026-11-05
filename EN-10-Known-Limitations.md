🇭🇺 [Magyar változat](HU-10-Ismert-korlatok)

> [!WARNING]
> **In development (v0.1, testing).** The mod is unstable: expect bugs, and expect changes that may reset the nutrient maps in your savegame. Do not use it on a savegame you cannot afford to lose.

# Known limitations and FAQ

This page lists what the mod does not do, where a game rule differs from reality, and what is still open. Frequently asked questions follow. Numbers are estimates (±20–30 %) unless marked otherwise. The [Sources](EN-11-Sources) page lists where they come from.

## What is not in the mod

- **No phosphorus leaching.** The P level changes only through application and harvest. Potassium does leach, and organic matter does decompose.
- **Tillage does not speed up organic matter decomposition.** Incorporating or mulching catch crops does add organic matter, though.
- **No nitrogen losses** (leaching, denitrification). Precision Farming does not model them either, so unused nitrogen stays on the map. The mod only adds the nitrogen released by decomposing organic matter to the PF nitrogen map.
- **No per-crop chloride sensitivity.** The amount of Potassium chloride 60 MOP per pass is held by a lenient, estimated cap (450 l/ha). For chloride-sensitive crops (potato, vegetables) split larger needs over two passes or use Patentkali.
- **No Hungarian humus table.** Organic matter uses the German VDLUFA humus balance method. The Hungarian manure and removal tables (Nitrát kézikönyv, 59/2008 FVM, Műtrágyázási irányelvek) were not available, so German values are used.
- **Nitrogen fixation by alfalfa is not modelled.** Precision Farming does not model it either. In the example rotations, slurry after each cut makes up for it.
- **No sulphur or magnesium.** Patentkali and superphosphate carry sulphur and magnesium, but they have no effect in the game. A new nutrient map is not planned for now.

## Known issues and game rules

- **The maps have an upper limit.** The P map stores at most 775 kg P₂O₅/ha, the K map 1240 kg K₂O/ha, and organic matter at most +2.19 percentage points above its target. Anything beyond that is lost. Details: [Technical details](EN-08-Technical-Details).
- **The 220 kg N/ha ceiling of the nitrogen map is a game rule.** On Szalók the PF nitrogen target is at most 220 kg N/ha and more nitrogen does not fit on the map. In the manure examples this limits how much manure is useful (see [Crop rotations](EN-06-Crop-Rotations)).
- **Two different products that contain nitrogen.** The PF nitrogen map locks by the soil's spray type, and all shop products use the same `FERTILIZER` type. The nitrogen of a second product on the same pixel is expected not to reach the PF nitrogen map without tillage in between. On the mod's own P, K and OM maps both products count. We left this unsolved on purpose, because a separate spray type per product would cost a lot of performance. Between two passes you can clear the soil's `FERTILIZER` state with the `clearFertilizerState` admin command of the [FS25_FertilizerStateCleaner](https://github.com/borondy/FS25_FertilizerStateCleaner) mod (see [Products and application](EN-05-Products-and-Application)).
- **Adding or removing a product shifts the product IDs.** The saved product lock holds the old IDs, so one pass may be off: a pixel can receive one application too many or too few. The mod handles at most 31 products.
- **The manual application rate is not saved.** After saving and loading it returns to the product's default. This is intentional.
- **PF handles nitrogen in 5 kg N/ha steps**, so for products that contain nitrogen the automatic rate can be off by about ±16–30 l/ha (NPK 15-15-15: one step is about 32 l/ha, NPK 8-24-24: about 60 l/ha).
- **Multiplayer: not fully tested yet.** By design only the server calculates and clients see the same maps, but according to `TESTS.md` this has not been checked in game yet. Client permissions for console commands are untested too.
- **Balance has not been reviewed with server experience yet.** The numbers are tuned for the server's fast time scale (`timeScale` 6) and may change.
- **Part of the test list is still open.** Application, harvest and the calculations are mostly confirmed by `vtszSelfTest`, but many in-game checks (for example save and load, removing the mod, products in the shop) have not been run yet.

## Frequently asked questions

### Why did my yield drop although nitrogen is perfect?
Phosphorus, potassium and organic matter can each lower yield when they are below target. Of phosphorus and potassium only the scarcer one counts, and organic matter multiplies on top. The mod never gives more yield than Precision Farming. Check the field info box and the three layers: [Phosphorus](EN-02-Phosphorus), [Potassium](EN-03-Potassium), [Organic matter](EN-04-Organic-Matter).

### Why is my phosphorus "low" when the number looks high?
On acid or strongly alkaline soil plants take up less phosphorus, so the mod adjusts the target to the pH (the field info box shows "(pH-adjusted)"). On loam at pH 5.5, for example, you need about 706 kg/ha instead of 600. Check the pH first. Details: [Phosphorus](EN-02-Phosphorus).

### Why does the second product's nitrogen not show on the N map?
The PF nitrogen map locks by the soil's spray type, and all shop products share one. On the mod's own P, K and OM maps both products do count. The workaround is clearing the state between the two passes: [Products and application](EN-05-Products-and-Application).

### Why do pixels differ after an even spread?
The mod rounds small changes randomly to a level, and the field average stays exact. That is why a soil sample can differ from its neighbour by up to 25 kg (P) or 40 kg (K). Details: [Technical details](EN-08-Technical-Details).

### Why does organic matter drop so fast?
On the VirtualTSZ server decomposition is multiplied by `timeScale` 6: about −0.070 percentage points per game year on loam (the config holds real-world annual values, and `timeScale` 6 multiplies every organic matter change per game year by 6). The server runs about 6 game years per real-time year. That is a VirtualTSZ server setting. The [Organic matter](EN-04-Organic-Matter) page shows what offsets it.

### Can I use it on another map?
In principle yes, but we have not tried another map yet. The mod takes the map size from the PF soil map and skips unknown crops and products. Values tuned for Szalók (targets, 3 cuts per year) need a review: [For map makers](EN-07-For-Map-Makers).

### Will it break my savegame?
We cannot promise it will not. The mod writes its own map files into the savegame folder (`vtsz_pMap.grle`, `vtsz_kMap.grle`, `vtsz_omMap8.grle`, `vtsz_productMap.grle`) and affects yield. Adding the mod to an existing savegame and removing it again are not tested yet. A later version may reset the maps. Do not use it on a valuable savegame without a backup.

### Why does the automatic rate spread nothing on a nitrogen-rich product?
The P/K-based automatic rate never applies more nitrogen than PF's own automatic rate would apply at that spot. Once the nitrogen target is met the rate drops to 0 and the spreader stops, even if P or K is missing. Use a nitrogen-free or P/K-rich product instead. Details: [Products and application](EN-05-Products-and-Application).

### Why does the application rate reset after loading?
The mod does not save the manual rate; this is intentional. Set it again with the keys (Left Ctrl + . and Left Ctrl + ,). See [Products and application](EN-05-Products-and-Application).

### How do I check that the mod works?
The [Console commands](EN-09-Console-Commands) page has a step-by-step check and describes `vtszSelfTest`.

---
See also: [Phosphorus](EN-02-Phosphorus) · [Products and application](EN-05-Products-and-Application) · [Technical details](EN-08-Technical-Details) · [Sources](EN-11-Sources)
