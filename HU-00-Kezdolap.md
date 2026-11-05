🇬🇧 [English version](Home)

> [!WARNING]
> **Fejlesztés alatt (v0.1, tesztelés).** A mod jelenleg instabil: hibákra és olyan változásokra is számíts, amelyek a mentésben lévő tápanyagtérképeket alaphelyzetbe állíthatják. Olyan mentésen ne használd, amelyet nem szeretnél elveszíteni.

> [!NOTE]
> **Mesterséges intelligencia.** A mod elkészítése és ez a dokumentáció is jelentős részben mesterséges intelligencia (Claude) bevonásával készült. A számok agronómiai becslések; hibák előfordulhatnak, ezért ellenőrizd őket, és jelezd, ha eltérést találsz.

# VirtualTSZ Precision Farming Extension

A Precision Farming a nitrogént és a pH-t követi. Ez a mod a talaj hiányzó részét teszi hozzá: a foszfort, a káliumot és a szerves anyagot.

## Miért készült?

A VirtualTSZ szerveren (Szalók térkép) elég reálisan játszunk. A tehenészetünk évente kétszer ugyanazokról a táblákról takarít be szerves anyagban gazdag növényt, silót. A Precision Farmingban ezt semmi nem büntette: a talaj nem lett szegényebb, akármennyi biomassza ment le a földről. A valóságban ez nem így van: a siló a növény nagy részét elviszi, és vele együtt távozik a foszfor, a kálium és a humusz is. Ezért megépítettük a hiányzó részt. Valós agronómiai adatokból dolgoztunk (német VDLUFA humuszmérleg, bajor LfL táblák, magyar talajadatok), a játékhoz egyszerűsítve.

## A szerves anyag egy tehenészeti forgóban

<img src="images/om-rotation-d-hu.svg" width="800" alt="Szerves anyag (%) 6 játékéven át egy tehenészeti silóforgóban vályogon: 3,25 %-ról 2,84 %-ra csökken.">

Ez a [Vetésforgók](HU-06-Vetesforgok) oldal D forgója (tehenészet, silókukorica kétszer, minden silókukorica után trágya), a mod saját konfigurációjával szimulálva. A szerves anyag a trágyázás ellenére csökken, mert a nitrogén korlátozza, mennyi trágyát lehet kiszórni. Hogyan fordíthatod meg a folyamatot, azt a [Szerves anyag](HU-04-Szerves-anyag) oldalon és az E forgó lucernás szünetében láthatod. Ez szimuláció tipikus hozamokkal, nem játékbeli mérés.

## A három újdonság

Mindhárom réteget talajmintavétellel fedheted fel, megjelenik a Precision Farming térképmenüjében és a mezőinfóban, és beleszámít a hozamba. A mod soha nem növeli a hozamot a Precision Farming által adott érték fölé: csak levon belőle, ha a talajból valami hiányzik.

### Foszfor (P₂O₅)

Minden betakarítás elviszi, vissza csak műtrágyával és trágyával kerül. A talaj pH-ja dönti el, mennyit tud belőle felvenni a növény. A célérték alatt csökken a hozam.

![Képernyőkép hamarosan: PF térképmenü, foszfor réteg egy mintavételezett mezőn (jelmagyarázattal)](images/placeholder-home-phosphorus.svg)

Részletek: [Foszfor](HU-02-Foszfor)

### Kálium (K₂O)

Az elvonás a növényt követi: a siló, a burgonya és a cukorrépa sokat visz, a gabona keveset. Minden növénynek saját célértéke van. A talajtípus célértéke fölött a kálium lassan kimosódik, főleg a könnyű talajokon.

![Képernyőkép hamarosan: PF térképmenü, kálium réteg egy mintavételezett mezőn (jelmagyarázattal)](images/placeholder-home-potassium.svg)

Részletek: [Kálium](HU-03-Kalium)

### Szerves anyag (OM)

