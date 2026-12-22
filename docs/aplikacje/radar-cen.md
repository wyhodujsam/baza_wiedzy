# radar-cen — radar cen telefonów (OPL)

> **TL;DR:** Codziennie pobiera ceny telefonów z Orange, T-Mobile, Play i Plus i pokazuje, gdzie konkurencja jest tańsza.
> Do tego symulacja obniżki, samonaprawa pobierania przez LLM i przycisk „Zgłoś problem”.

- **Kod:** `~/pomysly/radar-cenowy-telco` (repo prywatne `wyhodujsam/radar-cenowy-telco`, gałąź `aplikacja/radar`, PR #3)
- **Wdrożenie:** `~/apps/radar-cen`, dane w `~/pomysly/radar-cenowy-telco/dane/aplikacja`
- **Stack:** Java 21, Spring Boot 3.3, H2, React 18 + TypeScript + Vite
- **Port:** 8103 (bez logowania)
- **Uruchomienie:** usługa użytkownika `radar-app.service`; nowa wersja: `bash aplikacja/wdrozenie/wdroz.sh`
- **Zgłoszenia:** `skrypty/zgloszenia.mjs lista | pobierz RC-3 | status RC-3 …`

Szczegóły w repo: `aplikacja/SPEC.md`, `API.md`, `UX.md`, `ZGLOSZENIA.md`.
