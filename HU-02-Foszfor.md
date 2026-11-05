🇬🇧 [English version](EN-02-Phosphorus)

> [!WARNING]
> **Fejlesztés alatt (v0.1, tesztelés).** A mod jelenleg instabil: hibákra és olyan változásokra is számíts, amelyek a mentésben lévő tápanyagtérképeket alaphelyzetbe állíthatják. Olyan mentésen ne használd, amelyet nem szeretnél elveszíteni.

# Foszfor (P₂O₅)

## Egy bekezdésben

A foszfor a talaj egyik fő tápanyaga a nitrogén és a kálium mellett. A mod minden mezőhöz egy foszfortérképet ad, kg P₂O₅/ha értékekkel. Minden betakarítás elvisz belőle, és vissza csak foszfortartalmú műtrágya vagy trágya juttatja. Ha a talaj a célérték alatt van, a hozam csökken. Fölötte nem történik semmi: a foszfor nem mosódik ki, és nem is büntet.

## Mit tesz a hozamoddal

Minden talajtípusnak van **célértéke** (ennél a szintnél a foszfor nem korlátozza a hozamot) és **kezdőértéke** (az új térkép indulása, mezőn belül négy szinttel, mert a talaj nem egyenletes). A foszfor célja minden növényre ugyanaz, mert a kritikus foszforszintek növények között alig térnek el.

| Talajtípus | Célérték (kg P₂O₅/ha) | Kezdőérték (kg P₂O₅/ha) |
|---|--:|--:|
| Agyagos homok | 420 | 325 – 475 |
| Homokos vályog | 500 | 375 – 550 |
| Vályog | 600 | 450 – 675 |
| Iszapos agyag | 460 | 325 – 525 |

A célértékek és a kezdőértékek becslések: magyar AL-P₂O₅ ellátottsági osztályokból számoltuk őket (1 mg/kg AL-kivonat kb. 4 kg/ha), ±20–30 % bizonytalansággal. Forrásaik a [Források](HU-11-Forrasok) oldalon vannak.

A hozamtényező a célértéktől mért különbségből adódik, a köztes értékeket a mod lineárisan számolja:

| Különbség a céltól | Hozamtényező |
|--:|--:|
| 0 vagy fölötte | 1,00 |
| −100 kg | 0,95 |
| −200 kg | 0,87 |
| −300 kg | 0,80 |
| −600 kg és alatta | 0,65 |

A 0,65-ös alsó határ játékegyensúlyi döntés: a hosszú távú, foszfor nélküli kísérletek 20–40 % veszteséget mutatnak, és a szerveren a folyamatok a valóságnál gyorsabban mennek.

**A kulcsszabály:** a foszfor és a kálium közül **a szűkösebb korlátozza a hozamot** (Liebig minimumtörvénye). Ha mindkettő 0,95-ös tényezőt ad, az eredmény 0,95, nem 0,90. A szerves anyag külön szorzó. A mod csak levon a hozamból, ha a talajban valami hiányzik: **soha nem növeli a hozamot** a Precision Farming (PF) saját értéke fölé.

Állapot: a hozamgörbét önteszt (számítási szint) igazolja, játékban még nincs végigmérve.

## Mitől csökken

**Betakarítás.** Minden aratás (kaszálás vágásonként) elvon foszfort. A táblázatok **tipikus hozamra** vonatkoznak, és a mod a tényleges hozamhoz igazítja őket: jobb hozamnál több, gyengénél kevesebb megy el.

| Növény | Elvonás (kg P₂O₅/ha) | Ha a szalmát lehordják |
|---|--:|--:|
| Őszi búza | 64 | +19 |
| Őszi árpa | 56 | +15 |
| Szemes kukorica | 62 | |
| Silókukorica | 65 | |
| Repce | 55 | |
| Napraforgó | 56 | |
| Cukorrépa | 70 | |
| Burgonya | 56 | |
| Lóbab | 44 | |
| Fű (vágásonként) | 22 | |
| Lucerna (vágásonként) | 20 | |

<details>
<summary>Az összes növény elvonása</summary>

A fű, lucerna és here értékei vágásonkénti értékek, 3 vágással évente számolva (ez a VirtualTSZ szerver gyakorlata). Más vágásszámnál az értékeket át kell számolni, lásd [Térképkészítőknek](HU-07-Terkepkeszitoknek).

