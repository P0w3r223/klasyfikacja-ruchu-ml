# Klasyfikacja ruchu sieciowego z wykorzystaniem ML – raport z projektu

## Strona tytułowa

|  |  |
| --- | --- |
| Uczelnia | Politechnika Wrocławska |
| Wydział | Wydział Informatyki i Telekomunikacji |
| Kierunek | Telekomunikacja, V semestr, rok akademicki 2026/27 |
| Przedmiot | Inżynieria ruchu |
| Rodzaj dokumentu | Raport z projektu |
| Tytuł | Klasyfikacja ruchu sieciowego (WWW, VoIP, wideo) z wykorzystaniem uczenia maszynowego |
| Tytuł w języku angielskim | Machine learning classification of network traffic (web, VoIP, video) |
| Autor | Piotr Cząstkiewicz |
| Prowadzący | do uzupełnienia |
| Słowa kluczowe | klasyfikacja ruchu, uczenie maszynowe, CIC-Darknet2020, VPN, podział po sesjach, skróty w danych |
| Miejsce i rok | Wrocław 2027 |

### Streszczenie

Raport sprawdza, czy statystyki przepływów pozwalają rozpoznać przeglądanie WWW, rozmowy VoIP i wideo, także w ruchu przez VPN. Porównałem k-NN, drzewo decyzyjne i Random Forest na zbiorze CIC-Darknet2020 (32 441 przepływów po odfiltrowaniu ruchu tła). Oceniałem je zagnieżdżoną walidacją krzyżową po sesjach.

Wynik wewnątrz zbioru jest wysoki, ale w dużej części mierzy warunki nagrania. Cechy `Idle *` niosą datę nagrania, a cechy okna TCP zależą od systemu nagrywającego. Po ich usunięciu F1 makro Random Forest spada z 0,896 do 0,797 (WWW vs Video) i z 0,989 do 0,957 (VoIP vs Video). Random Forest odróżnia też kampanię pomiarową na samym wideo z dokładnością zbalansowaną 0,982.

Podział losowy zawyża wynik o 0,11–0,14 w zadaniu trzech usług, a wewnątrz kampanii najwyżej o 0,03. Tunel VPN nie daje spójnego spadku, a 5 pierwszych pakietów nie daje wykrytej różnicy względem pełnego przepływu. Na zewnętrznym zbiorze USBVPN2022 wszystkie modele spadają do poziomu zgadywania.

### Abstract

This report asks whether flow statistics can identify web browsing, VoIP and video, also over VPN. k-NN, a decision tree and a random forest were compared on CIC-Darknet2020 (32,441 flows after removing background traffic), with nested session-grouped cross-validation. In-dataset scores are high but largely reflect recording conditions: after removing a timestamp leak (`Idle *`) and TCP window features, random forest macro-F1 drops from 0.896 to 0.797 (web vs video) and from 0.989 to 0.957 (VoIP vs video). On the external USBVPN2022 dataset all models fall to chance level.

## 1. Wstęp

### 1.1. Motywacja

Operator sieci musi wiedzieć, jaki ruch przenosi, aby planować przepustowość, nadawać priorytety (QoS) i wykrywać przeciążenia. VoIP wymaga małych opóźnień i małego jittera, wideo dużej i stabilnej przepływności, a przeglądanie WWW znosi krótkie opóźnienia.

Klasyczne metody rozpoznawania ruchu przestają działać. Numery portów nie wskazują już usługi, a szyfrowanie (TLS, QUIC, VPN) uniemożliwia analizę treści pakietów (DPI). Zostaje to, co widać z zewnątrz: rozmiary pakietów, odstępy między nimi, kierunek i czas trwania przepływu.

