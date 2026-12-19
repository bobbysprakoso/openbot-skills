# openbot-skills

Empat skill routing yang dipakai bersama oleh agen OpenBot dan Hermes CLI. Paket ini berisi **aturan proses**, bukan kode produksi.

- **[Panduan pemasangan di environment baru](INSTALL.md)**
- **[dev-delivery-routing](dev-delivery-routing/README.md)** — jalur pengembangan perangkat lunak dan prototype
- **[tridharma-office-routing](tridharma-office-routing/README.md)** — jalur kerja akademik Tri Dharma
- **[book-authoring](book-authoring/README.md)** — sub-skill produksi buku akademik (Bahan Ajar, Referensi, Luaran Dosen/BKD)
- **[figure-intake-gate](figure-intake-gate/README.md)** — gerbang cek sebelum diagram/figure dibuat

## Isi paket

| Skill | Versi | Dokumentasi | Berkas aturan | Hash `SKILL.md` |
|---|---|---|---|---|
| `dev-delivery-routing` | v11 (revisi 11) | [README](dev-delivery-routing/README.md) | [`dev-delivery-routing/SKILL.md`](dev-delivery-routing/SKILL.md) | `64a00a25a5ddbfc351ba0c032ea63dddb3cb6b2501227e5eef0723b62c361bcb` |
| `tridharma-office-routing` | v14 (revisi 14) | [README](tridharma-office-routing/README.md) | [`tridharma-office-routing/SKILL.md`](tridharma-office-routing/SKILL.md) | `28f9f5b54c697340ef5f4998f1724766f40aebe51f6759b1a9adccda4c74f189` |
| `book-authoring` | v1 | [README](book-authoring/README.md) | [`book-authoring/SKILL.md`](book-authoring/SKILL.md) | `1feed57ffb5c9b3236cb81accb254e0307fdd5dfe7a3d2c8945c8faff7219c5b` |
| `figure-intake-gate` | v3 (`1.2.0`) | [README](figure-intake-gate/README.md) | [`figure-intake-gate/SKILL.md`](figure-intake-gate/SKILL.md) | `28750d98c51b3d89639277823a6a50d4c1992268957d88955be86e997733d43f` |

Setiap folder skill juga memuat berkas pendukung yang dirujuk dari `SKILL.md`:

- `dev-delivery-routing/references/runtime-verification.md` — uji pemicu, pembuktian versi, publikasi revisi, pemaketan repo.
- `tridharma-office-routing/references/paper-lifecycle-patterns.md` — checklist Introduction, benchmark, dan rebuttal (atribusi CC BY-NC-SA 4.0).

Versi dan hash di atas berasal dari `.openbot/skills-lock.json` agen dan dicocokkan dengan berkas di disk. Pemasangan terverifikasi: `dev-delivery-routing` di HUGINN, EITRI, HEIMDALL; `tridharma-office-routing` v14 di HUGINN, SAGA, HEIMDALL, EITRI, MIMIR, dan agen Hermes (`agent-090e2653…`); `figure-intake-gate` v3 di HUGINN, SAGA, EITRI, HEIMDALL, MIMIR.

## Hubungan dan handoff antar skill

| Sinyal pada brief | Router | Eksekusi |
|---|---|---|
| Kode, repo, bug, deploy | `dev-delivery-routing` | Agen dev, misalnya EITRI |
| Naskah, sitasi, Tri Dharma, laporan akademik | `tridharma-office-routing` | SAGA menulis, MIMIR mencari sumber, HUGINN mengonsolidasi |
| Prototype teknis murni | `dev-delivery-routing` lewat `P0` | EITRI; berhenti di `P2` bila tidak dipromosikan |
| Prototype untuk riset | Tridharma memberi kerangka, lalu handoff ke `dev-delivery-routing` | HUGINN mendelegasikan ke agen dev; `P0 → G1–G6` bila dipromosikan |
| Campuran | Kedua jalur berurutan | Nyatakan di brief mana yang memegang keputusan akhir |
| Permintaan diagram/figure | `figure-intake-gate` dulu, lalu router sesuai tujuan | Sosmed/slide → tema A; jurnal/paper → tema B dengan guideline publisher dicek sebelum menggambar, minimal dua varian untuk dipilih pengguna |