| Növény | Elvonás (kg P₂O₅/ha) | Szalma lehordva (+) |
|---|--:|--:|
| Őszi búza | 64 | 19 |
| Őszi árpa | 56 | 15 |
| Zab | 44 | 13 |
| Rozs | 48 | 14 |
| Tritikálé | 52 | 16 |
| Tönkölybúza | 40 | 12 |
| Szemes kukorica | 62 | 0 |
| Silókukorica | 65 | 0 |
| Cirok (becslés) | 55 | 0 |
| Zöldrozs | 40 | 0 |
| Rozsos bükköny | 45 | 0 |
| Repce | 55 | 0 |
| Napraforgó | 56 | 0 |
| Cukorrépa | 70 | 0 |
| Burgonya | 56 | 0 |
| Szója | 42 | 0 |
| Borsó | 44 | 0 |
| Takarmányborsó | 44 | 0 |
| Lóbab | 44 | 0 |
| Fű, mezőfű, mezei fű (vágásonként) | 22 | 0 |
| Lucerna, here (vágásonként) | 20 | 0 |
| Minden más növény | 50 | 12 |

</details>

**Lehordott szalma.** A gabonáknál a lehordott (bálázott) szalma extra foszfort visz el, az aprított szalma nem. A repce szalmáját a játékban nem lehet bálázni, az mindig a földön marad.

**Szecskázás és kasza.** A gabona egész növényes betakarítása a szalmát is leviszi, ezért a foszforvesztés a lehordott szalmás aratással egyezik. Ezt játékban még nem ellenőriztük.

**Kimosódás nincs.** A foszfor nem mosódik ki, és nem bomlik le: a szintje csak kijuttatással és betakarítással változik. Ha egy mezőt nem használsz, a foszforszintje nem csökken.

Állapot: a kaszálás és a kombájn elvonása a logban rendben van; a legtöbb növény értékét játékban még nem mértük végig.

## Hogyan javíthatom

A mod a kijuttatott termék literei alapján írja a foszfort a térképre. Ugyanazt a terméket pixelenként egyszer számolja egy menetben (zárolás), amíg talajművelés, vetés vagy aratás fel nem oldja.

| Termék | kg P₂O₅ / 1000 l | Megjegyzés |
|---|--:|---|
| Tripleszuperfoszfát (0-46-0) | 506 | alap mennyiség 230 l/ha ≈ +116 kg/ha |
| MAP (11-52-0) | 499,2 | nitrogént is ad; 200 l/ha ≈ +100 kg/ha |
| NPK (8-24-24) | 252 | |
| Szuperfoszfát (0-18-0) | 189 | 300 l/ha ≈ +57 kg/ha |
| NPK (15-15-15) | 157,5 | |
| Carbolime (cukorgyári mésziszap, a Szalók térkép saját terméke) | 18 | |
| Fermentált | 3,0 | |
| Trágya | 1,75 | |
| Hígtrágya | 1,7 | |
| Élesztővinasz (3-0,5-5) | 3,78 | |

Az alapjáték szilárd műtrágyája (FERTILIZER) alapból csak nitrogént ad, foszfort nem. A Pétisó, Karbamid és Nitrosol szintén csak nitrogén. A termékekről, a mennyiség-billentyűkről és az automatikus mennyiségről a [Termékek és kijuttatás](HU-05-Termekek-es-kijuttatas) oldalon olvashatsz.

Példa: 25 000 l/ha hígtrágya +42 kg P₂O₅/ha. A trágyák foszfortartalma kicsi, ezért foszforhiányt velük nem pótolsz.

Állapot: a termékek P-tartalmát önteszt igazolja; a kijuttatás szabályai (termékenként és menetenként egyszer) játékban működnek. A bolti termékeket játékban még nem próbáltuk ki.

## Hogyan látod

1. **Talajmintavétel.** Mint a PF nitrogén- és pH-rétege, a foszforréteg is rejtett, amíg meg nem mintavételezed a mezőt. Mintavétel nélkül a térkép üres.
2. **Térképréteg.** ESC › Térkép › PF választó › **Foszfor**. A jelmagyarázat piros-sárga-zöld, 300 és 700 kg P₂O₅/ha között (színtévesztő módban a PF saját színei).
3. **Mezőinfó.** A mező fölött állva: `Foszfor (P₂O₅): X kg/ha / <cél>`. A sor színe a hozamtényezőtől függ: 0,99 vagy több zöld, 0,90 és 0,99 között sárga „alacsony”, 0,90 alatt piros „nagyon alacsony”.

![Képernyőkép hamarosan: PF térképmenü, foszfor réteg egy mintavételezett mezőn, jelmagyarázattal](images/placeholder-phosphorus-map-layer.svg)

![Képernyőkép hamarosan: Mezőinfó a foszfor sorral (érték / cél, „alacsony” jelzés)](images/placeholder-phosphorus-fieldinfo.svg)

A mintavételezés, a jelmagyarázat és a mezőinfó sorok játékban ki vannak próbálva. Részletek: [Első lépések](HU-01-Elso-lepesek).

## A foszfor különleges szabályai

### pH és felvehetőség

