# figure-intake-gate

← [README utama](../README.md) · [Panduan pemasangan](../INSTALL.md)

## Ringkasan

| Field | Nilai |
|---|---|
| Nama | `figure-intake-gate` |
| Versi | v3 (`1.2.0`) |
| Jenis | Skill gerbang / intake |
| Berkas utama | [`SKILL.md`](SKILL.md) |
| Bahasa | Inggris |
| Status | Aktif; terpasang di HUGINN, SAGA, EITRI, HEIMDALL, MIMIR |

Dijalankan sebelum diagram atau figure dibuat: klasifikasi tujuan, pilih tema, dan cek aturan venue.

| Tujuan | Tema | Panah |
|---|---|---|
| Sosmed, slide, penjelasan internal | A — gelap, screen-first | lengkung boleh |
| Jurnal, skripsi, paper, submission | B — putih, cetak | siku, tanpa Bézier |
| Tujuan tidak jelas | tanya | jangan menggambar dulu |

Untuk tema B, guideline publisher diambil dan dicatat URL serta tanggal aksesnya. Cek caption, format/dpi, font, warna/aksesibilitas, anonimitas, dan konvensi simbol. Venue hanya menjadi acuan setelah dikonfirmasi pengguna untuk submission ini; APJITM/UKM bukan acuan utama dan guideline 27 Nov 2026 hanya contoh cara membaca aturan. Bila guideline sunyi soal bentuk simbol, pakai notasi konvensional (keputusan = belah ketupat, proses = persegi panjang, terminator = persegi panjang membundar) dan tandai sebagai asumsi.

## Yang baru di v3

Empat aturan ditambahkan, semuanya untuk figure paper (tema B). Tema A dan sketsa cepat tidak berubah.

| Aturan | Isi | Kenapa |
|---|---|---|
| Varian | Minimal 2 versi berbeda, maksimal 4 bila pengguna minta lebih banyak atau display itu Figure 1 | Satu gambar hanya membuktikan "rapi", belum tentu "bagus". Pilihan visual tetap milik pengguna |
| Rencana set | Paper dengan 2 display atau lebih merencanakan semua figure dan tabel lebih dulu di `figures/display-plan.md` | Tanpa rencana, bentuk dan hasil berulang antar-figure |
| Status display | `draft → picked → installed → accepted` | "Sudah dipasang" sering keliru dianggap "sudah disetujui" |
| Cek cacat cetak | `figcheck.py` pada PDF dengan lebar slot yang benar | Memeriksa hal yang tidak terlihat mata: font tidak ter-embed, teks di bawah batas pt, teks menimpa teks, garis terlalu tipis |

### Pemicu, bukan otomatis

Gate ini berjalan saat figure dipesan atau dipasang, bukan saat ada berkas baru di folder. Tidak ada pemantau folder dan tidak ada pemeriksaan terjadwal. Sesi baru mulai dari permintaan yang ada di depannya; tugas lama tidak dibuka sendiri.

`figcheck.py` juga tidak berjalan sendiri. Ia dipanggil di dalam tugas figure yang sedang berjalan, dan hanya bila perkakasnya tersedia. Bila PyMuPDF tidak ada, agen **tidak boleh** memasangnya sendiri: ia melaporkan bahwa cek tidak dijalankan dan figure hanya diperiksa secara visual.

### Batas yang perlu diketahui

- `figcheck.py` berasal dari repo PaperDraw (Apache-2.0) dan memerlukan PyMuPDF. Di mesin ini keduanya belum dipasang.
- Lebar bawaan 468 pt adalah lebar teks penuh. Figure satu kolom harus diberi lebar kolom (sekitar 234 pt), kalau tidak hasilnya salah tuduh.
- Laporan `WARN` bisa berasal dari badge atau celah garis, jadi periksa dulu sebelum menganggapnya cacat.

## Verifikasi dan batas

- Review independen HEIMDALL atas draf integrasi v1: **PASS**. Revisi v2 mengubah acuan venue: **PASS WITH LIMITATIONS** (runtime gate belum diuji, venue akhir belum dikonfirmasi).
- Render SVG/PNG/PDF dengan headless Chrome dan inspeksi PNG pada warna serta grayscale sudah dijalankan secara lokal.
- Perilaku gate pada brief runtime berikutnya tetap **NEEDS RUNTIME VALIDATION**.
- v3 (2026-12-18): revisi diterbitkan sebagai revisi 3 di library lokal dan dipasang ke HUGINN, SAGA, EITRI, HEIMDALL, MIMIR. Review independen HEIMDALL atas v3: **REVIEW PENDING** (belum diminta pada sesi ini). Uji runtime varian dan status display belum dijalankan.
