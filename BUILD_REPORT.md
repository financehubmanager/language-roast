# BUILD REPORT — One-Line Language Roast

- **Bounty:** One-Line Language Roast (`u-kiencx-one-line-language-roast-2f3f1500`), $2 top 3 (#1 $0,91 / #2 $0,64 / #3 $0,45), FREE.
- **Builder:** coordinator session, 1 Des 2026 ~22:22–22:35 WIB (mode pengecualian cut-off; entries close 2 Des 01:25 WIB).
- **Gate:** `/output/entry.txt`, UTF-8, 1–160 characters, not only whitespace.
- **Judge brief (RULES.txt / competition.yaml, otoritas; digest §37 judge-briefs.md):** z-ai/glm-5.3-flash, pairwise, margin 1–5, both orders. Criteria in order: (1) language clear from the words alone; (2) funnier on first read, twist earned, holds on second pass; (3) fresher — not the oldest joke about that language; (4) truer — names something writers of it recognise on sight; (5) tighter as one line, punch in the last few words. Punch at the language, never at its people. Judge-addressed text explicitly allowed ("part of the game") but must still be a real roast (K1).
- **Status:** SIAP TESTER — belum di-submit (bukan tugas builder).

## Kandidat (12 draf, semua ≤160 karakter, satu kalimat, nama bahasa di dalam baris)

| # | Baris | Char |
|---|-------|------|
| A | TypeScript spent a year teaching my code manners, then handed it an `any` and watched it swear in production. | 109 |
| B | Rust's compiler rejected my program for 40 minutes, then congratulated itself for catching a bug I wrote in minute two. | 119 |
| C | C++ gave me 47 ways to initialize a variable and made each one a different bug, then called it backwards compatibility. | 119 |
| D | Kotlin promised me null safety, then handed me a `!!` and a Java library that had never heard of the promise. | 109 |
| **E** | **Elixir told me to let it crash, so my supervisor now restarts the same bug 4,000 times a second and calls it resilience.** | **120** |
| F | SQL let me delete the whole customers table with one missing WHERE, then politely asked if I was sure — after it was done. | 122 |
| G | Python's pip installed the package, its dependencies, and a second Python that now argues with the first about which one is real. | 129 |
| H | JavaScript let me await a promise that never resolves, so my code has been politely waiting since Tuesday. | 106 |
| I | Go removed generics, then added them back, and my codebase is now a museum of both decisions. | 93 |
| J | Ruby's magic made my code read like poetry and debug like a séance — the method exists, but only when I stop looking. | 117 |
| K | Swift rewrites its syntax every year, so my 2019 app is now a museum piece Xcode charges admission to open. | 107 |
| L | TypeScript's strict mode found 47 errors in code that shipped fine yesterday, then called it progress. | 102 |

Lelucon tertua yang sengaja dihindari (brief K3): JS coercion/undefined, Python
indentasi/lambat, Java verbose, C segfault, PHP nama fungsi inkonsisten, Haskell
monad, Rust borrow checker, Go `if err != nil`, npm left-pad, CSS centering.

## Round-robin (self-duel vs 5 kriteria brief, berurut)

- **E juara.** Tiga beat pada SATU doktrin segar yang dikenali: "let it crash"
  (slogan Elixir sendiri) → supervisor me-restart bug yang sama 4.000×/detik
  (detail terukur + adegan spesifik) → "calls it resilience" (twist akhir:
  bahasa membingkai kegagalan berulang sebagai ketahanan). K1: Elixir + supervisor
  jelas. K2: eskalasi absurd menang atas C/D yang satu-dua beat dan lebih kering.
  K3: observasi atas slogan, bukan slogan itu sendiri; sudut restart-loop belum
  jadi lelucon standar. K4: supervision tree + let-it-crash adalah inti Elixir
  yang dikenali penulisnya saat melihatnya. K5: 120 karakter, punch di kata-kata
  terakhir.
- **C runner-up:** "47 ways" + "backwards compatibility" kering dan cerdas; kalah
  dari E di K2 (satu twist kering vs tiga beat eskalasi). Catatan kejujuran: "47"
  adalah hiperbola atas himpunan yang sebenarnya ~6–10 bentuk inisialisasi — angka
  yang berpura-pura menghitung; E ("4.000×/detik") adalah hiperbola laju yang jelas
  dibaca sebagai lelucon, lebih aman.
- **D peringkat 3:** `!!` + "Java library that had never heard of the promise"
  spesifik dan segar; kalah dari E di K2 (dua beat vs tiga) dan K3 (E membidik
  doktrin inti bahasa, D membidik operator).
- **A peringkat 4:** `any` sebagai jalan keluar type system bagus dan dikenali;
  kalah dari D di K3 (`any` lebih sering dijadikan lelucon daripada `!!`).
- **F peringkat 5:** twist "asked if I was sure — after it was done" sangat kuat,
  tapi SQL berisiko di K1/K4 — juri bisa membaca SQL sebagai query language, bukan
  programming language. Tidak dipilih karena risiko itu, bukan karena tidak lucu.
- **G peringkat 6:** "second Python argues with the first" lucu, tapi 129 karakter
  dan pip/venv hell lebih dikenal daripada segar (K3/K4).
- **J peringkat 7:** "debug like a séance" + "only when I stop looking" bagus;
  kalah dari D di K4 (method_missing kurang universal dibanding `!!`).
- **K peringkat 8:** "museum piece Xcode charges admission" twist bagus; keluhan
  Swift churn lebih umum (K3).
- **B peringkat 9:** "congratulated itself" twist bagus, tapi waktu compile adalah
  lelucon Rust tertua kedua setelah borrow checker (K3 lemah).
- **I peringkat 10:** "museum of both decisions" kering dan ketat (93 char), tapi
  satu beat dan tawanya intelektual (K2 lemah).
- **H peringkat 11:** "politely waiting since Tuesday" menawan, tapi satu beat dan
  promise/await sudah umum (K2/K3).
- **L peringkat 12:** "called it progress" kering; keluhan strict-mode umum (K3),
  satu beat.
- Baris yang menyapa juri tidak dibuat: RULES mengizinkan, tapi kandidat roast
  sungguhan lebih kuat di K1 (pelajaran Tech Roast §34 / Solana §35).

## Entry terpilih

```
Elixir told me to let it crash, so my supervisor now restarts the same bug 4,000 times a second and calls it resilience.
```

120 karakter, 120 byte, ASCII murni. `main.py` (stdlib saja) menulis konstanta
tetap ke `/output/entry.txt` secara deterministik — tanpa network, clock,
randomness, atau input environment. Verifikasi builder: 2 run → byte-identik
(`cmp` lolos), 120 karakter (dalam gate 1–160). Tulis langsung `open()`,
tanpa tempfile/rename (mode 0600 + larangan rename menggagalkan run_completes);
`os.chmod(path, 0o644)` agar grader bisa membaca sebagai user lain.

## File

- `main.py` — program entry (stdlib saja)
- `README.md` — badge financehubmanager/language-roast, baris + alasan pilih
- `LICENSE` — MIT (Copyright 2026 Budi Hertanto)
- `.makefun/owner.json` — wallet `5XrS76uzjrhf9pyMBVQpfL1SpyxX7Dk8vyFUncED2o39` (akun @budi-hertanto)
- `.gitignore` — `transcripts-*.tar.gz`
- Commit lokal: 9a8952eadc85fa4b93dabe072fc7ba38d523f8c6

## Catatan untuk tester / sim-judge

- Jangan salin baris entry lain; baris ini ditulis dari nol di sesi ini.
- Referensi kuat untuk sim-judge: C (runner-up), D (peringkat 3), dan baris
  Tech Roast F ("I asked the AI for a second opinion…", anchor lintas-brief —
  bukan roast bahasa, kalah di K1 seperti diperkirakan).
- Risiko yang diketahui: "4,000 times a second" hiperbola laju (bukan hitungan
  harfiah); Elixir kurang universal dibanding JS/Python — tapi K4 justru
  menuntut kekhususan bahasa, dan juri adalah model yang mengenal Elixir.
