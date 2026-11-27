# Klasyfikacja ruchu sieciowego (WWW, VoIP, wideo) z wykorzystaniem ML

Projekt na przedmiot *Inżynieria ruchu* (Politechnika Wrocławska, telekomunikacja, 2026/27). Autor: Piotr Cząstkiewicz.

**Cel.** Sprawdzić, czy z samych statystyk przepływów (bez treści pakietów) da się rozpoznać usługę: przeglądanie WWW, VoIP albo wideo, także w ruchu przez VPN. Drugi cel to uczciwa ocena tych wyników: podział losowy kontra podział po sesjach, cechy będące skrótami oraz test na zbiorze z innego laboratorium.

**Wynik.** Random Forest na CIC-Darknet2020, podział po sesjach, F1 makro:

| Zadanie | wszystkie cechy | bez skrótów | inny zbiór (USBVPN2022) |
| --- | ---: | ---: | ---: |
| WWW vs Video | 0,896 | 0,797 | 0,469 |
| VoIP vs Video | 0,989 | 0,957 | 0,545 |
| 3 usługi | 0,955 | 0,713 | 0,108 |

Część cech to skróty. `Idle *` zawiera datę nagrania, a `Init Win Bytes` i `Fwd Seg Size Min` zależą od systemu nagrywającego. Po ich usunięciu wynik spada, a na innym zbiorze wszystkie modele są na poziomie zgadywania. Wysoki wynik wewnątrz zbioru opisuje więc w dużej części warunki nagrania, a nie tylko usługę. Odpowiedzi na pytania badawcze P1–P4: [reports/wyniki.md](reports/wyniki.md). Dziennik decyzji: [docs/decyzje.md](docs/decyzje.md).

- **Dane:** CIC-Darknet2020, czyli ruch Non-Tor, NonVPN i VPN z klasami Browsing, VOIP i Video-Streaming (32 441 przepływów po czyszczeniu). E7 testuje modele na USBVPN2022, bez treningu na nim.
- **Modele:** DummyClassifier (punkt odniesienia), k-NN, drzewo decyzyjne, Random Forest. Każdy jest zapisany jako cały potok (skalowanie + model).
- **Pokaz:** aplikacja Streamlit `app/streamlit_app.py` z plikami w `app/demo/`.

## Struktura repozytorium

```text
app/         streamlit_app.py (aplikacja), demo/ (pliki CSV do pokazu)
data/        dane, poza gitem: raw/ (Darknet.CSV), processed/ (flows.parquet), external/ (E6, E7)
docs/        decyzje.md (dziennik decyzji), plan_projektu.md, srodowisko.md, research/ (źródła)
models/      metadata.json (w gicie) i 9 potoków .joblib (Release models-v1)
notebooks/   01_eda.ipynb (eksploracja danych z wynikami)
reports/     wyniki.md i wyniki_tabele.md (zestawienie), results/ (wyniki przebiegów), figures/
src/         dane: preprocess.py, features.py, inspect_raw.py
             ocena: experiments.py (rejestr eksperymentów), train.py, evaluate.py, models.py, importance.py
             modele finalne i E5: finalize.py, model_store.py, check_models.py, e5_audio.py
             E6: pcap_flows.py, e6.py, e6_ocena.py · E7: usbvpn.py, cic_features.py, e7.py, e7_ocena.py
             test kampanii: campaign_test.py
             aplikacja: app_logic.py, darknet_csv.py, demo_files.py
             rysunki i tabele: make_figures_*.py, figures_08.py, wyniki_dane.py, wyniki_tabele.py
tests/       testy pytest
```

## Instalacja (Windows, PowerShell)

Wymagania: Python 3.13 i git. Polecenia uruchamiasz w PowerShell, w katalogu repozytorium. Na Windows `python` bywa zaślepką ze sklepu Microsoft, dlatego venv zakładamy przez `py -3.13`, a dalej używamy `.venv\Scripts\python`.

```powershell
git clone https://github.com/P0w3r223/klasyfikacja-ruchu-ml.git
cd klasyfikacja-ruchu-ml
py -3.13 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
$env:PYTHONIOENCODING = "utf-8"   # polskie znaki w konsoli; ustaw w każdym nowym oknie
```

