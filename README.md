successfully downloaded text file (SHA: 8140593d791afd5f69e0a59f4adb04d27f8bd45c)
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
| `dev-delivery-routing` | v7 (revisi 7) | [README](dev-delivery-routing/README.md) | [`dev-delivery-routing/SKILL.md`](dev-delivery-routing/SKILL.md) | `584859a1a6d2803c0c72e79520f4f2ad2989776934a25357a167271b23ffdfbc` |
| `tridharma-office-routing` | v13 (revisi 13) | [README](tridharma-office-routing/README.md) | [`tridharma-office-routing/SKILL.md`](tridharma-office-routing/SKILL.md) | `2930fdfb31ed1ba70d320082aba17b62782c0d18e0e12fd9aebdda4071b326f7` |
| `book-authoring` | v1 | [README](book-authoring/README.md) | [`book-authoring/SKILL.md`](book-authoring/SKILL.md) | `f9c84f6f44cc22404f09947cbd305b05d25d115c04959daa74631836fb09b1c4` |
| `figure-intake-gate` | v2 (`1.1.0`) | [README](figure-intake-gate/README.md) | [`figure-intake-gate/SKILL.md`](figure-intake-gate/SKILL.md) | `169c2d6514cd7c8f91edab8a4668059674161a9042c6e27181f67ededc44ba1b` |

Setiap folder skill juga memuat berkas pendukung yang dirujuk dari `SKILL.md`:

- `dev-delivery-routing/references/runtime-verification.md` — uji pemicu, pembuktian versi, publikasi revisi, pemaketan repo.
- `tridharma-office-routing/references/paper-lifecycle-patterns.md` — checklist Introduction, benchmark, dan rebuttal (atribusi CC BY-NC-SA 4.0).

Versi di atas mengikuti skill lokal yang terpasang; hash `SKILL.md` dihitung SHA-256 dari berkas yang ada di repo ini, bukan dari `.openbot/skills-lock.json`. Pemasangan terverifikasi: `dev-delivery-routing` di HUGINN, EITRI, HEIMDALL; `tridharma-office-routing` di HUGINN, SAGA, HEIMDALL, EITRI, MIMIR, dan agen Hermes (`agent-090e2653…`); `figure-intake-gate` di HUGINN, SAGA, EITRI, HEIMDALL.

## Hubungan dan handoff antar skill

| Sinyal pada brief | Router | Eksekusi |
|---|---|---|
| Kode, repo, bug, deploy | `dev-delivery-routing` | Agen dev, misalnya EITRI |
| Naskah, sitasi, Tri Dharma, laporan akademik | `tridharma-office-routing` | SAGA menulis, MIMIR mencari sumber, HUGINN mengonsolidasi |
| Prototype teknis murni | `dev-delivery-routing` lewat `P0` | EITRI; berhenti di `P2` bila tidak dipromosikan |
| Prototype untuk riset | Tridharma memberi kerangka, lalu handoff ke `dev-delivery-routing` | HUGINN mendelegasikan ke agen dev; `P0 → G1–G6` bila dipromosikan |
| Campuran | Kedua jalur berurutan | Nyatakan di brief mana yang memegang keputusan akhir |
| Permintaan diagram/figure | `figure-intake-gate` dulu, lalu router sesuai tujuan | Sosmed/slide → tema A; jurnal/paper → tema B dengan guideline publisher dicek sebelum menggambar |

HUGINN memutus jalur secara eksplisit di intake, sebelum klasifikasi internal dan sebelum gerbang `G1` atau `P0`. Router yang dipilih wajib dinyatakan di brief sebagai jejak audit; auto-match saja tidak cukup. Handoff dilakukan oleh HUGINN dengan brief penerima — agen akademik **tidak perlu** memuat skill dev secara lokal, dan agen dev tidak perlu memuat skill akademik secara lokal.

Aturan berhenti: bila pengguna meminta review terlebih dahulu atau mengatakan untuk tidak menulis apa pun dulu, hasilkan draf/rencana lalu berhenti. Pemasangan skill, perubahan konfigurasi, dan penulisan catatan baru hanya dilakukan setelah persetujuan eksplisit.

Bahasa isi: `dev-delivery-routing` berbahasa Indonesia; `tridharma-office-routing` dan `figure-intake-gate` berbahasa Inggris. Aturan bersama seperti evidence level, format laporan penyelesaian, dan pencatatan Obsidian tidak disalin antar-skill; tetap mengacu ke skill yang bersangkutan.

## Riwayat paket

| Perubahan | Ringkasan |
|---|---|
| `dev-delivery-routing` v4→v5 | Dua kesenjangan hasil uji runtime v4 diperbaiki: handoff dinyatakan dilakukan HUGINN ke agen dev, dan prototype dari tridharma diklasifikasikan `research prototype` dengan gerbang `P0 → G1–G6`. Review HEIMDALL: PASS WITH LIMITATIONS. |
| Paket awal | `tridharma-office-routing` v5 ditambahkan ke repo; README disusun ulang dari deskripsi satu skill menjadi deskripsi dua skill beserta hubungan handoff. |
| v6 + gate | Kedua router mendapat gerbang gambar dan diagram; `figure-intake-gate` v1 ditambahkan. Review HEIMDALL: PASS. |
| v7 + gate v2 | Acuan venue diubah: hanya guideline venue yang dikonfirmasi pengguna yang dipakai; APJITM/UKM menjadi contoh, bukan acuan utama. Review HEIMDALL: **PASS WITH LIMITATIONS** (runtime gate belum diuji, venue akhir belum dikonfirmasi). |
| v13 + sub-skill buku | `tridharma-office-routing` mendapat klasifikasi baseline sebelum brainstorming, sub-routing Education (teaching-studio, teaching-simulator, book-authoring) dan Research (jurnal, prosiding, hibah, monograf), serta handoff + loop-back ke sub-skill `book-authoring` v1. |
| Struktur repo | `dev-delivery-routing` dipindahkan dari akar repo ke folder sendiri; README utama dipringkas, README detail dibuat per skill, panduan pemasangan dipisah, dan dua berkas `references/` yang sebelumnya hanya ada di instalasi lokal ikut disertakan. |

## Lisensi

Paket ini belum memiliki lisensi tunggal. Berkas `tridharma-office-routing/references/paper-lifecycle-patterns.md` membawa atribusi CC BY-NC-SA 4.0 dari HKUSTDial/Supervisor-Skills dan tetap non-komersial serta share-alike.
