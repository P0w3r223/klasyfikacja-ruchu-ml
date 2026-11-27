# STATUS - klasyfikacja-ruchu-ml

Updated: 2026-11-27 · Branch: main · Last gate: standard @ 25554f2 - PASS with notes (etap 09); poprawki po gate w 8630554

## Stage
Etap 10 (dokumentacja: README do odtworzenia wyników i uruchomienia pokazu, robimy na PC) - w toku.
Etap 10 od: 0cc2810

Etap 09 (Streamlit, M5 17.01.2027) zamknięty 27.11. M1 oddany, M2 i M3 domknięte, M4 (21.12) ma modele finalne, E5 i zestawienie wyników; eksperymenty E1–E7 policzone.

## Done (with evidence)
- Etapy 00–07 (E1–E7, modele w Release models-v1, E6 / P4) - do e5cf6e6, /gate 01a52be
- Etap 08: zestawienie wyników (`reports/wyniki.md` szkic P1–P4, `reports/wyniki_tabele.md` T1–T7, rysunki 08–17, slajdy S1–S5), test kampanii `src/campaign_test.py` - 68c4520, 4ec0d59
- Etap 09: `app/streamlit_app.py`, `src/app_logic.py`, `src/demo_files.py` → `app/demo/` (2 pliki Darknet z sesji holdout + tło, 2 pliki E7), README z instrukcją - 25554f2, 8630554
- Kontrola etapu 09 w świeżym klonie na PC (decyzja autora zamiast laptopa): `check_models.py` 9 potoków OK, `pytest -q` → 242 passed, 1 skipped (T2 bez predictions.parquet), `streamlit run` headless health ok, AppTest 36 kombinacji bez błędów, drzewo/RF ≤ 0,12 s, k-NN do 7,5 s (ważność permutacyjna na E7) - wpis w decyzje.md, 35bbb18
- `.venv/Scripts/python -m pytest -q` w repo roboczym → 243 passed (8630554)

## In progress (uncommitted)
- brak

## Next step
Etap 10 według docs/prompty/10_dokumentacja.md · Scope: README.md, docs/srodowisko.md, porządek w repo (lista plików do usunięcia tylko do akceptacji autora) · Done when: subagent w świeżym klonie przechodzi szybką ścieżkę w całości oraz odtworzenie danych (te same liczności) i E2 RF z pełnej ścieżki; każdy krok poza README poprawiony. Na starcie: `git pull`, linia `Etap 10 od: <sha>` w sekcji Stage.

## Open decisions
- brak

## Blockers
- brak

## To verify
- Laptop: aplikacja nie była jeszcze uruchamiana na laptopie (k-NN może liczyć wolniej) - sprawdzić w etapie 13 (próba generalna)
- Kontrola 27.11: `check_models.py` wymaga też `data-processed-v1` (nie tylko `models-v1`) - README szybkiej ścieżki musi to rozróżnić (aplikacja vs kontrola modeli)
- E7 policzony starą definicją `Fwd Act Data Pkts` (+1 przy ładunku w 1. pakiecie; usbvpn_flows.parquet, 06_e7, pliki demo); nieprzeliczany - w raporcie nie mieszać z definicją z E6
- Raport, P4: „brak wykrytej różnicy przy 3–5 foldach”, nie równoważność; liczb populacji `wszystkie` i `min20` nie zestawiać ze sobą
- Raport: VoIP w Darknet to tylko VoIPBuster (rozmowy głosowe = Audio-Streaming, wideo = Video) - opisać przy E3 i E5
- T2 w wyniki_tabele.md (czułość Video per kampania) wymaga lokalnych predictions.parquet: pełne odtworzenie `make_figures_08.py` tylko na PC
- `reports/figures/` nie jest wyłączony z flagi dirty: skrypty rysunków uruchamiaj po przebiegach i commituj przed kolejnymi
- SHA-256 Darknet.CSV vs UNB: formularz CICDarknet2020 powinien działać; autor podaje ścieżkę pliku
- Raport: VoIP USBVPN2022 to 62 przepływy z jednego spotkania; wynik tej klasy z licznością i bez wniosków ogólnych

## Plan
Full plan: docs/plan_projektu.md · Etapy: docs/prompty/README.md · Decyzje: docs/decyzje.md · Wyniki: reports/wyniki.md