Wersje bibliotek w `requirements.txt` są przypięte. Pliki `.joblib` wczytują się tylko z tą samą wersją scikit-learn, z którą je zapisano.

Duże pliki (dane, modele) nie są w gicie, tylko w [GitHub Releases](https://github.com/P0w3r223/klasyfikacja-ruchu-ml/releases). Pobierasz je przez `curl.exe`, który jest w Windows 10 i 11, bez logowania. W PowerShell 5.1 samo `curl` jest aliasem innego polecenia, więc pisz `curl.exe`. Najpierw ustaw adres w bieżącym oknie:

```powershell
$rel = "https://github.com/P0w3r223/klasyfikacja-ruchu-ml/releases/download"
```

| Release | Pliki | Katalog | Potrzebny do |
| --- | --- | --- | --- |
| `models-v1` | 9 potoków `.joblib` (k-NN, drzewo, RF × 3 zadania) | `models/` | aplikacji i kontroli modeli |
| `data-processed-v1` | `flows.parquet`, `features.json` | `data/processed/` | kontroli modeli i eksperymentów |
| `data-raw-v1` | `darknet2020_kaggle.zip` (surowy `Darknet.CSV`) | `data/raw/` | odtworzenia danych i plików demo |
| `usbvpn-processed-v1` | `usbvpn_flows.parquet` | `data/external/` | E7 |

## Szybka ścieżka: gotowe modele i aplikacja

**1. Potoki z `models-v1`** (ok. 22 MB). `models/metadata.json` jest już w repozytorium.

```powershell
foreach ($t in "uslugi3_plain", "voip_video_vpncamp", "www_video_tor") {
    foreach ($m in "knn", "tree", "rf") {
        curl.exe -sSL --fail -o "models/${t}__$m.joblib" "$rel/models-v1/${t}__$m.joblib"
    }
}
```

**2. Aplikacja.** Do pokazu wystarczą potoki z kroku 1. Danych nie trzeba pobierać, a aplikacja działa bez internetu.

```powershell
.venv\Scripts\python -m streamlit run app/streamlit_app.py
```

Przeglądarka otworzy `http://localhost:8501` (gdy się nie otworzy, wpisz ten adres ręcznie). Bez przeglądarki działanie sprawdza `curl.exe http://localhost:8501/_stcore/health` w drugim oknie: odpowiedź to `ok`. Aplikację zatrzymujesz klawiszami Ctrl+C w konsoli. W panelu po lewej wybierasz zadanie, model i plik: jeden z `app/demo/` albo własny CSV w formacie Darknet.CSV (CICFlowMeter). Aplikacja:
- sprawdza kolumny wymagane przez `models/metadata.json` i podaje, których brakuje;
- usuwa ruch tła tym samym filtrem co `src/preprocess.py` oraz wiersze z inf/NaN;
- pokazuje klasę i pewność każdego przepływu, rozkład klas i najważniejsze cechy; gdy plik ma etykiety (druga kolumna `Label`), także macierz pomyłek i F1.

Przy innych wersjach bibliotek niż w `metadata.json` aplikacja zatrzymuje się i podaje, które wersje się różnią. Opis plików demo: [app/demo/README.md](app/demo/README.md).

**3. Kontrola modeli i testy (opcjonalnie).** `check_models.py` sprawdza wersje bibliotek, sumy SHA-256 potoków oraz wczytanie i predykcję na sesjach odłożonych na pokaz. Te sesje odczytuje z `flows.parquet`, więc potrzebuje też `data-processed-v1` (ok. 6 MB).

```powershell
foreach ($f in "flows.parquet", "features.json") {
    curl.exe -sSL --fail --create-dirs -o "data/processed/$f" "$rel/data-processed-v1/$f"
}
.venv\Scripts\python src/check_models.py
.venv\Scripts\python -m pytest -q
```

`check_models.py` sprawdza 9 potoków i kończy się bez błędów. W `pytest` jeden test jest pomijany (`skipped`), bo potrzebuje `predictions.parquet` z pełnej ścieżki.

## Pełna ścieżka: dane i eksperymenty

Odtwarza `flows.parquet`, eksperymenty E1–E5 i E7, test kampanii, potoki finalne, rysunki i pliki demo. Wyniki trafiają do plików śledzonych przez git (`reports/`, `models/metadata.json`), więc **`git status` i `git diff` po każdym kroku pokazują, co się zmieniło.** Zakłada pobrane pliki z szybkiej ścieżki (kroki 1 i 3).

Uruchamiaj z czystego drzewa i w podanej kolejności. Przebiegi zapisują w `run.json` commit i flagę `dirty`, która jest prawdą, gdy pliki śledzone poza `reports/results/` mają zmiany. Dlatego rysunki (krok 7, zmienia `reports/figures/`) idą na końcu.

**1. Dane z surowego pliku** (poniżej minuty). Kontrola: po przebiegu `git status` nie pokazuje zmian w `reports/preprocess_report.md` (liczności po każdym kroku, na końcu 32 441 przepływów) ani w `reports/features.json`.

```powershell
curl.exe -sSL --fail --create-dirs -o data/raw/darknet2020_kaggle.zip "$rel/data-raw-v1/darknet2020_kaggle.zip"
Expand-Archive data/raw/darknet2020_kaggle.zip -DestinationPath data/raw -Force
.venv\Scripts\python src/preprocess.py
git status --short
```

Skrypt nadpisuje `data/processed/flows.parquet` i `features.json`. Żeby zachować pobraną wersję, dodaj `--out-dir <katalog> --reports-dir <katalog>`.

**2. Eksperymenty E1–E4** (rejestr w `src/experiments.py`; wszystkie razem około godziny na komputerze autora). Jeden eksperyment, np. E1/E2 dla VoIP vs Video (ok. 1 min):

```powershell
.venv\Scripts\python src/train.py --experiment e1e2_voip_video_vpncamp
git diff --stat reports/results/e1e2_voip_video_vpncamp
git diff --exit-code reports/results/e1e2_voip_video_vpncamp/summary.csv
```

Kontrola: `summary.csv` (F1 makro per model i podział) nie zmienia się, więc ostatnie polecenie nic nie wypisuje. Zmieniają się tylko czasy w `folds.csv` (`fit_s`, `search_s`, `predict_s`), `run.json` (commit, data przebiegu, a przy przebiegach zapisanych starszą wersją kodu także nowe pola `importance_models`, `dirty_excludes`, `changed_during_run`) i `predictions.parquet`, który nie jest w gicie. Wszystkie eksperymenty po kolei:

```powershell
$names = .venv\Scripts\python -c "import sys; sys.path.insert(0, 'src'); from experiments import EXPERIMENTS; print(*EXPERIMENTS, sep=chr(10))"
foreach ($n in $names) { .venv\Scripts\python src/train.py --experiment $n }
```

Nazwy: `e1e2_*` (podział losowy i po sesjach), `e2_gap15_*` i `e2_ippair_*` (wrażliwość definicji sesji), `e3_*` (wpływ VPN), `e4_*` (zestawy cech i ważność grup), `e2_bez_skrotow_*`, `pilot_03a`.

**3. Test kampanii.** RF odróżnia kampanię pomiarową na samym wideo; wynik zapisuje do `reports/results/04_kampania/`.

```powershell
.venv\Scripts\python src/campaign_test.py
```

**4. Potoki finalne i E5** (Audio przez model 3 usług). `finalize.py` nadpisuje `models/*.joblib` i `models/metadata.json`; w `metadata.json` zmieniają się tylko commit i data, sumy SHA-256 potoków są takie jak w `models-v1`.

```powershell
.venv\Scripts\python src/finalize.py
.venv\Scripts\python src/e5_audio.py
.venv\Scripts\python src/check_models.py
```

**5. E7 na USBVPN2022.** Gotowe przepływy z Release albo, zamiast nich, ich odtworzenie z archiwum Zenodo (`src/usbvpn.py build` pobiera 812 MB z kontrolą MD5).

```powershell
curl.exe -sSL --fail --create-dirs -o data/external/usbvpn_flows.parquet "$rel/usbvpn-processed-v1/usbvpn_flows.parquet"
.venv\Scripts\python src/e7.py rozklady
.venv\Scripts\python src/e7.py ocena
.venv\Scripts\python src/e7.py demo
```

**6. E6 (opcjonalnie): ile pierwszych pakietów wystarczy.** Wymaga oryginalnych PCAP-ów ISCX VPN-nonVPN 2016 (5 archiwów `PCAPs`, 26 GB po rozpakowaniu), które udostępnia tylko CIC przez [formularz](https://www.unb.ca/cic/datasets/vpn.html); nie możemy ich rozpowszechniać. Pliki rozpakuj do `data/external/iscx_vpn2016/`, potem:

```powershell
.venv\Scripts\python src/e6.py przeplywy
.venv\Scripts\python src/e6.py dopasuj
.venv\Scripts\python src/e6.py prefiksy
.venv\Scripts\python src/e6_ocena.py
.venv\Scripts\python src/make_figures_07.py
```

Bez tego kroku wyniki E6 zostają takie, jak w `reports/results/07_e6/`.

**7. Tabele, rysunki i pliki demo** (bez treningu, z `reports/results/`). `make_figures_03b.py`, `make_figures_04.py` i `make_figures_04_e4.py` zapisują tabele etapów 03b i 04 w `reports/results/`. `make_figures_08.py` odtwarza rysunki 08–17, slajdy w `reports/figures/slajdy/` i `reports/wyniki_tabele.md`. Tabela T2 potrzebuje `predictions.parquet` z kroku 2. `demo_files.py` wycina pliki do `app/demo/` z surowego `Darknet.CSV` i kopiuje pliki E7 z kroku 5.

```powershell
.venv\Scripts\python src/make_figures_03b.py
.venv\Scripts\python src/make_figures_04.py
.venv\Scripts\python src/make_figures_04_e4.py
.venv\Scripts\python src/make_figures_08.py
.venv\Scripts\python src/demo_files.py
git status --short
```

Notatnik EDA (`notebooks/01_eda.ipynb`) jest w repozytorium z wynikami. Wersję bez wyników tworzy `src/make_eda_notebook.py notebooks/01_eda.ipynb`, a przelicza ją `.venv\Scripts\python -m jupyter nbconvert --to notebook --execute --inplace notebooks/01_eda.ipynb`.

## Źródła danych i licencje

**CIC-Darknet2020** ([UNB](https://www.unb.ca/cic/datasets/darknet2020.html), kopia z Kaggle `peterfriedrich1/cicdarknet2020-internet-traffic`). Warunkiem korzystania ze zbioru jest cytowanie: A. H. Lashkari, G. Kaur, A. Rahali, *DIDarknet: A Contemporary Approach to Detect and Characterize the Darknet Traffic using Deep Image Learning*, 10th International Conference on Communication and Network Security (ICCNS), 2020.

**ISCX VPN-nonVPN 2016** (tylko E6, PCAP-y z [UNB](https://www.unb.ca/cic/datasets/vpn.html)): G. Draper-Gil, A. H. Lashkari, M. S. I. Mamun, A. A. Ghorbani, *Characterization of Encrypted and VPN Traffic Using Time-Related Features*, ICISSP 2016.

**USBVPN2022:** M. Naas, J. Fesl, *Encrypted VPN Dataset*, Zenodo, https://doi.org/10.5281/zenodo.7301756; artykuł: Data in Brief 2023, https://pmc.ncbi.nlm.nih.gov/articles/PMC9925847/. Licencja [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). `usbvpn_flows.parquet` oraz pliki `usbvpn2022_*.csv` w `app/demo/` i `reports/results/06_e7/demo/` to utwory zależne, udostępniane na tej samej licencji. Zmiany względem oryginału:
- z rekordów pmacct policzono przepływy i cechy według definicji CICFlowMeter;
- usunięto ruch tła i infrastruktury;
- scalone segmenty TCP rozbito na segmenty MSS;
- w plikach demo dodano zastępcze adresy IP (RFC 5737).

## Dla autora

Konfiguracja dwóch maszyn (PC i laptop), wydawanie nowych wersji w Releases przez `gh` i zasady przenośności modeli: [docs/srodowisko.md](docs/srodowisko.md). Bieżący stan: [docs/STATUS.md](docs/STATUS.md); etapy: [docs/prompty/README.md](docs/prompty/README.md).
