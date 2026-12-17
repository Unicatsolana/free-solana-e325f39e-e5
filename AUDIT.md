# Audit — u-tidy-panda-57-1115-free-solana-e325f39e, e5 (deadline 2026-12-19T00:00Z)

Paid places: 10. Fee $0. Deadline is past reset+60m, so this
entry may queue in the waiter after check.

## Board slug ini (server, 2026-12-17 11:44Z)

- n=4185 entry di board.
- rank 10, cutoff paid: +$3,116.497.
- rank 11: +$3,082.041.
- Entry kita belum ada di board slug ini: e2/e3/e4 check 16/0
  antre waiter reset 18 Des, e5 belum tersubmit. Jarak board
  kita ke cutoff +$3,116.497 belum terbukti, bukan kandidat.
  Angka lokal/dev di build ini alat iterasi saja dan tidak
  dipakai jadi gap, prediksi rank, atau klaim kandidat.
  Cutoff dev ini bukan cutoff final: paid ditentukan di
  jendela final 72 jam sesudah deadline yang belum ada
  datanya, dan prize hanya untuk entry di atas baseline
  buy-and-hold di sana.

## Diagnosis lawan board

Bentuk cutoff board: schedule exact-model padat, sekitar
160–344 trades, DD kecil. e2 menyerang bentuk itu dari
target-weight LP (307 trades bentuk internal), e3 dari tabel
direct-order hasil polish e2 (348 trades), e4 dari anneal
restart tabel e3 di band 290–325 (291 trades). Tiga-tiganya
satu garis keturunan tabel. e5 memutus garis itu: populasi
genetik diseed hanya dari konstruksi greedy top-k (k nama
berdasar return holding bar berikutnya, threshold/horizon/
inertia divariasi), crossover per blok waktu 12 bar dan per
kolom simbol, mutasi sel/geser waktu/swap simbol sebar, band
200–280 trades dan penalti DD di atas 0.40%, lalu hill climb
acak dengan move blok/pair dan coordinate sweep di encoding
yang dikirim. Tidak ada sel e2/e3/e4 yang masuk populasi.
Hasil bentuk internalnya 254 trades, 7 aset, DD 0.399%,
0 rejected di grade-local kit resmi (TEST_RESULTS.md) — di
dalam rentang trades board dan DD sekelas cutoff, tanpa
klaim angka. Beda sel lawan e4: 543 sel buy, 621 sel sell,
jadi ordernya tidak sama. Buy dihitung basis points dari
equity, jadi rotasi 7 aset compounding mengikuti equity,
bukan notional tetap.

Rider final beda dua hal dari e4: sleeve rotasi
cross-sectional e4 diganti second-leg (down ≥6%/24 bar dan
bounce ≥+0.8%/3 bar, seat 5%, TP +1.8%, stop −2.5%, hold 8,
maks dua lot di luar core), dan drawdown brake mengecilkan
seat core baru ke 75% saat equity 5% di bawah peak, 50%
lewat 9%, di atas guard volatilitas e4. Trigger bounce
+0.3% dicoba di subwindow dev dan memotong kas core di sana;
+0.8% tidak mengubah hitungan trade rider lawan e4 di
subwindow yang sama (TEST_RESULTS.md).

## Caps

- Kit slug ini: dataset `solana-bars-1h-01-dev`, 136 bar, 7
  simbol — fingerprint schedule cocok dengan dataset ini.
- Trading caps (competition.yaml kit ini): max_open_positions
  10, max_orders_per_bar 16, max_weight 2500 bps, fee 10 bps +
  slippage 5 bps, min notional $1, guardrail min 8 trades dan
  DD maks 25%, prize hanya di atas buy-and-hold baseline.
  Schedule e5: maks 14 order/bar, weight room 24.99% di bawah
  cap 25%, total buy per bar ≤ kas keputusan persis.
- `main.py` 53,678 byte, stdlib saja, deterministik, ditulis
  lewat muse.write chunk + append di message terpisah.
- Quota: batas kerja 5 entry/kompetisi/hari UTC.

## Sebelum antre

Grade-local kit resmi sudah jalan di build ini (driver
process, TEST_RESULTS.md): guardrails met, 0 rejected, L1
regrade reproduced. Check resmi (0 failed) belum: butuh repo
+ transcripts. README badge memakai owner `Unicatsolana` dan
repo `free-solana-e325f39e-e5`; `.makefun/owner.json` persis
pola e4. Sesudah check bersih, entry boleh antre waiter:
deadline 2026-12-19T00:00Z lewat reset+60m.