A foszfor felvehetősége a talaj pH-jától függ. Savanyú talajon az alumínium és a vas köti meg, meszes (pH 7 fölötti) talajon kalcium-foszfát formájában tapad meg. A mod a PF pH-térképéből olvassa a talaj pH-ját, és a célértéket elosztja a pH-hoz tartozó **felvehetőségi aránnyal**: az optimumtól távol ugyanannyi hozamhoz nagyobb foszforkészlet kell.

| pH | 5,0 és alatta | 5,5 | 6,2 – 7,2 | 7,8 | 8,2 és fölötte |
|---|--:|--:|--:|--:|--:|
| Felvehetőség | 70 % | 85 % | 100 % | 90 % | 80 % |

A köztes pH-értékeket a mod lineárisan számolja. **Ezek a százalékok becslések**, nem forrásból átvett adatok; az irány (savanyú és meszes talajon rosszabb) viszont forrásokkal alátámasztott.

Példa: vályogon a cél 600 kg/ha. pH 5,5-nél a hozamhoz 600 / 0,85 = 706 kg/ha kell. A mezőinfó ezt írja: `525 / 706 (pH-hoz igazítva)`. Az „(pH-hoz igazítva)” megjegyzés csak akkor jelenik meg, ha a hatás számottevő (a felvehetőség 97 % alatt van).

![Képernyőkép hamarosan: Mezőinfó savanyú mezőn, foszfor sor „(pH-hoz igazítva)” megjegyzéssel](images/placeholder-phosphorus-ph-adjusted.svg)

**Korlát.** A pH-hoz igazított célt a mod legfeljebb 750 kg/ha-ra vágja le (a térkép maximuma 775 mínusz egy lépés, 25 kg). Enélkül egy nagyon savanyú vályogon a cél 857 kg/ha lenne, amit a térkép nem tud tárolni, és a mező sosem érné el az 1,0-s tényezőt. Így a teljesen feltrágyázott mező mindig elérheti. A korlát pH 5,0-nál a vályogon számít; ugyanitt az igazított cél: agyagos homok 600, homokos vályog 714, iszapos agyag 657, vályog 750.

Aratáskor a mod a gép alatti pixel pH-ját használja, ehhez nem kell talajmintavétel. A PF saját pH-hozamtényezője (a mész hatása) külön marad, a két hatás mérsékelt, hogy ne számoljon kétszer.

Állapot: a pH-szabály számítási szinten ellenőrzött (önteszt), játékban még nem.

> [!TIP]
> Mielőtt a foszfort hibáztatod egy gyenge mezőért, nézd meg a pH-t. Savanyú vagy meszes talajon a mezőinfó nagyobb célt mutat, és ugyanaz a foszforszint kevesebb hozamot ad.

## A térkép felső határa

A foszfortérkép legfeljebb **775 kg P₂O₅/ha** értéket tárol (25 kg-os lépésekben). Ami ennél többet kerülne a talajba, elvész, tehát a határ fölé szórt foszfor pazarlás. Vályogon a célhoz (600) képest 175 kg tartalék van, ez kis feltöltésre elég, de a tartós, nagy túlfeltöltésre nem.

Ez játékszabály. A valóságban a foszfor a talajban marad, és a feltöltő trágyázás szokásos gyakorlat.

## Tippek

- **Először a pH-t és a mintát nézd.** Savanyú talajon a cél magasabb, tehát ugyanahhoz a hozamhoz több foszfor kell.
- **Ha lehordod a szalmát, számolj vele.** Az őszi búza 64 helyett 83 kg P₂O₅-t visz, az árpa 56 helyett 71-et. A példa B vetésforgóban (szalma lehordva, csak műtrágya) a foszfor a P-műtrágyával az évek végén 600 és 634 kg/ha között maradt, a legrosszabb hozamtényező 0,98 és 1,00 között volt (szimuláció, nem játékbeli mérés).
- **Ne építs a határ fölé.** Vályogon 775 felett semmi nem marad meg. Elég a célértéket és az elvonást pótolni.
- **Trágya mellé foszforműtrágya kell.** A trágyák foszfortartalma csekély (1,7–3 kg 1000 literenként), a hiányt tripleszuperfoszfáttal, MAP-pel vagy szuperfoszfáttal pótold.
- **Az automatikus mennyiség segít.** A tripleszuperfoszfát és a szuperfoszfát automatikus mennyisége a térképből számol, lásd [Termékek és kijuttatás](HU-05-Termekek-es-kijuttatas).

Az elvonás számai becslések (±20–30 %), a források a [Források](HU-11-Forrasok) oldalon vannak.

## Lásd még

- [Termékek és kijuttatás](HU-05-Termekek-es-kijuttatas)
- [Vetésforgók](HU-06-Vetesforgok)
- [Kálium](HU-03-Kalium)
- [Technikai részletek](HU-08-Technikai-reszletek)
