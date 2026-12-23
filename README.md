# South Africa — OpenStreetMap places and cities

The named places and the cities of **South Africa** (ZA), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 325,295 places in 25 part(s) of this repository
- 9,721 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 10,608 transport stops and 369 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **38 cities**, **733 towns** and 8,950 smaller settlements, 9,721 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Bloemfontein | city | -29.1164 | 26.2155 |
| Botshabelo | city | -29.2324 | 26.7333 |
| Cape Town | city | -33.9288 | 18.4172 |
| Durban | city | -29.8618 | 31.0099 |
| eMalahleni (Witbank) | city | -25.8762 | 29.2100 |
| George | city | -33.9597 | 22.4587 |
| Gqeberha (Port Elizabeth) | city | -33.9619 | 25.6187 |
| Johannesburg | city | -26.2050 | 28.0497 |
| Kimberley | city | -28.7383 | 24.7642 |
| Klerksdorp | city | -26.8625 | 26.6657 |
| Krugersdorp | city | -26.0956 | 27.7756 |
| KuGompo City (East London) | city | -33.0192 | 27.8999 |
| Louis Trichardt | city | -23.0383 | 29.9067 |
| Mahikeng | city | -25.8636 | 25.6586 |
| Makhanda (Grahamstown) | city | -33.3071 | 26.5263 |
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
| uMnambithi (Ladysmith) | city | -28.5580 | 29.7817 |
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
| Bambanandi | town | -27.2712 | 31.2728 |
| Bangalong | town | -23.4892 | 28.1831 |
| Bapong | town | -25.7108 | 27.6722 |
| Barberton | town | -25.7822 | 31.0475 |
| Barkly West | town | -28.5356 | 24.5199 |
| Beaufort West | town | -32.3536 | 22.5806 |
| Bedford | town | -32.6783 | 26.0883 |
| Beeshoek | town | -28.2923 | 22.9964 |
| Bela-Bela | town | -24.8806 | 28.2905 |
| Bella Vista | town | -33.3283 | 19.3197 |
| Bellville | town | -33.8826 | 18.6308 |
| Benoni | town | -26.1930 | 28.3082 |
| Bergville | town | -28.7311 | 29.3517 |
| Berseba | town | -25.5539 | 27.5314 |
| Bethal | town | -26.4571 | 29.4671 |
| Bethanie | town | -25.5553 | 27.6086 |
| Bethelsdorp | town | -33.8723 | 25.5109 |
| Bethlehem | town | -28.2308 | 28.3089 |
| Bethulie | town | -30.4964 | 25.9750 |
| Betty's Bay | town | -34.3536 | 18.9178 |
| Bhisho | town | -32.8494 | 27.4464 |
| Bholani | town | -32.2006 | 27.9372 |
| Bizana | town | -30.8590 | 29.8533 |
| Bloemhof | town | -27.6461 | 25.6067 |
| Blue Downs | town | -34.0000 | 18.6975 |
| Boesmansriviermond | town | -33.6853 | 26.6553 |
| Boiketlo | town | -24.7269 | 30.9981 |
| Bokisi | town | -23.2005 | 30.1013 |
| Boksburg | town | -26.2125 | 28.2617 |
| Borwa | town | -29.1962 | 27.0313 |
| Boshof | town | -28.5386 | 25.2388 |
| Botha | town | -33.5639 | 19.2583 |
| Bothashoek | town | -24.6111 | 30.2906 |
| Bothaville | town | -27.3889 | 26.6167 |
| Botrivier | town | -34.2268 | 19.2023 |
| Brakpan | town | -26.2353 | 28.3700 |
| Brandvlei | town | -30.4633 | 20.4861 |
| Bredasdorp | town | -34.5331 | 20.0428 |
| Bredasdorp | town | -34.5323 | 20.0473 |
| Brits | town | -25.6297 | 27.7842 |
| Britstown | town | -30.5875 | 23.5040 |
| Broederstroom | town | -25.8025 | 27.8760 |
| Bronkhorstspruit | town | -25.8081 | 28.7414 |
| Bronville | town | -27.9986 | 26.8222 |
| Buffeljagsrivier | town | -34.0444 | 20.5250 |
| Bultfontein | town | -29.1681 | 26.7755 |
| Bultfontein | town | -28.2869 | 26.1506 |
| Bungeni | town | -23.1828 | 30.1744 |
| Burgerregt | town | -22.9945 | 28.9541 |
| Burgersdorp | town | -30.9922 | 26.3247 |
| Burgersfort | town | -24.6736 | 30.3283 |
| Bushbuckridge | town | -24.8336 | 31.0677 |
| Cacadu (Lady Frere) | town | -31.7027 | 27.2335 |
| Cala | town | -31.5226 | 27.6961 |
| Caledon | town | -34.2300 | 19.4283 |
| Calitzdorp | town | -33.5327 | 21.6879 |
| Calvinia | town | -31.4694 | 19.7772 |
| Carletonville | town | -26.3614 | 27.4019 |
| Carnarvon | town | -30.9678 | 22.1333 |
| Carolina | town | -26.0689 | 30.1164 |
| Cedarville | town | -30.3866 | 29.0414 |
| Cederberg | town | -32.5006 | 19.2569 |
| Centurion | town | -25.8364 | 28.1803 |
| Ceres | town | -33.3683 | 19.3092 |
| Chakaskraal | town | -29.4510 | 31.2204 |
| Chaneng | town | -25.4144 | 27.1228 |
| Chatsworth | town | -29.9177 | 30.8937 |
| Chavani | town | -23.1997 | 30.1318 |
| Christiana | town | -27.9136 | 25.1646 |
| Chuenespoort | town | -24.1988 | 29.4788 |
| Citrusdal | town | -32.5894 | 19.0147 |
| Clanwilliam | town | -32.1786 | 18.8910 |
| Clarens | town | -28.5137 | 28.4194 |
| Clermont | town | -29.7928 | 30.9047 |
| Colesberg | town | -30.7211 | 25.0967 |
| Coligny | town | -26.3344 | 26.3213 |
| Cookhouse | town | -32.7441 | 25.8026 |
| Cornelia | town | -27.2361 | 28.8514 |
| Cowville | town | -30.6219 | 27.1223 |
| Cuba | town | -32.3194 | 28.1997 |
| Cullinan | town | -25.6706 | 28.5289 |
| Daggakraal | town | -27.1326 | 29.9758 |
| Damonsville | town | -25.6242 | 27.8475 |
| Daniëlskuil | town | -28.1865 | 23.5522 |
| Dannhauser | town | -28.0142 | 30.0581 |
| Darling | town | -33.3764 | 18.3792 |
| De Aar | town | -30.6506 | 24.0075 |
| De Deur | town | -26.5020 | 27.9321 |
| De Doorns | town | -33.4794 | 19.6708 |
| De Hoek | town | -32.9408 | 18.7592 |
| De Rust | town | -33.4896 | 22.5353 |
| Dealesville | town | -28.6755 | 25.7651 |
| Delareyville | town | -26.6867 | 25.4553 |
| Delmas | town | -26.1461 | 28.6836 |
| Deneysville | town | -26.8900 | 28.0964 |
| Derde Gelid | town | -24.6194 | 30.2142 |
| Despatch | town | -33.7983 | 25.4688 |
| Dewetsdorp | town | -29.5830 | 26.6692 |
| Didimala | town | -24.6269 | 30.7561 |
| Diepkuil | town | -25.4408 | 27.2811 |
| Diepsloot | town | -25.9309 | 28.0106 |
| Dimbaza | town | -32.8353 | 27.2158 |
| Dinga, South Africa | town | -23.0448 | 30.7145 |
| Dinopeng | town | -26.7895 | 23.3483 |
| Dipelaneng | town | -29.5082 | 27.1535 |
| Dipping | town | -24.6581 | 30.8028 |
| Dordrecht | town | -31.3734 | 27.0465 |
| Douglas | town | -29.0550 | 23.7766 |
| Dundee | town | -28.1614 | 30.2350 |
| Durban North | town | -29.7806 | 31.0358 |
| Durbanville | town | -33.8403 | 18.6494 |
| Durbanville | town | -33.8323 | 18.6569 |
| Dutywa | town | -32.0971 | 28.3043 |
| Dwarsberg | town | -24.9340 | 26.6086 |
| Dwarskersbos | town | -32.6958 | 18.2278 |
| Dysselsdorp | town | -33.5736 | 22.4333 |
| Edenburg | town | -29.7347 | 25.9369 |
| Edendale | town | -29.6528 | 30.3147 |
| Edenville | town | -27.5536 | 27.6756 |
| Eersterivier | town | -34.0000 | 18.7217 |
| eGobhoza | town | -25.4250 | 31.1833 |
| eHlau-Hlau | town | -25.3750 | 31.1825 |
| Ekhephini (Barkly East) | town | -30.9683 | 27.5957 |
| Elandsbaai | town | -32.3108 | 18.3450 |
| Elandsrand | town | -25.6119 | 27.8103 |
| Elim | town | -23.1597 | 30.0604 |
| Elsiesriver | town | -33.9308 | 18.5864 |
| eLukwatini | town | -26.0483 | 30.7947 |
| eMakhazeni | town | -25.6875 | 30.0334 |
| eMankayana | town | -25.4150 | 31.1200 |
| eMaXesibeni (Mount Ayliff) | town | -30.8092 | 29.3669 |
| eMbonisweni | town | -25.3083 | 31.1333 |
| eMdlankhomo | town | -25.2750 | 31.2333 |
| Emgwenya (Waterval Boven) | town | -25.6398 | 30.3336 |
| eMjindini | town | -25.7646 | 31.0162 |
| eMondlo | town | -27.9878 | 30.7214 |
| Empangeni | town | -28.7461 | 31.8972 |
| Ennerdale | town | -26.4149 | 27.8463 |
| eNtokozweni (Machadodorp) | town | -25.6676 | 30.2498 |
| Ermelo | town | -26.5201 | 29.9862 |
| Eshowe | town | -28.8892 | 31.4704 |
| Estcourt | town | -29.0103 | 29.8686 |
| Etwatwa | town | -26.1109 | 28.4659 |
| Evander | town | -26.4678 | 29.1114 |
| Evaton | town | -26.5297 | 27.8514 |
| Excelsior | town | -28.9414 | 27.0611 |
| Ezakheni | town | -28.6324 | 29.8877 |
| Fauresmith | town | -29.7485 | 25.3147 |
| Ficksburg | town | -28.8737 | 27.8794 |
| Flagstaff | town | -31.0804 | 29.4944 |
| Forest Hills | town | -29.7589 | 30.8306 |
| Fouriesburg | town | -28.6227 | 28.2109 |
| Franschhoek | town | -33.9092 | 19.1194 |
| Fraserburg | town | -31.9156 | 21.5136 |
| Ga-Boelang | town | -24.5989 | 30.9672 |
| Ga-Kgoroshi | town | -23.7194 | 29.1086 |
| Ga-Lepadima | town | -23.5778 | 29.0050 |
| Ga-Luka | town | -25.5136 | 27.1842 |
| Ga-Mamatlhola | town | -24.2558 | 30.4625 |
| Ga-Mantlhodi | town | -23.4745 | 29.0410 |
| Ga-Masemola | town | -24.5688 | 29.6519 |
| Ga-Mmabasotho | town | -23.6039 | 29.1503 |
| Ga-Mogajane | town | -25.4883 | 27.3639 |
| Ga-Mohoai | town | -23.7167 | 29.0253 |
| Ga-Mokobodi | town | -23.5994 | 29.0147 |
| Ga-Molepo | town | -24.0213 | 29.8100 |
| Ga-Monlala | town | -24.6056 | 30.7708 |
| Ga-Motlhware | town | -27.3116 | 23.3545 |
| Ga-Motodi | town | -24.5553 | 30.3408 |
| Ga-Ramokadi-Kadi | town | -23.6778 | 29.0406 |
| Ga-Ramoshwane | town | -23.6344 | 29.1011 |
| Ga-Rankuwa | town | -25.5885 | 28.0075 |
| Ga-Selolo | town | -23.7464 | 29.0011 |
| Ga-Setshaba | town | -23.7233 | 29.1347 |
| Gansbaai | town | -34.5828 | 19.3522 |
| Ganyesa | town | -26.5892 | 24.1719 |
| Gariep Dam | town | -30.5931 | 25.4925 |
| Garies | town | -30.5612 | 17.9895 |
| Gcuwa (Butterworth) | town | -32.3320 | 28.1445 |
| Genadendal | town | -34.0334 | 19.5584 |
| Germiston | town | -26.2294 | 28.1806 |
| Giyani | town | -23.3153 | 30.7256 |
| Glencoe | town | -28.1739 | 30.1647 |
| Glenmore | town | -31.0133 | 30.2547 |
| Glenmore Beach | town | -31.0083 | 30.2564 |
| Gonubie | town | -32.9436 | 28.0133 |
| Goudini | town | -33.6667 | 19.2583 |
| Graafwater | town | -32.1526 | 18.6048 |
| Grabouw | town | -34.1531 | 19.0139 |
| Graskop | town | -24.9311 | 30.8414 |
| Greylingstad | town | -26.7458 | 28.7477 |
| Greyton | town | -34.0508 | 19.6082 |
| Greytown | town | -29.0606 | 30.5889 |
| Griekwastad | town | -28.8482 | 23.2528 |
| Groblersbrug | town | -23.0011 | 27.9460 |
| Groblersdal | town | -25.1675 | 29.3928 |
| Groblershoop | town | -28.8958 | 21.9833 |
| Grootdrink | town | -28.5636 | 21.7486 |
| Gwaba | town | -32.9089 | 27.2783 |
| Haartbeesfontein | town | -25.4375 | 27.5061 |
| Hanover | town | -31.0675 | 24.4436 |
| Harding | town | -30.5758 | 29.8847 |
| Harmony | town | -28.0806 | 26.8700 |
| Hartbeesfontein | town | -25.4367 | 27.4861 |
| Hartswater | town | -27.7517 | 24.8100 |
| Hazyview | town | -25.0442 | 31.1284 |
| Heidelberg | town | -34.0900 | 20.9586 |
| Heidelberg | town | -26.4972 | 28.3592 |
| Heilbron | town | -27.2864 | 27.9694 |
| Hendrina | town | -26.1583 | 29.7161 |
| Hennenman | town | -27.9738 | 27.0279 |
| Herbertsdale | town | -34.0153 | 21.7617 |
| Hermanus | town | -34.4175 | 19.2361 |
| Hermon | town | -33.4369 | 18.9681 |
| Hertzogville | town | -28.1267 | 25.5053 |
| Hillcrest | town | -29.7756 | 30.7656 |
| Hlohlolwane (Clocolan) | town | -28.9139 | 27.5656 |
| Hluhluwe | town | -28.0175 | 32.2692 |
| Hobhouse | town | -29.5279 | 27.1403 |
| Hoedspruit | town | -24.3530 | 30.9513 |
| Homer | town | -26.6492 | 27.8914 |
| Hoopstad | town | -27.8342 | 25.9126 |
| Hopefield | town | -33.0634 | 18.3498 |
| Hopetown | town | -29.6240 | 24.0830 |
| Hout Bay | town | -34.0431 | 18.3557 |
| Howick | town | -29.4836 | 30.2242 |
| Humansdorp | town | -34.0301 | 24.7701 |
| iBhayi | town | -33.8494 | 25.5465 |
| Ifafi | town | -25.7439 | 27.8983 |
| Imbangi | town | -28.5191 | 30.1902 |
| Inanda | town | -29.7150 | 30.9500 |
| Indwe | town | -31.4678 | 27.3386 |
| Ingwavuma | town | -27.1336 | 31.9967 |
| Irene | town | -25.8684 | 28.2180 |
| Ixopo | town | -30.1535 | 30.0587 |
| Jacobsdal | town | -29.1292 | 24.7742 |
| Jagersfontein | town | -29.7606 | 25.4283 |
| James Calata (Jamestown) | town | -31.1251 | 26.8065 |
| Jan Kempdorp | town | -27.9207 | 24.8359 |
| Jansenville | town | -32.9433 | 24.6708 |
| Jeffreys Bay | town | -34.0511 | 24.9222 |
| Jeppe's Reef | town | -25.7236 | 31.4728 |
| Jericho | town | -25.3403 | 27.8078 |
| Jerusalem | town | -25.1972 | 31.1139 |
| Jimmy Jones, South Africa | town | -23.0379 | 30.6494 |
| Jongensfontein | town | -34.4248 | 21.3418 |
| Joubertina | town | -33.8250 | 23.8578 |
| Jozini | town | -27.4308 | 32.0664 |
| Juno | town | -23.6256 | 29.0300 |
| Kagiso | town | -25.3544 | 27.0786 |
| Kamagugu | town | -25.4556 | 31.0102 |
| KaMaqhekeza | town | -25.6750 | 31.8667 |
| Kamhlushwa | town | -25.6450 | 31.6834 |
| Kamsogwaba | town | -25.3333 | 31.1806 |
| Kanana | town | -24.6636 | 30.8103 |
| Kanyamazane | town | -25.4720 | 31.1785 |
| Kanyamazane | town | -25.4646 | 31.1736 |
| Kariega (Uitenhage) | town | -33.7679 | 25.3978 |
| Kathu | town | -27.6958 | 23.0500 |
| Kempton Park | town | -26.0964 | 28.2336 |
| Kenhardt | town | -29.3493 | 21.1560 |
| Kenton-on-Sea | town | -33.6817 | 26.6745 |
| Keurboomstrand | town | -34.0019 | 23.4572 |
| Kgotsong | town | -27.3760 | 26.6523 |
| Khayelitsha | town | -34.0406 | 18.6674 |
| Khowa (Elliot) | town | -31.3346 | 27.8500 |
| Khuma | town | -26.8507 | 26.8670 |
| Khutsong | town | -24.6167 | 30.7614 |
| Kitty | town | -28.1292 | 26.8297 |
| Klawer | town | -31.7750 | 18.6256 |
| Kleinmond | town | -34.3389 | 19.0253 |
| Kleinpoort | town | -33.3303 | 24.8831 |
| Klipgat | town | -25.4878 | 27.9975 |
| Klipplaat | town | -33.0183 | 24.3416 |
| Kloof | town | -29.7858 | 30.8253 |
| Knysna | town | -34.0357 | 23.0485 |
| Koffiefontein | town | -29.4064 | 25.0042 |
| Kokstad | town | -30.5475 | 29.4244 |
| Komani | town | -31.8959 | 26.8710 |
| Komatipoort | town | -25.4328 | 31.9558 |
| Komga | town | -32.5794 | 27.8933 |
| Kosmos | town | -25.7394 | 27.8509 |
| Koster | town | -25.8594 | 26.8972 |
| Kotzesrus | town | -30.9630 | 17.8342 |
| Kraaifontein | town | -33.8478 | 18.7161 |
| Kraalhoek | town | -24.9179 | 27.0782 |
| Kriel | town | -26.2589 | 29.2628 |
| Kroonstad | town | -27.6533 | 27.2355 |
| Kuilsrivier | town | -33.9269 | 18.6856 |
| Kurland | town | -30.9500 | 23.4958 |
| Kuruman | town | -27.4602 | 23.4348 |
| Kutlwanong | town | -27.8606 | 26.7647 |
| Kwa Noheleni (Nieu-Bethesda) | town | -31.8651 | 24.5537 |
| KwaBhaca (Mount Frere) | town | -30.9003 | 28.9933 |
| KwaDukuza (Stanger) | town | -29.3384 | 31.2881 |
| Kwaggasvlakte | town | -24.5375 | 27.4578 |
| KwaMakhutha | town | -30.0308 | 30.8611 |
| KwaMaqoma (Fort Beaufort) | town | -32.7783 | 26.6306 |
| KwaMashu | town | -29.7414 | 30.9622 |
| KwaMhlanga | town | -25.4262 | 28.7045 |
| KwaNobuhle | town | -33.8080 | 25.3945 |
| KwaNojoli (Somerset East) | town | -32.7179 | 25.5876 |
| Laaste Hoop | town | -23.9827 | 29.6627 |
| Ladismith | town | -33.4922 | 21.2667 |
| Lady Grey | town | -30.7119 | 27.2156 |
| Ladybrand | town | -29.1927 | 27.4576 |
| Laingsburg | town | -33.1950 | 20.8592 |
| Lambert's Bay | town | -32.0934 | 18.3073 |
| Langebaan | town | -33.0907 | 18.0349 |
| Lebotlwane | town | -25.0478 | 27.9303 |
| Lebowakgomo | town | -24.3003 | 29.5411 |
| Ledig | town | -25.3625 | 27.0550 |
| Leeudoringstad | town | -27.2325 | 26.2261 |
| Leeupoort Vakansiedorp | town | -24.9196 | 27.6394 |
| Leisure Bay | town | -31.0247 | 30.2417 |
| Leisure Crest | town | -31.0186 | 30.2461 |
| Lekubu | town | -25.3853 | 26.0908 |
| Lekwadi | town | -25.3783 | 27.0664 |
| Lenasia | town | -26.3195 | 27.8246 |
| Leokaneng | town | -23.5250 | 29.0269 |
| Lepelsfontein | town | -31.0444 | 17.8492 |
| Lephalale | town | -23.6833 | 27.7333 |
| Lesung | town | -25.4882 | 27.3234 |
| Letlhabile | town | -25.4844 | 27.8381 |
| Letlhabile | town | -25.3544 | 27.0411 |
| Letsitele | town | -23.8908 | 30.3865 |
| Lichtenburg | town | -26.1499 | 26.1593 |
| Lime Acres | town | -28.3636 | 23.4704 |
| Lindley | town | -27.8814 | 27.9186 |
| Loeriesfontein | town | -30.9553 | 19.4436 |
| Longaneng | town | -27.6278 | 24.9447 |
| Lonsdale | town | -23.6141 | 29.1603 |
| Louwsburg | town | -27.5772 | 31.2903 |
| Loxton | town | -31.4772 | 22.3497 |
| Luckhoff | town | -29.7500 | 24.7869 |
| Lulekani | town | -23.8652 | 31.0763 |
| Lusikisiki | town | -31.3630 | 29.5730 |
| Lydenburg | town | -25.0994 | 30.4589 |
| Mabotsha | town | -24.5356 | 30.2883 |
| Machadodorp | town | -25.6697 | 30.2514 |
| Madadeni | town | -27.7450 | 30.0386 |
| Madeira | town | -24.2628 | 30.4289 |
| Madibogo | town | -26.3893 | 25.1808 |
| Madidi | town | -25.4467 | 27.9383 |
| Madikwe | town | -25.3553 | 26.5314 |
| Magaliesburg | town | -26.0002 | 27.5478 |
| Magogong | town | -27.6531 | 24.8175 |
| Mahubahuba | town | -24.5806 | 30.3192 |
| Mahudua | town | -24.6061 | 30.7758 |
| Makgaung | town | -24.2900 | 30.4600 |
| Makgori | town | -27.5286 | 24.9533 |
| Makolokwe | town | -25.6253 | 27.6192 |
| Makwassie | town | -27.3142 | 25.9950 |
| Malalane | town | -25.4944 | 31.5094 |
| Malamulele | town | -23.0037 | 30.6985 |
| Malamulele | town | -23.0027 | 30.6947 |
| Maletswai (Aliwal North) | town | -30.6942 | 26.7097 |
| Malmesbury | town | -33.4603 | 18.7236 |
| Maluti | town | -30.2626 | 28.7919 |
| Mamelodi | town | -25.7158 | 28.3808 |
| Manguzi | town | -26.9883 | 32.7560 |
| Mankweng | town | -23.8842 | 29.7194 |
| Manokwane | town | -27.5561 | 24.7986 |
| Manyatseng | town | -29.1663 | 27.4623 |
| Manyii | town | -22.8706 | 29.9423 |
| Mapetla | town | -25.6067 | 27.9522 |
| Marakaneng | town | -30.5890 | 27.0948 |
| Margate | town | -30.8642 | 30.3686 |
| Marikana | town | -25.6879 | 27.4915 |
| Marquard | town | -28.6639 | 27.4303 |
| Marydale | town | -29.4057 | 22.1050 |
| Mashadi | town | -24.7586 | 29.8783 |
| Mashamba | town | -23.2151 | 30.2628 |
| Mashelebeng | town | -24.6347 | 30.7519 |
| Matatiele | town | -30.3417 | 28.8119 |
| Matjiesfontein | town | -33.2319 | 20.5803 |
| Matlakeng | town | -30.2932 | 27.0996 |
| Matlala | town | -23.7400 | 29.0836 |
| Matolong | town | -27.5806 | 24.7539 |
| Matsulu | town | -25.5000 | 31.3337 |
| Mbhokota Village | town | -23.2034 | 30.0956 |
| Mboloko | town | -25.4333 | 27.8511 |
| Mbonisweni | town | -30.6140 | 27.1342 |
| McGregor | town | -33.9488 | 19.8275 |
| Mdantsane | town | -32.9323 | 27.7426 |
| Mdladla | town | -25.5917 | 31.6806 |
| Meerhof | town | -25.7567 | 27.8969 |
| Melkbosstrand | town | -33.7222 | 18.4458 |
| Melkbosstrand | town | -33.7178 | 18.4518 |
| Melkhoutfontein | town | -34.3256 | 21.4372 |
| Melmoth | town | -28.5867 | 31.3981 |
| Melmoth | town | -28.5866 | 31.3981 |
| Melodie | town | -25.7335 | 27.8900 |
| Meloding | town | -28.1406 | 26.8949 |
| Meqheleng | town | -28.9012 | 27.8792 |
| Merriespruit | town | -28.1189 | 26.8428 |
| Merweville | town | -32.6681 | 21.5133 |
| Meyerhof | town | -27.3839 | 26.6022 |
| Meyerton | town | -26.5583 | 28.0197 |
| Mhole | town | -27.5364 | 24.8017 |
| Middelburg | town | -31.5029 | 25.0133 |
| Middelburg | town | -31.4939 | 25.0067 |
| Middelburg | town | -25.7678 | 29.4555 |
| Middeldeel | town | -29.0664 | 26.8375 |
| Midrand | town | -25.9993 | 28.1259 |
| Milnerton | town | -33.8794 | 18.4964 |
| Mitchells Plain | town | -34.0506 | 18.6181 |
| Mkhuhlu | town | -24.9777 | 31.2450 |
| Mmantserre | town | -24.9444 | 27.0961 |
| Modderspruit | town | -25.7250 | 27.6500 |
| Modikwe | town | -25.5242 | 27.5331 |
| Modimolle | town | -24.7011 | 28.4089 |
| Mogalatsana | town | -24.7312 | 29.4327 |
| Mogono | town | -25.4854 | 27.1838 |
| Mogwadi | town | -23.3683 | 29.3247 |
| Mogwase | town | -25.2761 | 27.2158 |
| Moiletswane | town | -25.3814 | 27.9289 |
| Mokhololine | town | -24.6033 | 30.9933 |
| Mokwena | town | -29.1933 | 26.8378 |
| Molelema | town | -27.6558 | 24.9986 |
| Moloro | town | -24.6117 | 30.9808 |
| Molteno | town | -31.3967 | 26.3628 |
| Monnakato | town | -25.3528 | 27.2722 |
| Montagu | town | -33.7870 | 20.1178 |
| Monyekeng | town | -27.8283 | 26.3744 |
| Monywaneng | town | -23.6242 | 29.2486 |
| Mooinooi | town | -25.7469 | 27.5564 |
| Mooirivier | town | -29.2078 | 29.9947 |
| Mookgophong (Naboomspruit) | town | -24.5144 | 28.7163 |
| Moorreesburg | town | -33.1553 | 18.6564 |
| Mopyane | town | -24.9478 | 27.0709 |
| Moremela Village | town | -24.6617 | 30.7986 |
| Moretele | town | -25.1456 | 27.9642 |
| Moria | town | -23.9394 | 29.7892 |
| Morokweng | town | -27.5794 | 24.9378 |
| Morolaneng | town | -24.7533 | 30.9683 |
| Morolaneng | town | -24.7436 | 30.9933 |
| Mossel Bay | town | -34.1832 | 22.1536 |
| Motherwell | town | -33.8008 | 25.5907 |
| Mothibistad | town | -27.4019 | 23.4917 |
| Mothutlung | town | -25.6033 | 27.8975 |
| Motlamogale | town | -24.7033 | 30.9794 |
| Motlatla | town | -29.1994 | 26.8667 |
| Motsheko | town | -25.2153 | 27.9750 |
| Mount Anderson | town | -25.1075 | 30.7663 |
| Mpumalanga | town | -29.8133 | 30.6303 |
| Msauli | town | -26.0093 | 31.0784 |
| Msobomvu | town | -32.3211 | 28.1758 |
| Mtubatuba | town | -28.4157 | 32.1885 |
| Murraysburg | town | -31.9625 | 23.7606 |
| Naas | town | -25.6698 | 31.8554 |
| Naledi | town | -30.6025 | 27.1182 |
| Napier | town | -34.4747 | 19.8981 |
| Napier | town | -34.4731 | 19.8933 |
| Nduli | town | -33.3556 | 19.3456 |
| Ngagane | town | -27.8386 | 29.9981 |
| Ngcobo | town | -31.6750 | 27.9961 |
| Ngqeleni | town | -31.6731 | 29.0351 |
| Ngwathe | town | -27.5508 | 27.6542 |
| Ngwetsintshage | town | -24.6753 | 30.7989 |
| Niekerkshoop | town | -29.3292 | 22.8383 |
| Nieuwoudtville | town | -31.3757 | 19.1126 |
| Nigel | town | -26.4260 | 28.4704 |
| Nkandla | town | -28.6200 | 31.0906 |
| Nofeliti | town | -32.8583 | 27.2994 |
| Nongoma | town | -27.9107 | 31.6480 |
| Northam | town | -24.9575 | 27.2656 |
| Noupoort | town | -31.1800 | 24.9516 |
| Nqanqarhu (Maclear) | town | -31.0662 | 28.3462 |
| Nqutu | town | -28.2167 | 30.6733 |
| Nqweba (Kirkwood) | town | -33.3941 | 25.4440 |
| Ntabozuko (Berlin) | town | -32.8851 | 27.5814 |
| Ntsimekweni | town | -30.6068 | 27.1958 |
| Nxuba (Cradock) | town | -32.1644 | 25.6208 |
| Odendaalsrus | town | -27.8742 | 26.6853 |
| Olympus | town | -23.6294 | 29.0753 |
| Op die Berg | town | -33.0197 | 19.3108 |
| Orania | town | -29.8178 | 24.4119 |
| Orkney | town | -26.9753 | 26.6719 |
| Osizweni | town | -27.7869 | 30.1292 |
| oThongathi | town | -29.5608 | 31.1222 |
| Oudekraalfontein | town | -33.0686 | 18.3394 |
| Oudtshoorn | town | -33.5903 | 22.2042 |
| Paradys | town | -29.0961 | 26.8381 |
| Parow | town | -33.9025 | 18.5869 |
| Parys | town | -26.9044 | 27.4561 |
| Paternoster | town | -32.8074 | 17.8927 |
| Paterson | town | -33.4397 | 25.9728 |
| Paul Roux | town | -28.2958 | 27.9522 |
| Paulpietersburg | town | -27.4231 | 30.8158 |
| Pearston | town | -32.5817 | 25.1378 |
| Peddie | town | -33.1966 | 27.1108 |
| Penge | town | -24.3856 | 30.2853 |
| Petrus Steyn | town | -27.6483 | 28.1308 |
| Petrusville | town | -30.0807 | 24.6588 |
| Petsana | town | -27.8036 | 28.4436 |
| Phakamisa | town | -32.9333 | 27.4535 |
| Phalaborwa | town | -23.9485 | 31.1376 |
| Phathakahle | town | -27.7767 | 26.6549 |
| Phatsima | town | -25.3950 | 27.0114 |
| Philippolis | town | -30.2652 | 25.2739 |
| Philipstown | town | -30.4369 | 24.4719 |
| Phoenix | town | -29.7016 | 31.0072 |
| Phokeng | town | -25.5754 | 27.1565 |
| Pholoholo | town | -27.6375 | 24.9858 |
| Phuthaditjhaba | town | -28.5342 | 28.8163 |
| Pienaar | town | -25.4206 | 31.1803 |
| Piet Retief | town | -27.0067 | 30.8078 |
| Piketberg | town | -32.9042 | 18.7575 |
| Pinetown | town | -29.8143 | 30.8582 |
| Plettenberg Bay | town | -34.0528 | 23.3694 |
| Pofadder | town | -29.1283 | 19.3958 |
| Pongola | town | -27.3776 | 31.6169 |
| Port Alfred | town | -33.5982 | 26.8915 |
| Port Edward | town | -31.0559 | 30.2228 |
| Port Shepstone | town | -30.7428 | 30.4506 |
| Port St Johns | town | -31.6205 | 29.5453 |
| Porterville | town | -33.0141 | 18.9957 |
| Portobello | town | -31.0022 | 30.2614 |
| Postmasburg | town | -28.3267 | 23.0689 |
| Potsdam | town | -32.9290 | 27.6668 |
| Prieska | town | -29.6663 | 22.7444 |
| Prince Albert | town | -33.2226 | 22.0303 |
| Pudimoe | town | -27.4116 | 24.7205 |
| Qonce (King William's Town) | town | -32.8802 | 27.3938 |
| Queensburgh | town | -29.8639 | 30.9147 |
| Ramakgaphola | town | -23.7475 | 29.2342 |
| Ramalapa | town | -23.7158 | 29.0483 |
| Randfontein | town | -26.1736 | 27.6942 |
| Rankin's Pass | town | -24.5299 | 27.9149 |
| Rasimone | town | -25.4628 | 27.1131 |
| Rawsonville | town | -33.6847 | 19.3152 |
| Rayton | town | -25.7401 | 28.5332 |
| Reddersburg | town | -29.6523 | 26.1735 |
| Redelinghuys | town | -32.4789 | 18.5381 |
| Reitz | town | -27.8006 | 28.4275 |
| Reivilo | town | -27.5608 | 24.1919 |
| Rhodes | town | -30.7952 | 27.9645 |
| Richmond | town | -31.4131 | 23.9436 |
| Richmond | town | -29.8733 | 30.2733 |
| Riebeeckstad | town | -27.9272 | 26.8092 |
| Rietbron | town | -32.8998 | 23.1504 |
| Rietfontein | town | -26.7458 | 20.0258 |
| Rietgat | town | -25.3914 | 27.8233 |
| Rietvlei | town | -30.4857 | 29.8331 |
| Riverplaats | town | -23.2224 | 30.0614 |
| Riversdale | town | -34.0949 | 21.2615 |
| Riviersonderend | town | -34.1503 | 19.9144 |
| Robert Sobukwe Town (Graaff-Reinet) | town | -32.2492 | 24.5348 |
| Robertson | town | -33.8036 | 19.8816 |
| Rosebank | town | -26.1429 | 28.0398 |
| Rouxville | town | -30.4184 | 26.8372 |
| Saaiplaas | town | -28.0625 | 26.8664 |
| Sabie | town | -25.0956 | 30.7794 |
| Saldanha | town | -32.9978 | 17.9456 |
| Salt Rock | town | -29.5021 | 31.2371 |
| Salubindza | town | -25.1333 | 31.1417 |
| Sandfontein | town | -25.1842 | 27.2658 |
| Sannieshof | town | -26.5312 | 25.8108 |
| Sasolburg | town | -26.8103 | 27.8214 |
| Schoemansville | town | -25.7294 | 27.8733 |
| Schweizer-Reneke | town | -27.1934 | 25.3320 |
| Scottburgh | town | -30.2860 | 30.7544 |
| Sebokeng | town | -26.5603 | 27.8625 |
| Sedgefield | town | -34.0156 | 22.8028 |
| Segwaelane | town | -25.6611 | 27.6106 |
| Sekgakgapeng | town | -24.1694 | 28.9728 |
| Selosesha | town | -29.1990 | 26.8184 |
| Selosesha | town | -29.1812 | 26.8171 |
| Selosesha 5 | town | -29.1660 | 26.8049 |
| Selosesha-IA | town | -29.1938 | 26.8018 |
| Senekal | town | -28.3309 | 27.6297 |
| Senekal | town | -28.3169 | 27.6225 |
| Senwabarwana | town | -23.2853 | 29.1380 |
| Serosecha | town | -25.3704 | 27.0655 |
| Setumong | town | -23.7481 | 29.0436 |
| Seymour | town | -32.5556 | 26.7661 |
| Shaka's Head | town | -29.4993 | 31.2046 |
| Shaka's Rock | town | -29.5136 | 31.2312 |
| Silwerkrans | town | -25.4950 | 26.6253 |
| Simon's Town | town | -34.1932 | 18.4333 |
| Sir Lowry's Pass | town | -34.1096 | 18.9216 |
| Siyabuswa | town | -25.1133 | 29.0561 |
| Siyanda | town | -32.3167 | 28.1622 |
| Smithfield | town | -30.2172 | 26.5303 |
| Smithfield | town | -30.2131 | 26.5306 |
| SofaSonke | town | -25.4767 | 27.9728 |
| Somerset West | town | -34.0822 | 18.8489 |
| Somerset West | town | -34.0679 | 18.8306 |
| Springbok | town | -29.6661 | 17.8831 |
| Springfontein | town | -30.2625 | 25.7033 |
| Springs | town | -26.2550 | 28.4373 |
| Standerton | town | -26.9433 | 29.2436 |
| Stanford | town | -34.4394 | 19.4545 |
| Steelpoort | town | -24.7316 | 30.2056 |
| Stella | town | -26.5531 | 24.8686 |
| Stellenbosch | town | -33.9344 | 18.8692 |
| Sterkstroom | town | -31.5572 | 26.5533 |
| Steynsrus | town | -27.9514 | 27.5631 |
| Steytlerville | town | -33.3295 | 24.3450 |
| Stilbaai | town | -34.3683 | 21.4111 |
| Stilfontein | town | -26.8430 | 26.7832 |
| Strand | town | -34.1056 | 18.8306 |
| Struisbaai | town | -34.8041 | 20.0541 |
| Strydenburg | town | -29.9443 | 23.6759 |
| Stutterheim | town | -32.5703 | 27.4261 |
| Sun City | town | -25.3438 | 27.0922 |
| Sutherland | town | -32.3939 | 20.6611 |
| Swartruggens | town | -25.6513 | 26.6873 |
| Swellendam | town | -34.0211 | 20.4419 |
| Tabankulu | town | -30.9586 | 29.3023 |
| Tankwa Town | town | -32.5141 | 19.9525 |
| Tarkastad | town | -32.0072 | 26.2606 |
| Taung | town | -23.7111 | 29.0667 |
| Thaba Nchu 10 | town | -29.2208 | 26.8542 |
| Thaba Nchu 16 | town | -29.2369 | 26.8297 |
| Thaba Nchu 19 | town | -29.2245 | 26.8351 |
| Thaba Nchu 21 | town | -29.2154 | 26.8289 |
| Thaba Nchu 22 | town | -29.2315 | 26.8413 |
| Thaba Nchu 6 | town | -29.2205 | 26.8585 |
| Thabazimbi | town | -24.5888 | 27.4118 |
| Thembinkosi | town | -30.0792 | 24.6720 |
| Thembisa | town | -26.0222 | 28.2015 |
| Theunissen | town | -28.4006 | 26.7106 |
| Thohoyandou | town | -22.9676 | 30.4597 |
| Tibanefontein | town | -23.6411 | 29.0133 |
| Tierkloof | town | -32.9094 | 17.9831 |
| Tlaseng | town | -25.4730 | 27.3494 |
| Tlhowe | town | -25.1153 | 27.9114 |
| Tlokoeng (Mount Fletcher) | town | -30.6912 | 28.5061 |
| Tolofiyeni | town | -32.8661 | 27.3314 |
| Tonga | town | -25.6896 | 31.7867 |
| Touws River | town | -33.3378 | 20.0336 |
| Touwsranten | town | -33.9535 | 22.6205 |
| Trompsburg | town | -30.0322 | 25.7825 |
| Tshabalala | town | -25.0778 | 31.1681 |
| Tshepisong | town | -26.1901 | 27.8034 |
| Tshirelang | town | -24.6628 | 30.7922 |
| Tsitsing | town | -25.4678 | 27.3214 |
| Tsolo | town | -31.3085 | 28.7553 |
| Tswafeng | town | -24.7711 | 30.9764 |
| Tulbagh | town | -33.2851 | 19.1407 |
| Tweeling | town | -27.5561 | 28.5161 |
| Tweespruit | town | -29.1851 | 27.0304 |
| Tzaneen | town | -23.8319 | 30.1611 |
| Ugie | town | -31.1975 | 28.2339 |
| Ulundi | town | -28.2919 | 31.4294 |
| Umbogintwini | town | -30.0225 | 30.9125 |
| Umhlali | town | -29.4773 | 31.2181 |
| Umhlanga Rocks | town | -29.7300 | 31.0828 |
| Umkomaas | town | -30.2064 | 30.7961 |
| Umlazi | town | -29.9525 | 30.9003 |
| Umlazi | town | -29.9525 | 30.9003 |
| Umzimkulu | town | -30.2625 | 29.9397 |
| Underberg | town | -29.7920 | 29.4942 |
| Uniondale | town | -33.6556 | 23.1256 |
| Vaalwater | town | -24.2981 | 28.1208 |
| Valdezia | town | -23.1014 | 30.1844 |
| Van Wyksvlei | town | -30.3514 | 21.8242 |
| Vanderbijlpark | town | -26.7069 | 27.8363 |
| Vanrhynsdorp | town | -31.6089 | 18.7417 |
| Velddrif | town | -32.7856 | 18.1806 |
| Ventersburg | town | -28.0844 | 27.1392 |
| Ventersdorp | town | -26.3165 | 26.8227 |
| Verena | town | -25.4807 | 29.0168 |
| Verulam | town | -29.6439 | 31.0431 |
| Victoria West | town | -31.4031 | 23.1206 |
| Vierfontein | town | -27.0958 | 26.7756 |
| Viljoenskroon | town | -27.2083 | 26.9481 |
| Villiers | town | -27.0297 | 28.6008 |
| Villiersdorp | town | -33.9903 | 19.2900 |
| Virginia | town | -28.1031 | 26.8594 |
| Volksrust | town | -27.3628 | 29.8825 |
| Volmoed | town | -33.6528 | 22.0875 |
| Vosburg | town | -30.5751 | 22.8797 |
| Vrede | town | -27.4265 | 29.1637 |
| Vredefort | town | -27.0050 | 27.3656 |
| Vredenburg | town | -32.9067 | 17.9900 |
| Vredendal | town | -31.6794 | 18.4922 |
| Vryburg | town | -26.9553 | 24.7301 |
| Vryheid | town | -27.7705 | 30.7886 |
| Vully Valley | town | -32.3136 | 28.2047 |
| Wakkerstroom | town | -27.3536 | 30.1450 |
| Warden | town | -27.8550 | 28.9647 |
| Warrenton | town | -28.1114 | 24.8497 |
| Waterval Boven | town | -25.6378 | 30.3349 |
| Wellington | town | -33.6431 | 19.0106 |
| Wepener | town | -29.7289 | 27.0365 |
| Wesselsbron | town | -27.8539 | 26.3647 |
| White River | town | -25.3264 | 31.0144 |
| Whittlesea | town | -32.1752 | 26.8235 |
| Williston | town | -31.3390 | 20.9162 |
| Willowmore | town | -33.2953 | 23.4883 |
| Willowvale | town | -32.2661 | 28.4981 |
| Winburg | town | -28.5167 | 27.0108 |
| Winnie Mandela (Brandfort) | town | -28.6966 | 26.4612 |
| Witbank | town | -28.8633 | 18.6694 |
| Witsand | town | -34.3944 | 20.8461 |
| Wolmaransstad | town | -27.2005 | 25.9799 |
| Wolwefontein | town | -33.2942 | 24.8269 |
| Worcester | town | -33.6462 | 19.4459 |
| Xamdeboo (Aberdeen) | town | -32.4767 | 24.0658 |
| Xigalo | town | -22.9369 | 30.7204 |
| Yzerfontein | town | -33.3461 | 18.1602 |
| Zastron | town | -30.3012 | 27.0846 |
| Zava | town | -30.5965 | 27.0978 |
| Zeerust | town | -25.5377 | 26.0744 |
| Zidenge | town | -32.6742 | 27.3214 |
| Zindenge | town | -32.6697 | 27.2872 |
| Zizamele | town | -32.3347 | 28.1989 |
| Zwelitsha | town | -32.9205 | 27.4234 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
