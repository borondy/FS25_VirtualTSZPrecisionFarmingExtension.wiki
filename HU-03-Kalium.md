🇬🇧 [English version](EN-03-Potassium)

> [!WARNING]
> **Fejlesztés alatt (v0.1, tesztelés).** A mod jelenleg instabil: hibákra és olyan változásokra is számíts, amelyek a mentésben lévő tápanyagtérképeket alaphelyzetbe állíthatják. Olyan mentésen ne használd, amelyet nem szeretnél elveszíteni.

# Kálium (K₂O)

## Dióhéjban

A kálium a nagy tömegű, zöld növények tápanyaga: a siló, a cukorrépa és a burgonya sokat visz el belőle, a gabona keveset. A mod egy külön K₂O térképet vezet a mezőidről (kg K₂O/ha). Minden aratás levon belőle, a trágya és a kálitartalmú műtrágya visszaadja, és a cél fölötti rész lassan kimosódik. Ha a talaj kevés káliumot tartalmaz az adott növényhez, a hozam csökken. Ezért érdemes a térképet nézni: a silókukorica után a kálium fogy a leggyorsabban.

## Mit tesz a hozamoddal

A hozamot a mod csak levonja, ha a talaj kevés: a Precision Farming (PF) saját hozama fölé soha nem visz. A foszfor és a kálium közül a **szűkösebb** számít (Liebig minimum-törvénye): ha mindkettő 0,95-ös tényezőt adna, az eredmény 0,95, nem 0,90. A szerves anyag külön szorzó (lásd [Szerves anyag](HU-04-Szerves-anyag)).

### Célértékek talajtípusonként

A táblázat a talajtípus **alapcélját** és a kezdőértékek tartományát mutatja (kg K₂O/ha). Új mentésnél a mezőn belül négy zajérték szerint szór a kezdőérték.

| Talajtípus | K₂O cél | Kezdőérték |
|---|--:|---|
| Agyagos homok | 500 | 360 – 560 |
| Homokos vályog | 700 | 520 – 800 |
| Vályog | 740 | 560 – 840 |
| Iszapos agyag | 820 | 640 – 920 |

### A cél növényfüggő

A K-igényes növénynek magasabb talajszint kell, mint a gabonának. A mod ezért a talajtípus céljához hozzáadja **az adott növény K-elvonásának felét**. Néhány példa (kg K₂O/ha):

| Növény | Agyagos homok | Homokos vályog | Vályog | Iszapos agyag |
|---|--:|--:|--:|--:|
| (talajtípus alapcél) | 500 | 700 | 740 | 820 |
| Őszi búza | 522 | 722 | 762 | 842 |
| Repce | 515 | 715 | 755 | 835 |
| Cukorrépa | ≈ 588 | ≈ 788 | ≈ 828 | ≈ 908 |
| Silókukorica | 595 | 795 | 835 | 915 |
| Burgonya | 620 | 820 | 860 | 940 |

A hozamszámítás ezt a növényhez tartozó célt használja: ugyanaz a K-szint a búzának elég lehet, a burgonyának már kevés.

### A hozamtényező

A tényező a tényleges K és a növény célja közti különbségtől függ. A közbenső értékeket a mod lineárisan számolja.

| Különbség a céltól | Hozamtényező |
|---|--:|
| −600 kg vagy kevesebb | 0,65 |
| −400 kg | 0,80 |
| −250 kg | 0,88 |
| −100 kg | 0,95 |
| a cél | 1,00 |
| +200 kg | 1,00 |
| +400 kg | 0,97 |
| +600 kg vagy több | 0,95 |

Példa: vályogon silókukorica alatt a cél 835, a térkép 700. A különbség −135 kg, a tényező kb. 0,93.

A cél fölötti enyhe büntetés (a +400 kg-nál 0,97, a +600 kg-nál 0,95) játékegyensúlyi szabály, kis valós alappal (a sok K akadályozza a magnézium felvételét). A mérték becslés, nincs rá mért adat. A tényezők számítás szinten ellenőrzöttek (`vtszSelfTest`), játékban az aratási hozamtényezőt még nem próbáltuk ki.

## Mitől csökken

### Aratás

Az aratás (vagy kaszálás, vágásonként) levonja a K-t, és az elvonás **követi a tényleges hozamot**: a tipikus hozamhoz tartozó értéket a mod a PF hozamszorzójával arányosan skálázza (gyenge hozamnál kevesebb, kiváló hozamnál több megy el). Az alábbi értékek tipikus hozamra vonatkoznak.

