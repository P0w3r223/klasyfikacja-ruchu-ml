# Środowisko pracy: komputer i laptop

Instalację, pobieranie plików z Releases przez `curl.exe` (bez logowania) i obie ścieżki odtworzenia (szybka i pełna) opisuje [README.md](../README.md). Ten plik dotyczy pracy autora na dwóch maszynach.

| Maszyna | Rola |
| --- | --- |
| **Komputer** (ok. 1 TB wolnego miejsca) | Ciężkie etapy: przygotowanie danych, EDA, strojenie i trening modeli, PCAP-y ISCX do E6 (`data/external/iscx_vpn2016/`, 51 GB z kopiami `.zip`) |
| **Laptop** | Uruchamianie gotowych modeli i aplikacji Streamlit (np. na prezentacji) |

Duże pliki nie trafiają do historii gita. Wymiana między maszynami idzie przez **GitHub Releases** (lista plików w README):

- `data-raw-v1`: surowy `Darknet.CSV` (zip);
- `data-processed-vN`: oczyszczony podzbiór (`flows.parquet`, `features.json`);
- `models-vN`: wytrenowane potoki (`.joblib`) i `models/metadata.json` (ten także w gicie);
- `usbvpn-processed-v1`: przepływy z USBVPN2022 do E7 (CC BY 4.0, autorzy: Naas, Fesl). Odtworzenie z archiwum Zenodo: `src/usbvpn.py build`.

Pośrednie pliki E6 (`data/external/iscx_e6/`) i `predictions.parquet` z eksperymentów są tylko na komputerze. Nie ma ich w Releases: E6 da się przeliczyć tylko z PCAP-ów z formularza CIC, a `predictions.parquet` odtwarza `src/train.py`.

## Pobieranie przez gh (autor, zalogowany)

`gh release download` wymaga `gh auth login`, także dla publicznego repozytorium. Osoby z zewnątrz używają `curl.exe` z README.

```powershell
gh release download models-v1 -D models --skip-existing --pattern "*.joblib"
gh release download data-processed-v1 -D data/processed --skip-existing
gh release download data-raw-v1 -D data/raw --skip-existing
Expand-Archive data/raw/darknet2020_kaggle.zip -DestinationPath data/raw -Force
gh release download usbvpn-processed-v1 -D data/external --skip-existing
```

`--skip-existing` pomija pliki, które już są na dysku (np. wygenerowane lokalnie przez `preprocess.py`). Przy przejściu na nową wersję (`data-processed-v2` itd.) użyj `--clobber`, żeby nadpisać stare pliki.

**Nowe dane lub modele** idą do nowego Release, nie do gita: `gh release create <tag> <pliki> --title "..." --notes "..."`. Po nowym Release dopisz go do tabeli w README i w CLAUDE.md.

## Laptop przed pokazem

Laptop potrzebuje tylko kodu, venv i `models-v1` (szybka ścieżka z README, krok 1 i 2). `check_models.py` dodatkowo wymaga `data-processed-v1` (ok. 6 MB), bo sesje odłożone na pokaz odnajduje w `flows.parquet`. Kontrola na laptopie (czas k-NN) jest w etapie 13.

## Zasady przenośności modeli (żeby laptop „po prostu działał”)

1. **Ta sama wersja Pythona (3.13) i bibliotek z `requirements.txt` na obu maszynach.** Plik `.joblib` z innej wersji scikit-learn może się nie wczytać albo zachowywać inaczej.
2. Zapisujemy **cały potok** (skalowanie + model), nie sam model.
3. Obok modeli zapisujemy `metadata.json`: lista i kolejność cech, kolumny wymagane na wejściu, wersje bibliotek, SHA-256 każdego potoku, commit gita, klucze sesji odłożonych na pokaz i odsyłacz do wyniku CV z etapu 04. Wczytywanie przez `src/model_store.py`: inna wersja biblioteki, inna suma SHA-256 albo ostrzeżenie przy wczytaniu przerywa pracę.
4. Ścieżki w kodzie są względne wobec katalogu repozytorium (`pathlib`), bez `C:\Users\...`.