HUGINN memutus jalur secara eksplisit di intake, sebelum klasifikasi internal dan sebelum gerbang `G1` atau `P0`. Router yang dipilih wajib dinyatakan di brief sebagai jejak audit; auto-match saja tidak cukup. Handoff dilakukan oleh HUGINN dengan brief penerima — agen akademik **tidak perlu** memuat skill dev secara lokal, dan agen dev tidak perlu memuat skill akademik secara lokal.

Aturan berhenti: bila pengguna meminta review terlebih dahulu atau mengatakan untuk tidak menulis apa pun dulu, hasilkan draf/rencana lalu berhenti. Pemasangan skill, perubahan konfigurasi, dan penulisan catatan baru hanya dilakukan setelah persetujuan eksplisit.

Bahasa isi: `dev-delivery-routing` berbahasa Indonesia; `tridharma-office-routing` dan `figure-intake-gate` berbahasa Inggris. Aturan bersama seperti evidence level, format laporan penyelesaian, dan pencatatan Obsidian tidak disalin antar-skill; tetap mengacu ke skill yang bersangkutan.

## Riwayat paket

| Perubahan | Ringkasan |
|---|---|
| `dev-delivery-routing` v4→v5 | Dua kesenjangan hasil uji runtime v4 diperbaiki: handoff dinyatakan dilakukan HUGINN ke agen dev, dan prototype dari tridharma diklasifikasikan `research prototype` dengan gerbang `P0 → G1–G6`. Review HEIMDALL: PASS WITH LIMITATIONS. |
| Paket awal | `tridharma-office-routing` v5 ditambahkan ke repo; README disusun ulang dari deskripsi satu skill menjadi deskripsi dua skill beserta hubungan handoff. |
| v6 + gate | Kedua router mendapat gerbang gambar dan diagram; `figure-intake-gate` v1 ditambahkan. Review HEIMDALL: PASS. |
| v11 + gate v2 | G5 diperjelas: mode consolidated vs interactive, aturan loop EGM, peta nama subagent, dan tiga skill upstream di-vendor ke `templates/dev/upstream/`. Review HEIMDALL: **CHANGES REQUIRED** pada v10 (aset upstream hilang), temuan sudah ditutup di v11; verdict v11 menunggu audit ulang. |
| v7 + gate v2 | Acuan venue diubah: hanya guideline venue yang dikonfirmasi pengguna yang dipakai; APJITM/UKM menjadi contoh, bukan acuan utama. Review HEIMDALL: **PASS WITH LIMITATIONS** (runtime gate belum diuji, venue akhir belum dikonfirmasi). |
| v13 + sub-skill buku | `tridharma-office-routing` mendapat klasifikasi baseline sebelum brainstorming, sub-routing Education (teaching-studio, teaching-simulator, book-authoring) dan Research (jurnal, prosiding, hibah, monograf), serta handoff + loop-back ke sub-skill `book-authoring` v1. |
| Struktur repo | `dev-delivery-routing` dipindahkan dari akar repo ke folder sendiri; README utama dipringkas, README detail dibuat per skill, panduan pemasangan dipisah, dan dua berkas `references/` yang sebelumnya hanya ada di instalasi lokal ikut disertakan. |
| v14 + gate v3 | Empat celah kualitas figure paper ditutup di `figure-intake-gate`: minimal dua varian (maksimal empat) yang ditampilkan berdampingan untuk dipilih pengguna tanpa rekomendasi, rencana semua display sebagai satu set (`figures/display-plan.md`) untuk paper dengan dua display atau lebih, status per display `draft → picked → installed → accepted`, dan cek cacat cetak `figcheck.py` pada PDF dengan lebar slot yang benar. Router `tridharma-office-routing` hanya memuat pointer ringkas keempat aturan itu. Tidak ada instalasi perangkat lunak baru; `figcheck.py` bersifat opsional dan dilaporkan sebagai tidak dijalankan bila PyMuPDF tidak ada. |

## Lisensi

Paket ini belum memiliki lisensi tunggal. Berkas `tridharma-office-routing/references/paper-lifecycle-patterns.md` membawa atribusi CC BY-NC-SA 4.0 dari HKUSTDial/Supervisor-Skills dan tetap non-komersial serta share-alike.
