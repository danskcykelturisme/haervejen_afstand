# Hærvejen – afstand mellem to punkter

Et kortværktøj, der måler afstanden mellem to punkter (A og B) langs Hærvejens ruter:
vandrerute øst, vandrerute vest og cykelrute nord-syd. Siden viser også etapesøjler,
toiletter, drikkevand og shelters langs ruterne.

Live: **https://hv.cykelturisme.dk**

Hele værktøjet er én statisk fil, `index.html`. Rutedata, punkter og kode ligger i
filen, så der er ingen server og ingen database. Kortet bruger Leaflet (fra cdnjs med
SRI-hash) og baggrundskort fra Esri.

## Filer

| Fil | Indhold | På GitHub? |
|---|---|---|
| `index.html` | Selve værktøjet, inkl. indlejrede data | Ja |
| `CNAME` | Det eget domæne til GitHub Pages (`hv.cykelturisme.dk`) | Ja |
| `README.md` | Denne vejledning | Ja |
| `build_routes.py` | Script, der bygger data ind i `index.html` | Nej (kun lokalt) |
| `env/` | Python-miljø til scriptet | Nej |

`.gitignore` er en hvidliste: alt er udelukket undtagen filerne ovenfor, der står
"Ja" ud for. Skal en ny fil med på GitHub, tilføjes den med `!filnavn` i `.gitignore`.

## Opdatere data

`build_routes.py` læser rute-GPX'erne og etapesøjlerne og henter friske punkter fra
OpenStreetMap (Overpass) og GeoFA. Derefter skriver det det hele ind i `index.html`
mellem markørerne `/*ROUTES_START*/`, `/*POIS_START*/` og `/*STAGES_START*/`. Resten af
filen (koden) bliver ikke ændret.

```bash
cd tools/a_to_b_distance
env/bin/python build_routes.py              # ruter + etapesøjler + friske OSM- og GeoFA-punkter
env/bin/python build_routes.py --no-osm     # behold de OSM-punkter, der allerede er i filen
env/bin/python build_routes.py --no-geofa   # behold de GeoFA-punkter, der allerede er i filen
```

Overpass svarer nogle gange med 502/504. Scriptet prøver selv igen, og det er kun et
problem, hvis alle forsøg fejler.

Indstillinger øverst i `build_routes.py`:

- `BASE` / `ROUTES`: hvor rute-GPX'erne ligger, og hvilke navne og farver ruterne har.
- `STAGES_DIR` / `STAGES`: GPX-filerne med etapesøjler (C = cykel, V = vandre).
- `MAX_DIST_M`: hvor langt fra ruten punkterne må ligge, pr. type. Lige nu er det
  500 m for toiletter og drikkevand og 1000 m for shelters.
- `POI_TYPES` / `GEOFA_TYPES`: hvilke OSM-tags og GeoFA-koder der hentes.

Til sidst i kørslen skriver scriptet antal punkter pr. type. Sammenlign med sidste
gang, så du opdager, hvis en kilde mangler.

## Udgive en ny version

Siden ligger på GitHub Pages i repoet `danskcykelturisme/haervejen_afstand`
(branch `main`, roden af repoet). Ændringer er live ca. et minut efter push:

```bash
git add index.html
git commit -m "Opdaterede data"
git push
```

Åbn `index.html` lokalt i en browser og tjek den, før du pusher.

## Domæne og HTTPS

- DNS styres hos Gigahost. `hv.cykelturisme.dk` har en CNAME-post, der peger på
  `danskcykelturisme.github.io`. Den går forud for wildcard-posten
  `*.cykelturisme.dk`.
- GitHub udsteder og fornyer selv HTTPS-certifikatet. "Enforce HTTPS" er slået til
  under repoets **Settings → Pages**.
- Domænet bør være verificeret på organisationen under **Settings → Pages →
  Verified domains**, med en TXT-post hos Gigahost. Det forhindrer, at andre kan
  overtage underdomænet på GitHub.
- Rør ikke ved de andre DNS-poster (MX, TXT/SPF, SRV, autodiscover/msoid). De bruges
  til mail, Outlook og Teams i Microsoft 365.

Tjek status:

```bash
dig +short hv.cykelturisme.dk
gh api repos/danskcykelturisme/haervejen_afstand/pages -q '{status: .status, cname: .cname, cert: .https_certificate.state}'
```

## Licenser og kreditering

- Kortdata vises med kreditering af Esri (baggrundskort), © OpenStreetMap-bidragydere
  (ODbL) og GeoFA / GeoDanmark. Krediteringen vises i kortets hjørne, mens det
  pågældende lag er slået til. Den skal blive stående.
- Esris baggrundskort er gratis til ikke-kommerciel brug. Ændres brugen, så tjek
  vilkårene.

## Opgradere Leaflet

Leaflet indlæses med `integrity`-hash (SRI). Skifter du version, skal hasherne for
CSS og JS opdateres, ellers nægter browseren at indlæse filerne, og kortet bliver tomt.
Hent de nye hashes på cdnjs.com eller beregn dem:

```bash
curl -sL <url> | openssl dgst -sha512 -binary | openssl base64 -A
```