| Növény | K₂O elvonás (kg/ha) | + lehordott szalma |
|---|--:|--:|
| Őszi búza | 44 | +90 |
| Őszi árpa | 42 | +120 |
| Kukorica | 55 | |
| Repce | 30 | |
| Napraforgó | 84 | |
| Cukorrépa | 175 | |
| Burgonya | 240 | |
| Silókukorica | 190 | |
| Zöldrozs | 150 | |
| Rozsos bükköny | 155 | |
| Fű (vágásonként) | 87 | |
| Lucerna (vágásonként) | 93 | |

A fű és a lucerna értéke **vágásonként** van megadva, a szerveren évente 3 vágással számolva (az éves elvonás kb. 260–280 kg).

A teljes lista a gabonákkal, a hüvelyesekkel és a többi növénnyel:

<details>
<summary>Összes növény K₂O elvonása (kg/ha, tipikus hozamnál)</summary>

| Növény | K₂O | + szalma |
|---|--:|--:|
| Egyéb (DEFAULT) | 50 | +80 |
| Őszi búza | 44 | +90 |
| Őszi árpa | 42 | +120 |
| Zab | 31 | +62 |
| Rozs | 33 | +67 |
| Tritikálé | 36 | +73 |
| Tönköly | 28 | +56 |
| Kukorica | 55 | |
| Silókukorica | 190 | |
| Cirok (becslés) | 170 | |
| Zöldrozs | 150 | |
| Rozsos bükköny | 155 | |
| Repce | 30 | |
| Napraforgó | 84 | |
| Cukorrépa | 175 | |
| Burgonya | 240 | |
| Szója | 55 | |
| Borsó, takarmányborsó | 40 | |
| Lóbab | 56 | |
| Fű, szántóföldi fű, mezei fű (vágásonként) | 87 | |
| Lucerna (vágásonként) | 93 | |
| Here (vágásonként) | 100 | |

</details>

A források és a pontosság: LfL Bayern Basisdaten (2025), IPNI és Ohio State (szója), Embrapa (cirok), a lucerna és here szénaértékekből számolva. A számok becslések, kb. ±20–30 %.

### Szalma

A gabonánál a "+ lehordott szalma" érték csak akkor vonódik le, ha a szalmát lehordod (nincs aprítás). Ha a kombájn **aprít**, a szalma káliuma a földön marad, vagyis a búzánál 90, az árpánál 120 kg K₂O/ha megspórolható. A szecskázó fejjel vagy kaszával vágott gabonánál a termény és a szalma is lekerül, ott a szalmatag is levonódik.

### Kimosódás

A **talajtípus célja fölötti** K lassan kimosódik, a könnyű talajon többet. Ami a cél alatt van, nem mosódik ki. A veszteség évi értéke (becslés):

| Talajtípus | Évi veszteség (kg K₂O/ha) |
|---|--:|
| Agyagos homok | 40 |
| Homokos vályog | 25 |
| Vályog | 15 |
| Iszapos agyag | 10 |

A veszteség az évszakokon szétosztva jelentkezik, a nedves, hűvös hónapokban (tavasz elején, késő ősszel, télen) több, nyáron (július–augusztus) a legkevesebb. Az évi érték játékévre vonatkozik, a `timeScale` nem szorozza (az csak a szerves anyagra hat). A VirtualTSZ szerveren egy valós évre kb. 6 játékév jut, ezért a talaj valós évenként 6-szor olyan gyorsan veszíti a K-t.

A kimosódás számítása ellenőrzött (`vtszSelfTest`), játékban még nem próbáltuk ki. A P nem mosódik ki.

## Hogyan javíthatom

Az értékek 1000 literenként értendők (K₂O). A kijuttatott mennyiséget a mod a kijuttatott literek alapján számolja.

| Termék | K₂O kg / 1000 l | Megjegyzés |
|---|--:|---|
| Kálisó 60 (0-0-60) | 660 | a legtöbb K, olcsó (játékbeli ár kb. 3,5 / kg K₂O) |
| Patentkali (0-0-30) | 357 | szulfátos, klórmentes |
| NPK (8-24-24) | 252 | P-t is ad |
| NPK (15-15-15) | 157,5 | N-t és P-t is ad |
| Élesztővinasz (3-0,5-5) | 37,8 | melléktermék |
| Hígtrágya | 5,0 | |
| Fermentált (biogáz-iszap) | 5,0 | |
| Trágya | 4,2 | |
| Carbolime (cukorgyári mésziszap, a Szalók saját terméke) | 1,2 | gyakorlatilag nulla |

Az alapjáték szilárd műtrágyája (FERTILIZER) alapból **csak nitrogént** ad, mint a PF-ben. A K-t a mod termékei adják. Ez a térkép `baseFertilizer` beállításával megváltoztatható.

