# South Africa — OpenStreetMap places and cities

The named places and the cities of **South Africa** (ZA), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 324,791 places in 25 part(s) of this repository
- 9,713 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **38 cities**, **732 towns** and 8,943 smaller settlements, 9,713 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Bloemfontein | city | -29.1164 | 26.2155 |
| Botshabelo | city | -29.2324 | 26.7333 |
| Cape Town | city | -33.9288 | 18.4172 |
| Durban | city | -29.8618 | 31.0099 |
| eMalahleni | city | -25.8762 | 29.2100 |
| George | city | -33.9597 | 22.4587 |
| Gqeberha | city | -33.9619 | 25.6187 |
| Johannesburg | city | -26.2050 | 28.0497 |
| Kimberley | city | -28.7383 | 24.7642 |
| Klerksdorp | city | -26.8625 | 26.6657 |
| Krugersdorp | city | -26.0956 | 27.7756 |
| KuGompo City | city | -33.0192 | 27.8999 |
| Louis Trichardt | city | -23.0383 | 29.9067 |
| Mahikeng | city | -25.8636 | 25.6586 |
| Makhanda | city | -33.3071 | 26.5263 |
| Mbombela | city | -25.4729 | 30.9773 |
| Mokopane | city | -24.1833 | 29.0167 |
| Mthatha | city | -31.5896 | 28.7878 |
| Musina | city | -22.3453 | 30.0268 |
| Newcastle | city | -27.7545 | 29.9326 |
| Paarl | city | -33.7310 | 18.9642 |
| Pietermaritzburg | city | -29.6000 | 30.3789 |
| Polokwane | city | -23.9058 | 29.4614 |
| Potchefstroom | city | -26.7078 | 27.0958 |
| Pretoria | city | -25.7459 | 28.1879 |
| Randburg | city | -26.0916 | 28.0020 |
| Randburg | city | -26.0914 | 28.0021 |
| Richards Bay | city | -28.7708 | 32.0578 |
| Roodepoort | city | -26.1567 | 27.8856 |
| Rustenburg | city | -25.6657 | 27.2415 |
| Sandton | city | -26.1045 | 28.0545 |
| Secunda | city | -26.5161 | 29.2028 |
| Soweto | city | -26.2228 | 27.8900 |
| Thaba Nchu | city | -29.1979 | 26.8322 |
| uMnambithi | city | -28.5580 | 29.7817 |
| Upington | city | -28.4563 | 21.2419 |
| Vereeniging | city | -26.6747 | 27.9261 |
| Welkom | city | -27.9823 | 26.7380 |
| Acornhoek | town | -24.5894 | 31.0819 |
| Addo | town | -33.5221 | 25.7125 |
| Adelaide | town | -32.7060 | 26.2950 |
| Aggeneys | town | -29.2371 | 18.8407 |
| Akasia | town | -25.6556 | 28.0969 |
| Albertinia | town | -34.2052 | 21.5876 |
| Alberton | town | -26.2670 | 28.1221 |
| Alexandria | town | -33.6531 | 26.4094 |
| Alice | town | -32.7884 | 26.8365 |
| Alicedale | town | -33.3156 | 26.0842 |
| Allanridge | town | -27.7548 | 26.6435 |
| Alverton | town | -24.5725 | 30.3758 |
| Amersfoort | town | -27.0083 | 29.8675 |
| Amsterdam | town | -26.6267 | 30.6664 |
| Apara | town | -24.5947 | 30.7631 |
| Ashton | town | -33.8339 | 20.0553 |
| Atlantis | town | -33.5672 | 18.5003 |
| Augrabies | town | -28.6600 | 20.4306 |
| Badplaas | town | -25.9582 | 30.5681 |
| Balfour | town | -26.6587 | 28.5898 |
| Balkfontein | town | -27.4011 | 26.5042 |
| Ballito | town | -29.5439 | 31.2145 |

The other 710 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
