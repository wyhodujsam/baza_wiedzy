# rattle-pgg

PoC w języku **Rattle** (Anthropic, formalnie weryfikowany, research preview z 2026-12-17): rdzeń Public Goods Game z dowodami + porównanie z Javą.

- **Katalog:** `~/apps/rattle-pgg` (raport: `RAPORT.md`)
- **Toolchain:** `~/apps/rattle` (klon `anthropics/rattle`), kompilator `~/apps/rattle/rattle/build/rattle` — bootstrap trwał 10 h
- **Uruchomienie:** `bazel build //core:pgg_core` (dowody), `bazel run //cli:pgg -- 10 1 16 10`, `bazel run //bench:bench`

## Wnioski (2026-12-20)
- Dowody odrzuciły 20/20 mutantów (testy JUnit oryginału 11/18, testy agenta 19/20).
- Koszt agentów ~5,5× większy niż Java; pierwszy szkic kontraktów był słaby — potrzebna recenzja specyfikacji.
- Gwarancja ginie na granicy FFI z JVM; sensowna integracja = osobny proces.
- Formalizacja ujawniła 3 błędy w public-goods-game (niewołane `isValidMultiplier`, fałszywe `penaltiesApplied`, `double`).