Mennyiségek hektáronként: 25 000 l hígtrágya kb. +125 kg K₂O, 20 000 l trágya kb. +84 kg. A Kálisó alapadagja 230 l/ha (kb. 152 kg K₂O). A többi termék ára, a kijuttatás és az automatikus mennyiség a [Termékek és kijuttatás](HU-05-Termekek-es-kijuttatas) oldalon van.

> [!NOTE]
> A PF saját automatikus mennyisége csak a nitrogént kezeli. A mod a K-ra (és a P-re) is tud automatikus mennyiséget számolni, a [Termékek és kijuttatás](HU-05-Termekek-es-kijuttatas) oldal írja le. A mennyiségváltó billentyűk játékbeli tesztje még hátravan.

## Hogyan látod?

1. **Talajmintavétel.** Mint a PF nitrogén és pH rétege, a K réteg is rejtett, amíg a mezőt le nem mintázod. Mintavétel nélkül a réteg üres.
2. **Térképréteg.** ESC › Térkép › PF választó › **Kálium**. Piros-sárga-zöld jelmagyarázat, 400-tól 1000 kg K₂O/ha-ig.
3. **Mezőinfó.** A mezőn állva: `Kálium (K2O): X kg/ha K2O / cél`, és ha kevés, mellette "alacsony" vagy "nagyon alacsony".

![Képernyőkép hamarosan: PF térképmenü, a kálium réteg egy mintavételezett mezőn (a 400-1000 jelmagyarázattal)](images/placeholder-potassium-map-layer.svg)

![Képernyőkép hamarosan: mezőinfó a Kálium (K2O) sorral](images/placeholder-potassium-fieldinfo.svg)

Játékban (egyjátékos módban) kipróbáltuk: a réteg a PF választóban, a mintavétel, a jelmagyarázat és a mezőinfó sorok. A mezőinfó "várható hozam" sorába kerülő K-hatás ellenőrzése még hátravan.

## Különleges szabályok

### Növényfüggő cél

Lásd fent. Gyakorlatban: silókukorica vagy burgonya előtt nézd meg a növény célját, nem a talajtípusét, mert a hozam ahhoz viszonyítódik. A mod súgója is kiírja (ESC › Súgó › VirtualTSZ tápanyagok › Növények tápanyagigénye; a súgóoldal játékbeli ellenőrzése még hátravan).

### A Kálisó klórtartalma

A Kálisó 60 kálium-klorid, tehát klórt visz a talajba. A klórra érzékeny növények (burgonya, zöldségek) kb. 675 kg Cl/ha-t viselnek el szezononként, a szokásos növények kb. 140 kg Cl/ha-ig nem mutatnak kárt (APNI, K+S). Ezért a mod a Kálisót **legfeljebb 450 l/ha-ig** engedi menetenként (kb. 495 kg termék, 297 kg K₂O, kb. 230 kg klorid). Egyetlen forrás sem ad kemény egyszeri határt, ezért a korlát engedékeny becslés, nem szabály a valóságból. Nagyobb igényt két menetben, vagy Patentkalival (szulfát) adj ki. A mod növényenkénti kloridérzékenységet nem modellez. A korlát az automatikus mennyiségre is érvényes.

## Térképkorlát

A K térkép legfeljebb **1240 kg K₂O/ha**-t tárol. Ami ezen felül kerülne a talajba, elvész, tehát a nagy feltöltés pazarlás: a korlát vályogon 500 kg-ra van a talajtípus céljától, a burgonya célja (860) fölött csak 380 kg a tartalék. Ez játékszabály. A valóságban a feltöltő trágyázás szokásos, és a K nem tűnik el így. A cél fölé szórt K ráadásul lassan kimosódik, és nagyon magas szintnél a hozam is enyhén csökken.

## Tippek

- Silókukorica után számolj: a tipikus szecskázás 190 kg K₂O-t visz el, ez kb. 290 l/ha Kálisó. A hígtrágya csak kb. 125 kg-ot ad vissza 25 000 l/ha-nál.
- Ha a szalmát nem kell lehordani, aprítsd: a búzánál 90, az árpánál 120 kg K₂O/ha marad a földön.
- Könnyű talajon (agyagos homok, homokos vályog) ne építs a cél fölé: ott mosódik ki a legtöbb.
- K-igényes növény (burgonya, cukorrépa, silókukorica) előtt emeld a szintet a növény céljára, nem csak a talajtípuséra.
- Ha a Kálisó 450 l/ha-s korlátja szűk, osszd két menetre, vagy használj Patentkalit.

## Lásd még

- [Termékek és kijuttatás](HU-05-Termekek-es-kijuttatas)
- [Vetésforgók](HU-06-Vetesforgok)
- [Technikai részletek](HU-08-Technikai-reszletek)
- [Foszfor](HU-02-Foszfor)
