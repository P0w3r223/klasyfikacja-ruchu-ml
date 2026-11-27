# STATUS - klasyfikacja-ruchu-ml

Updated: 2026-11-27 · Branch: main · Last gate: standard @ 25554f2 - PASS with notes (etap 09); etapy 10–11 to dokumentacja i raport, bez zmian kodu

## Stage
Etap 11 (raport pisemny, M6, zwykle 2–3 sesje) - w toku: pierwsza wersja raportu gotowa, przed recenzją.
Etap 11 od: 2a44410

M1 oddany, M2 i M3 domknięte, M4 (21.12) ma modele finalne, E5 i zestawienie wyników; eksperymenty E1–E7 policzone; aplikacja (M5) gotowa; README do odtworzenia (etap 10).

## Done (with evidence)
- Etapy 00–10 (dane, E1–E7, modele `models-v1`, `reports/wyniki.md`, aplikacja Streamlit, README) - do 1948c97
- Etap 11, sesja 1: raport w Claude Docs (https://claude.ai/artifact/5jb91L7mm6JtKQutK3Xkd1): strona tytułowa według zaleceń edytorskich PWr (WPPT), streszczenie PL/EN, rozdziały 1–8, 17 pozycji literatury, 8 rysunków z `reports/figures` - eksport `docs/raport.md` (ok. 5,4 tys. słów), 477480b
- Ustalenia autora na start etapu 11: Claude Docs, ok. 12–15 stron, cytowania jak w M1 (Autor i in., rok + numerowana lista), układ według domyślnego szablonu PWr - wpis w tej sesji, jeszcze nie w decyzje.md

## In progress (uncommitted)
- `docs/STATUS.md`, `.claude/sessions/2026-11-27.md` (ten handoff)

## Next step
`/recenzja docs/raport.md` z perspektywy prowadzącego + raport zmian na poniedziałek · Scope: poprawki w dokumencie Claude Docs (tekst już napisany zmieniaj jako sugestie), ponowny eksport do `docs/raport.md`; raport zmian od ostatniego raportu postępów (1f1f8bd, 09.11.2026) · Done when: ocena ogólna ≥ 7/10, poprawki Top 5 (liczby, źródła, metodyka) wprowadzone, reszta zaakceptowana lub odrzucona przez autora; raport zmian gotowy do pokazania prowadzącemu

## Open decisions
- Redakcja `redakcja-pl`: przed recenzją czy po niej (zalecane: po poprawkach z recenzji, żeby nie redagować tekstu dwa razy)
- Forma raportu zmian na poniedziałek: dokument Claude Docs albo HTML jak `raport_postepow.html` (usunięty z repo w 44797f9)
- Forma oddania raportu: eksport do Worda/PDF ze stroną tytułową PWr; oficjalnego wzoru WIT nie znaleziono

## Blockers
- brak

## To verify
- Raport, strona tytułowa: imię i nazwisko prowadzącego (pole „do uzupełnienia”)
- Raport, literatura: inicjały autorów poz. 4 (Jerabek i in.), 8 (Naas, Fesl), 13 (Wang i in.)
- Raport, 6. Ograniczenia: zdanie „nie liczę testów istotności” i tytuł pracy Engelena i in. wpisane bez sprawdzenia w źródle
- Spis treści: Claude Docs go nie tworzy, dodać przy eksporcie do Worda/PDF
- Laptop: aplikacja nie była uruchamiana na laptopie - etap 13
- E7 policzony starą definicją `Fwd Act Data Pkts`; w raporcie opisane w ograniczeniach
- SHA-256 Darknet.CSV vs UNB: formularz CICDarknet2020 powinien działać; autor podaje ścieżkę pliku

## Plan
Full plan: docs/plan_projektu.md · Etapy: docs/prompty/README.md · Decyzje: docs/decyzje.md · Wyniki: reports/wyniki.md · Raport: docs/raport.md
