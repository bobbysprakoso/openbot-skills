# dev-delivery-routing

← [README utama](../README.md) · [Panduan pemasangan](../INSTALL.md)

## Ringkasan

| Field | Nilai |
|---|---|
| Nama | `dev-delivery-routing` |
| Versi | v11 (`revisi 11`) |
| Jenis | Skill routing / proses |
| Berkas utama | [`SKILL.md`](SKILL.md) |
| Referensi | [`references/runtime-verification.md`](references/runtime-verification.md) — uji pemicu, versi, publikasi, pemaketan |
| Status | Aktif; pemasangan per agen mengikuti penugasan dan perlu diverifikasi saat runtime |

Skill ini menguasai **seluruh** gerbang `G1–G6` dan `P0–P2`, bukan satu tahap saja, sehingga tidak kalah saat brief handoff mencocokkan skill tahap tunggal.

## Kapan dipakai

- perubahan kode, addon Odoo, skrip, pipeline data, dan alat internal;
- otomasi dan deploy;
- prototype teknis maupun prototype riset yang diserahkan dari jalur akademik.

Jangan dipakai untuk naskah, tinjauan literatur, atau laporan akademik murni. Itu wilayah `tridharma-office-routing`.

## Klasifikasi pekerjaan

Klasifikasi dilakukan setelah router dipilih dan sebelum `G1` atau `P0`, lalu dicatat di brief.

| Jenis | Ciri | Jalur |
|---|---|---|
| Dev normal | Perubahan kode untuk produksi/rilis | `G1–G6` |
| Research prototype | Artefak untuk menjawab pertanyaan riset, berasal dari tridharma | `P0 → G1–G6` bila dipromosikan |
| Engineering spike | Eksperimen buang-buang untuk validasi teknis | `P0 → P2`, tidak otomatis produksi |
| Perbaikan kecil | Satu file, tanpa keputusan desain | Catatan scope ringkas → `G4 → G5 → G6` |

Prototype yang diserahkan oleh tridharma **selalu** diklasifikasikan `research prototype`, bukan `engineering spike`, kecuali pengguna menyatakan eksperimen teknis buang-buang.

## Gerbang jalur dev

| Gerbang | Artefak wajib | Penyetuju |
|---|---|---|
| `G1` Brainstorming | Dokumen desain: masalah, tujuan, scope, non-goals, acceptance criteria | User |
| `G2` Desain teknis | Arsitektur modul, model data, kontrak antar-addon, risiko | User |
| `G3` UI spec (jika ada UI) | Spesifikasi view, state, aksesibilitas | User |
| `G4` Writing-plans | Task kecil berisi path file, perubahan, langkah verifikasi | User (`go`) |
| Eksekusi | TDD `RED→GREEN→REFACTOR`, code review per task | Test hijau, temuan blocking selesai |
| `G5` Verifikasi | Bukti runtime + review independen | HEIMDALL — `independent-review` + `HEIMDALL-5STAGE-REVIEW-template.md`; `REVIEW PENDING` bila belum ada |
| `G6` Rilis | CI/CD, changelog, rollback plan, Definition of Done | User |

EITRI tidak menulis kode produksi sebelum `G4` disetujui. HEIMDALL hanya masuk di `G5` agar tetap independen. Setiap delegasi mencantumkan objective, input/path, operasi yang diizinkan dan dilarang, format keluaran, bukti, kriteria selesai, dan fallback bila provider gagal.

## Jalur prototype

Prototype bukan kode produksi; boleh memakai workspace terpisah dan boleh dibuang.

**`P0` — Piagam prototype (wajib sebelum eksperimen):**

- pertanyaan yang ingin dijawab dan kriteria go/no-go yang terukur;
- pembedaan eksplisit antara hipotesis riset dan requirement perangkat lunak;
- jenis (`research prototype` atau `engineering spike`), path workspace, batas waktu dan scope;
- aturan data: tidak memakai data peserta nyata secara default, keluaran simulasi diberi label `synthetic=true`, tidak menyimpulkan sikap atau efektivitas populasi dari data sintetis;
- pemeriksaan awal repo/model/layanan: lisensi, dependensi, privasi, jaringan, biaya; kredensial tidak pernah ditulis ke artefak.

**`P1` — Eksekusi:** eksperimen boleh ringkas tanpa `G1–G4` penuh, tetapi perubahan, perintah, dan hasil mentah tetap dicatat. Kode spike tidak langsung menjadi baseline produksi.

**`P2` — Keputusan akhir:** `discard` (simpan hasil dan alasan), `promote` (masuk `G1` dengan dokumen desain baru dan ditulis ulang dengan TDD), atau `hold` (nyatakan yang belum terjawab dan syarat lanjut).

## Pencatatan dan Definition of Done

