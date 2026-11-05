🇬🇧 [English version](EN-10-Known-Limitations)

> [!WARNING]
> **Fejlesztés alatt (v0.1, tesztelés).** A mod jelenleg instabil: hibákra és olyan változásokra is számíts, amelyek a mentésben lévő tápanyagtérképeket alaphelyzetbe állíthatják. Olyan mentésen ne használd, amelyet nem szeretnél elveszíteni.

# Ismert korlátok és gyakori kérdések

Ez az oldal azt gyűjti össze, amit a mod nem csinál, ahol a játékszabály eltér a valóságtól, és ami még nyitott. Alatta a gyakori kérdések következnek. A számok becslések (±20–30 %), ahol nincs másképp jelölve. A forrásokat a [Források](HU-11-Forrasok) oldal sorolja fel.

## Ami nincs a modban

- **Foszfor-kimosódás nincs.** A P szint csak kijuttatással és betakarítással változik. A káliumnak van kimosódása, a szerves anyagnak lebomlása.
- **A talajművelés nem gyorsítja a szerves anyag lebomlását.** A takarónövények bedolgozása és mulcsozása viszont szerves anyagot ad.
- **Nincs nitrogénveszteség** (kimosódás, denitrifikáció). A Precision Farming sem modellezi, ezért a fel nem használt nitrogén a térképen marad. A mod a PF nitrogéntérképét csak a lebomló szerves anyag nitrogénjével növeli.
- **Nincs növényenkénti klorid-érzékenység.** A Kálisó 60 menetenkénti mennyiségét egy engedékeny, becsült felső korlát fogja (450 l/ha). Klorid-érzékeny növényeknél (burgonya, zöldségek) a nagyobb igényt érdemes két menetben vagy Patentkalival kiadni.
- **Nincs magyar humusztábla.** A szerves anyag számítása a német VDLUFA humuszmérleg módszerét használja. A magyar trágya- és elvonási táblák (Nitrát kézikönyv, 59/2008 FVM, Műtrágyázási irányelvek) nem voltak elérhetők, ezért német értékekkel dolgozunk.
- **A lucerna nitrogénkötése nincs modellezve.** A PF sem modellezi. A példavetésforgókban a kaszálásonkénti hígtrágya pótolja.
- **Kén és magnézium nincs.** A Patentkali és a szuperfoszfát ként és magnéziumot is hordoz, de a játékban ennek nincs hatása. Új tápanyagtérkép egyelőre nem tervezett.

## Ismert hibák és játékszabályok

