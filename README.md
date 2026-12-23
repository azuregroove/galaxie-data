# galaxie-data

Datové dlaždice pro interaktivní 3D mapu Mléčné dráhy **Galaxie**:
https://azuregroove.github.io/galaxie/ (kód: https://github.com/azuregroove/galaxie).

Repo obsahuje jen vygenerovaná data, servírovaná přes GitHub Pages. Historie se při každé aktualizaci přepíše
jedním commitem, takže repo drží vždy jen aktuální verzi. Data nejsou určena k ruční úpravě, generují je skripty
`pipeline/gaia500.py` a `pipeline/desi_dr1.py` v hlavním repu a publikuje `pipeline/publikovat_data.py`.

## `gaia500/` – hvězdy 100–500 pc z Gaia DR4

- **Zdroj:** ESA, mise Gaia, Gaia DR4 (vydána 2. 12. 2026), tabulka `gaia_source`; hromadné soubory ESA
  (https://cdn.gea.esac.esa.int/Gaia/gdr4/GaiaSource/), staženo 23. 12. 2026.
- **Výběr:** `parallax > 2 mas` a `parallax_over_error > 10`, bez hvězd do 100 pc (paralaxa nad 10 mas; ty má mapa ve vlastní
  vrstvě). Vzdálenost = 1 / paralaxa.
- **Filtr falešných paralax:** zdroje s příznakem `unreliable_astrometry` a z hustých polí (`gaia_source_environment`) jsou jen
  tehdy, když je potvrzuje Gaia DR3 (stejné číslo, shodná paralaxa). Vyřazeno 5 422 948 zdrojů, ponecháno 197 204. Verze z 6. 12. 2026
  filtr neměla a z jejích 19 988 087 hvězd bylo asi 1,4 mil. falešných.
- **Rozsah:** 16 163 903 hvězd, octree 2 458 uzlů, hloubka 5; body 119,0 MB, karty 99,2 MB, celkem 218 MB.

### Formát

| Soubor | Obsah |
|---|---|
| `index.json` | metadata a seznam uzlů `[klíč, počet]`; klíč `r` = kořen, každá další číslice 0–7 = oktant (bit 0: x ≥ střed, bit 1: y ≥ střed, bit 2: z ≥ střed) |
| `b/<klíč>.bin.gz` | grafika, po sloupcích: `int16` x, y, z (pc od středu uzlu × 32767 / polovina hrany), `uint8` G × 10, `uint8` (BP−RP + 1) × 40; chybějící hodnota `uint8` = 255; řazeno od nejsvítivější |
| `i/<klíč>.bin.gz` | údaje karty ve stejném pořadí: `uint32` id_lo, id_hi (Gaia DR4 `source_id`) |

Souřadnice jsou galaktické kartézské kolem Slunce v krychli ±512 pc: x ke galaktickému centru, y ke l = 90°,
z k severnímu galaktickému pólu.

## `desi/` – výseče přehlídky DESI DR1

- **Zdroj:** DESI Data Release 1 (DESI Collaboration 2025, arXiv:2503.14745; AJ 171, 285), https://data.desi.lbl.gov/:
  katalogy LSS v1.5 „clustering“ BGS_ANY, LRG, ELG_LOPnotqso (sever i jih) a katalog kvasarů
  `QSO_cat_iron_cumulative_v0` (ZWARN = 0, SPECTYPE = QSO).
- **Úpravy:** vzdálenost z rudého posuvu jako souřadnicová vzdálenost v kosmologii Planck 2018 (astropy `Planck18`),
  bez oprav na vlastní pohyby; polohy kvantované na 0,8 mil. ly; „mlha“ z přehustoty – vizualizace, ne měření.
- **Rozsah:** 10,03 mil. galaxií a 1,50 mil. kvasarů (z do 6,1), 115 MB.

### Formát

| Soubor | Obsah |
|---|---|
| `desi.json` | metadata: `bin` (název souboru, nebo seznam částí, které se spojí za sebou), `n`, `skala_mly`, posuny a délky polí `pos`, `tri`, `fog`, `z`, `delta`, počty podle typu, kosmologie |
| `desi-N.bin` | jeden binární blob rozdělený po 90 MB (limit GitHubu 100 MB na soubor): `int16` x, y, z × 3 (`skala_mly` mil. ly na jednotku, od Slunce v galaktických osách), `uint8` typ, `uint8` mlha, `uint16` z × 1000, mřížka přehustoty |

## Licence a citace

### DESI DR1
Data DESI DR1 jsou pod licencí **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**. Odvozená data tady
(výběr, převod rudého posuvu na vzdálenost, kvantizace): azuregroove, 2026, táž licence.

Při použití citujte DESI Collaboration 2025, *Data Release 1 of the Dark Energy Spectroscopic Instrument*, AJ 171, 285
(arXiv:2503.14745) a uveďte:

> This research used data obtained with the Dark Energy Spectroscopic Instrument (DESI). DESI construction and operations
> is managed by the Lawrence Berkeley National Laboratory. (Plné znění: https://data.desi.lbl.gov/doc/acknowledgments/)

### Gaia DR4
Data jsou odvozená z katalogu Gaia a šíří se pod stejnou licencí:
**© ESA/Gaia/DPAC, [CC BY-NC 3.0 IGO](https://creativecommons.org/licenses/by-nc/3.0/igo/)**
(licence dat Gaia podle https://www.cosmos.esa.int/web/gaia-users/license, ověřeno 5. 12. 2026; komerční užití jen
podle podmínek ESA). Úpravy (výběr, převod souřadnic, kvantizace a rozdělení do dlaždic): azuregroove, 2026.

Při použití citujte:

- Gaia Collaboration, Prusti T. et al. 2016, *The Gaia mission*, A&A 595, A1
- Gaia Collaboration, Brown A. G. A. et al. 2026, *Gaia Data Release 4: Content and properties*, arXiv:2612.06191

> This work has made use of data from the European Space Agency (ESA) mission Gaia
> (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium
> (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national
> institutions, in particular the institutions participating in the Gaia Multilateral Agreement.

Licence MIT z hlavního repa se vztahuje jen na kód aplikace, ne na tato data.

---

*English:* Derived tiles of Gaia DR4 stars at 100–500 pc (`gaia500/`, © ESA/Gaia/DPAC, CC BY-NC 3.0 IGO; please cite
Gaia Collaboration, Prusti et al. 2016, A&A 595, A1 and Gaia Collaboration, Brown et al. 2026, arXiv:2612.06191) and a derived point cloud of DESI DR1 galaxies and quasars
(`desi/`, CC BY 4.0; please cite DESI Collaboration 2025, AJ 171, 285 and acknowledge DESI) for the Galaxie 3D map.
Derived by azuregroove (selection, coordinate transforms, quantisation, tiling).
