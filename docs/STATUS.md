# STATUS - klasyfikacja-ruchu-ml

Updated: 2026-11-27 · Branch: main · Last gate: standard @ 25554f2 - PASS with notes (etap 09); etapy 10–11 to dokumentacja i raport, bez zmian kodu

## Stage
Etap 11 (raport pisemny, M6, zwykle 2–3 sesje) - w toku: pierwsza wersja zrecenzowana (7/10), Top 5 poprawek przyjęte; zostają drobne punkty i druga recenzja.
Etap 11 od: 2a44410

M1 oddany, M2 i M3 domknięte, M4 (21.12) ma modele finalne, E5 i zestawienie wyników; eksperymenty E1–E7 policzone; aplikacja (M5) gotowa; README do odtworzenia (etap 10).

## Done (with evidence)
- Etapy 00–10 (dane, E1–E7, modele `models-v1`, `reports/wyniki.md`, aplikacja Streamlit, README) - do 1948c97
- Etap 11, sesja 1: pierwsza wersja raportu w Claude Docs (https://claude.ai/artifact/5jb91L7mm6JtKQutK3Xkd1), eksport `docs/raport.md` - 477480b
- Etap 11, sesja 2: `/recenzja` (critic, perspektywa prowadzącego) 7/10; 31 sugestii Top 5 (bez nowych przebiegów) przyjętych przez autora, rys. 2.1, tab. 4.3 i 7.1, inicjały w literaturze sprawdzone na arXiv/Zenodo; eksport do `docs/raport.md`, wpis w `docs/decyzje.md` (etap 11) - 286ec3a
- Raport zmian na poniedziałek (od 1f1f8bd, 09.11) w Claude Docs: https://claude.ai/artifact/N8VzVJBEhLTwW1LKeEt6UJ (podsumowanie, etapy 05–11, wyniki E6/E7, oś czasu M1–M6, 4 pytania do prowadzącego)

## In progress (uncommitted)
- `docs/STATUS.md`, `.claude/sessions/2026-11-27.md` (ten handoff)

## Next step
Drobne punkty recenzji + druga recenzja · Scope: dokument Claude Docs raportu (zmiany jako sugestie), ponowny eksport do `docs/raport.md`. Punkty: cytowanie „powyżej 95%” w 1.1; jedna skala (procenty vs 0–1) w 5.2/5.4; suma liczności grup cech w 3.2 (15+5+22+4 ≠ 62, brak „liczności” i liczby cech TCP); wyjaśnienie, czemu N = 5 > pełny w E6 (4.7); 4 nagrania VoIP w ograniczeniach; podpisy rysunków bez ścieżek plików; potem `/recenzja` tylko na zmienionych częściach · Done when: punkty przyjęte lub odrzucone przez autora, druga recenzja bez nowych problemów Top 5, eksport zacommitowany

## Open decisions
- Rys. 4.1 (slajd S1) powiela tab. 4.1 - usunąć (zmieni numerację) czy zostawić (zostawiony)
- Redakcja `redakcja-pl`: po drugiej recenzji (zalecane, żeby nie redagować dwa razy)
- Forma oddania raportu: eksport do Worda/PDF ze stroną tytułową PWr i spisem treści
- Raport zmian: dopisać zdanie o recenzji i poprawkach (mówi jeszcze o „pierwszej wersji”)

## Blockers
- brak

## To verify
- Raport, strona tytułowa: imię i nazwisko prowadzącego (pole „do uzupełnienia”, uzupełnia autor)
- Raport, 6. Ograniczenia: zdanie „nie liczę testów istotności” i tytuł pracy Engelena i in. wpisane bez sprawdzenia w źródle
- Macierze pomyłek: `11_macierze_rf.png` jest z E2 na wszystkich cechach (z `Idle *`); w raporcie zamiast nich czułości per klasa
- Laptop: aplikacja nie była uruchamiana na laptopie - etap 13
- E7 policzony starą definicją `Fwd Act Data Pkts`; w raporcie opisane w ograniczeniach

## Plan
Full plan: docs/plan_projektu.md · Etapy: docs/prompty/README.md · Decyzje: docs/decyzje.md · Wyniki: reports/wyniki.md · Raport: docs/raport.md