- **A térképeknek felső határa van.** A P térkép legfeljebb 775 kg P₂O₅/ha-t, a K térkép 1240 kg K₂O/ha-t tárol, az OM a célérték fölött legfeljebb +2,19 %-pontot. Ami ennél több kerülne a talajba, elvész. Részletek: [Technikai részletek](HU-08-Technikai-reszletek).
- **A nitrogéntérkép 220 kg N/ha-os plafonja játékszabály.** A Szalók térképen a PF nitrogéncélja legfeljebb 220 kg N/ha, több nitrogén nem fér a térképre, ami a szervestrágya-példáknál korlátozza a hasznos mennyiséget (lásd [Vetésforgók](HU-06-Vetesforgok)).
- **Két különböző, nitrogént tartalmazó termék.** A PF nitrogéntérképe a talaj spray típusa szerint zár, a bolti termékek pedig mind ugyanazt a `FERTILIZER` típust használják. A második termék nitrogénje ugyanarra a pixelre művelés nélkül várhatóan nem kerül a PF nitrogéntérképére. A mod saját P, K és OM térképein mindkét termék számít. Ezt szándékosan nem oldottuk meg, mert minden termékhez külön talajtípus a futásteljesítményen sokat rontana. Két menet között a talaj `FERTILIZER` állapotát törölheted a [FS25_FertilizerStateCleaner](https://github.com/borondy/FS25_FertilizerStateCleaner) mod `clearFertilizerState` admin parancsával (lásd [Termékek és kijuttatás](HU-05-Termekek-es-kijuttatas)).
- **Termék felvétele vagy törlése eltolja a termékazonosítókat.** A mentett termékzár a régi azonosítókat tartalmazza, ezért egy menetre tévedhet: egy pixel eggyel több vagy kevesebb kijuttatást kaphat. A mod legfeljebb 31 terméket kezel.
- **A kézi kijuttatási mennyiség nem mentődik.** Mentés és betöltés után a termék alapértékére áll vissza. Ez szándékos.
- **A PF nitrogénje 5 kg N/ha-os lépcsőkben mozog**, ezért az automatikus mennyiség nitrogént tartalmazó terméknél a kívánt értéktől kb. ±16–30 l/ha-ral térhet el (NPK 15-15-15: egy lépcső kb. 32 l/ha, NPK 8-24-24: kb. 60 l/ha).
- **Multiplayer: még nincs végigtesztelve.** A mod terve szerint csak a szerver számol, és a kliensek szinkronban látják a térképet, de a `TESTS.md` szerint ez egyelőre nincs játékban ellenőrizve. A kliensoldali konzolparancs-jogosultság sincs tesztelve.
- **Az egyensúly még nincs átnézve a szerver tapasztalatai alapján.** A számok a szerver gyors időskálájához (`timeScale` 6) vannak hangolva, és változhatnak.
- **A tesztlista egy része még nyitott.** A kijuttatás, a betakarítás és a számítások nagy részét a `vtszSelfTest` igazolja, de sok játékbeli ellenőrzés (például a mentés-betöltés, a mod eltávolítása, a termékek a boltban) még nincs lefuttatva.

## Gyakori kérdések

### Miért esett a hozam, pedig a nitrogén tökéletes?
A hozamot a foszfor, a kálium és a szerves anyag is csökkentheti, ha a célérték alatt vannak. A foszfor és a kálium közül a szűkösebb számít, a szerves anyag ezt még külön szorozza. A mod soha nem ad több hozamot, mint a PF. Nézd meg a mezőinfót és a három réteget: [Foszfor](HU-02-Foszfor), [Kálium](HU-03-Kalium), [Szerves anyag](HU-04-Szerves-anyag).

### Miért „alacsony” a foszfor, ha a szám magasnak tűnik?
Savanyú vagy erősen meszes talajon a növény kevesebb foszfort tud felvenni, ezért a mod a célértéket a pH-hoz igazítja (a mezőinfóban „(pH-hoz igazítva)” megjegyzés jelenik meg). Vályogon pH 5,5-nél például 600 helyett kb. 706 kg/ha kell. Először a pH-t nézd meg. Részletek: [Foszfor](HU-02-Foszfor).

### Miért nem látszik a második termék nitrogénje a nitrogéntérképen?
A PF nitrogéntérképe a talaj spray típusa szerint zár, és a bolti termékek ugyanazt a típust használják. A mod saját P, K és OM térképein viszont mindkét termék számít. Megoldás a két menet közötti állapottörlés: [Termékek és kijuttatás](HU-05-Termekek-es-kijuttatas).

### Miért térnek el a pixelek egyenletes szórás után?
A mod a kis változásokat véletlenszerűen kerekíti egy szintre, a mezőátlag viszont pontos. Emiatt egy talajminta értéke akár 25 kg (P) vagy 40 kg (K) eltérést is mutathat a szomszédos mintától. Részletek: [Technikai részletek](HU-08-Technikai-reszletek).

### Miért fogy ilyen gyorsan a szerves anyag?
A VirtualTSZ szerveren a lebomlás `timeScale` 6-tal szorzódik: vályogon kb. −0,070 %-pont játékévente (a config valós éves értékeket tartalmaz, a `timeScale` 6 pedig minden szervesanyag-változást játékévente 6-szorosára szoroz). A szerveren egy valós év kb. 6 játékév. Ez a VirtualTSZ szerver beállítása. A [Szerves anyag](HU-04-Szerves-anyag) oldal megmutatja, mivel lehet ellensúlyozni.

### Használhatom másik térképen?
Elvileg igen, de más térképen még nem próbáltuk. A térkép méretét a mod a PF talajtérképéből veszi, az ismeretlen terményeket és termékeket kihagyja. A Szalókra hangolt értékeket (célértékek, 3 kaszálás évente) át kell nézni: [Térképkészítőknek](HU-07-Terkepkeszitoknek).

### Tönkreteszi a mentésemet?
Ezt nem ígérhetjük. A mod saját térképfájlokat ír a mentés mappájába (`vtsz_pMap.grle`, `vtsz_kMap.grle`, `vtsz_omMap8.grle`, `vtsz_productMap.grle`), és befolyásolja a hozamot. A mod hozzáadása meglévő mentéshez és az eltávolítása még nincs tesztelve. Egy későbbi verzió a térképeket alaphelyzetbe állíthatja. Biztonsági másolat nélkül ne használd értékes mentésen.

### Miért nem szór semmit az automatikus mennyiség egy nitrogénben gazdag terméknél?
A P/K alapú automatikus mennyiség sosem juttat ki több nitrogént, mint amennyit a PF saját automatája az adott helyen kijuttatna. Ha a nitrogéncél már teljesül, a mennyiség 0-ra esik és a szóró nem szór, akkor sem, ha a P vagy a K hiányzik. Ilyenkor nitrogénmentes vagy P/K-dús terméket használj. Részletek: [Termékek és kijuttatás](HU-05-Termekek-es-kijuttatas).

### Miért áll vissza a kijuttatási mennyiség betöltés után?
A kézi mennyiséget a mod nem menti, ez szándékos. Állítsd be újra a gombokkal (Bal Ctrl + . és Bal Ctrl + ,). Lásd [Termékek és kijuttatás](HU-05-Termekek-es-kijuttatas).

### Hogyan ellenőrzöm, hogy működik a mod?
A [Konzolparancsok](HU-09-Konzolparancsok) oldalon van egy lépésről lépésre ellenőrzés és a `vtszSelfTest` leírása.

---
Lásd még: [Foszfor](HU-02-Foszfor) · [Termékek és kijuttatás](HU-05-Termekek-es-kijuttatas) · [Technikai részletek](HU-08-Technikai-reszletek) · [Források](HU-11-Forrasok)