Minden hónapban lebomlik, nyáron a leggyorsabban, és nitrogént ad a Precision Farming nitrogéntérképének. Az egész növényes betakarítás és a lehordott szalma csökkenti, az aprított szalma, a trágya, a pillangósok, a lucerna és a takarónövények növelik. Az alacsony szerves anyag csökkenti a hozamot.

![Képernyőkép hamarosan: Mezőinfó a szerves anyag sorral, mellette az OM réteg](images/placeholder-home-om.svg)

Részletek: [Szerves anyag](HU-04-Szerves-anyag)

## A modban még

- 11 bolti termék realisztikus NPK-tartalommal: [Termékek és kijuttatás](HU-05-Termekek-es-kijuttatas)
- Automatikus kijuttatási mennyiség foszforra és káliumra (a Precision Farming saját automatája csak a nitrogént kezeli).
- HUD, amely a kijuttatott N, P₂O₅ és K₂O mennyiséget mutatja hektáronként.
- Minitérkép-réteg, amely követi a permetezőben lévő terméket.
- Játékbeli súgóoldal minden növény tápanyagigényével.
- Öt kidolgozott példa vetésforgó: [Vetésforgók](HU-06-Vetesforgok)

## A VirtualTSZ közösségnek készült

A mod a VirtualTSZ közösség játékmenetére készült a Szalók térképen, itt teszteljük és itt hangoljuk. A szerver-specifikus szabályokat az oldalakon külön jelöljük.

[![YouTube](https://img.shields.io/badge/YouTube-VirtualTSZ-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@VirtualTSZ-f3g)

## Más térképek

Elvileg bármely térképen működik, amely megfelel a követelményeknek. A térképkészítők a `map.xml`-ben felülírhatják a célértékeket, a kezdőértékeket, a növények elvonását és a termékeket; a csak Szalók-specifikus termékeket más térképen a mod kihagyja. Más térképen **nem teszteltük**. Lásd: [Térképkészítőknek](HU-07-Terkepkeszitoknek).

## Követelmények

| Mire van szükség | Megjegyzés |
|---|---|
| Precision Farming DLC (`FS25_precisionFarming`) | |
| [TR] Precision Farming Configurator (`FS25_0_TRPFConfigurator`) | 2048 × 2048-as térképek |

Dedikált szerveren a modot a szerverre és minden kliensre fel kell tenni.

## Letöltés és állapot

Letöltés (GitHub kiadások): {{RELEASES_URL}}

Mi működik, és mi nem:
- **Játékban, egyjátékos módban kipróbálva:** a mod betöltődik, a három réteg megjelenik a PF térképválasztóban, a talajmintavétel és a jelmagyarázat, a mezőinfó sorok, a konzolparancsok, a kijuttatás szabályai (termékenként és menetenként egyszer), a takarónövények mulcsozása, valamint hígtrágyával a terméket követő minitérkép-réteg és a HUD „auto N" sora. A takarónövények bedolgozása ekével, ekeszárral, tárcsával, kultivátorral vagy direktvetéssel kódból olvasott, játékban nem tesztelt.
- **Számítási szinten ellenőrizve (önteszt), játékban még nem:** a termékek tápanyagtartalma, a hozamtényezők, a lebomlás, a nitrogén-felszabadulás.
- **Még nincs tesztelve:** multiplayer és dedikált szerver, mentés és betöltés, a bolti termékek, a mennyiségi billentyűk, a HUD és a minitérkép többi része (csak a terméket követő minitérkép-réteget és az auto N sort próbáltuk ki, hígtrágyával).

A teljes lista és a korlátok: [Ismert korlátok](HU-10-Ismert-korlatok). Hibát itt jelezhetsz: {{REPO_URL}}/issues

## Innen indulj

- [Első lépések](HU-01-Elso-lepesek)
- [Szerves anyag](HU-04-Szerves-anyag)
- [Vetésforgók](HU-06-Vetesforgok)