Trigger wajib pencatatan: `P0` disetujui, `P2` diputuskan, setiap gerbang `G1–G6`, temuan HEIMDALL, dan Definition of Done. Catatan memisahkan keputusan dari pengetahuan/observasi, memuat evidence level (`VERIFIED` / `REPORTED` / `UNVERIFIED` / `FAILED`), fakta terverifikasi, item belum terjawab, risiko, path artefak, dan next action.

Sebelum dinyatakan selesai: test relevan lulus, review independen hadir atau `REVIEW PENDING` dinyatakan, bukti runtime tersedia, artefak dan catatan checkpoint dapat dibuka, dokumentasi sesuai, serta risiko dan next action tercantum. Jangan klaim deploy bila baru sampai tahap rencana atau scaffold.

## Integrasi skill

| Tahap | Skill | Catatan |
|---|---|---|
| `G1` | `brainstorming` | Dari superpowers |
| `G2` | `superior-architecture` | Lengkap dengan `references/` |
| `G3` | `superior-ui`, `superior-ux`, `odoo-view-spec` | Untuk Odoo pakai `odoo-view-spec` |
| `G4` | `writing-plans` | Terpasang |
| Eksekusi | `test-driven-development`, `requesting-code-review`, `subagent-driven-development` | `executing-plans` terpasang tetapi helper tidak ikut; pakai `subagent-driven-development` bila helper diperlukan |
| Sebelum figure | `figure-intake-gate` | Klasifikasi tujuan dan cek guideline publisher sebelum menggambar |
| `G5` | `independent-review` + `HEIMDALL-5STAGE-REVIEW-template.md` | 8 lensa goldfish (10 dispatch), resolve milik EITRI, lalu 5-check bukti; template dan aset upstream EGM ada di `Shared/AcademicOffice/templates/dev` |
| `G6` | `superior-delivery`, `docker-management` | `superior-delivery` hanya fallback dan belum terpasang; jangan diandalkan sebelum dipasang. |

Nama skill di tabel ini adalah rujukan; ketersediaan runtime tetap diverifikasi sebelum dipakai.

## Riwayat versi

| Versi | Perubahan |
|---|---|
| v3 | Versi awal yang terpasang; belum memuat bagian pemicu dan logika router. |
| v4 | Menambahkan bagian pemicu: aktivasi berdasarkan deskripsi, keputusan HUGINN di intake, aturan kode vs naskah, penjaga agar skill tahap tunggal tidak memenangkan brief handoff, serta aturan berhenti saat pengguna minta review. |
| v5 | Menegaskan handoff oleh HUGINN ke agen dev; agen akademik tidak perlu memuat skill dev secara lokal; prototype dari tridharma tetap `research prototype` dengan gerbang `P0 → G1–G6`. |
| v6 | Menambahkan gerbang gambar dan diagram: jalankan `figure-intake-gate`, spesifikasi `tujuan · tema · venue`, tema A gelap-lengkung untuk sosmed/slide, tema B putih-siku untuk paper, serta kewajiban membaca guideline publisher sebelum menggambar. Diagram arsitektur/peta proses masuk ke `G2/G3`; HEIMDALL tetap review di `G5`. |
| v7 | Acuan venue diubah: guideline resmi venue yang dikonfirmasi pengguna untuk submission ini; APJITM/UKM diturunkan menjadi contoh, bukan acuan utama. Venue belum dikonfirmasi membuat spec card ditahan. |
| v11 | G5 diperjelas: dua mode (consolidated vs interactive), aturan loop EGM (settled/fixed/clean round/convergen/cap/turn-taking), peta nama subagent per lensa, dan tiga skill upstream di-vendor sebagai aset rujukan di `templates/dev/upstream/`. Klaim `superior-*` dibetulkan menjadi "ada di library Hermes, tidak terpasang". |

## Verifikasi dan batas

- Review independen HEIMDALL atas v4 dan v5: **PASS WITH LIMITATIONS**; atas v6: **PASS** setelah dua kondisi terpenuhi. Atas revisi v7/gate v2: **PASS WITH LIMITATIONS** — runtime gate belum diuji, venue akhir belum dikonfirmasi.
- Hash `SKILL.md` v7 `584859a1…` cocok antara draf staging, lockfile HUGINN, EITRI, dan HEIMDALL, serta berkas repo.
- Batas review: HEIMDALL tidak menemukan `skills-lock.json` pada pencariannya, sehingga klaim pemasangan ditandai tidak didukung. Pemeriksaan ulang menemukan berkas tersebut di `.openbot/skills-lock.json` pada ketiga agen dengan versi dan hash yang cocok.
- Uji pemicu v6: EITRI awalnya salah pada tiga brief, lalu mengoreksi setelah membaca `SKILL.md`; SAGA sesuai untuk jalur akademik. Perilaku runtime gate saat produksi figure masih **NEEDS RUNTIME VALIDATION**.
