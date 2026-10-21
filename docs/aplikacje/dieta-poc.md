# dieta-poc — PoC modułu diety (licznik kalorii)

> **TL;DR:** Mały poligon UX/UI modułu diety Omniasystenta: bilans dnia z osią 5 posiłków, dodawanie ze zdjęcia/opisu
> (szacunek `claude -p` Sonnet), „czy się zmieści?”, waga. Docelowo moduł `dieta` platformy, tu bez kont i bazy.

- **Katalog:** `~/apps/dieta-poc` (git lokalnie, bez remote)
- **Stack:** Java 21, Spring Boot 3.5 (MVC), front: jeden HTML + vanilla JS (mobile-first), dane jako pliki JSON w `data/`
- **Port:** 8096 (0.0.0.0, z telefonu przez Tailscale)
- **Uruchomienie:** `./run.sh`; bez kosztu: `DIETA_SZACOWACZ=stub ./run.sh`
- **Front** serwowany prosto z `src/main/resources/static/` — zmiana UI = odświeżenie strony (uruchamiać z katalogu projektu)

Specyfikacja: `~/pomysly/porcje-ze-zdjec/WYTYCZNE.md`, `~/pomysly/agent-subskrypcja/NOTATKA.md`; szczegóły w README repo.
