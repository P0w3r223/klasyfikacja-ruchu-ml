# STATUS - klasyfikacja-ruchu-ml

Updated: 2026-11-27 · Branch: main · Last gate: standard @ 25554f2 - PASS with notes (etap 09); etap 10 to tylko dokumentacja i konfiguracja, sprawdzony kontrolą w czystym klonie

## Stage
Etap 11 (raport pisemny, M6, zwykle 2–3 sesje) - w toku.
Etap 11 od: 2a44410

Etap 10 (dokumentacja) zamknięty 27.11. M1 oddany, M2 i M3 domknięte, M4 (21.12) ma modele finalne, E5 i zestawienie wyników; eksperymenty E1–E7 policzone; aplikacja (M5) gotowa.

## Done (with evidence)
- Etapy 00–08 (E1–E7, modele w Release models-v1, zestawienie wyników `reports/wyniki.md`) - do e8338df
- Etap 09: aplikacja Streamlit i pliki demo, kontrola w świeżym klonie (36 kombinacji bez błędów) - 25554f2, 8630554, 35bbb18
- Etap 10: `README.md` dla osoby z zewnątrz (PowerShell, `curl.exe` bez logowania, szybka i pełna ścieżka), `docs/srodowisko.md` tylko dla autora, porządek w repo (4 `.gitkeep`, `raport_postepow.html`, wpis `.docx` w `.gitignore`) - 44797f9
- Kontrola etapu 10: subagent w świeżym klonie wykonał README dosłownie. Szybka ścieżka OK (`check_models.py` 9 potoków, `pytest` 242 passed, 1 skipped), `preprocess.py` daje 32 441 przepływów i pliki bajtowo identyczne z `data-processed-v1`, `e1e2_voip_video_vpncamp` bez zmian w `summary.csv` - wpis w decyzje.md, 1948c97
- Poprawka po kontroli: `showEmailPrompt = false` w `.streamlit/config.toml` (start bez `credentials.toml` → health `ok`) - 1948c97
- `.venv/Scripts/python -m pytest -q` w repo roboczym → 243 passed (przed 44797f9)

## In progress (uncommitted)
- brak (po tym handoffie: `docs/STATUS.md`, `.claude/sessions/2026-11-27.md`)

## Next step
Etap 11 według docs/prompty/11_raport.md · Scope: raport (narzędzie do wyboru autora: Claude Docs jak M1 albo Word) i eksport do docs/ · Done when: /recenzja z perspektywy prowadzącego ≥ 7/10, poprawki Top 5 (liczby, źródła, metodyka) wprowadzone, reszta zaakceptowana lub odrzucona przez autora. Na starcie: `git pull`, linia `Etap 11 od: <sha>` w sekcji Stage, pytanie o wymagania prowadzącego (format, objętość, styl cytowania).

## Open decisions
- Narzędzie raportu: Claude Docs (jak `docs/wstep_M1.md`) albo Word - decyzja autora na starcie etapu 11

## Blockers
- brak

## To verify
- Laptop: aplikacja nie była jeszcze uruchamiana na laptopie (k-NN może liczyć wolniej) - etap 13 (próba generalna)
- README, pełna ścieżka od kroku 2 w górę (wszystkie eksperymenty, `finalize.py` z SHA-256 jak w models-v1, E7, rysunki, `demo_files.py`) nie była wykonana w czystym klonie; opis oparty na decyzje.md
- E7 policzony starą definicją `Fwd Act Data Pkts` (+1 przy ładunku w 1. pakiecie); w raporcie nie mieszać z definicją z E6
- Raport, P4: „brak wykrytej różnicy przy 3–5 foldach”, nie równoważność; liczb populacji `wszystkie` i `min20` nie zestawiać ze sobą
- Raport: VoIP w Darknet to tylko VoIPBuster (rozmowy głosowe = Audio-Streaming, wideo = Video) - opisać przy E3 i E5
- Raport: VoIP USBVPN2022 to 62 przepływy z jednego spotkania; wynik tej klasy z licznością i bez wniosków ogólnych
- T2 w wyniki_tabele.md wymaga lokalnych predictions.parquet: pełne odtworzenie `make_figures_08.py` tylko na PC
- SHA-256 Darknet.CSV vs UNB: formularz CICDarknet2020 powinien działać; autor podaje ścieżkę pliku

## Plan
Full plan: docs/plan_projektu.md · Etapy: docs/prompty/README.md · Decyzje: docs/decyzje.md · Wyniki: reports/wyniki.md · Odtworzenie: README.md
