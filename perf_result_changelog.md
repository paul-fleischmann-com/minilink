# minilink: Profiling-Changelog (C vs. Rust)

Automatisch generiert vom woechentlichen `Weekly Profiling`-Workflow
(`.github/workflows/profile.yml`, siehe auch `profile.sh` und
`changelog_entry.sh`). Misst per `valgrind --tool=callgrind` die
ausgefuehrten Instruktionen (`Ir`, deterministisch, kein Wall-Clock-Sampling)
beim Linken der Testvariante `g` (`-T test/default.ldl --debug`) mit
`build/minilink` (C) bzw. `src/rust/target/release/minilink` (Rust) und
vergleicht das Ergebnis mit dem vorherigen Lauf. Niedriger ist besser
(weniger Instruktionen).

Neueste Eintraege stehen oben.

<!-- NEUE EINTRAEGE WERDEN HIER VON changelog_entry.sh EINGEFUEGT -->
## 2026-12-21 -- Commit `3c01eb5`

Vergleich zu Commit `3c01eb5`.

### C -- Gesamt: 🔴 schlechter

| Metrik | vorher | jetzt | Delta |
|---|---|---|---|
| Instruktionen (Ir) | 940795 | 940961 | 166 (+0.02%) |

#### Funktionen mit Aenderung

| Funktion | vorher | jetzt | Delta |  |
|---|---|---|---|---|
| `_dl_cache_libcmp` | 499 | 653 | 154 | 🔴 |
| `_dl_load_cache_lookup` | 224 | 236 | 12 | 🔴 |

### Rust -- Gesamt: 🔴 schlechter

| Metrik | vorher | jetzt | Delta |
|---|---|---|---|
| Instruktionen (Ir) | 1226187 | 1226224 | 37 (+0.00%) |

#### Funktionen mit Aenderung

| Funktion | vorher | jetzt | Delta |  |
|---|---|---|---|---|
| `_dl_cache_libcmp` | 1460 | 1534 | 74 | 🔴 |
| `strlen` | 356 | 352 | -4 | 🟢 |
| `_dl_load_cache_lookup` | 500 | 467 | -33 | 🟢 |

