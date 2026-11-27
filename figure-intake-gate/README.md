# figure-intake-gate

← [README utama](../README.md) · [Panduan pemasangan](../INSTALL.md)

## Ringkasan

| Field | Nilai |
|---|---|
| Nama | `figure-intake-gate` |
| Versi | v2 (`1.1.0`) |
| Jenis | Skill gerbang / intake |
| Berkas utama | [`SKILL.md`](SKILL.md) |
| Bahasa | Inggris |
| Status | Aktif; terpasang di HUGINN, SAGA, EITRI, HEIMDALL |

Dijalankan sebelum diagram atau figure dibuat: klasifikasi tujuan, pilih tema, dan cek aturan venue.

| Tujuan | Tema | Panah |
|---|---|---|
| Sosmed, slide, penjelasan internal | A — gelap, screen-first | lengkung boleh |
| Jurnal, skripsi, paper, submission | B — putih, cetak | siku, tanpa Bézier |
| Tujuan tidak jelas | tanya | jangan menggambar dulu |

Untuk tema B, guideline publisher diambil dan dicatat URL serta tanggal aksesnya. Cek caption, format/dpi, font, warna/aksesibilitas, anonimitas, dan konvensi simbol. Venue hanya menjadi acuan setelah dikonfirmasi pengguna untuk submission ini; APJITM/UKM bukan acuan utama dan guideline 27 Nov 2026 hanya contoh cara membaca aturan. Bila guideline sunyi soal bentuk simbol, pakai notasi konvensional (keputusan = belah ketupat, proses = persegi panjang, terminator = persegi panjang membundar) dan tandai sebagai asumsi.

## Verifikasi dan batas

- Review independen HEIMDALL atas draf integrasi v1: **PASS**. Revisi v2 mengubah acuan venue: **PASS WITH LIMITATIONS** (runtime gate belum diuji, venue akhir belum dikonfirmasi).
- Render SVG/PNG/PDF dengan headless Chrome dan inspeksi PNG pada warna serta grayscale sudah dijalankan secara lokal.
- Perilaku gate pada brief runtime berikutnya tetap **NEEDS RUNTIME VALIDATION**.
