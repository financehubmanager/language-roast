# SIM-JUDGE REPORT — One-Line Language Roast (first submission)

- **Bounty:** One-Line Language Roast (`u-kiencx-one-line-language-roast-2f3f1500`)
- **Panel:** 1 Des 2026 ~22:30–22:52 WIB, DeepSeek (cadangan) — Gemini gemini-3.5-flash GAGAL TOTAL: timeout 90 dtk lalu HTTP 429 (rate-limit sepanjang hari ini, sama seperti laporan Tech Roast). DeepSeek dipanggil dengan timeout 300 dtk per panggilan (default skrip 120 dtk tidak cukup untuk reasoning model ini; wrapper `/tmp/sim-duel.py`, duel yang sama, tanpa perubahan prompt/kriteria).
- **Entry (NEW):** "Elixir told me to let it crash, so my supervisor now restarts the same bug 4,000 times a second and calls it resilience." (120 karakter)
- **Kriteria:** §37 judge-briefs.md (5 kriteria berurut dari RULES.txt: bahasa jelas → lebih lucu → lebih segar → lebih benar → lebih ketat).
- **Catatan panel:** tidak ada versi lama yang ter-submit (entry pertama di bounty ini), jadi tidak ada duel NEW vs OLD. Panel = NEW vs 2 referensi internal + 1 referensi eksternal kuat. Verdict bersifat diagnostik sekuat gerbang: NEW harus menang atas referensi untuk lanjut.

## Hasil duel (DeepSeek, 2 panggilan per duel, tanpa seri)

| Duel | Hasil | Margin rata-rata | Penentu |
|------|-------|------------------|---------|
| NEW vs C (runner-up: "C++ gave me 47 ways to initialize a variable…") | NEW MENANG 2–0 | +2,0 | k2 |
| NEW vs D ("Kotlin promised me null safety, then handed me a `!!`…") | NEW MENANG 2–0 | +2,5 | k2 |
| NEW vs referensi eksternal ("Java is to JavaScript what car is to carpet." — lelucon bahasa paling terkenal yang terpublikasi) | NEW MENANG 2–0 | +3,5 | k2 |

- **Panel win rate: 3/3 = 1,00 (6/6 panggilan).**
- Alasan duel konsisten di semua panggilan: NEW menang di **k2 (lebih lucu)** — eskalasi absurd restart-loop + twist "calls it resilience" — dengan dukungan **k3 (lebih segar)**; satu-satunya kriteria yang pernah kalah: k4 di duel vs D (D lebih presisi teknis soal `!!` — tapi k2 memutuskan lebih dulu menurut aturan brief) dan k5 di duel vs carpet (carpet lebih pendek — tapi k2/k3 berbeda jauh lebih besar).
- Quirk DeepSeek yang terdokumentasi (skill sim-judge): pada panggilan urutan terbalik, label A/B di `per_criterion`/`reason` mengikuti label prompt panggilan itu (bukan label entry asli) — isi notasinya yang dibaca, bukan hurufnya. Agregasi skrip (`run_duel`) sudah menormalisasi winner ke label entry; ketiga duel: winner ternormalisasi = A (NEW) di semua 6 panggilan.

## Verdict: WORTH SUBMIT

- NEW mengalahkan runner-up internal (+2,0), peringkat 3 (+2,5), dan referensi eksternal kuat (+3,5) — semuanya 2–0 tanpa split. Tester independen: LAYAK SUBMIT, tanpa cacat.
- Tidak ada putaran fixer yang dibutuhkan. Lanjut ke repo → push → bundle → submit sebelum cutoff 2 Des 01:25 WIB.
- Batasan jujur: proxy DeepSeek ≠ juri asli (z-ai/glm-5.3-flash); kalibrasi DeepSeek tidak mentransfer 1:1; Gemini tidak bisa dipakai hari ini (429); sinyal RELATIF, bukan prediksi rank.
