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
## 2026-12-07 -- Commit `3c01eb5`

Vergleich zu Commit `3c01eb5`.

### C -- Gesamt: ⚪ unveraendert

| Metrik | vorher | jetzt | Delta |
|---|---|---|---|
| Instruktionen (Ir) | 940795 | 940795 | 0 (+0.00%) |

_Keine Aenderung bei den erfassten Funktionen._

### Rust -- Gesamt: 🔴 schlechter

| Metrik | vorher | jetzt | Delta |
|---|---|---|---|
| Instruktionen (Ir) | 1223317 | 1226187 | 2870 (+0.23%) |

#### Funktionen mit Aenderung

| Funktion | vorher | jetzt | Delta |  |
|---|---|---|---|---|
| `__vfscanf_internal` | 47248 | 48402 | 1154 | 🔴 |
| `____strtoul_l_internal` | 23380 | 23974 | 594 | 🔴 |
| `core::slice::memchr::memrchr_aligned` | 77600 | 78070 | 470 | 🔴 |
| `getdelim` | 3660 | 3777 | 117 | 🔴 |
| `_IO_sputbackc` | 4048 | 4140 | 92 | 🔴 |
| `__isoc23_sscanf` | 2288 | 2340 | 52 | 🔴 |
| `_IO_file_underflow@@GLIBC_2.2.5` | 203 | 252 | 49 | 🔴 |
| `_IO_str_init_static_internal` | 1672 | 1710 | 38 | 🔴 |
| `__memchr_avx2` | 1717 | 1755 | 38 | 🔴 |
| `__underflow` | 119 | 149 | 30 | 🔴 |
| `__strlen_avx2` | 1320 | 1346 | 26 | 🔴 |
| `_IO_no_init` | 1132 | 1157 | 25 | 🔴 |
| `__memcpy_avx_unaligned_erms` | 44418 | 44443 | 25 | 🔴 |
| `pthread_getattr_np@@GLIBC_2.32` | 1214 | 1238 | 24 | 🔴 |
| `_IO_old_init` | 992 | 1014 | 22 | 🔴 |
| `_IO_switch_to_get_mode` | 88 | 110 | 22 | 🔴 |
| `_IO_setb` | 887 | 906 | 19 | 🔴 |
| `__libc_cleanup_push_defer` | 624 | 637 | 13 | 🔴 |
| `__libc_cleanup_pop_restore` | 480 | 490 | 10 | 🔴 |
| `__strtoul_internal` | 440 | 450 | 10 | 🔴 |
| `0x0000000004921460` | 94 | 98 | 4 | 🔴 |
| `0x0000000004921680` | 334 | 338 | 4 | 🔴 |
| `getline` | 176 | 180 | 4 | 🔴 |
| `0x00000000049214e0` | 88 | 90 | 2 | 🔴 |

