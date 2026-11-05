🇬🇧 [English version](Getting-Started)

> [!WARNING]
> **Fejlesztés alatt (v0.1, tesztelés).** A mod jelenleg instabil: hibákra és olyan változásokra is számíts, amelyek a mentésben lévő tápanyagtérképeket alaphelyzetbe állíthatják. Olyan mentésen ne használd, amelyet nem szeretnél elveszíteni.

# Első lépések

Ez az oldal azt mutatja meg, hogyan telepítsd a modot, mi történik az első indításkor, és hogyan olvasd le a foszfor, a kálium és a szerves anyag értékét a saját tábládon.

## Telepítés

1. Töltsd le a modot: {{RELEASES_URL}}
2. Tedd a zip fájlt a játék `mods` mappájába. Ne csomagold ki.
3. Kapcsold be a mentésed mod-listáján a modot **és a két előfeltételét**:
   - Precision Farming DLC (`FS25_precisionFarming`)
   - [TR] Precision Farming Configurator (`FS25_0_TRPFConfigurator`)
4. Dedikált szerveren a zipet a szerverre **és minden kliensre** fel kell tenni, ahogy a Precision Farmingot is.

Más térképen a mod elvileg működik, de nem teszteltük. Lásd: [Térképkészítőknek](HU-Terkepkeszitoknek).

## Az első indítás

A mod három új térképet hoz létre (foszfor, kálium, szerves anyag), a Precision Farming talajtérképének méretében. A kezdőértékeket a talajtípus adja: minden talajtípusnak van egy kis tartománya, és a mező pixelei között ez zajszerűen oszlik el, ezért egy táblán belül is lesznek kicsit jobb és gyengébb foltok.

- **Új mentésen** a három térkép a kezdőértékekből indul.
- **Meglévő mentésen**, amelyben a mod még nem járt, ugyanez történik: a mod nem talál mentett térképet, ezért a kezdőértékekből készíti el őket. A mentésed addigi története (korábbi betakarítások, trágyázás) tehát nem számít bele, a mező úgy indul, mintha most kezdődne a mod.
- **Már használt mentésen** a mod a mentett térképeket tölti be (`vtsz_pMap.grle`, `vtsz_kMap.grle`, `vtsz_omMap8.grle`). A mentés és a betöltés a játékban még **nincs tesztelve** (egyjátékos módban és multiplayerben sem).

Honnan látod, hogy a mod betöltődött? A `log.txt`-ben (a játék felhasználói mappájában) keresd a `[VTSZ-NUT]` sorokat:

```
[VTSZ-NUT] P map 2048 x 2048, 5 bit, step 25, new
```

A sor végén a `new` új térképet jelent, a `loaded from savegame` mentésből betöltöttet. Mindhárom térképnek (P, K, OM) van ilyen sora. Ha nincs `[VTSZ-NUT]` sor, vagy a közelében `Error` áll, a mod nem töltődött be rendesen: nézd meg, hogy a két előfeltétel be van-e kapcsolva.

## Talajmintavétel

A három réteg addig rejtve van, amíg nem veszel talajmintát, ugyanúgy, mint a Precision Farming nitrogén és pH rétege. Vegyél mintát a Precision Farming talajmintavevőjével a tábla azon részein, amelyeket látni akarsz. Mintavétel nélkül a térkép üres.

> [!NOTE]
> A mintavétel csak a **megjelenítést** nyitja fel. A kijuttatás, az aratás és a hozamtényező mindig a valós értékkel számol, akkor is, ha még nem vettél mintát. A mintavétel nélküli mező tehát nem "védett": csak te nem látod, mi van a talajában. A mezőn a mod saját automatikus P/K mennyisége sem ad értéket mintavétel nélkül, ilyenkor a gép a kézzel beállított mennyiséget használja.

## A rétegek olvasása

### A térképmenüben

Nyisd meg az ESC menü Térkép oldalát, és válaszd ki a Precision Farming rétegválasztójában a **Foszfor**, **Kálium** vagy **Szerves anyag** réteget. A három bejegyzés a Vetőmag-mennyiség után áll.

![Képernyőkép hamarosan: PF térképmenü, a Foszfor, Kálium és Szerves anyag bejegyzéssel a réteg-választóban](images/placeholder-getting-started-map-menu.svg)

A színek piros-sárga-zöld átmenetet adnak: piros a kevés, zöld a sok. Színtévesztő módban a játék a Precision Farming saját színtévesztő átmenetét használja. A jelmagyarázat ablaka rétegenként ennyit mutat:

| Réteg | Jelmagyarázat |
|---|---|
| Foszfor | 300 – 700 kg/ha P₂O₅ |
| Kálium | 400 – 1000 kg/ha K₂O |
| Szerves anyag | −1,4 … +0,2 %-pont a céltól (mind a négy talajtípuson játékban még nincs ellenőrizve) |

A **szerves anyag térképe relatív**: nem a százalékot mutatja, hanem azt, hogy a talajtípus célértékétől mennyire vagy távol. A zöld minden talajtípuson azt jelenti, hogy a célnál vagy fölötte vagy, a piros a célnál sokkal alacsonyabb értéket. (A sárga kb. −0,6-nál és a piros kb. −1,2-nél játékban még nincs ellenőrizve.) Részletek: [Szerves anyag](HU-Szerves-anyag).

### A mezőinfóban

Ha mintavételezett mezőn állsz, a mezőinfóban megjelenik három új sor. Példa foszforra:

```
Foszfor (P2O5): 525 kg/ha P2O5 / 706 kg/ha P2O5
```

Az első szám a talaj mostani értéke, a második a célérték, amelyet a mező növénye és talajtípusa ad. Ha a pH miatt a célt a mod megemeli, a sor végén a " (pH-hoz igazítva)" megjegyzés áll (lásd [Foszfor](HU-Foszfor)). A kálium sora ugyanilyen (`Kálium (K2O)`).

A szerves anyagnál nincs "mostani / cél" pár, csak a céltól való távolság: például `Szerves anyag (a céltól): −0,32 %`.

A sor színe és az utána álló szöveg a **hozamtényezőt** mutatja, vagyis azt, hogy ez a tápanyag mennyire fogja vissza a termést:

| Szín | Hozamtényező | Szöveg |
|---|---|---|
| Zöld (színtévesztő módban kék) | 0,99 vagy több | nincs |
| Sárga | 0,90 – 0,99 | alacsony |
| Piros (színtévesztő módban narancs) | 0,90 alatt | nagyon alacsony, figyelmeztető jellel |

Ha a kurzor alatt nincs növény vagy talajtípus, a sor csak az aktuális értéket mutatja, célt nem.

![Képernyőkép hamarosan: Mezőinfó egy mintavételezett mezőn: a három tápanyagsor színekkel és az 'alacsony' jelzéssel](images/placeholder-getting-started-fieldinfo.svg)

### Kijuttatás közben

A permetezőn, illetve szórón a HUD mutatja a kijuttatási mennyiséget és azt, mennyi N, P₂O₅ és K₂O kerül ki hektáronként. A minitérkép a gépben lévő termékhez illő réteget mutatja. Mindez a [Termékek és kijuttatás](HU-Termekek-es-kijuttatas) oldalon van leírva.

![Képernyőkép hamarosan: Permetező HUD a kijuttatási mennyiséggel és az N / P2O5 / K2O sorral](images/placeholder-getting-started-hud.svg)

## Az első szezonod

1. **Végezz talajmintavételt** a táblán, és nézd meg mindhárom réteget a térképmenüben.
2. **Olvasd le a mezőinfót** a tábla közepén: melyik sor sárga vagy piros? A hozamot a foszfor és a kálium közül a szűkösebb korlátozza, a szerves anyag ezen felül külön szorzó.
3. **Válassz terméket.** Foszforhiányra foszfortartalmú, káliumhiányra káliumtartalmú műtrágya kell. A szerves anyagot műtrágya nem emeli, ahhoz trágya, szalma, pillangós vagy takarónövény kell. A termékeket a [Termékek és kijuttatás](HU-Termekek-es-kijuttatas) oldal sorolja fel.
4. **Használd az automatikus mennyiséget.** A mod a P és K termékekhez saját automatikus kijuttatási mennyiséget ad (a Precision Farming sajátja csak a nitrogént kezeli).
5. **Takarítsd be a termést**, és nézd meg, mennyit vitt el a növény. A betakarítás csökkenti a foszfort és a káliumot, a szerves anyagot is.
6. **A következő szezonban mintázz újra**, és hasonlítsd össze az értékeket az előzővel. Így látod, a pótlásod elég volt-e.

A mod a hozamot csak lefelé módosítja: soha nem növeli a Precision Farming által adott érték fölé.

## Lásd még

- [Foszfor](HU-Foszfor), [Kálium](HU-Kalium) és [Szerves anyag](HU-Szerves-anyag)
- [Termékek és kijuttatás](HU-Termekek-es-kijuttatas)
- [Ismert korlátok](HU-Ismert-korlatok)
