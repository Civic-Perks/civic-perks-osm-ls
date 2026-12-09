# Lesotho — OpenStreetMap places and cities

The named places and the cities of **Lesotho** (LS), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 25,831 places in 2 part(s) of this repository
- 7,302 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **38 towns** and 7,263 smaller settlements, 7,302 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Maseru | city | -29.3101 | 27.4782 |
| Alwynskop | town | -30.3953 | 27.6247 |
| Bela Bela | town | -29.0283 | 28.0245 |
| Bela Bela | town | -29.0252 | 28.0167 |
| Brakfontein | town | -30.2445 | 27.4394 |
| Butha-Buthe | town | -28.7671 | 28.2503 |
| Dilli-Dilli | town | -30.5278 | 27.6708 |
| Ha Lephoi | town | -29.7128 | 28.4261 |
| Ha Maputsoe | town | -28.8869 | 27.8980 |
| Ha Marakabei | town | -29.5434 | 28.1439 |
| Ha Sekake | town | -30.0466 | 28.3597 |
| Hlotse | town | -28.8710 | 28.0432 |
| Lejone | town | -29.1097 | 28.4869 |
| Mafeteng | town | -29.8224 | 27.2388 |
| Mantsonyane | town | -29.5339 | 28.2678 |
| Mapholaneng | town | -29.2070 | 28.8702 |
| Mapoteng | town | -29.1151 | 27.9727 |
| Matsieng | town | -29.6181 | 27.5653 |
| Mohale's Hoek | town | -30.1516 | 27.4770 |
| Mokhotlong | town | -29.2894 | 29.0632 |
| Morija | town | -29.6250 | 27.5143 |
| Mount Moorosi | town | -30.2743 | 27.8731 |
| Mphaki | town | -30.1949 | 28.1427 |
| Mpharane | town | -29.9999 | 27.5751 |
| Old Hoek | town | -30.1065 | 27.4736 |
| Peka | town | -28.9722 | 27.7649 |
| Phamong | town | -30.2434 | 27.8027 |
| Pitseng | town | -29.0005 | 28.2092 |
| Qacha's Nek | town | -30.1133 | 28.6811 |
| Qomoqomong | town | -30.4331 | 27.7471 |
| Quthing | town | -30.4004 | 27.7026 |
| Ramabanta | town | -29.6654 | 27.7945 |
| Roma | town | -29.4505 | 27.7142 |
| Sehlaba-Thebe | town | -29.8831 | 29.0630 |
| Sehong-hong | town | -29.7279 | 28.7692 |
| Semonkong | town | -29.8400 | 28.0511 |
| Seshote | town | -29.2709 | 28.5487 |
| Teyateyaneng | town | -29.1520 | 27.7428 |
| Thaba-Tseka | town | -29.5152 | 28.6036 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
