# Dziennik decyzji i ustaleń

## 2026-10-13: Źródło danych

- **Plik:** `Darknet.CSV`, 73 325 208 B, SHA-256 `3E89B9747841C44401FDCEEEA18B0FD3932F7A38F53D15A47395872CBAC18433`
- **Skąd:** kopia na Kaggle `peterfriedrich1/cicdarknet2020-internet-traffic` (wgrana 2020-09-25). Oficjalne źródło (UNB, http://cicresearch.ca/CICDataset/CICDarknet2020/) wymaga formularza rejestracyjnego. Rozmiar zgadza się z plikiem z serwera UNB (73,33 MB).
- **Licencja:** UNB pozwala na redystrybucję w dowolnej formie pod warunkiem cytowania: Lashkari, Kaur, Rahali, *DIDarknet…*, ICCNS 2020.
- **Kopia w projekcie:** GitHub Release `data-raw-v1`.
- **TODO:** porównać SHA-256 z plikiem pobranym z UNB (formularz wypełnia autor; 22.10.2026 formularz zwracał błąd serwera).

## 2026-10-13: Wstępny przegląd (`src/inspect_raw.py`)

- Wiersz 328 jest uszkodzony: dwa ucięte przepływy rozdzielone ~8 MB bajtów zerowych. Pomijamy go. Zostaje **141 530 przepływów**, tyle samo co w literaturze.
- Dwie kolumny nazywają się `Label`. Pierwsza to typ ruchu (Tor / Non-Tor / VPN / NonVPN), druga usługa.
- Etykiety usług mają niespójną pisownię: `Video-Streaming` / `Video-streaming`, `Audio-Streaming` / `AUDIO-STREAMING`, `File-Transfer` / `File-transfer`. Trzeba je ujednolicić.
- 49 wierszy z inf, 47 z NaN, 15 kolumn stałych (m.in. wszystkie `Active *`), 24 457 pełnych duplikatów i 38 361 duplikatów po usunięciu IP, portów i czasu.

### Liczności w zakresie projektu (po ujednoliceniu etykiet)

| Typ ruchu | Browsing | VOIP | Video-Streaming |
| --- | ---: | ---: | ---: |
| NonVPN | **0** | 2 101 | 5 039 |
| VPN | **0** | 1 167 | 1 144 |
| Non-Tor | 32 545 | **0** | 3 382 |

### Problem: Browsing i VoIP nie występują w tej samej kampanii pomiarowej

- **Browsing** jest tylko w ruchu Non-Tor (kampania ISCX Tor-nonTor: sieć 10.152.x przez bramę Whonix, lipiec 2015 i luty 2016).
- **VoIP** jest tylko w ruchu VPN / NonVPN (kampania ISCX VPN-nonVPN: sieć 131.202.x lub tunel 10.8.x, marzec–czerwiec 2015).
- Skutek 1: brakuje kombinacji VPN × Browsing, więc eksperyment E3 dla trzech klas nie jest wykonalny na samym CIC-Darknet2020.
- Skutek 2: klasa WWW jest doskonale skorelowana z kampanią pomiarową (inna sieć, inny sprzęt, inne daty). Model może uczyć się rozpoznawać kampanię zamiast usługi.
- VoIP to mało sesji: 69 par IP i 18 źródłowych IP (NonVPN), 51 par i 12 IP (VPN), każda kampania z jednego dnia. To ma znaczenie dla GroupKFold.
- Wideo występuje w obu kampaniach (Non-Tor i NonVPN), więc pozwala zmierzyć, jak silny jest efekt kampanii.

**Decyzja (2026-10-13): wariant A.** Zostajemy przy CIC-Darknet2020 i opisujemy problem jako wynik projektu:

- trzy klasy (WWW, VoIP, Video) tylko w ruchu zwykłym (`tunnel = plain`: Non-Tor + NonVPN);
- E3 dla dwóch klas (VoIP vs Video): zwykły ruch kontra VPN, w obrębie kampanii VPN-nonVPN;
- nowy test kontrolny efektu kampanii: Video występuje w obu kampaniach (Non-Tor i NonVPN), więc sprawdzamy, czy model odróżnia kampanię przy tej samej usłudze;
- do skonsultowania z prowadzącym przy oddaniu M1.

*Aktualizacja: test kontrolny wykonano w EDA (sekcja niżej), a jego wynik zmienił plan na zadania wewnątrz kampanii.*

## 2026-10-13: Ruch tła w etykietach usług

Etykiety nadano całym plikom przechwyceń, więc ruch tła systemu dostał etykietę usługi. Przykłady:
- 73% przepływów „VoIP” w NonVPN to LLMNR (224.0.0.252:5355);
- ok. 29% „Browsing” to zapytania DNS;
- ok. 2/3 „Audio-Stream” to DNS.

**Decyzja:** w `src/preprocess.py` usuwamy przepływy, w których dowolny port to DNS, mDNS, LLMNR, NetBIOS, SSDP, DHCP, NTP, SNMP albo Dropbox LAN sync. Usuwamy też ruch do adresów multicast/broadcast i protokoły inne niż TCP/UDP. Porty służą tu wyłącznie do filtrowania, nie są cechami modelu. Liczby: `reports/preprocess_report.md`.

Po filtrze VoIP ma tylko **391 przepływów** (204 NonVPN, 187 VPN), ale to prawdziwe rozmowy: ok. 1,4 mln pakietów, m.in. serwery VoipBuster. Przepływów jest mało, bo CICFlowMeter kończy przepływ po 120 s, a rozmowa to kilka długich strumieni UDP. To ograniczenie trzeba opisać w raporcie. Do F1 makro wliczamy F1 dla VoIP.

## 2026-10-13: Definicja sesji (wersja 1)

**Sesja** to przepływy z tą samą nieuporządkowaną parą adresów IP i tą samą etykietą (typ ruchu, usługa), w których przerwa między kolejnymi przepływami nie przekracza **5 minut**.

- Uzasadnienie: dla progów 1/5/15/60 min liczba sesji stabilizuje się od ok. 5–15 min, a przy 1 min jedna rozmowa rozpada się na wiele sztucznych sesji.
- Wynik: 49 sesji VoIP NonVPN (największa ma 30% przepływów), 25 sesji VoIP VPN, 3285 sesji WWW.
- Przy podziale grupowym użyjemy `StratifiedGroupKFold`, żeby każda klasa (szczególnie VoIP) trafiła do każdego foldu.
- W E2 sprawdzimy wrażliwość wyników na próg (5 vs 15 min).

## 2026-10-13: EDA – efekt kampanii potwierdzony (`notebooks/01_eda.ipynb`)

- Random Forest odróżnia wideo z kampanii Tor-nonTor od wideo z kampanii VPN-nonVPN z dokładnością zbalansowaną **0,997** (podział grupowy, 5 foldów). Bez cech TCP: 0,989, same czasowe: 0,92, same rozmiarowe: 0,96.
- Najsilniejsze skróty: `Fwd Seg Size Min` (rozmiar nagłówka TCP, zależny od systemu operacyjnego), `Init Win Bytes`, `Idle *`.
- Wewnątrz kampanii Tor-nonTor WWW i wideo są do siebie bardzo podobne na poziomie przepływu.

**Propozycja (do potwierdzenia):** oprócz klasyfikacji trzech usług prowadzić dwa zadania wewnątrz jednej kampanii:
1. WWW vs wideo, kampania Tor-nonTor;
2. VoIP vs wideo, kampania VPN-nonVPN (ruch zwykły i VPN; zawiera E3).

Różnica wyników (3 klasy vs zadania wewnątrz kampanii) mierzy wkład efektu kampanii. Cechy TCP zależne od systemu (`Fwd Seg Size Min`, `Init Win Bytes`) traktujemy jako podejrzane: w E4 wariant z nimi i bez nich.

*Aktualizacja: propozycja zaakceptowana przez prowadzącego (sekcja niżej).*

## 2026-10-21: Decyzje prowadzącego i zakres dalszych prac

- M1 (wstęp) oddany, etap zamknięty.
- Prowadzący zaakceptował dwa zadania wewnątrz kampanii jako **główną miarę wiarygodności**: WWW vs Video (Tor-nonTor) oraz VoIP vs Video (VPN-nonVPN). Klasyfikacja trzech usług zostaje jako punkt odniesienia; różnica wyników mierzy wkład efektu kampanii.
- E3 w wersji dwuklasowej (VoIP vs Video, ruch zwykły kontra VPN) zaakceptowany.
- Zakres eksperymentów (decyzja autora): E1–E5 obowiązkowe, E7 w planie (przerwa świąteczna), E6 opcjonalny. E6 zaczynamy od oceny wykonalności; jeśli nie jest łatwo wykonalny, pomijamy go i opisujemy w raporcie.
- Prezentacja (decyzja autora): slajdy (ok. 7 min) + pokaz aplikacji Streamlit na przygotowanych plikach CSV (ok. 3 min), z nagraniem zapasowym.

## 2026-10-22: Weryfikacja źródeł i E6 (etap 00, `docs/research/zrodla.md`)

- **CIC-Darknet2020 z Kaggle zostaje.** Licencja UNB nadal pozwala na kopie, a rozmiar kopii zgadza się co do bajta. Formularz CIC (UNB) zwracał 22.10 „Server error”, więc SHA-256 z plikiem UNB nadal nieporównane. Serwer UNB jest zapasem.
- **Lepszego zbioru nie ma.** Nie znaleziono publicznego zbioru z WWW + VoIP + wideo z jednej kampanii, z PCAP-ami lub cechami CICFlowMeter i jasną licencją.
  - USBVPN2022 sprawdzony po pobraniu. Nie usuwa problemu: VoIP bez VPN to 72 przepływy z jednego dnia, z ruchem tuneli i routera w plikach „Non VPN”; przez VPN cały tunel to 1–2 przepływy; brak adresów IP.
  - USBVPN2022 i VNAT (bez licencji, bez WWW) to zapas.
- **E7: narzędzie do cech.** Pythonowy `cicflowmeter` (MIT, v0.5.0) zamiast nieutrzymywanego CICFlowMeter w Javie (Java jako zapas). W etapie 06 najpierw test zgodności cech z Darknet.CSV.
- **CICFlowMeter ma znane błędy** (Engelen i in. 2021): `Active`/`Idle`, kończenie przepływu TCP po pierwszym FIN, PSH/URG. Dotyczą też Darknet.CSV, więc warto o nich wspomnieć w E4, bo `Idle *` jest wśród podejrzanych skrótów.
- **E6: no-go z warunkiem powrotu** (decyzja autora). Powody:
  - PCAP-y ISCX dostępne tylko przez niedziałający formularz;
  - WWW w kampanii VPN-nonVPN nie ma osobnych plików;
  - zamiennik ma za mało danych.
  
  Etap 07 pomijamy, a w raporcie E6 trafia do ograniczeń i dalszych prac. Powrót tylko wtedy, gdy formularz CIC zadziała przed 15.12.2026, a etapy do 05 będą w terminie.
- CESNET-QUIC22 zostaje perspektywą dla pracy inżynierskiej.

## 2026-10-22: Literatura (etap 01, `docs/research/literatura.md`)

- **Lista literatury przyjęta.** 16 prac, każda z oceną wiarygodności. Pytania P1–P3 mają po co najmniej 2 prace z liczbami sprawdzonymi w tekście źródła. Liczby oznaczone [N] nie trafiają do raportu bez weryfikacji.
- **Poprawki do §11 planu** (planu nie edytujemy, obowiązuje literatura.md):
  - poz. 3 (Rust-Nguyen, Stamp) nie jest opisem zbioru. Cytujemy ją jako antyprzykład: ~0,92 F1 przy IP w cechach i podziale losowym;
  - poz. 4 cytujemy w wersji IEEE S&P 2025, poz. 5 w wersji SIGCOMM 2025.
- **Poz. 6 (EJCSIT) usunięta z raportu** (decyzja autora). Wydawca jest na liście Bealla, a praca nie bada podziału po sesjach. Argument za podziałem grupowym opieramy na: Sweet Danger (SIGCOMM 2025), Jerabek i in. 2025, SoK (Guideline 5) i Arp i in. (USENIX Sec 2022).
- **Do dyskusji P3:** literatura podaje sprzeczne kierunki wpływu VPN (Draper-Gil: gorzej, FlowPic: lepiej). Razooqi i Pekár (CNSM 2026) wyjaśniają to osobnymi sesjami VPN i non-VPN w ISCX. To samo ograniczenie dotyczy naszego E3.
- **Luki = oryginalność projektu:**
  - brak pracy z podziałem po sesjach na CIC-Darknet2020;
  - brak porównania grupy cech czasowych z rozmiarową na cechach CICFlowMeter dla usług.
- **Do etapu 02:** sprawdzić duplikaty przepływów w `flows.parquet` (Jerabek i in.: w ponad połowie zbiorów ponad 50% próbek jest zbędnych).

## 2026-10-22: Weryfikacja danych (etap 02)

- **`flows.parquet` jest odtwarzalny.** `Darknet.CSV` z archiwum Release `data-raw-v1` ma ten sam SHA-256 co kopia lokalna. `src/preprocess.py` uruchomiony od zera na nowym venv (Python 3.13.2, wersje z `requirements.txt`) daje pliki **identyczne bajt w bajt** z `data-processed-v1`: `flows.parquet` (SHA-256 `9cccd872…`), `features.json` i `preprocess_report.md`. Release v2 nie jest potrzebny.
- **Testy:** `tests/test_preprocess.py`, 43 testy pytest na ręcznie zbudowanych ramkach. Pokrywają filtr ruchu tła (każdy port po obu stronach, protokół, multicast, kolejność przyczyn), adresy multicast/broadcast (w tym znane fałszywe trafienia `.255`, przypięte dla odtwarzalności v1), sesje (przerwa dokładnie 5 min = ta sama sesja, odwrócona para IP, inna etykieta, nieposortowane wejście) i czyszczenie (inf/NaN, duplikaty, konflikty etykiet). Testy nie wykazały błędu w definicji sesji.
- **Znane ograniczenie reguły broadcastu, zostawione świadomie (decyzja autora).** Reguła „adres kończy się na .255” usunęła 36 przepływów. 33 to słuszne usunięcia: Audio, UDP do `131.202.243.255:57621`, czyli broadcast podsieci /22 UNB, Spotify LAN discovery. 3 to przepływy Video TCP do zwykłych hostów (`173.194.115.255:443`, `54.145.236.255:80`), usunięte błędnie (0,05% klasy Video). Zostajemy przy v1, żeby nie zmieniać danych pod wynikami EDA. Gdyby powstał v2 z innego powodu, regułę `.255` stosujemy tylko do UDP. Niepoprawnych adresów IP i multicastu po stronie Src IP nie ma.
- **Duplikaty (wniosek z literatury).** W `flows.parquet` nie ma duplikatów o tych samych 62 cechach i tej samej etykiecie. Czyszczenie usunęło wcześniej 3043 przepływy (8,6%), w tym 2894 WWW (12,6% tej klasy), więc problem jest dużo mniejszy niż „ponad 50% zbędnych próbek” u Jerabka i in. Konflikty etykiet (identyczne cechy, różne etykiety) to 255 przepływów w 122 grupach. W zadaniach głównych (bez Audio) zostaje 163 przepływy: prawie wyłącznie WWW↔Video w Tor-nonTor oraz 1 grupa VoIP NonVPN↔VPN (istotna dla E3).
- **Środowisko:** `.venv` na stacjonarnym był skopiowany z innej maszyny (`C:\Users\Ja\...`). Odtworzony z `requirements.txt`; do pliku dopisany `pytest==9.1.1`.

## 2026-10-22: Schemat oceny modeli (etap 03a)

Projekt: @architect. Decyzje: autor.

- **Zagnieżdżona walidacja krzyżowa po sesjach.**
  - Zewnętrzna: `StratifiedGroupKFold(5)`. Każda sesja jest w teście dokładnie raz, więc ocenione są wszystkie sesje VoIP: 49 w ruchu zwykłym, 25 w VPN, 74 razem.
  - Wewnętrzna: `StratifiedGroupKFold(3)` w `GridSearchCV`, refit na F1 makro. Hiperparametry dobierane są wyłącznie na części treningowej foldu zewnętrznego.
  - Powód: VoIP ma mało sesji, a są one bardzo nierówne (w ruchu zwykłym największa sesja to 30% przepływów, 3 największe to 50%; w VPN 3 największe to 44%). Jeden hold-out 70/30 dałby jedną liczbę bez rozrzutu, a w VoIP VPN ocenę na ok. 7 sesjach.
- **Odstępstwa od planu (§5.1, §5.3):**
  - CV wewnętrzna ma 3 foldy zamiast 5, bo przy 5 foldach VoIP VPN miałby po 4 sesje na fold;
  - E1 (podział losowy) to `StratifiedKFold` 5×3 w tej samej strukturze zamiast hold-outu 70/30, więc różnica E1−E2 wynika tylko z rodzaju podziału.
- **Wyniki** w `reports/results/<eksperyment>/`:
  - F1 makro per fold (średnia, odchylenie, min, max) oraz F1 z predykcji spoza foldu (OOF) i zbiorcza macierz pomyłek;
  - diagnostyka każdego foldu: liczba sesji i przepływów każdej klasy w teście, udział największej sesji testowej;
  - pomocniczo F1 makro ważona sesjami (każda sesja waży tyle samo).
- **Ochrona przed cichym błędem:** fold testowy z mniej niż 2 sesjami którejś klasy przerywa przebieg błędem.
- **Powtórzenia:** `n_repeats=1`. Powtórzoną CV (R=3) dla zadań z VoIP włączamy po pilotażu, jeśli rozrzut między foldami okaże się duży.
- **Model bazowy:** `DummyClassifier(strategy="stratified")`. Przy `most_frequent` F1 makro jest z definicji bardzo niska i nic nie mówi.
- **Struktura kodu:**
  - `src/evaluate.py`: schemat oceny bez I/O, zamrożony od 03a;
  - `src/models.py`: potoki i siatki hiperparametrów;
  - `src/experiments.py`: rejestr zadań i eksperymentów, jedyne miejsce zmian w etapach 03b–05;
  - `src/train.py`: dane, zapis wyników, CLI.
  - Foldy definiujemy na populacji testowej, a trening to populacja treningowa minus sesje foldu testowego. To obsługuje też E3 plain→VPN na tych samych foldach VPN.

**Pilotaż** (`python src/train.py --experiment pilot_03a`, wyniki w `reports/results/pilot_03a/`, kod z commitu `66bb9b0`). Zadanie VoIP vs Video, kampania VPN-nonVPN, ruch zwykły i VPN razem, 5 foldów.

| Model | Podział losowy | Podział po sesjach | Zakres po sesjach (min–max) |
| --- | --- | --- | --- |
| Dummy | 0,515 | 0,519 | 0,50–0,53 |
| k-NN | 0,994 | 0,969 | 0,95–1,00 |
| Drzewo | 0,994 | 0,979 | 0,97–0,99 |
| RF | 0,992 | 0,989 | 0,985–0,996 |

Wartości to F1 makro, średnia z foldów.

- **Rozrzut między foldami jest mały:** odchylenie standardowe nie przekracza 0,023, także w foldzie z największą sesją VoIP. **Decyzja autora: zostajemy przy `n_repeats=1`.**
- **Pomocnicza F1 ważona sesjami:** dla drzewa spada do 0,91, więc pomyłki trafiają głównie w małe sesje.
- **Wysoki wynik to jeszcze nie wniosek:** w zadaniu jest ruch zwykły i VPN, a VoIP to głównie UDP. Wkład `Protocol` i cech TCP sprawdza E4.

## 2026-10-22: E1/E2, odpowiedź na P2 (etap 03b)

Wyniki: `reports/results/03b_tabela.md` (F1 makro per fold, F1 per klasa, accuracy, czasy), `reports/results/e1e2_*`, `e2_gap15_*`, `e2_ippair_*`, rysunki `reports/figures/08–11`. Przebieg z commitu `8a5d4b1`, odtworzenie: `python src/train.py --experiment <nazwa>`, potem `python src/make_figures_03b.py`. Dwa przebiegi dały identyczne wyniki poza czasami. Sekcja o efekcie kampanii w `03b_tabela.md` wymaga lokalnych `predictions.parquet` (poza gitem), więc odtwarza się ją na komputerze stacjonarnym. Słupki błędu na rysunku 09 są orientacyjne: foldy nie są niezależne.

**Decyzje autora:**
- Opcja D (grupowanie po samej nieuporządkowanej parze IP, bez czasu i etykiety) jako analiza wrażliwości E2, tylko RF i Dummy.
- Zadanie 3 usług liczone na **3 foldach zewnętrznych** zamiast 5. Największa sesja VoIP w ruchu zwykłym ma 30% przepływów VoIP. `StratifiedGroupKFold` wyrównuje udział przepływów, nie sesji, więc przy 5 i 4 foldach jej fold dostawał tylko tę jedną sesję VoIP, a ochrona z etapu 03a przerywała przebieg. Przy 3 foldach rozkład sesji VoIP między foldy to 20/22/7. E1 i E2 mają tę samą liczbę foldów, więc różnica E1−E2 jest porównywalna wewnątrz zadania. Schemat oceny (`evaluate.py`) bez zmian.

**F1 makro, średnia z foldów zewnętrznych** (E2 = sesje 5 min):

| Zadanie | Model | E1 losowy | E2 po sesjach | E1−E2 | E2 15 min | E2 para IP |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| WWW vs Video (Tor-nonTor) | Dummy | 0,496 | 0,496 | 0,000 | 0,496 | 0,496 |
| | k-NN | 0,841 | 0,808 | 0,033 | 0,812 | – |
| | drzewo | 0,898 | 0,892 | 0,006 | 0,891 | – |
| | RF | 0,903 | 0,896 | 0,007 | 0,898 | 0,899 |
| VoIP vs Video (VPN-nonVPN) | Dummy | 0,515 | 0,519 | −0,004 | 0,519 | 0,517 |
| | k-NN | 0,994 | 0,969 | 0,025 | 0,969 | – |
| | drzewo | 0,994 | 0,979 | 0,015 | 0,977 | – |
| | RF | 0,992 | 0,989 | 0,003 | 0,986 | 0,987 |
| 3 usługi, ruch zwykły (3 foldy) | Dummy | 0,336 | 0,336 | 0,000 | 0,336 | 0,336 |
| | k-NN | 0,923 | 0,763 | 0,160 | 0,794 | – |
| | drzewo | 0,957 | 0,908 | 0,049 | 0,913 | – |
| | RF | 0,962 | 0,955 | 0,007 | 0,935 | 0,942 |

**Odpowiedź na P2:**
- **Podział losowy wyraźnie zawyża wynik k-NN, słabiej drzewa, a dla RF różnica jest nieodróżnialna od szumu.** W zadaniach wewnątrz kampanii E1−E2 wynosi dla k-NN 0,025–0,033, dla drzewa 0,006–0,015, a dla RF 0,003–0,007, przy odchyleniu między foldami RF 0,003–0,009. Przy 5 foldach zawyżenia dla RF nie da się wykazać. Dummy nie zmienia się, więc różnice pochodzą z modeli, nie z samego podziału.
- **Najmocniej cierpi klasa z małą liczbą sesji.** W zadaniu 3 usług F1 VoIP spada z E1 do E2: k-NN 0,952 → 0,520, drzewo 0,976 → 0,843, RF 0,985 → 0,972. Rozrzut E2 jest tam duży (F1 makro k-NN 0,64–0,84 między foldami): wynik zależy od tego, do którego foldu trafi kilka dużych sesji VoIP. Hipoteza (niesprawdzona w tym etapie): k-NN i drzewo dopasowują się do konkretnych sesji, a RF uśrednia. Przy 3 foldach i kilku dużych sesjach VoIP część różnicy może też wynikać z samego przydziału sesji do foldów.
- **Definicja sesji nie zmienia wniosku w zadaniach wewnątrz kampanii.** Tam próg 15 min zmienia wyniki o ≤ 0,004 (wszystkie modele), a grupowanie po parze IP (liczone tylko dla RF i Dummy) zmienia RF o ≤ 0,003. W 3 usługach RF spada do 0,935 (15 min) i 0,942 (para IP), głównie przez F1 VoIP (0,911 i 0,930), czyli znowu przez kilka dużych grup VoIP. **Uzupełnienie 23.10 (po /gate deep):** te liczby są z cech z przeciekiem `Idle *`. Powtórzone bez skrótów (`e2_bez_skrotow_*`, tabela w `04_e4_tabela.md`): wewnątrz kampanii próg 15 min zmienia wynik o ≤ 0,012 (wszystkie modele), a para IP zmienia RF o ≤ 0,003; w 3 usługach RF spada o 0,015 (15 min) i 0,022 (para IP) przy odchyleniu 0,06–0,10. Wniosek się utrzymuje. Na zestawie `bez_idle` (ze skrótami TCP) para IP obniża RF w VoIP vs Video o 0,021, więc tę różnicę dawały skróty.
- **Wkład efektu kampanii.** RF po sesjach: 3 usługi 0,955, WWW vs Video wewnątrz kampanii 0,896. F1 makro dla 2 i 3 klas nie jest wprost porównywalna, ale czułość Video jest: w zadaniu 3 usług RF rozpoznaje Video z kampanii VPN-nonVPN w 99,7%, a Video z Tor-nonTor (tej samej co WWW) w 84,2%. Tak samo drzewo (99,0% vs 84,1%) i k-NN (95,9% vs 62,0%). Zadanie 3 usług zawyża więc wynik, bo część Video da się odróżnić od WWW po kampanii, a nie po usłudze. Zadanie wewnątrz kampanii jest uczciwszą miarą.
- **Czasy** (średnia na fold, WWW vs Video): predykcja RF ok. 8 µs/przepływ, drzewo < 1 µs, k-NN ok. 95 µs. Strojenie RF ok. 11 s na fold.
- **Wniosek dla kolejnych etapów (do potwierdzenia przez autora):** E3–E5 raportujemy z podziałem po sesjach. RF jest najbardziej odporny na sposób podziału. **Zrewidowane 23.10 (wpis E4): odporność RF wynikała z `Idle *`.**

## 2026-10-23: `Idle *` to znacznik czasu przepływu (przeciek daty nagrania, etap 04)

Wykryte w E3: RF wytrenowany na ruchu zwykłym i testowany na VPN spadł do F1 makro 0,486 (poziom Dummy). Trzy cechy o największej ważności Gini (`Idle Max`, `Idle Mean`, `Idle Min`, razem 0,45) mają wartości rzędu 1,43·10¹⁵.

- **W 16 557 z 32 441 przepływów (51%) `Idle Max` to bezwzględny czas przepływu w µs od 1970 roku (UTC).** Różnica względem kolumny `ts` (czas lokalny) wynosi zawsze 3,0–4,0 h, czyli tyle, co strefa czasowa Kanady ze zmianą czasu. Pozostałe przepływy mają `Idle *` = 0 albo realne wartości (334 przepływy, 5–45 s).
- Udział przepływów ze znacznikiem czasu: od 61% (WWW) do 80% (VoIP zwykły) w każdej grupie usługa × tunel. To błąd CICFlowMeter w liczeniu `Active`/`Idle` (Engelen i in. 2021, wpis z 22.10).
- **Skutek:** model może odczytać datę i godzinę nagrania. W kampanii VPN-nonVPN mediana `Idle Max` to dla VoIP zwykłego 1,4303·10¹⁵, dla Video zwykłego 1,4277·10¹⁵, a dla VoIP VPN i Video VPN 1,4323 i 1,4325·10¹⁵. RF trenowany na ruchu zwykłym uczy się reguły „później → VoIP”, więc 574 z 1015 przepływów Video VPN uznaje za VoIP.
- **Decyzja autora:** `Idle *` traktujemy jako udowodniony przeciek, nie tylko „podejrzany skrót”. E3 liczymy dodatkowo bez `Idle *` (`bez_idle`) i bez wszystkich skrótów (`bez_skrotow`: `Idle *`, `Fwd Seg Size Min`, `FWD/Bwd Init Win Bytes`); zestawy są w `src/experiments.py`.
- **Ryzyko dla E1/E2:** usługi nagrywano w różnych dniach i godzinach, więc wyniki z 03b mogą być zawyżone przez datę także przy podziale po sesjach. Wyników 03b nie zmieniamy; E4 policzy zadania z 03b na zestawach bez `Idle *` i bez skrótów, a raport poda obie wersje.
- **Dla E4 (P1):** `feature_group` w `src/features.py` zalicza `Idle *` do cech czasowych. Wariant „tylko czasowe” z `Idle *` mierzyłby więc datę, a nie dynamikę ruchu. E4 musi to uwzględnić.

## 2026-10-23: E3, odpowiedź na P3 (etap 04)

Wyniki: `reports/results/04_e3_tabela.md` (F1 makro per fold, F1 per klasa, F1 ważone sesjami, sesje VoIP w foldach), `reports/results/e3_*`, rysunek `reports/figures/12_e3_warianty.png`. Przebieg z commitu `83ecc31` (`dirty=false`), odtworzenie: `python src/train.py --experiment <nazwa>`, potem `python src/make_figures_04.py`. Dwa przebiegi dały identyczne wyniki poza czasami.

**Decyzja autora:** wszystkie 4 warianty na **3 foldach zewnętrznych**, żeby rozrzuty były porównywalne. W ruchu zwykłym przy 5 i 4 foldach największa sesja VoIP (62 z 204 przepływów) zostaje sama w foldzie i ochrona z 03a przerywa przebieg. Sesje VoIP w foldach testowych: ruch zwykły 20/7/22, VPN 8/8/9. Wariant zwykły → VPN ma te same foldy VPN co VPN → VPN, a trening to cały ruch zwykły (test w `tests/test_train_cli.py`). Wariant mieszany to zadanie `voip_video_vpncamp` z 03b, tu na 3 foldach.

**Co mierzy E3 w tych danych:**
- Przepływy „VPN” to ruch wewnątrz tunelu (adres interfejsu 10.8.x, prawdziwe adresy docelowe, porty 443/80), nie zaszyfrowany tunel. E3 pyta więc, czy ruch kierowany przez VPN, widziany po dekapsulacji, ma inne cechy przepływu, a nie czy da się sklasyfikować sam tunel.
- Każda grupa usługa × tunel to osobne dni nagrań: Video zwykłe 30.03–1.04.2015, VoIP zwykły 29.04, VoIP VPN 22.05, Video VPN 24.05. Różnica „VPN vs zwykły” to zawsze także różnica sesji i dnia (Razooqi i Pekár [15]).
- E3 jest dwuklasowy, bo w danych nie ma VPN × Browsing.

**F1 makro, średnia (odchylenie) z 3 foldów po sesjach:**

| Zestaw cech | Model | zwykły → zwykły | VPN → VPN | zwykły → VPN | mieszany |
| --- | --- | ---: | ---: | ---: | ---: |
| wszystkie | k-NN | 0,786 (0,202) | 0,972 (0,020) | 0,972 (0,022) | 0,966 (0,026) |
| | drzewo | 0,965 (0,028) | 0,962 (0,025) | 0,838 (0,024) | 0,983 (0,014) |
| | RF | 0,976 (0,031) | 0,985 (0,010) | **0,486** (0,061) | 0,991 (0,007) |
| bez `Idle *` | k-NN | 0,792 (0,194) | 0,971 (0,018) | 0,977 (0,021) | 0,975 (0,033) |
| | drzewo | 0,765 (0,181) | 0,951 (0,028) | 0,922 (0,011) | 0,944 (0,016) |
| | RF | 0,813 (0,236) | 0,976 (0,001) | 0,971 (0,018) | 0,977 (0,015) |
| bez skrótów | k-NN | 0,751 (0,164) | 0,955 (0,012) | 0,936 (0,018) | 0,915 (0,022) |
| | drzewo | 0,752 (0,180) | 0,822 (0,213) | 0,893 (0,007) | 0,865 (0,056) |
| | RF | 0,791 (0,236) | 0,897 (0,111) | 0,947 (0,018) | 0,960 (0,016) |

Dummy: 0,487–0,500 we wszystkich wariantach.

**Odpowiedź na P3:**
- **Nie znaleźliśmy dowodu, że tunel VPN utrudnia rozpoznanie VoIP vs Video.** Bez `Idle *` RF osiąga w VPN → VPN 0,976, a model wytrenowany na ruchu zwykłym i testowany na VPN 0,971. Oba warianty mają te same foldy testowe VPN, więc porównujemy je parami po foldach (sekcja „parami po foldach” w `04_e3_tabela.md`; poprawione po /gate deep 23.10). Odchyleń nie da się porównać wprost: w wariancie zwykły → VPN każdy fold trenuje ten sam model (cały ruch zwykły), więc jego rozrzut to tylko zmienność testu. Różnica RF parami: −0,005 (per fold −0,025 · 0,010 · −0,001); k-NN +0,006, drzewo −0,029. Bez wszystkich skrótów zwykły → VPN jest średnio wyżej (RF +0,050, drzewo +0,071), ale całą przewagę daje jeden fold, w którym VPN → VPN wypada słabo (RF 0,770; parami +0,156, w pozostałych −0,015 i +0,009); k-NN −0,019. Spójnego spadku przy przenoszeniu modelu na VPN nie ma. Porównanie zwykły → zwykły z VPN → VPN jest słabsze, bo F1 makro zależy od proporcji klas w teście (VoIP:Video ok. 1:13 w ruchu zwykłym i 1:5 w VPN); dlatego główną miarą P3 jest porównanie parami.
- **Pozorny spadek przy przenoszeniu modelu to przeciek daty.** Na wszystkich cechach RF zwykły → VPN spada do 0,486 (poziom Dummy), a drzewo do 0,838. Model uczy się z `Idle *` reguły „później → VoIP”, a wideo VPN nagrano po VoIP zwykłym. Po usunięciu `Idle *` RF wraca do 0,971. Bez tej kontroli E3 dałby fałszywą odpowiedź „VPN bardzo utrudnia przenoszenie modelu”. k-NN jest odporny, bo po skalowaniu 4 cechy `Idle *` to 4 z 62 wymiarów.
- **Ruch zwykły jest trudniejszy od VPN, ale przez jedną sesję.** W wariancie zwykły → zwykły wynik zależy od foldu z największą sesją VoIP (62 przepływy, jedna rozmowa): bez `Idle *` RF rozpoznaje w niej 3% przepływów VoIP (pozostałe sesje VoIP 91%), a na wszystkich cechach 100%, bo rozpoznaje ją po dacie. Stąd rozrzut 0,54–0,97. F1 ważone sesjami tego nie ciągnie: RF bez `Idle *` 0,901 w ruchu zwykłym i 0,952 w VPN. To ta sama rozmowa, która w 03b wymusiła 3 foldy.
- **Porównanie z literaturą.** Draper-Gil i in. [1] (C4.5, same cechy czasowe, 10-fold CV losowo, 7 kategorii) podają gorszą precyzję w VPN (0,84 vs 0,89). FlowPic [9] (histogram rozmiar × czas, podział chroniący tylko 5-krotkę) podaje lepszy wynik w VPN (98,4 vs 85,0) i dobre przeniesienie non-VPN → VPN (VoIP 99,4, Video 98,8). Nasz wynik po usunięciu przecieku jest bliżej FlowPic: przeniesienie zwykły → VPN działa. Różnice warunków: 2 klasy zamiast 5–7, cechy CICFlowMeter, podział po sesjach. Razooqi i Pekár [15] zastrzegają, że w ISCX VPN i non-VPN to osobne sesje, więc żaden z tych wyników nie izoluje samego tunelu. Nasze dane mają to samo ograniczenie, a do tego cechy liczone są z ruchu wewnątrz tunelu.
- **Wniosek dla raportu:** pytanie P3 da się na tych danych rozstrzygnąć tylko w wersji „czy ruch przez VPN widziany od środka ma inne cechy przepływu”. Odpowiedź: w zadaniu VoIP vs Video praktycznie nie. Pytanie o sam zaszyfrowany tunel wymaga zbioru z tymi samymi przepływami przed tunelem i po nim (np. [15]) i trafia do ograniczeń.
- **Ranking modeli:** bez `Idle *` RF ≈ k-NN > drzewo w wariantach z testem na VPN. Na wszystkich cechach ranking zwykły → VPN jest odwrócony (k-NN 0,972 > drzewo 0,838 > RF 0,486). To też efekt przecieku.

## 2026-10-23: E4, odpowiedź na P1 i rewizja P2 (etap 04)

Wyniki: `reports/results/04_e4_tabela.md` (F1 makro dla zestawów cech, E1/E2 bez `Idle *`, ważność grup), `reports/results/e4_*` (w tym `importance.csv`), rysunki `reports/figures/13_e4_zestawy_cech.png` i `14_e4_waznosc_grup.png`. Przebieg z commitu `c6d9f5f` (`dirty=false`), odtworzenie: `python src/train.py --experiment <nazwa>`, potem `python src/make_figures_04_e4.py`. `e4_all_*` odtwarza E2 z 03b bit w bit (różnica F1 na każdym foldzie 0,0).

**Decyzje autora:**
- `Idle *` jest w osobnej grupie `przeciek_czasu`, a grupa „czasowe” to tylko `Flow Duration` i IAT (15 cech). W EDA (etap 02, notatnik nieprzeliczany) „czasowe” obejmowały jeszcze `Idle *`.
- Dwa warianty czasowe: `tylko_czasowe` (15 cech) i `czasowe_tempo` (plus 5 cech B/s i pakiety/s, jak cechy czasowe u Draper-Gil i in. [1]). `tylko_rozmiarowe` ma 22 cechy. Żaden zestaw E4 poza „wszystkie” nie ma `Idle *`; `bez_protocol` = `bez_idle` bez `Protocol`.
- Ważność permutacyjna: wszystkie kolumny grupy dostają jedną wspólną permutację wierszy (5 powtórzeń, spadek F1 makro na teście foldu), bo cechy w grupie są silnie skorelowane i permutacja pojedynczych cech zaniża wkład grupy. Obok Gini zsumowany w grupach. Tylko RF, podział po sesjach.
- E1/E2 przeliczone bez `Idle *` jako uzupełnienie P2; wyniki 03b bez zmian.

**F1 makro RF, podział po sesjach** (średnia ± odchylenie po foldach; foldy jak w 03b):

| Zestaw cech | WWW vs Video (Tor-nonTor) | VoIP vs Video (VPN-nonVPN) | 3 usługi (odniesienie, 3 foldy) |
| --- | ---: | ---: | ---: |
| wszystkie (62) | 0,896 ± 0,009 | 0,989 ± 0,006 | 0,955 ± 0,011 |
| bez `Idle *` (58) | 0,853 ± 0,010 | 0,983 ± 0,010 | 0,802 ± 0,124 |
| bez skrótów (55) | 0,797 ± 0,012 | 0,957 ± 0,022 | 0,713 ± 0,095 |
| bez `Idle *` i `Protocol` (57) | 0,852 ± 0,011 | 0,979 ± 0,015 | 0,798 ± 0,121 |
| tylko czasowe (15) | 0,777 ± 0,012 | 0,895 ± 0,040 | 0,643 ± 0,061 |
| czasowe + tempo (20) | 0,785 ± 0,015 | 0,897 ± 0,053 | 0,663 ± 0,062 |
| tylko rozmiarowe (22) | 0,689 ± 0,012 | 0,933 ± 0,040 | 0,715 ± 0,138 |

Dummy: 0,496 / 0,519 / 0,336. Pozostałe modele w `04_e4_tabela.md`.

**Odpowiedź na P1:**
- **Która grupa cech lepiej odróżnia usługi, zależy od pary usług.** WWW vs Video odróżniają głównie cechy czasowe: same czasowe dają RF 0,777, same rozmiarowe 0,689 (wszystkie 3 modele w tej kolejności). VoIP vs Video odróżniają głównie rozmiary: 0,933 vs 0,895 (u k-NN 0,932 vs 0,855). Ważność permutacyjna w modelu bez skrótów mówi to samo: WWW vs Video czasowe 0,263, rozmiarowe 0,047; VoIP vs Video rozmiarowe 0,355, czasowe 0,160. W zadaniu 3 usług wynik jest niejednoznaczny (rozmiarowe 0,715 vs czasowe 0,643 przy odchyleniu do 0,14; permutacja czasowe 0,285 vs rozmiarowe 0,236).
- **Żadna grupa sama nie dorównuje obu razem.** Bez skrótów RF ma 0,797 (WWW vs Video) i 0,957 (VoIP vs Video), czyli więcej niż najlepsza pojedyncza grupa (0,777 i 0,933).
- **Tempo prawie nic nie wnosi.** Dodanie 5 cech B/s i pakiety/s do czasowych zmienia RF o +0,008 / +0,002 / +0,020, a ich ważność permutacyjna wynosi od −0,04 do 0,007 (ujemna = permutacja nieco pomaga, czyli szum).
- **Ile dają skróty.** Spadek RF od „wszystkie” do „bez skrótów”: WWW vs Video 0,099 (z tego `Idle *` 0,043), VoIP vs Video 0,032 (`Idle *` 0,006), 3 usługi 0,242 (`Idle *` 0,153). Na zestawie „wszystkie” `Idle *` (4 cechy) to najważniejsza grupa we wszystkich trzech zadaniach: permutacja obniża F1 o 0,40 / 0,33 / 0,50.
- **Skróty się zastępują.** Po usunięciu `Idle *` jego rolę przejmuje grupa TCP i protokół (permutacja VoIP vs Video 0,258 → 0,393, 3 usługi 0,156 → 0,255). Dopiero po usunięciu `Fwd Seg Size Min` i `Init Win Bytes` spada ona do 0,03–0,06, a ważność przenosi się na czasowe i rozmiarowe. Raport musi więc pokazywać wynik bez wszystkich skrótów, nie tylko bez `Idle *`.
- **`Protocol` jest neutralny.** `bez_idle` → `bez_protocol` zmienia RF o ≤ 0,004 we wszystkich zadaniach (drzewo w 3 usługach −0,059, ale przy odchyleniu 0,13).
- **Czy usunięcie skrótów zmienia ranking modeli: tak, a różnice się zacierają.** Na wszystkich cechach ranking to RF > drzewo > k-NN w każdym zadaniu. Bez skrótów: WWW vs Video RF 0,797 > k-NN 0,791 > drzewo 0,782 (odchylenia ok. 0,01); VoIP vs Video RF 0,957 > k-NN 0,942 > drzewo 0,926 (odchylenia 0,02–0,04); 3 usługi k-NN 0,717 ≈ RF 0,713 > drzewo 0,698 (odchylenia ok. 0,09). Drzewo traci najwięcej (0,110 / 0,053 / 0,210), k-NN najmniej (0,017 / 0,027 / 0,046), więc przewaga drzew na pełnym zestawie wynika w dużej części ze skrótów. RF zostaje najlepszy wewnątrz kampanii, ale z przewagą rzędu odchylenia między foldami.
- **Porównanie z Draper-Gil i in. [1].** Najbliższy ich warunkom jest wariant „czasowe + tempo”: RF 0,785 (WWW vs Video) i 0,897 (VoIP vs Video), drzewo 0,768 i 0,856. Oni podają średnią precyzję C4.5 0,84 (VPN) i 0,89 (non-VPN). Liczby nie są porównywalne wprost. Różnice: narzędzie (ISCXFlowMeter vs CICFlowMeter), liczba cech (23 vs 20; u nas bez `Active *`, które są stałe, i bez `Idle *`, które są przeciekiem), timeout przepływu (u nich 15–120 s, u nas taki, jak w CSV zbioru), klasyfikatory (C4.5 i KNN w Weka vs drzewo, k-NN i RF w scikit-learn ze strojeniem), podział (10-fold CV losowo vs CV po sesjach), metryka (precyzja vs F1 makro), liczba klas (7 kategorii vs 2–3) i zbiór (ISCXVPN2016 vs CIC-Darknet2020).

**Efekt kampanii bez przecieku (kontrola po /gate deep, 23.10).** Test z EDA (RF 200 drzew, `StratifiedGroupKFold` 5 po sesjach, ziarno 42, wideo z ruchu zwykłego, cel: kampania, zbalansowana dokładność) powtórzony na zestawach E4: wszystkie 0,997, bez `Idle *` 0,996, bez skrótów 0,982, tylko rozmiarowe 0,961, tylko czasowe 0,888. Kampanię rozpoznaje się więc z cech ruchu, nie tylko z daty nagrania, i decyzja o zadaniach wewnątrz kampanii jako głównej mierze się utrzymuje.

**Rewizja P2 (wpis z 22.10):**
- **Wniosek „RF najbardziej odporny na sposób podziału” był artefaktem `Idle *`.** Bez `Idle *` E1−E2 w zadaniu 3 usług wynosi RF 0,140 (było 0,008), drzewo 0,113 (było 0,048), k-NN 0,136 (było 0,160). `Idle *` niesie datę nagrania, która jest wspólna dla klasy także między sesjami, więc podział po sesjach nie odcinał RF od tej informacji.
- Wewnątrz kampanii różnice bez `Idle *` są małe dla wszystkich modeli: WWW vs Video RF 0,018, drzewo 0,019, k-NN 0,032; VoIP vs Video RF 0,004, drzewo 0,030, k-NN 0,005.
- **Poprawiony wniosek:** podział losowy zawyża wynik wszystkich modeli tam, gdzie klasa ma mało sesji (3 usługi, VoIP), o 0,11–0,14. Wewnątrz kampanii zawyżenie wynosi do 0,03. Wyniki E3–E5 raportujemy z podziałem po sesjach i bez skrótów. Wniosek z 22.10 zostaje w dzienniku jako zrewidowany.

**Akceptacja (23.10, etap 05):** autor zaakceptował rewizję P2.

## 2026-10-23: Modele finalne i E5 (etap 05)

Kod: `src/finalize.py`, `src/model_store.py`, `src/check_models.py`, `src/e5_audio.py`, testy `tests/test_finalize.py`. Potoki z przebiegu `e45bdf6`, powtórzonego po /gate z `b31a711` z identycznymi plikami `.joblib` (`dirty=false`), Release `models-v1`; `models/metadata.json` w gicie (`856aa2e`). E5 z commitu `856aa2e` (`dirty=false`), wyniki w `reports/results/05_e5/`. Odtworzenie: `python src/finalize.py`, potem `python src/e5_audio.py`.

**Decyzje autora:**
- **Zadania aplikacji:** WWW vs Video (Tor-nonTor) i VoIP vs Video (VPN-nonVPN, ruch zwykły + VPN) jako główne, 3 usługi w ruchu zwykłym jako odniesienie z opisem efektu kampanii. Dla każdego k-NN, drzewo i RF, razem 9 potoków. Opisy zadań są w `metadata.json` (`tasks`).
- **Zestaw cech:** `bez_skrotow` (55 cech), zgodnie z wynikiem E4.
- **Sesje na pokaz:** jeden wspólny zbiór, wyłączony z treningu każdego potoku. W każdej grupie usługa × kampania × tunel losujemy (ziarno 42) 2 sesje mające ≥ 5 przepływów i < 10% przepływów grupy, więc duże rozmowy VoIP zostają w treningu. Daje to 12 sesji i 83 przepływy. Klucz sesji jest trwały: etykieta, usługa, nieuporządkowana para IP, zakres `ts`, liczba przepływów. Pasuje także do surowego `Darknet.CSV` (etap 09). Dopasowanie klucza do innej liczby przepływów przerywa pracę.
- **`metadata.json` w gicie i w Release**, bo zmiany kontraktu z aplikacją mają być widoczne w historii.

**Potoki.** Hiperparametry wybiera wewnętrzna CV po sesjach (3 foldy) na całej populacji zadania bez sesji odłożonych (`evaluate.fit_tuned`). Raportowanym wynikiem zostaje CV z E4 (`e4_bez_skrotow_*`); `metadata.json` do niego odsyła. F1 makro wewnętrznej CV: WWW vs Video k-NN 0,794 / drzewo 0,784 / RF 0,801; VoIP vs Video 0,944 / 0,939 / 0,950; 3 usługi 0,719 / 0,774 / 0,723. To ta sama skala co w E4, więc trening finalny nie odbiega od ocenianego. Na sesjach odłożonych (28–57 przepływów, wynik tylko orientacyjny) RF ma 0,82 / 0,95 / 0,73. Odłożona sesja nie jest niezależnym testem: inne sesje tej samej pary IP i etykiety (po przerwie > 5 min) zostają w treningu, więc odcięta jest sesja, a nie host. Do pokazu to wystarcza, a ocena modeli to CV z E4.

**E5: Audio (5 926 przepływów) przez model 3-klasowy.** Odsetek przepływów RF (drzewo, k-NN):

| Kampania, tunel | WWW | VoIP | Video |
| --- | ---: | ---: | ---: |
| Tor-nonTor, zwykły (1 321) | 29,1 (36,5; 52,5) | 0,2 (0,4; 1,0) | 70,7 (63,1; 46,6) |
| VPN-nonVPN, zwykły (1 081) | 2,4 (4,5; 9,6) | 0,0 (1,5; 1,2) | 97,6 (94,0; 89,2) |
| VPN-nonVPN, VPN (3 524) | 10,8 (14,4; 24,0) | 0,7 (0,5; 1,1) | 88,5 (85,0; 74,9) |

- **Audio model uznaje głównie za Video, prawie nigdy za VoIP.** VoIP to najwyżej 1,5% przepływów i 1,5% sesji (klasa większości w sesji), we wszystkich modelach. Pod względem cech przepływu strumień audio przypomina strumień wideo, a nie rozmowę.
- **Efekt kampanii widać także tu.** W kampanii Tor-nonTor Audio dostaje WWW ok. 12 razy częściej niż w ruchu zwykłym VPN-nonVPN (RF 29,1% vs 2,4%). WWW występuje tylko w kampanii Tor-nonTor, więc część cech kampanii model wiąże z WWW.
- **Przesunięcie VPN jest umiarkowane:** udział WWW rośnie w RF z 2,4% do 10,8%, przy modelu uczonym tylko na ruchu zwykłym. Rozkład per sesja daje ten sam obraz (`e5_tabela.md`). Remis głosów w sesji rozstrzyga kolejność alfabetyczna, więc w krótkich sesjach z remisem wygrywa Video; dlatego główną miarą E5 są przepływy.
- k-NN rozprasza Audio najbardziej (WWW 52,5% w Tor-nonTor), drzewa są bardziej zdecydowane.

**Sprawdzenie na laptopie (18.11, zamyka etap 05).** Klon na laptopie na `1f1f8bd`, bez lokalnych zmian. Python 3.13.15, biblioteki zgodne z `requirements.txt`. `flows.parquet` i `features.json` mają te same SHA-256 co w `data-processed-v1`. Potoki pobrane z `models-v1`. `src/check_models.py` wczytał 9 potoków bez ostrzeżeń: wersje i SHA-256 zgodne z `metadata.json`. Wyniki na sesjach odłożonych są takie same jak na PC (RF 0,821 / 0,945 / 0,726). `pytest -q` → 128 passed. To nie był świeży `git clone`, tylko istniejący folder z czystym drzewem; kontrola sum SHA-256 obejmuje wszystko, co się liczy.

## 2026-11-18: E7 na zbiorze zewnętrznym USBVPN2022 zamiast własnych nagrań (zmiana zakresu etapu 06)

**Decyzja autora.** Własnych nagrań nie robimy. E7 sprawdza modele z `models-v1` na zbiorze z innego laboratorium i innego roku: **USBVPN2022** (Naas, Fesl, „Encrypted VPN Dataset”, Zenodo 10.5281/zenodo.7301756, CC BY 4.0, `encrypted_vpn_dataset.zip` 811,7 MB, MD5 `35a4aef78526440cd6e352de49c4daf2`). Powód: przed prezentacją nie ma czasu na nagrania, a do pokazu potrzebny jest gotowy wynik.

**Odrzucone: oryginalne pliki ISCX VPN-nonVPN 2016.** Z trzech powodów:
- formularz CIC 18.11 nadal zwracał „Server error”, a kopii na Kaggle nie znaleziono;
- to te same nagrania, z których powstała część VPN-nonVPN w CIC-Darknet2020, więc test nie byłby niezależny;
- pliki mają 23 cechy czasowe z ISCXFlowMeter, a potoki wymagają 55 cech `bez_skrotow`.

Kopia na Zenodo (rekord 8035724) ma 69 innych cech (szeregi czasowe przepływu), więc też nie pasuje do potoków.

**Ustalenia dla E7** (wcześniejsze sprawdzenie zbioru: `docs/research/zrodla.md`):
- **Tylko test, bez treningu.** Modele uczone na Darknet oceniamy na całym USBVPN2022. Brak adresów IP nie przeszkadza, bo nie dzielimy tego zbioru na sesje.
- **Klasy:** `non_streaming` → WWW, `streaming` → Video, `meet` → VoIP. `mail` i `ssh` są poza zakresem.
- **Tylko ruch bez VPN.** Przez VPN cały tunel to 1–2 przepływy na klasę, więc część VPN opisujemy samą licznością.
- **Cechy** liczy własny skrypt z `x_packets` według definicji CICFlowMeter. Nie używamy `cicflowmeter` (Python), bo zbiór nie ma PCAP-ów. Przed oceną trzeba porównać rozkłady cech z Darknet.
- **Ruch infrastruktury** (GRE, UDP/9000, UDP/13231, TCP/8291, TCP/10443) i ruch tła usuwamy regułą ustaloną przed oceną modeli, a nie dobraną pod wynik.

Rok 2022 i inna sieć oznaczają, że E7 mierzy łącznie trzy rzeczy: efekt zbioru, zmianę aplikacji i różnicę narzędzia liczącego cechy. Raport ma je rozdzielić tak dalece, jak pozwolą rozkłady cech. Słaby wynik też jest wynikiem.

## 2026-11-18: E7, krok 1: cechy z USBVPN2022 i rozkłady przed oceną (etap 06, sesja 1)

**Kod.** `src/usbvpn.py` (pobranie z kontrolą MD5, JSON czytany strumieniowo prosto z zip, filtr, przepływy), `src/cic_features.py` (55 cech `bez_skrotow`), `src/e7.py rozklady` (KS). Testy na ręcznie policzonych przepływach: `tests/test_cic_features.py`, `tests/test_usbvpn.py`, `tests/test_e7.py`. Archiwum i parquet są w `data/external/` (poza gitem).

**Format danych (rozstrzygnięte na danych).**
- `bytes` to **całkowita długość pakietu IP**: czysty ACK ma `bytes = 52` przy `ip_header_len = 20` i `tcp_header_len = 32`. Ładunek = |bytes| − nagłówek IP − nagłówek TCP (UDP: 8 B).
- Znak `bytes` to kierunek w obrębie rekordu (+ od `port_src` do `port_dst`); rekord pmacct jest dwukierunkowy.
- `tcp_flags` to 6 bitów URG-ACK-PSH-RST-SYN-FIN.
- Wpis z `packets` = k > 1 (k pakietów z tej samej mikrosekundy, bez pól nagłówków; 0,7% wpisów WWW, 4,3% Video, 0,8% VoIP) dzielimy na k pakietów po równo. Nagłówek IP przyjmujemy jako 20 B, nagłówek TCP bierzemy z poprzedniego pakietu, flaga ACK.
- Tylko IPv4 (`ip_header_len` zawsze 20).

**Definicje CICFlowMeter sprawdzone na Darknet.** Każda poniższa zależność zachodzi w 100% przepływów `flows.parquet`:
- długości to ładunek L4 (TCP ≤ 1460 B, z rzadkimi scalonymi segmentami do 48 KB), a `Header Length` to suma nagłówków L4 (UDP 8 B na pakiet);
- `Packet Length Mean/Std/Variance` liczą pierwszy pakiet dwa razy (błąd w `BasicFlow.firstPacket`), a `Average Packet Size` = (suma + ładunek 1. pakietu) / n;
- odchylenia są próbkowe (n − 1);
- `Fwd PSH Flags` to PSH pierwszego pakietu (maksimum 1, nigdy razem z SYN);
- `Down/Up Ratio` = bwd // fwd;
- `Subflow *` = wartość // liczba wszystkich pakietów;
- „Bwd bulk” obejmuje pakiety obu kierunków (jest > 0 także przy 0 pakietach wstecz), a wartość jest obcięta do liczby całkowitej.

Granice przepływu jak w CICFlowMeter: koniec po pakiecie z FIN albo gdy pakiet przychodzi > 120 s od startu (w Darknet max 119 999 999 µs). Po timeoucie kierunek zostaje ze starego przepływu (36 przepływów bez pakietów Fwd).

**Połączenia.** pmacct tnie długie połączenia na rekordy po ok. 120–186 s, a rekordy w pliku nie są posortowane. Rekordy z tym samym protokołem i parą portów łączymy w jeden strumień pakietów i dopiero go tniemy regułami CICFlowMeter (WWW: 46 191 rekordów → 20 744 połączenia). Adresów IP nie ma, więc dwa hosty z tą samą parą portów zostałyby scalone; przy portach efemerycznych to rzadkie.

**Scalone segmenty (GRO karty).** Dotyczą tylko TCP. Scalony ładunek jest zwykle wielokrotnością MSS kierunku (najczęściej 1400 B). Udział przepływów z ładunkiem > 1460 B:

| | ładunek > 1460 B |
| --- | ---: |
| Darknet WWW, Video Tor-nonTor, VoIP | 0% |
| Darknet Video VPN-nonVPN | 8,8% |
| USBVPN2022 przed rozbiciem | 33–43% |

**Wariant domyślny: rozbijamy** pakiety IP > 1500 B na segmenty MSS (MSS = największy ładunek kierunku mieszczący się w MTU) z tym samym czasem i nagłówkiem, a PSH/FIN zostawiamy na ostatnim segmencie. Wariant bez rozbijania jest policzony do porównania (`reports/results/06_e7/bez_rozbijania/`). Średni KS jest w obu wariantach prawie ten sam (0,43), więc ten wybór nie decyduje o wyniku.

**Filtr (ustalony przed oceną).** Jak w `preprocess.py`: protokoły inne niż TCP/UDP i porty tła. Do tego infrastruktura laboratorium: GRE, UDP/9000, UDP/13231, TCP/8291, TCP/10443. Reguły multicast/broadcast nie da się zastosować (brak IP). Usunięte rekordy:

| | rekordy | wpisy `x_packets` |
| --- | ---: | ---: |
| WWW | 8 410 z 46 191 | 12,3 mln z 17,1 mln (głównie GRE i UDP/9000) |
| Video | 1 033 z 3 807 | |
| VoIP | 21 z 72 | |

Po filtrze zostają krótkie próby połączeń na porty inne niż 443/80/STUN (1433, 2323, 5555, 47691…; mediana 2–3 pakiety): 1,1% WWW, 4,7% Video, 11% VoIP. Zostają zgodnie z regułą. Ich usunięcie byłoby dodatkową regułą do decyzji autora przed oceną.

**Czyszczenie** jak w `preprocess.py` (inf/NaN, duplikaty cech w klasie). Próbkowanie nie jest potrzebne: `non_streaming.json` (4 GB) liczy się w ok. 1 min. Wynik: **WWW 42 797, Video 2 914, VoIP 62** przepływów (`data/external/usbvpn_flows.parquet`). VoIP to jedno spotkanie Meet, więc jego wynik będzie bardzo niepewny.

**Rozkłady (KS per cecha i klasa, przed oceną; `reports/results/06_e7/rozklady.md`, `ks_heatmap.png`).**

| porównanie | średni KS |
| --- | ---: |
| USBVPN2022 vs Darknet, cztery porównania | 0,36–0,46 |
| dwie kampanie Darknet na wideo (różnica, po której RF rozpoznaje kampanię z dokładnością 0,997) | 0,17 |

Przesunięcie zbioru jest więc 2–3 razy większe niż efekt kampanii.
- Najbardziej rozjechane: `Bwd Bulk Rate Avg` (0,64–0,73), średnie i odchylenia długości pakietów (0,5–0,7), `Flow Bytes/s` (do 0,78), `Flow IAT Min`.
- Najbliższe: `RST Flag Count`, `Subflow Fwd Packets`, `Fwd PSH Flags`, `Down/Up Ratio` (≤ 0,19).

Przyczyny widać w profilu ruchu:

| | Darknet | USBVPN2022 |
| --- | --- | --- |
| ładowanie stron | ręczne przeglądanie z długimi połączeniami keep-alive | Selenium, krótkie ładowanie strony |
| mediana czasu przepływu | 5–20 s | 0,1 s |
| przepływy z przerwą > 1 s | 56–71% | 12–28% |
| przepływy TCP z FIN | 64–94% | ok. 31% |
| przepływy TCP bez ładunku | 37–56% | 11–31% |
| mediana bajtów na przepływ | 0–1 317 | 7 400–8 250 |
| udział UDP (głównie QUIC) | 0,4–6% (VoIP 62%) | 21–37% |

Przesunięcie dotyczy wszystkich grup cech, także czasowych i liczności, a nie tylko rozmiarów, więc nie wynika z jednego wyboru w ekstraktorze.

**Oczekiwanie przed oceną:** modele dostaną dane spoza rozkładu uczącego, więc słaby wynik E7 jest prawdopodobny i będzie opisany jako efekt zbioru (sposób nagrania, aplikacje 2022, QUIC), nie samej usługi.

**Decyzja autora (18.11, po obejrzeniu rozkładów, przed oceną).** Oba warianty domyślne:
- scalone segmenty TCP **rozbijamy** na segmenty MSS;
- filtr zostaje taki, jak ustalono; krótkie próby połączeń na inne porty zostają w danych.

Do oceny w sesji 2 idzie więc `usbvpn_flows.parquet` z Release `usbvpn-processed-v1`. Wariant bez rozbijania służy tylko do opisu w raporcie.

## 2026-11-18: E7, wynik: modele z CIC-Darknet2020 nie przenoszą się na USBVPN2022 (etap 06, sesja 2)

Kod: `src/e7.py ocena` i `demo`, `src/e7_ocena.py`, `src/darknet_csv.py`, `src/usbvpn.py vpn`; testy `tests/test_e7_ocena.py` (`pytest -q` → 172 passed). Przebieg z `aaaa94c` (`dirty=false`). Wyniki w `reports/results/06_e7/ocena/`: `ocena.md`, `metryki.csv`, `macierze_pomylek.png`, `czulosc_rozbicie.csv`, `cechy_przesuniecie.csv`. Dane: `usbvpn_flows.parquet` z Release `usbvpn-processed-v1` (SHA-256 zgodne). Tylko test: 9 potoków z `models-v1`, bez treningu i bez strojenia. Porównanie z CV z E4 (`e4_bez_skrotow_*`, podział po sesjach).

**F1 makro: CV z E4 → USBVPN2022** (w nawiasie dokładność zbalansowana na USBVPN2022). Proporcje klas są inne niż w Darknet, a dokładność zbalansowana od nich nie zależy.

| zadanie (przepływy USBVPN2022) | k-NN | drzewo | RF | klasa większości |
| --- | ---: | ---: | ---: | ---: |
| WWW vs Video (WWW 42 797, Video 2 914) | 0,791 → 0,503 (0,503) | 0,782 → 0,455 (0,522) | 0,797 → 0,469 (0,512) | 0,484 (0,500) |
| VoIP vs Video (VoIP 62, Video 2 914) | 0,942 → 0,487 (0,488) | 0,926 → 0,532 (0,531) | 0,957 → 0,545 (0,546) | 0,495 (0,500) |
| 3 usługi (jak wyżej) | 0,717 → 0,270 (0,389) | 0,698 → 0,114 (0,348) | 0,713 → 0,108 (0,363) | 0,322 (0,333) |

**Czułość RF: CV → USBVPN2022** (pozostałe modele w `ocena.md`):

| zadanie | WWW | VoIP | Video |
| --- | ---: | ---: | ---: |
| WWW vs Video | 92,1% → 73,9% | – | 79,7% → 28,5% |
| VoIP vs Video | – | 92,1% → 11,3% (7 z 62) | 99,2% → 98,0% |
| 3 usługi | 95,0% → 9,0% | 36,3% → 3,2% | 86,6% → 96,5% |

**Wnioski:**
- **Żaden potok nie rozróżnia usług w USBVPN2022.** Dokładność zbalansowana wynosi 0,49–0,55 w zadaniach 2-klasowych i 0,35–0,39 w zadaniu 3 usług, czyli tyle co zgadywanie (0,5 i 0,333). F1 makro jest na poziomie stałej odpowiedzi „klasa większości” albo niżej.
- **Predykcja prawie nie zależy od prawdziwej usługi.** Wiersze macierzy pomyłek są do siebie podobne. Przykład: RF w WWW vs Video oznacza jako Video 26% przepływów WWW i 28% przepływów Video. Każdy model przypisuje cały nowy ruch do jednego obszaru przestrzeni cech: WWW vs Video głównie do WWW (k-NN 95%), VoIP vs Video i 3 usługi głównie do Video (RF 89–98%).
- **Model 3-klasowy uznaje prawie wszystko za Video** (RF: 91% WWW i 84% VoIP). Tak samo było z Audio w E5. WWW w Darknet pochodzi wyłącznie z kampanii Tor-nonTor, więc obszar „WWW” to w dużej części cechy tej kampanii (długie połączenia keep-alive, przerwy > 1 s). Ruch USBVPN2022 ma inny profil i do tego obszaru nie trafia. To zgodne z efektem kampanii, ale bez osobnego testu jest to interpretacja, a nie dowód.
- **QUIC/UDP.** W Darknet UDP ma 0,4% WWW, 2–6% Video i 62% VoIP, a w USBVPN2022 21–37% przepływów każdej usługi. Model 3-klasowy wszystkie przepływy UDP z WWW uznaje za Video (czułość WWW na UDP 0%, na TCP 11%).
- **Przesunięcie dotyczy też cech, na których opierają się modele.** Średni KS ważony ważnością Gini RF wynosi 0,47 (WWW vs Video), 0,42 i 0,42. Bez ważenia jest to 0,43, 0,42 i 0,42, więc przesunięcie nie omija ważnych cech. WWW vs Video opiera się na przerwach między pakietami (`Flow IAT Max/Min`, `Fwd IAT Max`; KS 0,43–0,68). To zgadza się z profilem ruchu z kroku 1: mediana czasu przepływu 5–20 s → 0,1 s. VoIP vs Video opiera się na rozmiarach i flagach (`ACK Flag Count`, `Packet Length Min`, `Protocol`; KS 0,25–0,56).
- **Czego E7 nie rozstrzyga.** Wynik łączy trzy rzeczy: sposób nagrania (Selenium i krótkie ładowanie stron zamiast ręcznego przeglądania), aplikacje i protokoły z 2022 r. (QUIC) oraz własny ekstraktor cech zamiast CICFlowMeter. Wpływ ekstraktora jest ograniczony, bo definicje cech zgadzają się w 100% przepływów Darknet, a wariant bez rozbijania scalonych segmentów ma ten sam KS (krok 1). Nie da się jednak zbadać, czy usługi w USBVPN2022 są w ogóle rozróżnialne tymi cechami, bez treningu na tym zbiorze, a to wykracza poza ustalenia E7.
- **VoIP to 62 przepływy z jednego spotkania Meet.** Wynik tej klasy (RF 7 z 62) podajemy z licznością i bez wniosków ogólnych.

**Wniosek do raportu:** modele z CIC-Darknet2020 uczą się warunków nagrania co najmniej tak samo jak usługi. Wysoki wynik CV wewnątrz zbioru (nawet po sesjach i bez skrótów) nie oznacza, że model zadziała w innej sieci. Uzupełnia to efekt kampanii z EDA i E4: tam warunki nagrania różnicowały klasy wewnątrz zbioru, tu różnicują zbiory.

**Część VPN: tylko liczności** (`reports/results/06_e7/usbvpn_vpn.md`, 6 typów VPN × 3 usługi, bez filtra). W każdym pliku 98,5–100% wpisów `x_packets` należy do jednego połączenia, czyli do tunelu: L2TP UDP/1701, L2TP IPsec UDP/4500, OpenVPN TCP/1194, PPTP GRE, SSTP TCP/443, WireGuard UDP/13231. Każdy plik ma tylko 1–4 połączenia. Ruch aplikacji jest więc niewidoczny jako osobne przepływy i tej części nie oceniamy. pmacct tnie tunel na rekordy (VoIP 2–4, Video 97–190, WWW 1 009–1 759 na plik), ale wszystkie należą do tego samego połączenia.

**Pliki do pokazu** (`reports/results/06_e7/demo/`, dla `app/demo/` w etapie 09): `usbvpn2022_www_video.csv` (WWW 300 + Video 300, 0,37 MB) i `usbvpn2022_voip_video.csv` (VoIP 62, czyli wszystkie, + Video 300, 0,22 MB). Losowanie z ziarnem 42. Format Darknet.CSV:
- identyfikatory przepływu, 55 cech kontraktu i dwie kolumny `Label` (`NonVPN`; `Browsing`, `Video-Streaming`, `VOIP`);
- adresy zastępcze z RFC 5737 (192.0.2.10 → 198.51.100.10), bo zbiór nie ma IP;
- kolumn, których nie liczymy (`Idle *`, `Init Win Bytes`, cechy stałe), nie ma w pliku, żeby nie wpisywać wymyślonych wartości.

`e7.py demo` sprawdza każdy plik po zapisie: kontrola kolumn z `metadata.json` (`model_store.missing_input_columns`, z etykietą), brak przepływów usuwanych przez filtr tła z `preprocess.py`, cechy zgodne ze źródłem (tolerancja względna 1e-12 na parser `read_csv`). Wszystkie przepływy są w jednej parze IP, więc aplikacja zobaczy je jako jedną sesję na etykietę. `Flow ID` może się powtarzać (przepływy po timeoucie na tej samej parze portów), tak jak w Darknet.CSV, więc aplikacja nie może usuwać duplikatów po `Flow ID`.

**Weryfikacja: `/gate standard 6677412..HEAD`, PASS with notes** (bez uwag CRITICAL i HIGH). Uwaga o rozbijaniu scalonych segmentów: MSS kierunku to największy ładunek pakietu ≤ MTU w rekordzie, więc mały pakiet z danymi obok scalonego bloku daje mały MSS i wiele sztucznych segmentów. Zmierzone na danych: MSS < 536 B ma 0,01–0,29% scalonych segmentów (WWW 602 z 1,14 mln), 536–1199 B 0,16–0,59%, a ≥ 1200 B 99,1–99,7%. Na wynik to nie wpływa, więc zostaje bez zmian, jako zastrzeżenie. Pozostałe uwagi były już opisane (łączenie połączeń bez IP, krok 1) albo mają niską wagę.

## 2026-11-19: E6 wraca: formularz CIC działa (zamyka etap 06)

**Fakt.** 19.11.2026 autor wysłał formularz CIC dla ISCX VPN-nonVPN 2016 (https://cicresearch.ca/CICDataset/ISCX-VPN-NonVPN-2016/). Formularz zadziałał i pokazał katalogi `CSVs` i `PCAPs`. Warunek powrotu z 22.10 jest więc spełniony: formularz działa przed 15.12.2026, a etapy do 05 są w terminie.

**Decyzja autora: wracamy do E6** (etap 07, termin 6.01.2027, PC). Zakres jest węższy niż w planie z 13.10:
- **tylko VoIP vs Video w kampanii VPN-nonVPN**, bo w tej kampanii WWW nie ma osobnych plików, a WWW z Tor-nonTor wprowadziłoby z powrotem efekt kampanii;
- **etykiety przez dopasowanie 5-krotki i czasu do Darknet.CSV**, bo nie wiadomo, jak CIC-Darknet2020 oznaczył rozmowy wideo (`*_video*`); z nazw plików bierzemy tylko wybór archiwów do pobrania;
- **cechy z pierwszych N pakietów liczy `src/cic_features.py`** (definicje CICFlowMeter sprawdzone na Darknet w etapie 06), więc „pełny przepływ” z tego samego skryptu da się porównać z wierszami Darknet.CSV.

Ten sam zbiór odrzuciliśmy 18.11 jako E7, bo to te same nagrania co Darknet. Dla E6 to zaleta, bo pytanie P4 dotyczy tych samych danych, a nie innej sieci.

Etap 06 jest zamknięty. Następny jest etap 07 (`docs/prompty/07_e6_wczesna_klasyfikacja.md`, przepisany pod ten zakres), a potem 08 i 09 według `docs/prompty/README.md`.

## 2026-11-19: E6, sesja 1: przepływy z PCAP-ów ISCX i etykiety z Darknet.CSV (etap 07)

**Dane.** Autor pobrał 5 archiwów `PCAPs` (NonVPN-PCAPs-01..03, VPN-PCAPs-01..02, 26 GB po rozpakowaniu). Leżą w `data/external/iscx_vpn2016/` (poza gitem), a kopie `.zip` w podkatalogu `zip/` zostają (decyzja autora). E6 czyta 60 plików z rozmowami i wideo (`voipbuster`, `*audio*`, `*video*`, `netflix`, `youtube`, `vimeo`; 7,5 GB, 14,5 mln ramek).

**Czytnik: dpkt 1.9.8** (decyzja autora, zamiast NFStream albo własnego czytnika; wpis w `requirements.txt`, laptop go nie potrzebuje). Uzasadnienie: `cic_features` potrzebuje danych o każdym pakiecie (czas, ładunek, nagłówek, flagi). NFStream składa przepływy według własnych reguł i dla pierwszych N pakietów daje tylko długość, kierunek i odstęp. Kod: `src/pcap_flows.py` (format rozpoznawany po zawartości, bo `vpn_hangouts_audio2.pcap` to w środku PCAPNG; Ethernet i raw IP) oraz `src/e6.py przeplywy|dopasuj`. Scalonych segmentów TCP nie rozbijamy, bo CICFlowMeter liczył Darknet z tych samych pakietów.

**Pliki VPN zawierają ruch wewnątrz tunelu.** Większość ma typ łącza raw IP (nagranie z interfejsu tunelu), a `vpn_voipbuster1a/1b` mają typ Ethernet, ale też ruch aplikacji. Dopasowanie do wierszy VPN w Darknet wynosi 85–100% na plik (11 plików), więc bierzemy pliki VPN (otwarta decyzja ze STATUS rozstrzygnięta na danych).

**Dopasowanie etykiet.** Używamy 5-krotki i czasu startu przepływu. Czas w Darknet.CSV to czas lokalny ADT, **UTC−3 h**, ucięty do sekundy. Przesunięcie zmierzono na 10 plikach: różnica wynosi −3 h co do sekundy. Tolerancja to 1 s. Przy kilku kandydatach decydują najpierw te same liczniki pakietów, potem najmniejsza różnica czasu. Różne etykiety oznaczają przepływ niejednoznaczny (0 takich). Jeden wiersz Darknet przypisujemy jednemu przepływowi (425 duplikatów). Wyniki: `reports/results/07_e6/dopasowanie.md`, `dopasowanie_pliki.csv`.
- **Darknet policzono tylko z plików `.pcap`:** wszystkie 21 plików `.pcapng` (wersje `*b`, `*3`, `*4`) ma 0 dopasowań i odpada. Stąd 141 255 z 166 113 przepływów bez dopasowania. W plikach `.pcap` dopasowuje się 76–100% przepływów (vimeo najmniej).
- **Pokrycie wierszy Darknet** (przed filtrem tła): NonVPN Video 96,4%, NonVPN VoIP 96,9%, VPN Video 99,4%, VPN VoIP 95,2%.
- **Etykiety Darknet według plików** (ważne dla interpretacji E3 i E5): **VoIP to tylko VoIPBuster** (`voipbuster*`, `vpn_voipbuster*`). Rozmowy głosowe Facebook, Hangouts i Skype (także VPN) mają etykietę **Audio-Streaming**. Rozmowy wideo (`facebook_video`, `hangouts_video`, `skype_video`) mają etykietę **Video-Streaming**, razem z Netflix, YouTube i Vimeo. Klasa „Video” w projekcie obejmuje więc rozmowy wideo, „VoIP” to jedna aplikacja, a „Audio” z E5 to głównie rozmowy głosowe. Etykiety są jednorodne w obrębie pliku.

**Po filtrze tła i czyszczeniu (jak `preprocess.py`):** NonVPN Video 2 612, NonVPN VoIP 202, VPN Video 982, VPN VoIP 187, razem 3 983. W `flows.parquet` jest odpowiednio 2 712, 204, 1 015 i 187. Plik: `data/external/iscx_e6/e6_flows.parquet`. Pliki źródłowe: Video NonVPN 20, VoIP NonVPN 2, Video VPN 4, VoIP VPN 2. Sesje (przerwa 5 min): VoIP NonVPN 53 sesje, największa ma 31% klasy (jak w Darknet); VoIP VPN 25 sesji (17%); Video NonVPN 462 sesje (4%); Video VPN 138 sesji (12%).

**Zgodność cech pełnego przepływu z Darknet.CSV** (`zgodnosc_cech.csv`): **95,5% przepływów ma wszystkie 55 cech równe** wierszowi Darknet, a 97,1% ma wszystkie w granicy 1%. Pozostałe ok. 4% różnią się liczbą pakietów (Total Fwd Packet równe w 95,9%), czyli granicami przepływu. Definicje z E7 potwierdzają się więc na tych samych pakietach.

**Poprawka `cic_features`: `Fwd Act Data Pkts` nie liczy pierwszego pakietu** (`firstPacket` w CICFlowMeter nie zwiększa licznika). W całym Darknet zawsze `Fwd Act Data Pkts ≤ Total Fwd Packet − 1`, a w UDP równość z `Total Fwd Packet − 1` zachodzi w 99,7% przepływów. Przed poprawką wynik był o 1 za duży, gdy pierwszy pakiet miał ładunek (wszystkie UDP, 77% zgodności tej cechy). E7 (USBVPN2022) policzono starą definicją: przepływy z ładunkiem w 1. pakiecie mają tam tę cechę o 1 większą. Wyników E7 nie przeliczamy (NIE RUSZAJ w etapie 07). Przy wyniku na poziomie zgadywania przesunięcie jednej cechy o 1 pakiet nie zmienia wniosku. Przy ponownym przebiegu E7 wartości tej cechy będą inne.

**Do sesji 2:** zadanie VoIP vs Video w kampanii VPN-nonVPN, czyli VoIP 389 przepływów. Największa sesja VoIP to 202 · 0,31 ≈ 62 przepływy, około 16% klasy, więc poniżej 1/5 przy 5 foldach. Sprawdzić przed przebiegiem.

## 2026-11-20: E6, wynik: 5 pierwszych pakietów wystarcza do VoIP vs Video (etap 07, sesja 2, P4)

**Cechy z pierwszych N pakietów** (`src/e6.py prefiksy`, N = 5, 10, 20, 50). Ponownie czytamy PCAP-y i liczymy 55 cech `bez_skrotow` z `pk[:N]` tym samym `cic_features`. Wszystkie 3 983 przepływy z `e6_flows.parquet` znalazły się w PCAP-ach. Cechy pełnego przepływu są identyczne z `e6_flows` (0 różnic). Żaden wariant nie dał wartości inf ani NaN, więc populacja jest ta sama dla każdego N. Plik: `data/external/iscx_e6/e6_prefiksy.parquet` (poza gitem), raport: `reports/results/07_e6/prefiksy.md`.

**Przepływy są krótkie:** mediana to 6 pakietów. Dłuższych niż N jest: Video 53% (N = 5), 29% (10), 20% (20), 10% (50); VoIP 63%, 55%, 47%, 37%. Tylko w tych przepływach cechy z N pakietów różnią się od pełnych.

**Dwie populacje (decyzja autora):**
- `wszystkie`: 3 983 przepływy, a przepływ krótszy niż N ma cechy z wszystkich swoich pakietów, czyli tak jak przy klasyfikacji w chwili N-tego pakietu. 5 foldów: największa sesja VoIP ma 16% klasy, każdy fold ma ≥ 7 sesji VoIP.
- `min20`: przepływy z ≥ 20 pakietami, czyli czysty efekt obcięcia dla N = 5, 10, 20. Video 734 / 264 sesje, VoIP 185 / 40 sesji. 3 foldy: największa sesja VoIP ma 33,5% klasy, a każdy fold ma 12–14 sesji VoIP.

**Schemat oceny** (`src/e6_ocena.py`): jak E2 `voip_video_vpncamp`, czyli warstwy usługa × tunel, podział po sesjach (5 min), dummy, k-NN, drzewo i RF z siatkami z 03a. W populacji każdy wariant N ma te same przepływy w tej samej kolejności, więc i te same foldy, a różnice między N są parami. Wyniki: `reports/results/07_e6/ocena/` (`e6_tabela.md`, `summary.csv`, `folds.csv`, `run.json`, przebieg z czystego drzewa). Rysunek: `reports/figures/15_e6_pierwsze_pakiety.png`.

**Punkt odniesienia odtwarza Darknet.** Pełny przepływ w E6 daje RF 0,957 ± 0,038, k-NN 0,939, drzewo 0,930. E4 `bez_skrotow` na `flows.parquet` (to samo zadanie) daje 0,957 ± 0,022, 0,942, 0,926. Przepływy z PCAP-ów są więc zamiennikiem danych z Darknet.CSV.

**Wynik, F1 makro, średnia ± odchylenie po foldach:**

| Populacja | Model | N = 5 | N = 10 | N = 20 | N = 50 | pełny |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| wszystkie | RF | 0,975 ± 0,010 | 0,958 | 0,958 | 0,959 | 0,957 ± 0,038 |
| wszystkie | k-NN | 0,954 | 0,945 | 0,942 | 0,950 | 0,939 |
| wszystkie | drzewo | 0,952 | 0,929 | 0,950 | 0,933 | 0,930 |
| min20 | RF | 0,967 | 0,945 | 0,937 | – | 0,968 |
| min20 | k-NN | 0,953 | 0,963 | 0,967 | – | 0,943 |
| min20 | drzewo | 0,937 | 0,962 | 0,959 | – | 0,940 |

Dummy: 0,50–0,52. Dokładność zbalansowana zachowuje się tak samo (RF w `wszystkie`: 0,976 przy N = 5, 0,962 pełny).
- RF parami (te same foldy), N minus pełny: w `wszystkie` przy N ≥ 10 |Δ| ≤ 0,006 w każdym foldzie, przy N = 5 od −0,007 do +0,071.
- W `min20` RF przy N = 10 i 20 traci tylko w jednym foldzie (−0,07 i −0,09), w pozostałych |Δ| ≤ 0,006. Spadek nie jest więc monotoniczny w N, tylko pochodzi z jednego foldu. W tym foldzie F1 ważone sesjami spada do 0,84, czyli dotyczy kilku sesji VoIP. k-NN i drzewo w `min20` nie tracą przy żadnym N.

**Różnica parami N − pełny, F1 makro, średnia ± odchylenie po foldach** (`folds.csv`):

| Populacja | Model | N = 5 | N = 10 | N = 20 | N = 50 |
| --- | --- | ---: | ---: | ---: | ---: |
| wszystkie | RF | +0,019 ± 0,032 | +0,001 ± 0,005 | +0,001 ± 0,004 | +0,002 ± 0,004 |
| wszystkie | k-NN | +0,014 ± 0,028 | +0,006 ± 0,031 | +0,003 ± 0,030 | +0,010 ± 0,033 |
| wszystkie | drzewo | +0,022 ± 0,050 | −0,001 ± 0,055 | +0,020 ± 0,045 | +0,003 ± 0,043 |
| min20 | RF | −0,001 ± 0,003 | −0,023 ± 0,040 | −0,031 ± 0,049 | – |
| min20 | k-NN | +0,009 ± 0,043 | +0,019 ± 0,041 | +0,024 ± 0,029 | – |
| min20 | drzewo | −0,003 ± 0,046 | +0,022 ± 0,019 | +0,019 ± 0,017 | – |

Liczby z populacji `wszystkie` (5 foldów) i `min20` (3 foldy) nie są porównaniem między sobą. Każda populacja ma własny punkt odniesienia.

**Odpowiedź na P4.** Przy 5 pierwszych pakietach przepływu nie wykryliśmy różnicy względem pełnego przepływu w VoIP vs Video (kampania VPN-nonVPN). Wszystkie różnice parami mieszczą się w rozrzucie między foldami. To brak wykrytej różnicy przy 3–5 foldach, a nie dowód równoważności. W praktyce **5 pakietów wystarcza** na tych danych. Hipoteza z planu („kilkanaście–kilkadziesiąt pakietów”) zakładała więcej.

**Zastrzeżenia (do raportu):**
- „VoIP” w Darknet to tylko VoIPBuster (wpis E6, sesja 1): 2 pliki źródłowe na tunel. Wynik mówi, że po 5 pakietach da się odróżnić VoIPBuster od wideo, a nie dowolną aplikację VoIP. Możliwe, że pierwsze pakiety (sygnalizacja, nawiązanie połączenia) mają rozmiary charakterystyczne dla aplikacji. Tego nie sprawdzaliśmy.
- `Protocol` sam nie rozdziela klas: 39% przepływów VoIP to TCP, 7% przepływów Video to UDP.
- Te same nagrania i warunki co Darknet. Po E7 (modele nie przenoszą się na USBVPN2022) wynik dotyczy tego zbioru, a nie ruchu w ogóle.
- Połowa przepływów ma ≤ 6 pakietów, więc w populacji `wszystkie` większość przepływów przy N ≥ 10 ma cechy pełne. Dlatego wniosek opieramy też na `min20`, gdzie każdy przepływ jest obcięty.

## 2026-11-20: Zestawienie wyników (etap 08)

Wynik: `reports/wyniki.md` (odpowiedzi na P1–P4, oś opowieści, efekt kampanii, E3, E5, E6, E7, ograniczenia) i `reports/wyniki_tabele.md` (tabele T1–T7 ze ścieżką źródła przy każdej). Wszystko odtwarza `python src/make_figures_08.py`. Skrypt z `reports/results/` tylko czyta. `tests/test_wyniki.py` sprawdza trzy rzeczy: ponowne uruchomienie daje tę samą treść tabel, nic nie zmienia się w `reports/results/` i każda liczba dziesiętna z `wyniki.md` jest w tabelach jako cała liczba. Etap od `e5cf6e6`.

**Decyzje autora:**
- **Rysunki: raport i slajdy.** Rysunki 08–15 zostają do raportu bez zmian. Skrypty 03b/04/04_e4/07 mają osobne `figures()`, więc orkiestrator rysuje je bez zapisu ich tabel do `reports/results/`, a pliki PNG są bajt w bajt takie jak dotąd. Nowe rysunki do raportu: 16 (E5, Audio) i 17 (E7). Slajdy 16:9 w `reports/figures/slajdy/`: S1 oś opowieści, S2 efekt kampanii, S3 E3, S4 E6, S5 E7. Na slajdach jest tylko RF i poziom zgadywania, bez punktów foldów. Rysunki 01–07 zostają z notebooka EDA, poza skryptem.
- **Test kampanii jako wynik w `reports/results/` (powrót do etapu 04).** Liczby 0,997 / 0,982 były dotąd tylko w notebooku i w kontroli z 23.10. `src/campaign_test.py` (commit `217d2d0`, przebieg `dirty=false`) zapisuje `reports/results/04_kampania/` i odtwarza je co do tysięcznej we wszystkich zestawach cech (wszystkie 0,997, bez `Idle *` 0,996, bez skrótów 0,982, tylko rozmiarowe 0,961, tylko czasowe 0,888).
- **S1 bez liczby z literatury.** Wynik Rust-Nguyen i Stamp (~0,92, 8 klas, IP w cechach, podział losowy) zostaje w tekście raportu, nie na rysunku z naszymi krokami.

**Nowe w zestawieniu:**
- Czułość Video w zadaniu 3 usług bez skrótów (RF, E2): Video z VPN-nonVPN 0,965, z Tor-nonTor 0,752 (z wszystkimi cechami było 0,997 i 0,842). Efekt kampanii w zadaniu 3 usług zostaje także po usunięciu skrótów. T2 wymaga lokalnych `predictions.parquet`, więc odtwarza się na PC.
- T1 liczy E1−E2 z niezaokrąglonych średnich, więc kilka różnic różni się o 0,001 od tabeli z wpisu 22.10. Przykłady: drzewo w WWW vs Video +0,007 (było 0,006), RF w 3 usługach +0,008 (było 0,007). Wnioski się nie zmieniają. Obowiązuje T1.

**Weryfikacja: `/gate standard e5cf6e6..68c4520`, PASS with notes** (bez CRITICAL i HIGH). Poprawione:
- test liczb porównuje całe liczby, a nie podciągi; dwie liczby zaokrąglone ręcznie w `wyniki.md` zastąpione wartościami z tabel;
- tabele E1–E4 składane tymi samymi funkcjami co rysunki 08–14 (pliki eksperymentów), a nie z plików zbiorczych `03b_folds.csv` itd., żeby rysunki i tabele nie mogły pokazać różnych przebiegów;
- `wyniki_tabele.md` zapisywany z LF.

Zostaje: `04_kampania/tabela.md` ma kropkę dziesiętną, jak inne tabele generowane przez skrypty eksperymentów. Plik jest w `reports/results/`, więc zmiana wymagałaby nowego przebiegu. `campaign_test.py` importuje `train._git_state`, tak jak `e5_audio.py`, `e6_ocena.py` i `e7.py`.

## 2026-11-20: Aplikacja Streamlit i pliki do pokazu (etap 09)

Wynik: `app/streamlit_app.py` (sam interfejs) i `src/app_logic.py` (logika bez Streamlit). Aplikacja wybiera zadanie i model z `models/metadata.json` i przyjmuje plik demo albo własny CSV w formacie Darknet.CSV. Kolumny sprawdza `model_store.missing_input_columns`. Ruch tła usuwa `preprocess.background_reason`, a do tego odpadają wiersze z inf/NaN; duplikatów aplikacja nie usuwa. Pokazuje klasę i pewność przepływów, rozkład klas i najważniejsze cechy, a przy etykietach także macierz pomyłek i F1. Instrukcja jest w README. Etap od `e8338df`.

**Decyzje autora:**
- **Pliki demo z Darknet: jeden na kampanię, z ruchem tła.** `darknet_tor_www_video.csv` to 4 sesje odłożone (WWW 12, Video 16) i 40 przepływów tła (DNS). `darknet_vpn_voip_video.csv` to 8 sesji (VoIP 30, Video 25) i 48 przepływów tła (LLMNR, DNS, NetBIOS, Dropbox, NTP, SNMP, inne protokoły). Tło to najwyżej 10 losowych przepływów tła hostów sesji z jej okna czasowego (ziarno 42). Wycina je `src/demo_files.py` z surowego Darknet.CSV (tylko PC). Pliki E7 to kopie z `reports/results/06_e7/demo/`.
- **Ważność cech:** dla drzewa i RF to Gini z modelu. Dla k-NN to ważność permutacyjna na wgranym pliku (spadek F1 makro, 5 powtórzeń, najwyżej 200 przepływów, ziarno 42), liczona tylko wtedy, gdy plik ma etykiety z klas zadania. Poniżej 100 przepływów aplikacja ostrzega, że kolejność cech jest niepewna.

**Ustalenia:**
- Przepływy sesji w plikach demo to dokładnie przepływy z `flows.parquet` (liczba zgodna z `n_flows`). Deduplikacja w `preprocess.build` działa na całym zbiorze, więc w oknie sesji WWW 2 wiersze są kopiami przepływów spoza okna, a te mogły być w treningu. Do pliku nie trafiają. Przepływów hostów sesji z innymi adresami też nie bierzemy, bo należą do innych sesji.
- F1 (makro) w aplikacji to średnia po klasach obecnych w etykietach pliku (uwaga z /gate). Plik z jedną klasą nie ma wtedy F1 zaniżonego zerem dla klasy bez etykiet, a aplikacja ostrzega, że wynik nie jest porównywalny z walidacją.
- Plik powyżej 50 000 przepływów dostaje komunikat: k-NN liczyłby minutami.
- Czas na PC: wynik poniżej 0,2 s; ważność permutacyjna k-NN 1–3 s na plikach Darknet i ok. 7 s na plikach E7 (liczona na końcu strony, z cache).
- F1 (makro) RF na plikach demo: WWW vs Video na pliku Tor 0,821 (28 przepływów), VoIP vs Video na pliku VPN 0,945 (55 przepływów), na plikach E7 ok. 0,50, czyli poziom zgadywania, jak w E7. Na tak małych plikach to ilustracja, nie wynik.

**Weryfikacja: `/gate standard e8338df..25554f2`, PASS with notes** (bez CRITICAL i HIGH, bez wycieku z holdoutu). Poprawione: F1 po obecnych klasach (także w ważności permutacyjnej), limit cache wgranych plików (3) i klucz cache plików demo z czasem modyfikacji, limit 50 000 przepływów, błąd odczytu pliku (`OSError`) jako komunikat. Zostaje: aplikacja mapuje etykietę z `strip()`, a `preprocess.load_raw` bez niego. Wspólna funkcja wymagałaby zmiany `load_raw`, na którym zbudowano `flows.parquet`.

**Kontrola w czystym klonie (27.11, zamyka etap 09).** Decyzja autora: kontrolę zrobiliśmy na PC, nie na laptopie. Świeży `git clone` z GitHuba na `aa56843` w katalogu tymczasowym, nowy venv (Python 3.13.2, sklearn 1.9.1, pandas 3.0.6, streamlit 1.65.0 z `requirements.txt`). Pobrane z Releases: `models-v1` (9 potoków) i `data-processed-v1` (tego potrzebuje `check_models.py`, nie sama aplikacja). `src/check_models.py`: 9 potoków, wyniki na sesjach odłożonych jak 18.11 (RF 0,821 / 0,945 / 0,726). `pytest -q` → 242 passed, 1 skipped (T2 potrzebuje lokalnych `predictions.parquet`). `streamlit run --server.headless true` odpowiada na `/_stcore/health` po ok. 1 s. Przejście `streamlit.testing.AppTest` przez 4 pliki demo × 3 zadania × 3 modele (36 kombinacji): bez wyjątków i bez komunikatów błędu. Czas jednej kombinacji z drzewem lub RF: 0,04–0,12 s. Z k-NN do 7,5 s, z czego większość to ważność permutacyjna na plikach E7 (najdłużej 3 usługi na `usbvpn2022_voip_video.csv`). Pierwsze uruchomienie aplikacji trwa 2,7 s. F1 na plikach Darknet zgadza się z `check_models.py`. Zostaje: przed pokazem uruchomić aplikację na laptopie (etap 13, próba generalna), bo laptop może liczyć k-NN wolniej.

## 2026-11-27: Dokumentacja do odtworzenia wyników i pokazu (etap 10)

**README dla osoby z zewnątrz** (`README.md`): polecenia w PowerShell 5.1, venv przez `py -3.13`, dalej `.venv\Scripts\python`. Dwie ścieżki:
- **szybka:** potoki z `models-v1`, aplikacja, osobno kontrola modeli (`check_models.py` potrzebuje też `data-processed-v1`) i `pytest`;
- **pełna:** dane z surowego zipa, E1–E4 (`train.py` w pętli po rejestrze), test kampanii, potoki finalne i E5, E7, opcjonalnie E6, a na końcu tabele, rysunki i pliki demo. Rysunki idą na koniec, bo `reports/figures/` nie jest wyłączony z flagi `dirty`. Każdy krok sprawdza się przez `git status` / `git diff` na plikach śledzonych.

**Decyzje autora:**
- pobieranie z Releases przez `curl.exe` z bezpośrednimi linkami, bez logowania, bo `gh release download` wymaga `gh auth login` także dla publicznego repo; `gh` zostaje w `docs/srodowisko.md` (tylko autor);
- usunięte: `src/`, `app/`, `notebooks/`, `reports/.gitkeep` (katalogi mają pliki), `reports/raport_postepow.html` (nic do niego nie odsyłało) i wpis `.docx` w `.gitignore`; sam plik `.docx` przeniesiony poza repo, na Pulpit.

**E6 w README jest opcjonalny:** PCAP-y ISCX VPN-nonVPN 2016 udostępnia tylko CIC przez formularz, więc ich nie rozpowszechniamy; bez nich zostają wyniki z `reports/results/07_e6/`.

**Kontrola: subagent w świeżym klonie** (`44797f9`, katalog tymczasowy, PowerShell 5.1, bez `gh` i bez dostępu do katalogu roboczego) wykonał README dosłownie:
- szybka ścieżka: 9 potoków (21,8 MB), `check_models.py` OK (RF 0,821 / 0,945 / 0,726, jak 18.11), `pytest` 242 passed i 1 skipped (T2);
- pełna ścieżka, krok 1: `preprocess.py` w 2 s, liczności 141 530 → 63 218 → 35 517 → 32 441, `git status` pusty, a `flows.parquet` i `features.json` są bajtowo identyczne z `data-processed-v1`;
- pełna ścieżka, krok 2: `e1e2_voip_video_vpncamp` w 41 s, `summary.csv` bez zmian (RF po sesjach 0,989), w `folds.csv` zmieniają się tylko czasy.

**Jedyne wyjście poza README:** przy pierwszym uruchomieniu Streamlit pyta o e-mail, a bez konsoli kończy się kodem 255. Poprawka: `showEmailPrompt = false` w `.streamlit/config.toml` (przeglądarka nadal otwiera się sama). Sprawdzone tym samym poleceniem z pustym katalogiem domowym (bez `credentials.toml`) i zamkniętym stdin: `/_stcore/health` zwraca `ok`. Pozostałe uwagi subagenta poprawione w README: `curl.exe -sS` (bez paska postępu), czas kroku 1, kontrola `git diff --exit-code` na `summary.csv`, nowe pola w starszych `run.json`, sprawdzenie aplikacji przez `/_stcore/health`.

Niesprawdzone w tym etapie: reszta pełnej ścieżki (wszystkie eksperymenty, `finalize.py`, E7, rysunki), zgodnie z GOTOWE GDY.

## 2026-11-27: Raport pisemny, pierwsza wersja i recenzja (etap 11)

**Decyzje autora na start etapu:**
- raport piszemy w Claude Docs (https://claude.ai/artifact/5jb91L7mm6JtKQutK3Xkd1), a eksport trafia do `docs/raport.md` z linkami do rysunków w `reports/figures/`;
- objętość ok. 12–15 stron, cytowania jak we wstępie M1 (Autor i in., rok, plus numerowana lista literatury);
- układ według zaleceń edytorskich PWr (WPPT), bo oficjalnego wzoru wydziału nie znaleźliśmy; spis treści dodajemy przy eksporcie do Worda lub PDF.

**Recenzja (`/recenzja`, agent `critic`, z perspektywy prowadzącego): 7/10.** Recenzent sprawdził ok. 40 liczb z T1–T7 i z tego dziennika, wszystkie się zgadzały. Top 5 problemów dotyczyło interpretacji i redakcji, nie liczb:
1. miejsca „do uzupełnienia” i zdanie, które przypisywało prowadzącemu akceptację wariantu A i filtra tła (21.10 zaakceptował tylko dwa zadania wewnątrz kampanii i E3 w wersji dwuklasowej);
2. P2 i P3 rozstrzygane na zestawie bez `Idle *`, choć za wiarygodny raport uznaje zestaw bez skrótów;
3. mało opisu samego ruchu;
4. naciągane werdykty hipotez P1, P2 i P4;
5. pominięte alternatywne wyjaśnienia (skład aplikacji w klasie Video, F1 0,108 poniżej Dummy w E7).

**Decyzja autora: Top 5 bez nowych przebiegów.** Wszystkie 31 sugestii przyjęte. Liczby pochodzą z T1–T7, z tego dziennika i z `reports/results/e3_bez_skrotow_*/folds.csv`. Zmiany:
- rozdz. 3: E1 policzony tylko na wszystkich cechach i bez `Idle *`, więc P2 rozstrzygamy na zestawie bez `Idle *`, a P3 podajemy w obu wersjach;
- 4.5: E3 bez skrótów (+0,050 daje jeden fold z +0,156). Słaby fold zwykły → zwykły to fold z największą rozmową VoIP: 62 z 68 przepływów VoIP w teście, F1 VoIP 0,09;
- tabela 7.1: werdykty P1–P4; P1 i P2 „częściowo”, P3 „nie potwierdzona”, P4 „potwierdzona z zapasem”;
- rys. 2.1 (`03_kluczowe_cechy.png`) z opisem profilu klas, tabela 4.3 z profilem ruchu Darknet a USBVPN2022, czułości per klasa w E7;
- inicjały autorów w literaturze sprawdzone na arXiv i Zenodo. arXiv:2608.30000 istnieje.

**Celowo pominięte:** macierze pomyłek. `11_macierze_rf.png` pochodzi z E2 na wszystkich cechach (z `Idle *`), więc nie pasuje do zestawu bez skrótów. Zamiast nich w tekście są czułości per klasa. Rys. 4.1 (slajd S1) zostaje, choć recenzent pisze, że powiela tab. 4.1.

**Zostaje:** prowadzący na stronie tytułowej, spis treści przy eksporcie i drobne punkty recenzji:
- cytowanie „powyżej 95%” w 1.1;
- skala w procentach a 0–1;
- suma liczności grup cech w 3.2;
- wyjaśnienie, dlaczego N = 5 wypada lepiej niż pełny przepływ w E6;
- 4 nagrania VoIP w ograniczeniach;
- ścieżki plików w podpisach rysunków.

Potem druga recenzja na zmienionych częściach.

## Do sprawdzenia w eksperymentach

- ~~`FWD Init Win Bytes`, `Bwd Init Win Bytes`: sprawdzić ich ważność w E4.~~ Sprawdzone 23.10 (wpis E4): po usunięciu `Idle *` grupa TCP i protokół staje się najważniejsza w VoIP vs Video, a po usunięciu `Init Win Bytes` i `Fwd Seg Size Min` jej wkład spada do 0,03–0,06.
- ~~`Protocol`: zobaczyć wynik bez niej.~~ Sprawdzone 23.10: zmiana RF ≤ 0,004.
