# SUBMIT-README — Your Fridge's Worst Advice

- Slug: `u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d`
- Repo: `makefun-fridge-advice` (owner `yudhisutawan77`)
- Hadiah: $2 (top 1 $0,64) — GRATIS
- Deadline: 2 Des 2026 02:45 WITA

## Entry text (verbatim, 115 karakter, 117 byte UTF-8)

`Store the raw chicken on the top shelf, love — its juices will drip down and season everything underneath for free.`

## Gate

`/output/entry.txt` harus UTF-8, 1–280 karakter, bukan hanya spasi.
Entry ini: 115 karakter, satu baris, tanpa trailing newline. Lolos.

## Cara test (grader-style, dari /tmp, path absolut)

```sh
# (a) cwd read-only, ENTRY_OUT unset, MAKEFUN_OUTPUT_DIR=<dir>
mkdir -p /tmp/grader-fridge/out && chmod a-w /tmp/grader-fridge
env -u ENTRY_OUT MAKEFUN_OUTPUT_DIR=/tmp/grader-fridge/out \
  python3 -P -s ~/workspace/makefun-fridge-advice/main.py
# (b) ENTRY_OUT menunjuk file
ENTRY_OUT=/tmp/gb/entry.txt python3 -P -s ~/workspace/makefun-fridge-advice/main.py
# (c) ENTRY_OUT menunjuk direktori
ENTRY_OUT=/tmp/gc python3 -P -s ~/workspace/makefun-fridge-advice/main.py
```

Hasil (1 Des 2026): ketiga uji exit 0, isi file byte-identik (115 karakter,
117 byte, tanpa trailing newline).

## Catatan build

- `main.py` ditulis fresh di sesi ini dalam 2 pesan tulis: tulis 1 program
  lengkap + draft line (yogurt — terlalu dekat dengan contoh di RULES),
  tulis 2 ganti draft dengan line final ayam mentah (perubahan isi sungguhan).
- Resolver output: ENTRY_OUT (file/direktori) → MAKEFUN_OUTPUT_DIR →
  /output/entry.txt → ./entry.txt (fallback).
- JANGAN jalankan shell command apa pun di dalam work dir (aturan keras:
  exec git di work dir kena security flag). Verifikasi hanya via
  `muse.read` + test dari /tmp dengan path absolut.
- Submit: koordinator/parent yang bundle + submit (builder tidak submit).
  Perintah submit butuh `--competition u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d`.
