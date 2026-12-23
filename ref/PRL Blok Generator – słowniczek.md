# PR|L Blok Generator – słowniczek

Dec 19, 2026 · @Ustyn

## Architektura bloku

- **Wielka płyta**: budynek składany z prefabrykowanych płyt ściennych i stropowych.
- **System (np. W-70 / Wk-70)**: „alfabet” prefabrykatów: wymiary płyt, złącza, zasady. Z niego biura składały konkretne budynki.
- **System otwarty / zamknięty**: otwarty to dowolne płyty w module (dużo swobody), zamknięty to gotowe całe sekcje (mało wariantów).
- **Moduł**: podstawowa jednostka miary, u nas 60 cm. Wszystkie wymiary to jego wielokrotności.
- **Oś (bay)**: pionowy pas fasady szerokości jednego pomieszczenia (np. 6 modułów = 3,6 m). Jedna płyta elewacyjna na piętrze.
- **Kondygnacja (floor)**: piętro, u nas 2,8 m. Parter to kondygnacja 0.
- **Obrys (footprint)**: kształt budynku z góry.
- **Front / tył / szczyt (gable)**: dłuższe ściany to front (strona wejść) i tył, a krótsze to szczyty.
- **Uskok (jog)**: krótki odcinek ściany tam, gdzie obrys robi schodek.
- **Segment**: fragment frontu leżący w jednej płaszczyźnie. Blok schodkowy ma kilka segmentów.
- **Sekcja**: klatka schodowa plus mieszkania, które obsługuje.
- **Klatkowiec**: niski blok (bez windy), w którym każda klatka obsługuje mieszkania po swoich bokach.
- **Wysokościowiec**: blok z windą, maszynownią na dachu, często z korytarzem i mieszkaniami po obu stronach.
- **Pas klatki**: pionowy pas okien klatki schodowej nad wejściem.
- **Wiatrołap**: niska przybudówka przed wejściem.
- **Pawilon**: większa parterowa dobudówka (sklep, usługi, trafo).
- **Filar (pier)**: pełny kawałek ściany obok okna.
- **Nadproże (lintel)**: ściana nad oknem.
- **Ściana podokienna (sill wall)**: ściana pod oknem.
- **Ościeże (reveal)**: boki wnęki okiennej.
- **Attyka**: murek na krawędzi płaskiego dachu.

## Nasz system

- **CORE (rdzeń)**: obrys po otwarciu morfologicznym, bez wiatrołapów. Z niego rośnie bryła.
- **Otwarcie morfologiczne**: zwężenie, a potem poszerzenie obrysu. Usuwa wąskie wypustki.
- **Adapter**: źródło wejścia (OSM, ręczny obrys, parametry). Każde daje to samo: rdzeń i listę wejść.
- **side**: rola ściany: front, back, gable, jog.
- **floor / bay**: numer piętra i numer osi płyty.
- **entrance**: płyta parteru z wejściem. **entrance\_source**: skąd się wzięła (osm albo rule).
- **facade\_role**: rola płyty: window, balcony, balcony\_base, stair, gable\_window, entrance, blank.
- **win\_layout**: układ okien w płycie: W (szerokie), Wn / nW (szerokie plus wąskie z prawej lub z lewej).
- **cell**: kawałek płyty po cięciu: pier, sill\_wall, opening, opening\_narrow, lintel.
- **Slicer**: wrangle tnący płytę na komórki (w stylu CGA).
- **min\_pier**: minimalny filar, który chroni narożniki.
- **Degradacja**: jeśli układ się nie mieści, przechodzimy na prostszy (para, potem pojedyncze okno, potem pełna ściana).
- **class**: klasa semantyczna, która trafi do masek w datasecie.

## Co dochodzi teraz

- **Styl**: przepis na fasadę całego budynku. Funkcja VEX, która decyduje o typie każdej osi.
- **bay\_type**: decyzja stylu dla osi (okno, balkon, okno z wąskim…).
- **Wzór (pattern)**: string typów osi, który zapętla się wzdłuż fasady.
- **Outliers**: procent osi, które dostają „niespodziankę” spoza wzoru.
- **mirror**: przełącznik symetrii.
- **Oś symetrii**: klatka (klatkowiec), trzon (wysokościowiec) albo środek segmentu.
- **axis\_dist / axis\_side**: odległość osi od najbliższej osi symetrii, w osiach, oraz strona (−1 / +1).
- **building\_type**: auto / walkup / highrise.
