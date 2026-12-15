- 🇬🇧 [English instructions](README.en.md)

# Jak używać:
1. wczytaj `gdos_pomniki_przyrody_punktowe-minified.geojson` do JOSM
2. zaznacz pomniki przyrody na obszarze, który Cię interesuje, odwróć zaznaczenie i usuń wszystko pozostałe
3. sprawdź, czy dany pomnik przyrody nie jest już zmapowany, a jeśli jest — zaktualizuj jego właściwości
    * zastosuj kwerendę Overpass API
    ```overpassql
    [out:json][timeout:250][bbox:{{bbox}}];
    (
      node["denotation"="natural_monument"];
      node["protected"="yes"];
    );
    out body;
    ```
4. upewnij się, że lokalizacja jest wystarczająco dobra, ponieważ dokładność geolokalizacji obiektów w CRFOP może być wątpliwa  
   * ~88 obiektów ma przypisane 2 lub więcej gatunków, ponieważ ich lokalizacja była taka sama, choć w rzeczywistości jest różna — może to zostać poprawione przez analizę dobrej fotomapy lub w terenie
5. wartość `name` powinna być spójna z [wytycznymi OSM](https://wiki.openstreetmap.org/wiki/Names#Proper_name_spelling), czyli zapisana zawsze z wielkiej litery
   * obiekty w jednym zbiorze mają często wszystkie nazwy tych obiektów połączone w jeden ciąg. W takim przypadku nazwy można spodziewać się w tej samej kolejności co identyfikatory `ref:gid=` i w tym porządku `name` można prawidłowo indywidualnie przypisać. 
6. usuń właściwość `podtyp=*`, `powierzch=*` oraz `obiekt=*` i zastąp właściwym tagiem jeśli to możliwe
7. `powierzch=*` określa powierzchnię, jaką zajmuje chroniony obiekt, wtedy warto mapować jako obszar o podanej wielkości
8. występują również inne obiekty chronione, które nie są drzewami. Wcześniej miały właściwość `obiekt=*`. Można je mapować, ale **przed wysłaniem dokładnie sprawdź wszystkie tagi**:
   * `głaz narzutowy` — głaz narzutowy
   * `jaskinia` — wejście do jaskini
   * `krzew` — krzew lub inna roślinność powierzchniowa
   * `skałka` — formacja skalna / skałka
   * `wodospad` — wodospad
   * `źródło` — źródło
   * `inne` — zazwyczaj chronione pnącze, ale może to być cokolwiek innego z powyższych

## właściwości obiektu:
```
crfop:inscription_date=1994-06-01                   / data ustanowienia pomnika przyrody
denotation=natural_monument
genus=Tilia
leaf_cycle=deciduous
leaf_type=broadleaved
name=Dagmara
natural=tree
protected=yes
ref:CRFOP=75950                                     / ID grupy pomników
ref:gid=30484                                       / ID konkretnego pomnika
ref:inspire=PL.ZIPOP.1393.PP.0201011.70             / identyfikator obiektu ZIPOP
website=https://crfop.gdos.gov.pl/CRFOP/widok/viewpomnikprzyrody.jsf?fop=PL.ZIPOP.1393.PP.0201011.70
species=Tilia platyphyllos
species:pl=Lipa szerokolistna
species:wikidata=Q156831
species:wikipedia=pl:Lipa szerokolistna
```

## warte dodania właściwości:
```
height=23.6               / w metrach, zwykle prezentowane w CRFOP
circumference=2.92        / w metrach, też zwykle prezentowane w CRFOP
diameter=920              / średnica w milimetrach !!
diameter_crown=16.2       / w metrach
description=              / opis może być odnaleziony w CRFOP
start_date=1888           / data posadzenia drzewa, zwykle przybliżona
```

## Rozwiązywanie problemów
* Baza zawiera dane z CRFOP aktualne do stycznia 2026 r. i w związku z tym powstał szereg `note`
  1. `note:fopid` ostrzega, że cała grupa obiektów może nie być już pomnikami przyrody gdyż pierwotne *fopid* nie występuje w zbiorze nowych pomników, ale grupie mogło zostać nadane nowe *fopid*
  2. `note:gid` ma podobną logikę, jednak zawsze dotyczy tylko unikalnego obiektu. Obiekt ten również mógł otrzymać nowy identyfikator i w takim wypadku twór zachowuje swój status pomnikowy
     * jeśli drzewo nie jest *pomnikiem przyrody* to mimo to może dalej rosnąć, a jego pierwotny wpis pozostaje w CRFOP. 
     * `protected=yes` pozostaje gdyż takie drzewo dalej może pozostawać pod względną ochroną ze względu na wystarczającą średnicę pnia
     * Dodaj `crfop:inscription_end_date=####` z datą zniesienia pomnikowej formy ochrony by było wiadomo dlaczego obiekt nie jest pomnikiem przyrody w tym momencie, ale był nim w przeszłości
  3. `note:location` wskazówka iż lokalizacja może być rozbieżna z CRFOP, jednakże najważniejsza jest rzeczywista lokalizacja, którą szczególnie warto zweryfikować
  4. `note:update` informacja o aktualizacji
* wszystkie `note` warto skasować przed wysłaniem zmian do OSM lub zmienić opis by ułatwić przyszłą weryfikację. 
* drzewa bywają ścięte i wtedy można zastosować `natural=tree_stump`

Stosuj pliki w [/archive/](/archive) `gdos_pomniki_przyrody_punktowe-init-ref.geojson` **wyłącznie** do kontroli ewentualnych uszkodzeń danych — zawiera on wiele obiektów w oryginalnym (niezminifikowanym) formacie.



## Q-kody `species:wikidata` i lista `species:wikipedia` : <sub>*(lista jest niepełna)*</sub>

Pełna lista Wikidata [List of Species](https://wiki.openstreetmap.org/wiki/Tag:natural%3Dtree/List_of_Species)

```
Ailanthus altissima         › Q159570 › pl:Bożodrzew gruczołkowaty
Betula pendula              › Q156895 › pl:Brzoza brodawkowata
Betula pubescens            › Q157624 › pl:Brzoza omszona
Fagus sylvatica             › Q146149 › pl:Buk zwyczajny
Tsuga canadensis            › Q1137143 › pl:Choina kanadyjska
Taxus baccata               › Q179729 › pl:Cis pospolity
Taxus × media               › Q6292155 › pl:Cis pośredni
Cupressus × leylandii       › Q1290970 › pl:Cyprysowiec Leylanda
Taxodium distichum          › Q148950 › pl:Cypryśnik błotny
Chamaecyparis lawsoniana    › Q161360 › pl:Cyprysik Lawsona
Chamaecyparis pisifera      › Q74068  › pl:Cyprysik groszkowy
Cupressus nootkatensis      › Q17275264 › pl:Cyprysik nutkajski
Quercus petraea             › Q158608 › pl:Dąb bezszypułkowy
Quercus rubra               › Q147525 › pl:Dąb czerwony
Quercus macranthera         › Q1105707 › pl:Dąb kaukaski
Quercus robur               › Q165145 › pl:Dąb szypułkowy
Pseudotsuga menziesii       › Q156687 › pl:Daglezja zielona
Gleditsia triacanthos       › Q157650 › pl:Glediczja trójcierniowa
Crataegus laevigata         › Q159553 › pl:Głóg dwuszyjkowy
Crataegus monogyna          › Q161511 › pl:Głóg jednoszyjkowy
Carpinus betulus            › Q158776 › pl:Grab pospolity
Pyrus pyraster              › Q149332 › pl:Grusza polna
Pyrus communis              › Q146281 › pl:Grusza pospolita
Malus domestica             › Q18674606 › pl:Jabłoń domowa
Malus sylvestris            › Q47161  › pl:Jabłoń dzika
Juniperus chinensis         › Q157697 › pl:Jałowiec chiński
Juniperus communis          › Q26325  › pl:Jałowiec pospolity
Juniperus virginiana        › Q157522 › pl:Jałowiec wirginijski
Sorbus torminalis           › Q147459 › pl:Jarząb brekinia
Sorbus aucuparia            › Q146198 › pl:Jarząb pospolity
Sorbus intermedia           › Q27980  › pl:Jarząb szwedzki
Fraxinus pennsylvanica      › Q161164 › pl:Jesion pensylwański
Fraxinus angustifolia       › Q518949 › pl:Jesion wąskolistny
Fraxinus excelsior          › Q156907 › pl:Jesion wyniosły
Abies concolor              › Q145939 › pl:Jodła kalifornijska
Abies homolepis             › Q1166864 › pl:Jodła nikko
Abies alba                  › Q146992 › pl:Jodła pospolita
Castanea sativa             › Q22699  › pl:Kasztan jadalny
Aesculus × carnea           › Q163779 › pl:Kasztanowiec czerwony
Aesculus hippocastanum      › Q26899  › pl:Kasztanowiec pospolity
Acer rubrum                 › Q161364 › pl:Klon czerwony
Acer pseudoplatanus         › Q156944 › pl:Klon jawor
Acer negundo                › Q161166 › pl:Klon jesionolistny
Acer campestre              › Q158785 › pl:Klon polny
Acer saccharinum            › Q158301 › pl:Klon srebrzysty
Acer platanoides            › Q26745  › pl:Klon zwyczajny
Corylus colurna             › Q148939 › pl:Leszczyna turecka
Tilia cordata               › Q158746 › pl:Lipa drobnolistna
Tilia × europaea            › Q163760 › pl:Lipa holenderska
Tilia × euchlora            › Q159657 › pl:Lipa krymska
Tilia tomentosa             › Q161382 › pl:Lipa srebrzysta
Tilia platyphyllos          › Q156831 › pl:Lipa szerokolistna
Magnolia                    › Q157017 › pl:Magnolia
Magnolia × soulangeana      › Q731443 › pl:Magnolia pośrednia
Ginkgo biloba               › Q43284  › pl:Miłorząb dwuklapowy
Larix decidua               › Q146048 › pl:Modrzew europejski
Alnus glutinosa             › Q156904 › pl:Olsza czarna
Juglans nigra               › Q852572 › pl:Orzech czarny
Platanus × hispanica        › Q161374 › pl:Platan klonolistny
Robinia pseudoacacia        › Q157417 › pl:Robinia akacjowa
Pinus nigra                 › Q145954 › pl:Sosna czarna
Pinus mugo                  › Q147475 › pl:Kosodrzewina
Pinus rigida                › Q837410 › pl:Sosna smołowa
Pinus strobus               › Q157230 › pl:Sosna wejmutka
Pinus sylvestris            › Q133128 › pl:Sosna zwyczajna
Catalpa bignonioides        › Q163831 › pl:Surmia bignoniowa
Catalpa ovata               › Q1144805 › pl:Surmia żółtokwiatowa
Picea abies                 › Q145992 › pl:Świerk pospolity
Picea omorika               › Q147824 › pl:Świerk serbski
Populus balsamifera         › Q149471 › pl:Topola balsamiczna
Populus × berolinensis      › Q4460779 › pl:Topola berlińska
Populus alba                › Q146269 › pl:Topola biała
Populus nigra               › Q147064 › pl:Topola czarna
Populus × canadensis        › Q149622 › pl:Topola kanadyjska
Populus tremula             › Q146110 › pl:Topola osika
Populus × canescens         › Q149553 › pl:Topola szara
Liriodendron tulipifera     › Q158783 › pl:Tulipanowiec amerykański
Ulmus glabra                › Q147498 › pl:Wiąz górski
Ulmus minor                 › Q147487 › pl:Wiąz pospolity
Ulmus laevis                › Q147492 › pl:Wiąz szypułkowy
Salix alba                  › Q156918 › pl:Wierzba biała
Salix fragilis              › Q157518 › pl:Wierzba krucha
Prunus avium                › Q165137 › pl:Wiśnia ptasia
Thuja plicata               › Q147417 › pl:Żywotnik olbrzymi
Thuja occidentalis          › Q147468 › pl:Żywotnik zachodni
```

## "Gatunki" bez określonej odmiany z `genus:wikidata` i `genus:wikipedia` : <sub>*(lista jest niepełna)*</sub>
```
Betula       › Q25243 › pl:Brzoza
Fagus        › Q25403 › pl:Buk
Quercus      › Q12004 › pl:Dąb
Carpinus     › Q158513 › pl:Grab
Sorbus       › Q157964 › pl:Jarząb
Fraxinus     › Q128887 › pl:Jesion
Aesculus     › Q158752 › pl:Kasztanowiec
Acer         › Q42292 › pl:Klon
Tilia        › Q127849 › pl:Lipa
Platanus     › Q163025 › pl:Platan
Populus      › Q25356 › pl:Topola
Ulmus        › Q131113 › pl:Wiąz
Salix        › Q36050 › pl:Wierzba
```

## Właściwości [`obiekt=głaz narzutowy`](https://wiki.openstreetmap.org/wiki/Tag:natural%3Dstone)
```
natural=stone
geological=glacial_erratic
denotation=natural_monument
protected=yes
```

## Właściwości [`obiekt=źródło`](https://wiki.openstreetmap.org/wiki/Tag:natural%3Dspring)
```
natural=spring
denotation=natural_monument
protected=yes
```

## Właściwości [`obiekt=jaskinia`](https://wiki.openstreetmap.org/wiki/Tag:natural%3Dcave_entrance)
```
natural=cave_entrance
denotation=natural_monument
protected=yes
```

## Właściwości [`obiekt=skałka`](https://wiki.openstreetmap.org/wiki/Tag:natural%3Drock)
```
natural=rock
denotation=natural_monument
protected=yes
```
* sprawdz, czy `natural=cliff` nie jest bardziej odpowiednie
* `natural=bare_rock` gdy możesz mapować jako obszar

## Właściwości [`obiekt=wodospad`](https://wiki.openstreetmap.org/wiki/Pl:Tag:waterway%3Dwaterfall)
```
waterway=waterfall
denotation=natural_monument
protected=yes
```

## [Better JOSM](https://github.com/Yukiroshi/Clean-JOSM) od [Yukiro](https://github.com/Yukiroshi)
<img width="360" src="https://github.com/user-attachments/assets/649d3f1c-583e-4ed2-ab53-373cbc9693e5" />

- Wyświetla `species:*`(gatunek:język) w języku aplikacji JOSM
- Gdy nie ma takiego znacznika, wyświetla `species`(gatunek)
- Jeśli nie ma `species`(gatunek), pokazuje `genus`(rodzaj)

## Narzędzia dla [JOSM scripting plugin](https://wiki.openstreetmap.org/wiki/JOSM/Plugins/Scripting)
* [JOSMscripting merge_node_gid_pairs.py](<utils/JOSMscripting merge_node_gid_pairs.py>) - szuka węzłów z tym samym `ref:gid` i łączy w jeden, a właściwości, których wartości się różnią, są łączone średnikiem
* [JOSMscripting plugin merge_with_semicolon.py](<utils/JOSMscripting plugin merge_with_semicolon.py>) - Łączy wszystkie węzły blisko siebie, a ich różniące się własności łączy średnikiem
  * w 18 wierszu zmień dokładność zaokrąglania współrzędnych w tym kodzie: `key = "{:.7f},{:.7f}"`

## Minifikacja pliku .geojson z JOSM poleceniem Pythona:
```python
python -c "import sys
w=sys.stdout.buffer.write
for line in sys.stdin.buffer:
    w(line.lstrip().rstrip(b'\r\n'))" < gdos_pomniki_przyrody_punktowe.geojson > gdos_pomniki_przyrody_punktowe-minified.geojson
```