Literatura podaje dla takich zadań wyniki powyżej 0,95, np. dokładność 0,984 dla FlowPic w ruchu VPN ([Shapira, Shavitt, 2021](https://doi.org/10.1109/TNSM.2021.3071441)) i F1 makro 0,970 dla ET-BERT na ISCX-VPN przy podziale po pakietach ([Zhao i in., 2025](https://arxiv.org/abs/2507.16438)). Nowsze prace pokazują jednak, że część tych wyników zawyżają błędy w przygotowaniu danych i sposób podziału na trening i test ([Wickramasinghe i in., 2025](https://arxiv.org/abs/2503.20093); [Arp i in., 2022](https://www.usenix.org/system/files/sec22-arp.pdf)). Projekt łączy więc zbudowanie klasyfikatora z krytyczną oceną, na ile jego wynik jest wiarygodny.

### 1.2. Cel i zakres

Celem było zbudowanie i porównanie klasyfikatorów k-NN, drzewa decyzyjnego i Random Forest, które rozpoznają usługę ze statystyk przepływu, oraz rzetelna ocena ich skuteczności. Punktem odniesienia jest model losowy (Dummy). Projekt obejmuje też aplikację Streamlit, która klasyfikuje przepływy z pliku CSV gotowymi modelami.

*Tabela 1.1. Pytania badawcze i hipotezy robocze z wstępu projektu (M1)*

| ID | Pytanie badawcze | Hipoteza robocza |
| --- | --- | --- |
| P1 | Które cechy lepiej odróżniają usługi: czasowe czy rozmiarowe? | Rozmiary i tempo (B/s) odróżnią VoIP od wideo lepiej niż odstępy czasowe. |
| P2 | O ile podział losowy zawyża wynik względem podziału po sesjach? | Wynik po sesjach wyraźnie spadnie, szczególnie dla k-NN i drzewa. |
| P3 | Czy tunel VPN utrudnia rozpoznanie usługi? | Skuteczność spadnie, ale nie do poziomu modelu bazowego. |
| P4 | Ile pierwszych pakietów przepływu wystarczy? | Kilkanaście–kilkadziesiąt pakietów da wynik zbliżony do pełnego przepływu. |

Główną miarą jest F1 makro przy podziale po sesjach. Przegląd danych przed modelowaniem zmienił część zakresu z planu. Trzy zmiany opisuję jako ustalenia projektu w rozdziale 2: klasyfikację trzech usług tylko dla ruchu zwykłego (wariant A), filtr ruchu tła i dwa zadania wewnątrz jednej kampanii pomiarowej jako główną miarę. Wariant A i filtr tła wybrałem po przeglądzie danych. Prowadzący zaakceptował 21.10.2026 dwa zadania wewnątrz kampanii jako główną miarę oraz E3 w wersji dwuklasowej.

Kod, dane po przygotowaniu i modele są w repozytorium [github.com/P0w3r223/klasyfikacja-ruchu-ml](https://github.com/P0w3r223/klasyfikacja-ruchu-ml). README opisuje odtworzenie wszystkich wyników.

## 2. Dane

Po przygotowaniu danych zostało 32 441 przepływów z 62 cechami. Klasa WWW i klasa VoIP pochodzą jednak z dwóch różnych kampanii pomiarowych, co ustawiło cały dalszy plan badań.

### 2.1. Zbiór CIC-Darknet2020

Zbiorem głównym jest CIC-Darknet2020 z Canadian Institute for Cybersecurity, UNB ([Lashkari i in., 2020](https://dl.acm.org/doi/10.1145/3442520.3442521); [opis zbioru UNB](https://www.unb.ca/cic/datasets/darknet2020.html)). Plik `Darknet.CSV` zawiera przepływy z ok. 80 statystykami wyliczonymi narzędziem CICFlowMeter. Użyłem kopii z Kaggle (`peterfriedrich1/cicdarknet2020-internet-traffic`). Jej rozmiar zgadza się z plikiem z serwera UNB.

Wiersz 328 jest uszkodzony (dwa ucięte przepływy rozdzielone ok. 8 MB bajtów zerowych), więc go pomijam. Zostaje 141 530 przepływów, tyle samo, ile podaje literatura. Dwie kolumny nazywają się `Label`: pierwsza to typ ruchu (Tor, Non-Tor, VPN, NonVPN), druga to usługa. Pisownię etykiet usług ujednolicam (np. `Video-Streaming` i `Video-streaming`).

### 2.2. Problem kampanii i wariant A

CIC-Darknet2020 łączy dwie wcześniejsze kampanie ISCX nagrane w różnych sieciach i w różnych miesiącach:

- **Tor-nonTor:** sieć 10.152.x przez bramę Whonix, lipiec 2015 i luty 2016. Tylko tu występuje przeglądanie WWW.
- **VPN-nonVPN:** sieć uczelniana UNB (131.202.x) albo tunel (10.8.x), marzec–czerwiec 2015. Tylko tu występuje VoIP.

Wideo występuje w obu kampaniach. W zbiorze nie ma więc ruchu WWW przez VPN, a klasa WWW jest w pełni powiązana z kampanią (inna sieć, inny sprzęt, inne daty). Model może przez to uczyć się rozpoznawać kampanię zamiast usługi.

Wybrałem wariant A: zostaję przy CIC-Darknet2020 i dostosowuję zadania do tego, co zbiór zawiera. Trzy usługi klasyfikuję tylko w ruchu zwykłym (Non-Tor i NonVPN). Wpływ VPN (P3) badam na dwóch klasach, VoIP i Video, wewnątrz kampanii VPN-nonVPN. Ruch Tor (ok. 1% zbioru) i pozostałe kategorie (czat, e-mail, P2P, transfer plików) są poza zakresem. Kategoria Audio służy tylko do testu kontrolnego E5.

### 2.3. Ruch tła w etykietach

Etykiety nadano całym plikom przechwyceń, więc ruch tła systemu dostał etykietę usługi. 73% przepływów „VoIP” w ruchu NonVPN to zapytania LLMNR systemu Windows (224.0.0.252:5355). Ok. 29% przepływów „Browsing” to zapytania DNS, a ok. 2/3 przepływów Audio to też DNS.

Dlatego usuwam przepływy, w których dowolny port należy do DNS, mDNS, LLMNR, NetBIOS, SSDP, DHCP, NTP, SNMP albo Dropbox LAN sync. Usuwam też ruch do adresów multicast i broadcast oraz protokoły inne niż TCP i UDP. Porty służą tylko do tego filtra i nie są cechami modelu.

### 2.4. Czyszczenie i cechy

*Tabela 2.1. Liczba przepływów po kolejnych krokach przygotowania danych*

| Krok | Przepływy |
| --- | --: |
| Surowy plik bez wiersza 328 | 141 530 |
| Bez Tor; tylko WWW, VoIP, Video i Audio | 63 218 |
| Po odfiltrowaniu ruchu tła | 35 517 |
| Po usunięciu 33 wierszy z inf/NaN i 3043 duplikatów | 32 441 |

Usuwam 15 cech stałych (m.in. wszystkie `Active *` i cechy `Bulk`), więc do modelowania zostają 62 cechy liczbowe. 255 przepływów ma identyczne cechy, ale różne etykiety. Zostawiam je, bo ograniczają osiągalną dokładność tak samo, jak ograniczyłyby ją w praktyce.

*Tabela 2.2. Liczba przepływów w zadaniach projektu (Audio: 5926 przepływów, tylko do E5)*

| Tunel | WWW | VoIP | Video |
| --- | --: | --: | --: |
| Ruch zwykły (Non-Tor i NonVPN) | 20 033 | 204 | 5 076 |
| VPN | – | 187 | 1 015 |

VoIP ma tylko 391 przepływów, ale to prawdziwe rozmowy: ok. 1,4 mln pakietów. CICFlowMeter kończy przepływ po 120 s, więc rozmowa daje kilka długich przepływów UDP. VoIP w tym zbiorze to wyłącznie aplikacja VoIPBuster.

Rysunek 2.1 pokazuje rozkłady wybranych cech dla trzech usług. VoIP ma wąski rozkład średniego rozmiaru pakietu (rząd 100 B), krótkie odstępy między pakietami (rząd 10 ms) i wyższą przepływność niż typowy przepływ WWW i Video. Rozkłady WWW i Video są szerokie i w dużej części się pokrywają, a różnią się głównie odstępami między pakietami.

![Rys. 2.1. Rozkłady wybranych cech przepływu dla WWW, VoIP i Video](../reports/figures/03_kluczowe_cechy.png)

*Rys. 2.1. Rozkłady wybranych cech przepływu dla WWW, VoIP i Video (skala log10(1 + x); czasy w µs)*

### 2.5. Sesje

Sesja to przepływy z tą samą nieuporządkowaną parą adresów IP i tą samą etykietą, w których przerwa między kolejnymi przepływami nie przekracza 5 minut. Przy progach 1, 5, 15 i 60 min liczba sesji stabilizuje się od ok. 5–15 min. Przy 1 min jedna rozmowa rozpada się na wiele sztucznych sesji.

VoIP w ruchu zwykłym ma 49 sesji, a największa z nich obejmuje 30% przepływów klasy. VoIP w VPN ma 25 sesji, WWW 3285. Adresy IP, porty i czas służą tylko do definicji sesji i nie są cechami modelu.

### 2.6. Zbiór zewnętrzny USBVPN2022

Do testu na innych danych (E7) użyłem zbioru USBVPN2022 ([Naas, Fesl, 2022](https://doi.org/10.5281/zenodo.7301756), licencja CC BY 4.0). Pochodzi z innego laboratorium i z innego roku. Zbiór nie ma plików PCAP ani adresów IP, tylko sekwencje pakietów przepływów. Cechy policzyłem własnym skryptem według definicji CICFlowMeter, sprawdzonych wcześniej na CIC-Darknet2020.

Klasy przypisałem tak: `non_streaming` → WWW (42 797 przepływów), `streaming` → Video (2914), `meet` → VoIP (62 przepływy z jednego spotkania). Używam tylko ruchu bez VPN, bo przez VPN cały tunel to 1–2 przepływy na klasę. Zbiór służy wyłącznie do testu, bez treningu i strojenia.

W planie z M1 E7 miał być testem na własnych nagraniach z 2026 r. Zamieniłem je 18.11.2026 na USBVPN2022, bo przed prezentacją zabrakło czasu na nagrania. Oryginalnych plików ISCX VPN-nonVPN do E7 nie użyłem, bo to te same nagrania, z których powstała część CIC-Darknet2020.

## 3. Metodyka

Każdy model oceniam zagnieżdżoną walidacją krzyżową, w której sesja trafia w całości do treningu albo do testu. Porównuję trzy modele na trzech zadaniach i kilku zestawach cech. Wynik, który uważam za wiarygodny, pochodzi z zestawu bez skrótów (55 cech). E1 (podział losowy) policzyłem tylko na wszystkich cechach i bez `Idle *`, więc P2 rozstrzygam na tym drugim zestawie. P3 podaję w obu wersjach (punkt 4.5).

### 3.1. Zadania

Efekt kampanii (punkt 2.2) sprawdziłem już w analizie danych, przed modelowaniem. Random Forest uczony na samym wideo odróżnia wideo z kampanii Tor-nonTor od wideo z VPN-nonVPN z dokładnością zbalansowaną 0,997. Dlatego główną miarą są dwa zadania wewnątrz jednej kampanii, a zadanie trzech usług jest tylko odniesieniem:

*Tabela 3.1. Zadania klasyfikacji*

| Zadanie | Kampania | Ruch | Rola |
| --- | --- | --- | --- |
| WWW vs Video | Tor-nonTor | zwykły | miara główna |
| VoIP vs Video | VPN-nonVPN | zwykły i VPN | miara główna, także E3 i E6 |
| 3 usługi (WWW, VoIP, Video) | obie | zwykły | odniesienie, łączy klasy z dwóch kampanii |
| Kampania na samym wideo | obie | zwykły | test kontrolny efektu kampanii |

### 3.2. Grupy cech i skróty

62 cechy dzieliłem na grupy: czasowe (`Flow Duration` i odstępy między pakietami, 15 cech), tempo (B/s i pakiety/s, 5 cech), rozmiarowe (22 cechy), liczności pakietów (6 cech), TCP i protokół (flagi i okno TCP, 10 cech) oraz `Idle *` (4 cechy). Razem 15 + 5 + 22 + 6 + 10 + 4 = 62. Ta ostatnia grupa okazała się przeciekiem, więc w kodzie nazywa się `przeciek_czasu`, a nie „czasowe”.

**`Idle *` niesie datę nagrania.** W 51% przepływów (16 557 z 32 441) `Idle Max` to bezwzględny czas przepływu w mikrosekundach od 1970 r. To błąd CICFlowMeter w liczeniu `Active` i `Idle` ([Engelen i in., 2021](https://doi.org/10.1109/SPW53761.2021.00009)). Każdą grupę usługa × tunel nagrano w inne dni, więc model może rozpoznać klasę po dacie.

**Cechy okna TCP zależą od systemu nagrywającego.** `Fwd Seg Size Min`, `FWD Init Win Bytes` i `Bwd Init Win Bytes` przejmują rolę `Idle *`, gdy go usunąć (punkt 4.2). Podobny artefakt środowiska opisują [Wang i in. (2026)](https://arxiv.org/abs/2601.10180). Zestaw **bez skrótów** usuwa obie grupy i ma 55 cech.

### 3.3. Modele

Scikit-learn 1.9.1. Skalowanie (`StandardScaler`) i model tworzą jeden potok, więc dane testowe nie wpływają na skalowanie. Nierówne liczności klas kompensują wagi klas (`class_weight="balanced"`) w drzewie i Random Forest.

*Tabela 3.2. Modele i siatki hiperparametrów*

| Model | Siatka hiperparametrów |
| --- | --- |
| Dummy (`strategy="stratified"`) | brak; poziom zgadywania |
| k-NN | k ∈ {3, 5, 11, 21, 41}; wagi: równe lub od odległości; metryka: euklidesowa lub Manhattan |
| Drzewo decyzyjne | głębokość ∈ {5, 10, 20, bez limitu}; min. liść ∈ {1, 5, 20}; kryterium: Gini lub entropia |
| Random Forest (200 drzew) | głębokość ∈ {10, 20, bez limitu}; cechy w podziale: √n lub 30%; min. liść ∈ {1, 5} |

Dummy losuje klasę zgodnie z proporcjami w treningu. Przy strategii „najczęstsza klasa” F1 makro byłoby z definicji bardzo niskie i nic by nie mówiło.

### 3.4. Schemat oceny

- **Pętla zewnętrzna:** `StratifiedGroupKFold` z 5 foldami po sesjach. Każda sesja jest w teście dokładnie raz, więc ocenione są wszystkie 74 sesje VoIP.
- **Pętla wewnętrzna:** `StratifiedGroupKFold` z 3 foldami w `GridSearchCV`, wybór hiperparametrów po F1 makro tylko na części treningowej foldu zewnętrznego. 3 foldy zamiast 5, bo przy 5 VoIP w VPN miałby po 4 sesje na fold.
- **Mniej foldów tam, gdzie wymusza to VoIP.** W ruchu zwykłym jedna rozmowa ma 30% przepływów VoIP. Przy 5 foldach zostałaby sama w foldzie, dlatego zadanie 3 usług i E3 liczę na 3 foldach zewnętrznych.
- **Ochrona przed cichym błędem:** fold testowy z mniej niż 2 sesjami którejś klasy przerywa przebieg.
- **Podział losowy (E1)** to `StratifiedKFold` o tej samej strukturze 5 × 3. Różnica E1−E2 wynika więc tylko z rodzaju podziału.

Miarą główną jest F1 makro, średnia z foldów zewnętrznych, z odchyleniem standardowym. W teście kampanii i w E7 podaję dokładność zbalansowaną, bo proporcje klas w teście są tam inne niż w treningu. Warianty z tymi samymi foldami testowymi porównuję parami, fold po foldzie.

### 3.5. Eksperymenty

*Tabela 3.3. Eksperymenty i pytania, na które odpowiadają*

| Eksperyment | Co zmienia | Pytanie |
| --- | --- | --- |
| E1 | podział losowy | P2 |
| E2 | podział po sesjach; wrażliwość na próg sesji (15 min) i na grupowanie po parze IP | P2 |
| E3 | 4 warianty trening → test: zwykły → zwykły, VPN → VPN, zwykły → VPN, mieszany | P3 |
| E4 | zestawy cech (wszystkie, bez `Idle *`, bez skrótów, tylko czasowe, czasowe + tempo, tylko rozmiarowe) i ważność permutacyjna grup | P1, skróty |
| E5 | przepływy Audio podane modelowi 3 usług | test kontrolny |
| E6 | cechy z pierwszych N = 5, 10, 20, 50 pakietów, liczone ponownie z plików PCAP ISCX VPN-nonVPN | P4 |
| E7 | modele finalne testowane na USBVPN2022 bez treningu | przenaszalność |

W ważności permutacyjnej wszystkie kolumny grupy dostają jedną wspólną permutację wierszy (5 powtórzeń). Cechy w grupie są silnie skorelowane, więc permutacja pojedynczych cech zaniżałaby wkład grupy.

Do E6 przeczytałem ponownie 60 plików PCAP z rozmowami i wideo (7,5 GB) i dopasowałem przepływy do wierszy `Darknet.CSV` po 5-krotce i czasie startu. 95,5% przepływów ma wszystkie 55 cech równe wierszowi z `Darknet.CSV`. Pełny przepływ z PCAP-ów daje RF 0,957, tyle samo co E4 na danych z CSV.

Wszystkie przebiegi są uruchamiane z czystego drzewa gita, a każdy zapisuje commit, wersje bibliotek i ziarno losowości (42). Przygotowanie danych od zera daje pliki identyczne bajt w bajt z wersją w repozytorium.

## 4. Wyniki

Wysoki wynik wewnątrz CIC-Darknet2020 w dużej części mierzy warunki nagrania. Po usunięciu skrótów Random Forest ma 0,797 (WWW vs Video) i 0,957 (VoIP vs Video). Na innym zbiorze wszystkie modele spadają do poziomu zgadywania. Poziom zgadywania (Dummy) to 0,496, 0,519 i 0,336.

### 4.1. Ile zostaje z wysokiego wyniku

*Tabela 4.1. F1 makro Random Forest w kolejnych krokach oceny*

| Zadanie | E1: podział losowy | E2: po sesjach | E2 bez skrótów | USBVPN2022 (tylko test) |
| --- | --: | --: | --: | --: |
| WWW vs Video | 0,903 | 0,896 | 0,797 | 0,469 |
| VoIP vs Video | 0,992 | 0,989 | 0,957 | 0,545 |
| 3 usługi | 0,962 | 0,955 | 0,713 | 0,108 |

W zadaniu 3 usług na USBVPN2022 F1 makro RF (0,108) jest niższe niż poziom zgadywania z walidacji (Dummy 0,336), bo model uznaje za Video 91% przepływów WWW. To systematyczne przesunięcie, a nie losowe odpowiedzi. Stała odpowiedź „klasa większości” ma na USBVPN2022 F1 makro 0,484, 0,495 i 0,322.

![Rys. 4.1. F1 makro RF od podziału losowego do innego zbioru](../reports/figures/slajdy/S1_os_opowiesci.png)

*Rys. 4.1. Wynik RF od podziału losowego do innego zbioru*

### 4.2. Skróty i P1: które cechy odróżniają usługi (E4)

Na wszystkich cechach `Idle *` to najważniejsza grupa w każdym zadaniu: permutacja obniża F1 RF o 0,398, 0,329 i 0,496. Po jej usunięciu rolę przejmuje grupa TCP i protokół. Dopiero po usunięciu cech okna TCP ważność przechodzi na cechy czasowe i rozmiarowe.

*Tabela 4.2. F1 makro RF po sesjach dla zestawów cech (średnia ± odchylenie po foldach)*

| Zestaw cech | WWW vs Video | VoIP vs Video | 3 usługi |
| --- | --: | --: | --: |
| wszystkie (62) | 0,896 ± 0,009 | 0,989 ± 0,006 | 0,955 ± 0,011 |
| bez `Idle *` (58) | 0,853 ± 0,010 | 0,983 ± 0,010 | 0,802 ± 0,124 |
| bez skrótów (55) | 0,797 ± 0,012 | 0,957 ± 0,022 | 0,713 ± 0,095 |
| tylko czasowe (15) | 0,777 ± 0,012 | 0,895 ± 0,040 | 0,643 ± 0,061 |
| czasowe + tempo (20) | 0,785 ± 0,015 | 0,897 ± 0,053 | 0,663 ± 0,062 |
| tylko rozmiarowe (22) | 0,689 ± 0,012 | 0,933 ± 0,040 | 0,715 ± 0,138 |

**Odpowiedź na P1: zależy od pary usług.** WWW vs Video odróżniają głównie cechy czasowe (ważność permutacyjna 0,263 wobec 0,047 dla rozmiarowych). VoIP vs Video odróżniają głównie rozmiary (0,355 wobec 0,160). Cały zestaw bez skrótów daje więcej niż najlepsza pojedyncza grupa (0,797 wobec 0,777 i 0,957 wobec 0,933), ale w VoIP vs Video ta różnica mieści się w odchyleniu (± 0,040). Hipoteza z M1 potwierdza się częściowo: rozmiary odróżniają VoIP od wideo lepiej niż czasy, ale tempo (B/s i pakiety/s) prawie nic nie wnosi. Dodane do cech czasowych zmienia F1 RF o +0,002 do +0,020.

W RF bez skrótów najwyższą ważność Gini w WWW vs Video mają przerwy między pakietami (`Flow IAT Max`, `Flow IAT Min`, `Fwd IAT Max`), a w VoIP vs Video rozmiary i flagi (`Packet Length Min`, `ACK Flag Count`, `Protocol`). Zgadza się to z profilem ruchu z rys. 2.1. VoIP to małe pakiety (rząd 100 B) w krótkich odstępach (rząd 10 ms), a 62% jego przepływów to UDP. Przeglądanie WWW w CIC-Darknet2020 to ręczne ładowanie stron z długimi połączeniami keep-alive, w których przerwy między pakietami odróżniają je od strumienia wideo.

Bez skrótów różnice między modelami zacierają się do rzędu odchylenia między foldami: WWW vs Video RF 0,797, k-NN 0,791, drzewo 0,782; VoIP vs Video RF 0,957, k-NN 0,942, drzewo 0,926.

![Rys. 4.2. F1 makro dla zestawów cech](../reports/figures/13_e4_zestawy_cech.png)

*Rys. 4.2. F1 makro dla zestawów cech*

![Rys. 4.3. Ważność permutacyjna grup cech](../reports/figures/14_e4_waznosc_grup.png)

*Rys. 4.3. Ważność permutacyjna grup cech*

### 4.3. P2: o ile podział losowy zawyża wynik (E1, E2)

Na wszystkich cechach zawyżenie E1−E2 jest wyraźne tylko dla k-NN: +0,033, +0,025 i +0,160. Dla RF wynosi +0,007, +0,003 i +0,008. Ta „odporność” RF wynikała z `Idle *`, bo data nagrania jest wspólna dla klasy także między sesjami. Bez `Idle *` zawyżenie w zadaniu 3 usług wynosi k-NN +0,136, drzewo +0,113 i RF +0,140.

**Odpowiedź na P2:** bez `Idle *` podział losowy zawyża wynik zadania 3 usług o 0,113–0,140, a wewnątrz kampanii najwyżej o 0,032. Hipoteza z M1 potwierdza się częściowo. Wynik po sesjach spada wyraźnie tylko w zadaniu 3 usług, a najwięcej traci w nim RF (+0,140), a nie k-NN (+0,136) i drzewo (+0,113). Sama liczba sesji VoIP tego nie wyjaśnia: VoIP vs Video ma 74 sesje VoIP, w tym te same 49 z ruchu zwykłego, a zawyżenie wynosi tam najwyżej 0,030. Przypuszczalnie część zawyżenia w zadaniu 3 usług wynika z efektu kampanii (punkt 4.4), czego osobno nie testowałem.

Wynik po sesjach mało zależy od definicji sesji. Bez skrótów próg 15 min zmienia wynik wewnątrz kampanii najwyżej o 0,012, a grupowanie po samej parze IP zmienia RF najwyżej o 0,003. W zadaniu 3 usług RF spada o 0,015 (15 min) i 0,022 (para IP) przy odchyleniu 0,06–0,10.

![Rys. 4.4. Zawyżenie E1−E2](../reports/figures/09_zawyzenie_e1_e2.png)

*Rys. 4.4. Zawyżenie E1−E2 dla modeli i zadań*

### 4.4. Efekt kampanii

RF odróżnia wideo z dwóch kampanii z dokładnością zbalansowaną 0,997 na wszystkich cechach i 0,982 bez skrótów. Same rozmiary dają 0,961, same czasy 0,888. Efekt kampanii nie jest więc artefaktem przecieku daty.

W zadaniu 3 usług kampania podpowiada klasę. Czułość Video RF bez skrótów wynosi 0,965 dla wideo z VPN-nonVPN i 0,752 dla wideo z Tor-nonTor, gdzie wideo trzeba odróżnić od WWW z tej samej sieci.

Test kampanii nie oddziela warunków nagrania od składu aplikacji. Video w VPN-nonVPN obejmuje rozmowy wideo (Facebook, Hangouts, Skype) obok Netflix, YouTube i Vimeo, a składu Video w Tor-nonTor z nim nie porównywałem. Część różnicy kampanii może więc wynikać z innych aplikacji, a nie z sieci i sprzętu.

### 4.5. P3: czy tunel VPN utrudnia rozpoznanie usługi (E3)

Na wszystkich cechach RF uczony na ruchu zwykłym i testowany na VPN spada do 0,486, czyli do poziomu zgadywania. Model nauczył się z `Idle *` reguły „później → VoIP”, bo wideo przez VPN nagrano po VoIP bez VPN. Po usunięciu `Idle *` RF wraca do 0,971 (VPN → VPN: 0,976).

Różnica parami RF bez `Idle *` (zwykły → VPN minus VPN → VPN, te same foldy testowe) wynosi −0,005. **Odpowiedź na P3:** nie znalazłem spójnego spadku przy przenoszeniu modelu z ruchu zwykłego na VPN. Przepływy VPN w zbiorze to ruch wewnątrz tunelu po dekapsulacji, więc wynik nie dotyczy samego zaszyfrowanego tunelu.

Na zestawie bez skrótów zwykły → VPN wypada średnio lepiej niż VPN → VPN (RF +0,050), ale całą przewagę daje jeden fold, w którym VPN → VPN ma tylko 0,770 (parami +0,156, w pozostałych foldach −0,015 i +0,009). Spójnego spadku przy przenoszeniu nie ma więc także bez skrótów.

Niski wynik zwykły → zwykły na rys. 4.5 (RF bez skrótów 0,791 ± 0,236) daje jeden fold. Trafiła do niego największa sesja VoIP: jedna rozmowa, 62 z 68 przepływów VoIP w teście. F1 klasy VoIP wynosi w tym foldzie 0,09, a w pozostałych 0,96 i 0,76. Model nie rozpoznaje więc jednej długiej rozmowy, a nie ruchu zwykłego w ogóle.

![Rys. 4.5. E3: warianty trening i test](../reports/figures/12_e3_warianty.png)

*Rys. 4.5. E3: cztery warianty trening → test dla trzech zestawów cech*

### 4.6. E5: Audio przez model 3 usług

Model 3 usług uznaje Audio głównie za Video: RF w 70,7% przepływów w Tor-nonTor, 97,6% w VPN-nonVPN bez VPN i 88,5% przez VPN. Za VoIP prawie nigdy (najwyżej 1,5%). Audio to w tych danych głównie rozmowy głosowe (Facebook, Hangouts, Skype), a VoIP to tylko VoIPBuster. Najprostsze wyjaśnienie, którego osobno nie sprawdzałem: klasa Video obejmuje rozmowy wideo tych samych aplikacji, więc rozmowa głosowa trafia do klasy z tą samą aplikacją, a nie do VoIPBuster. Wynik potwierdza oczekiwanie z M1, że Audio trafi głównie do wideo, a tym samym zasadność wyłączenia Audio z zadań.

![Rys. 4.6. Przewidziane klasy dla Audio](../reports/figures/16_e5_audio.png)

*Rys. 4.6. Przewidziane klasy dla przepływów Audio*

### 4.7. P4: ile pierwszych pakietów wystarczy (E6)

Dla wszystkich przepływów (5 foldów) RF przy 5 pierwszych pakietach ma 0,975 ± 0,010, a przy pełnym przepływie 0,957 ± 0,038. Różnica parami to +0,019 ± 0,032. Dla przepływów z co najmniej 20 pakietami (3 foldy) różnica przy N = 5 wynosi −0,001 ± 0,003. Przewagę N = 5 wśród wszystkich przepływów daje jeden z 5 foldów: RF ma w nim 0,964 przy N = 5 i 0,893 przy pełnym przepływie, a F1 klasy VoIP rośnie z 0,81 do 0,93. W pozostałych foldach różnica wynosi od −0,007 do +0,029, a przy N ≥ 10 w żadnym foldzie nie przekracza 0,006. Mediana długości przepływu to 6 pakietów, więc N = 5 zmienia cechy tylko w części przepływów (Video 53%, VoIP 63%). Nie sprawdzałem, dlaczego w tym foldzie krótszy opis przepływów VoIP działa lepiej.

**Odpowiedź na P4:** przy 5 pierwszych pakietach nie wykryłem różnicy względem pełnego przepływu w zadaniu VoIP vs Video. To brak wykrytej różnicy przy 3–5 foldach, nie dowód równoważności. Hipoteza z M1 zakładała kilkanaście–kilkadziesiąt pakietów.

![Rys. 4.7. F1 makro od liczby pierwszych pakietów](../reports/figures/15_e6_pierwsze_pakiety.png)

*Rys. 4.7. F1 makro od liczby pierwszych pakietów*

### 4.8. E7: modele na innym zbiorze (USBVPN2022)

Dziewięć potoków bez skrótów, bez treningu i strojenia na USBVPN2022, ma dokładność zbalansowaną 0,488–0,546 w zadaniach dwuklasowych i 0,348–0,389 w zadaniu 3 usług. To poziom zgadywania. Wynik VoIP opiera się na 62 przepływach z jednego spotkania, więc nie wyciągam z niego wniosków ogólnych.

Przesunięcie między zbiorami jest 2–3 razy większe niż efekt kampanii. Średni KS cech między USBVPN2022 a CIC-Darknet2020 wynosi 0,36–0,46, a między dwiema kampaniami na samym wideo 0,17. Przyczyny widać w profilu ruchu:

*Tabela 4.3. Profil ruchu w CIC-Darknet2020 i USBVPN2022 (WWW, VoIP, Video)*

| Cecha ruchu | CIC-Darknet2020 | USBVPN2022 |
| --- | --- | --- |
| Ładowanie stron | ręczne przeglądanie, długie połączenia keep-alive | Selenium, krótkie ładowanie strony |
| Mediana czasu przepływu | 5–20 s | 0,1 s |
| Przepływy z przerwą > 1 s | 56–71% | 12–28% |
| Przepływy TCP z FIN | 64–94% | ok. 31% |
| Przepływy TCP bez ładunku | 37–56% | 11–31% |
| Mediana bajtów na przepływ | 0–1 317 | 7 400–8 250 |
| Udział UDP (głównie QUIC) | 0,4–6% (VoIP 62%) | 21–37% |

Predykcja prawie nie zależy od prawdziwej usługi. RF w WWW vs Video oznacza jako Video 26% przepływów WWW i 28% przepływów Video. W VoIP vs Video rozpoznaje 7 z 62 przepływów VoIP (czułość 11,3%), a w zadaniu 3 usług uznaje za Video 91% przepływów WWW i 84% VoIP. Model WWW vs Video opiera się na przerwach między pakietami, a te zmieniają się najbardziej: KS cech `Flow IAT Max`, `Flow IAT Min` i `Fwd IAT Max` wynosi 0,43–0,68.

![Rys. 4.8. CIC-Darknet2020 a USBVPN2022](../reports/figures/17_e7_usbvpn.png)

*Rys. 4.8. Walidacja na CIC-Darknet2020 a test na USBVPN2022*

## 5. Dyskusja

Najważniejszy wynik projektu nie dotyczy wyboru modelu. Wysoki wynik na CIC-Darknet2020 da się w dużej części osiągnąć bez rozpoznawania usługi: wystarczą data nagrania, ustawienia stosu TCP i kampania pomiarowa.

### 5.1. Efekt kampanii i skróty

To, co nazywam efektem kampanii, [Arp i in. (2022)](https://www.usenix.org/system/files/sec22-arp.pdf) nazywają pozornymi korelacjami (*spurious correlations*): artefakty niezwiązane z problemem tworzą skrót, który rozdziela klasy. W CIC-Darknet2020 skrótów jest kilka i zastępują się nawzajem. Po usunięciu `Idle *` jego rolę przejmują cechy okna TCP. Dlatego sam test „bez jednej podejrzanej cechy” nie wystarcza.

[Wang i in. (2026)](https://arxiv.org/abs/2601.10180) wskazują rozmiar okna TCP jako cechę najsilniej zależną od środowiska pomiaru (dywergencja KL 2,36). Wynik E4 jest z tym zgodny. Efekt kampanii zostaje jednak także bez skrótów (0,982 na samym wideo). Różnice sieci, sprzętu i być może składu aplikacji (punkt 4.4) widać więc także w rozmiarach i odstępach pakietów, a nie tylko w kilku cechach.

### 5.2. Podział danych

Literatura opisuje duże zawyżenie przy podziale losowym. [Jerabek i in. (2025)](https://arxiv.org/abs/2506.08655) podają na CIC-DoHBrw spadek z 0,987 do 0,796 przy podziale rozłącznym. [Zhao i in. (2025)](https://arxiv.org/abs/2507.16438) pokazują na ISCX-VPN spadek F1 makro ET-BERT z 0,970 do 0,697 przy przejściu z podziału po pakietach na podział po przepływach.

W tym projekcie zawyżenie wewnątrz kampanii jest dużo mniejsze (do 0,032). Widzę dwa możliwe wyjaśnienia, których osobno nie testowałem. Klasy WWW i Video mają tysiące sesji, więc podział losowy rzadko daje modelowi nową informację. Do tego skróty działają tak samo przy obu podziałach, bo data i system nagrywający są wspólne dla klasy także między sesjami. Podział po sesjach jest więc konieczny, ale nie wystarcza: nie chroni przed cechami, które opisują całe nagranie.

Najbliższą pracą na tym samym zbiorze jest [Rust-Nguyen i Stamp (2022)](https://arxiv.org/abs/2206.06371): Random Forest ma F1 0,922 dla 8 klas aplikacji. Wynik uzyskano z oktetami adresów IP w cechach, przy podziale losowym i bez rozdzielenia kampanii. Nie jest więc wprost porównywalny z wynikiem bez skrótów (0,713 dla 3 usług), ale pokazuje, jak duża część typowego wyniku może pochodzić ze skrótów. Wytyczne [Wickramasinghe i in. (2025)](https://arxiv.org/abs/2503.20093) zalecają to samo, co zrobiłem: bez adresów i portów w cechach i bez sesji wspólnych dla treningu i testu.

### 5.3. Cechy czasowe i rozmiarowe

[Draper-Gil i in. (2016)](https://www.scitepress.org/Papers/2016/57407/57407.pdf) uzyskali na samych cechach czasowych średnią precyzję C4.5 0,84 (VPN) i 0,89 (bez VPN). Najbliższy ich warunkom jest zestaw „czasowe + tempo”: RF 0,785 (WWW vs Video) i 0,897 (VoIP vs Video). Liczby nie są porównywalne wprost. Różnią się narzędzie, liczba klas (7 kategorii wobec 2–3), podział (losowa 10-krotna walidacja wobec podziału po sesjach) i miara (precyzja wobec F1 makro).

[Luxemburk i Čejka (2023)](https://arxiv.org/abs/2202.11984) pokazują, że bez czasów pakietów traci się mniej niż 0,5% dokładności, a rozmiary są najważniejszym wejściem. W tym projekcie tak jest tylko dla VoIP vs Video. Dla WWW vs Video ważniejsze są czasy, co może wynikać z różnicy między zapytaniami strony a ciągłym strumieniem. Recenzowanej ablacji „czasowe wobec rozmiarowych” na cechach CICFlowMeter dla tych usług nie znalazłem.

### 5.4. VPN

Literatura podaje sprzeczne kierunki. Draper-Gil i in. mają gorszą precyzję w VPN (0,84 wobec 0,89). FlowPic ([Shapira, Shavitt, 2021](https://doi.org/10.1109/TNSM.2021.3071441)) ma lepszy wynik w VPN (0,984 wobec 0,850) i dobre przeniesienie modelu z ruchu zwykłego na VPN (VoIP 0,994, Video 0,988). Wynik projektu po usunięciu przecieku jest bliżej FlowPic: przeniesienie działa.

[Razooqi i Pekár (2026)](https://arxiv.org/abs/2608.30000) wyjaśniają, skąd ta sprzeczność: w ISCX ruch VPN i zwykły nagrano w osobnych sesjach, więc żaden z tych wyników nie izoluje samego tunelu. Projekt pokazuje jeszcze jedno źródło błędu. Bez kontroli `Idle *` E3 dałby fałszywą odpowiedź „VPN uniemożliwia przeniesienie modelu” (RF 0,486).

### 5.5. Wybrany model

Na wszystkich cechach ranking to RF > drzewo > k-NN w każdym zadaniu. Bez skrótów różnice spadają do rzędu odchylenia między foldami. Drzewo traci najwięcej (do 0,210), k-NN najmniej (do 0,047), więc przewaga drzew na pełnym zestawie wynika w dużej części ze skrótów. RF zostaje najlepszy wewnątrz kampanii, ale z przewagą rzędu odchylenia. Aplikacja udostępnia wszystkie 9 potoków (3 modele × 3 zadania, zestaw bez skrótów), a wynik dla drzewa i RF liczy się w mniej niż 0,2 s na plik.

## 6. Ograniczenia

Wyniki dotyczą jednego zbioru, w którym klasa, kampania i dzień nagrania są ze sobą powiązane. Poniższe ograniczenia zawężają, do czego wnioski się stosują.

- **Klasy powiązane z kampaniami.** Browsing jest tylko w Tor-nonTor, VoIP tylko w VPN-nonVPN. Każda grupa usługa × tunel to inne dni nagrań, więc różnica klas jest zawsze także różnicą sesji i dnia. Zadania wewnątrz kampanii ograniczają ten problem, ale go nie usuwają.
- **Klasy węższe, niż sugerują nazwy.** VoIP to tylko VoIPBuster z 4 nagrań (2 pliki PCAP bez VPN i 2 przez VPN), więc 74 sesje VoIP nie są od siebie niezależne. Video obejmuje także rozmowy wideo (Facebook, Hangouts, Skype) obok Netflix, YouTube i Vimeo. Audio to głównie rozmowy głosowe. Wynik „VoIP vs Video” nie mówi więc nic o innych aplikacjach VoIP.
- **Mało sesji VoIP.** Zadanie 3 usług i E3 liczę na 3 foldach, bo jedna rozmowa ma ok. 30% przepływów VoIP w ruchu zwykłym. Rozrzut między foldami jest duży (RF bez skrótów w 3 usługach ± 0,095), a foldy nie są niezależne, więc nie liczę testów istotności.
- **E3 mierzy ruch wewnątrz tunelu.** Przepływy VPN w zbiorze to ruch po dekapsulacji (adres interfejsu 10.8.x, prawdziwe adresy docelowe), nie zaszyfrowany tunel. Sesje VPN i zwykłe to osobne nagrania. Pytanie o sam tunel wymaga zbioru z tymi samymi przepływami przed tunelem i po nim, jak u Razooqi i Pekára (2026).
- **E6 to jedno zadanie.** Zbadałem tylko VoIP vs Video, na tych samych nagraniach co CIC-Darknet2020. Wyniki populacji „wszystkie przepływy” (5 foldów) i „przepływy z co najmniej 20 pakietami” (3 foldy) nie są ze sobą porównywalne. Brak wykrytej różnicy nie dowodzi równoważności.
- **E7 łączy trzy czynniki.** Wynik na USBVPN2022 obejmuje naraz sposób nagrania, aplikacje i protokoły z 2022 r. (m.in. QUIC) oraz własny ekstraktor cech. E7 ich nie rozdziela. Cechę `Fwd Act Data Pkts` policzyłem tam starą definicją (o 1 większą, gdy pierwszy pakiet ma ładunek). Wyników nie przeliczyłem, bo przy wyniku na poziomie zgadywania przesunięcie jednej cechy nie zmienia wniosku. Część VPN tego zbioru to jedno połączenie tunelu na plik, więc jej nie oceniam.
- **Znane błędy CICFlowMeter.** Poza `Idle *` dotyczą m.in. kończenia przepływu TCP po pierwszym FIN (Engelen i in., 2021). Nie poprawiałem ich, bo zmieniłoby to zbiór względem literatury.
- **Reguła broadcastu.** Filtr „adres kończy się na .255” usunął błędnie 3 przepływy Video TCP (0,05% klasy). Zostawiłem go dla zgodności danych z wynikami analizy wstępnej.

## 7. Wnioski

Statystyki przepływów odróżniają usługi wewnątrz jednej kampanii (F1 makro RF bez skrótów 0,797 i 0,957), ale modele nie przenoszą się na inne nagrania.

1. **Wynik bez kontroli skrótów jest zawyżony.** `Idle *` niesie datę nagrania, a cechy okna TCP system nagrywający. Ich usunięcie obniża F1 makro RF o 0,099 (WWW vs Video), 0,032 (VoIP vs Video) i 0,242 (3 usługi).
2. **P1:** która grupa cech jest ważniejsza, zależy od pary usług. WWW od wideo odróżniają głównie czasy, VoIP od wideo głównie rozmiary. Tempo prawie nic nie wnosi, więc hipotezę z M1 potwierdzam tylko w części o rozmiarach.
3. **P2:** podział losowy zawyża wynik o 0,11–0,14 w zadaniu trzech usług i najwyżej o 0,03 wewnątrz kampanii. Podział po sesjach nie chroni przed cechami, które opisują całe nagranie.
4. **P3:** po usunięciu przecieku nie znalazłem spójnego spadku przy przenoszeniu modelu z ruchu zwykłego na VPN (różnica parami RF −0,005). Dotyczy to ruchu widzianego wewnątrz tunelu.
5. **P4:** przy 5 pierwszych pakietach nie wykryłem różnicy względem pełnego przepływu w zadaniu VoIP vs Video.
6. **Efekt kampanii jest silny i nie wynika tylko z przecieku:** RF odróżnia kampanię na samym wideo z dokładnością zbalansowaną 0,982 bez skrótów. Zadanie trzech usług na CIC-Darknet2020 mierzy więc w części kampanię.
7. **Na USBVPN2022 wszystkie 9 potoków jest na poziomie zgadywania** (dokładność zbalansowana 0,49–0,55 w zadaniach dwuklasowych). Modele uczą się warunków nagrania co najmniej tak samo jak usługi.
8. **Wybór modelu ma mniejsze znaczenie niż przygotowanie danych.** Bez skrótów RF, k-NN i drzewo różnią się w zadaniu WWW vs Video o 0,006–0,015, czyli o rząd odchylenia między foldami (± 0,007–0,012).

*Tabela 7.1. Hipotezy robocze z M1 a wyniki*

| Pytanie | Hipoteza z M1 | Werdykt | Liczba |
| --- | --- | --- | --- |
| P1 | Rozmiary i tempo odróżnią VoIP od wideo lepiej niż czasy | częściowo: rozmiary tak, tempo nie; WWW od wideo odróżniają czasy | VoIP vs Video: rozmiarowe 0,933, czasowe 0,895; tempo +0,002 |
| P2 | Wynik po sesjach wyraźnie spadnie, szczególnie dla k-NN i drzewa | częściowo: spadek tylko w zadaniu 3 usług, największy dla RF | E1−E2 bez `Idle *`: RF +0,140, k-NN +0,136, drzewo +0,113; wewnątrz kampanii ≤ 0,032 |
| P3 | Skuteczność spadnie, ale nie do poziomu modelu bazowego | nie potwierdzona: brak spójnego spadku (ruch wewnątrz tunelu) | różnica parami RF: −0,005 bez `Idle *`, +0,050 bez skrótów (jeden fold) |
| P4 | Kilkanaście–kilkadziesiąt pakietów da wynik zbliżony do pełnego przepływu | potwierdzona z zapasem: brak wykrytej różnicy już przy 5 pakietach | RF 0,975 (N = 5) wobec 0,957 (pełny); parami +0,019 ± 0,032 |

Praktyczny wniosek dla inżynierii ruchu: klasyfikatora uczonego na jednym zbiorze nie można wdrożyć w innej sieci bez danych z tej sieci. Wynik walidacji trzeba zestawiać z testem kampanii i testem na innym zbiorze, bo sama walidacja krzyżowa tego nie pokaże.

## 8. Perspektywa pracy inżynierskiej

Projekt zostawia potok danych, sprawdzone definicje cech CICFlowMeter (`src/cic_features.py`), czytnik plików PCAP i schemat oceny po sesjach. Na tej bazie można zbudować pracę inżynierską, która usunie główne ograniczenie projektu: związek klasy z kampanią pomiarową.

- **Własne nagrania w jednej sieci.** WWW, VoIP i wideo nagrane w tej samej sieci, tego samego dnia i na tym samym sprzęcie, z VPN i bez niego. To jedyny sposób, żeby różnica klas nie była różnicą kampanii. Cechy policzy istniejący kod z plików PCAP.
- **Te same przepływy przed tunelem i po nim.** Nagranie obu stron tunelu, jak u Razooqi i Pekára (2026), pozwoli zbadać sam tunel, a nie tylko ruch wewnątrz niego.
- **Ruch z prawdziwej sieci.** Zbiór CESNET-QUIC22 ([Luxemburk i in., 2023](https://doi.org/10.1016/j.dib.2023.108888)) zawiera ruch QUIC z sieci szkieletowej i sekwencje 30 pierwszych pakietów każdego przepływu. Nadaje się do testu przenaszalności i wczesnej klasyfikacji na dużą skalę.
- **Wczesna klasyfikacja dla większej liczby usług.** E6 nie wykazał dla VoIP vs Video różnicy między 5 pierwszymi pakietami a pełnym przepływem. Warto to sprawdzić dla WWW i innych usług oraz zmierzyć opóźnienie decyzji, ważne dla QoS ([Rezaei, Liu, 2018](https://arxiv.org/abs/1812.09761)).
- **Klasyfikacja na żywo i hierarchiczna.** Aplikacja przechwytująca ruch z karty sieciowej, najpierw rozpoznająca typ ruchu (zwykły, VPN, Tor), potem usługę.
- **Modele sekwencyjne** na sekwencjach pakietów, porównane z modelami z tego projektu na tym samym schemacie oceny po sesjach i z testem na innym zbiorze.

## Literatura i źródła danych

1. D. Arp i in., „Dos and Don'ts of Machine Learning in Computer Security”, USENIX Security 2022, s. 3971–3988. [usenix.org](https://www.usenix.org/system/files/sec22-arp.pdf)
2. G. Draper-Gil, A. H. Lashkari, M. S. I. Mamun, A. A. Ghorbani, „Characterization of Encrypted and VPN Traffic using Time-related Features”, ICISSP 2016, s. 407–414. DOI [10.5220/0005740704070414](https://doi.org/10.5220/0005740704070414)
3. G. Engelen, V. Rimmer, W. Joosen, „Troubleshooting an Intrusion Detection Dataset: the CICIDS2017 Case Study”, IEEE Security and Privacy Workshops (SPW) 2021. DOI [10.1109/SPW53761.2021.00009](https://doi.org/10.1109/SPW53761.2021.00009)
4. K. Jerabek, J. Luxemburk, R. Plný, J. Koumar, J. Pešek, K. Hynek, „When Simple Model Just Works: Is Network Traffic Classification in Crisis?”, arXiv:2506.08655, 2025. [arxiv.org](https://arxiv.org/abs/2506.08655)
5. A. H. Lashkari, G. Kaur, A. Rahali, „DIDarknet: A Contemporary Approach to Detect and Characterize the Darknet Traffic using Deep Image Learning”, ICCNS 2020, ACM. DOI [10.1145/3442520.3442521](https://doi.org/10.1145/3442520.3442521) (cytowanie zbioru CIC-Darknet2020)
6. J. Luxemburk, T. Čejka, „Fine-grained TLS services classification with reject option”, Computer Networks 220 (2023) 109467. DOI [10.1016/j.comnet.2022.109467](https://doi.org/10.1016/j.comnet.2022.109467)
7. J. Luxemburk, K. Hynek, T. Čejka, A. Lukačovič, P. Šiška, „CESNET-QUIC22: A large one-month QUIC network traffic dataset from backbone lines”, Data in Brief 46 (2023) 108888. DOI [10.1016/j.dib.2023.108888](https://doi.org/10.1016/j.dib.2023.108888)
8. M. Naas, J. Fesl, „Encrypted VPN Dataset” (USBVPN2022), Zenodo, 2022, licencja CC BY 4.0. DOI [10.5281/zenodo.7301756](https://doi.org/10.5281/zenodo.7301756)
9. Y. S. Razooqi, A. Pekár, „Matched-View Cross-Domain Evaluation of WireGuard VPN Traffic Classification Using Early-Flow Fingerprints”, arXiv:2608.30000, przyjęte na CNSM 2026. [arxiv.org](https://arxiv.org/abs/2608.30000)
10. S. Rezaei, X. Liu, „How to Achieve High Classification Accuracy with Just a Few Labels: A Semi-supervised Approach Using Sampled Packets”, arXiv:1812.09761, 2018. [arxiv.org](https://arxiv.org/abs/1812.09761)
11. N. Rust-Nguyen, M. Stamp, „Darknet Traffic Classification and Adversarial Attacks”, arXiv:2206.06371, 2022. [arxiv.org](https://arxiv.org/abs/2206.06371)
12. T. Shapira, Y. Shavitt, „FlowPic: A Generic Representation for Encrypted Traffic Classification and Applications Identification”, IEEE Transactions on Network and Service Management, 2021. DOI [10.1109/TNSM.2021.3071441](https://doi.org/10.1109/TNSM.2021.3071441)
13. C. Wang, X. Xie, T. Wang, Y. Cui, „Bias in the Shadows: Explore Shortcuts in Encrypted Network Traffic Classification”, IEEE/ACM IWQoS 2026. DOI [10.1109/IWQoS70441.2026.11661209](https://doi.org/10.1109/IWQoS70441.2026.11661209)
14. N. Wickramasinghe, A. Shaghaghi, G. Tsudik, S. Jha, „SoK: Decoding the Enigma of Encrypted Network Traffic Classifiers”, IEEE S&P 2025, s. 1825–1843. DOI [10.1109/SP61157.2025.00165](https://doi.org/10.1109/SP61157.2025.00165)
15. Y. Zhao, G. Dettori, M. Boffa, L. Vassio, M. Mellia, „The Sweet Danger of Sugar: Debunking Representation Learning for Encrypted Traffic Classification”, ACM SIGCOMM 2025. DOI [10.1145/3718958.3750498](https://doi.org/10.1145/3718958.3750498)
16. CIC-Darknet2020, opis zbioru, Canadian Institute for Cybersecurity, UNB. [unb.ca](https://www.unb.ca/cic/datasets/darknet2020.html)
17. Repozytorium projektu (kod, dane po przygotowaniu, modele). [github.com/P0w3r223/klasyfikacja-ruchu-ml](https://github.com/P0w3r223/klasyfikacja-ruchu-ml)
