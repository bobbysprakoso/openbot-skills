---
name: dev-delivery-routing
description: Route software development and prototype work through planning gates, implementation evidence, and release checkpoints. Use for code changes, prototypes, automation, deployment, and when tridharma-office-routing hands off prototype execution; govern the G1-G6 and P0-P2 gates rather than a single stage skill.
---

# Dev Delivery Routing

**Status: aktif, revisi 5 (v5). Skill pendukung tercatat di pustaka skill; pemasangan ke agen OpenBot mengikuti penugasan dan harus diverifikasi saat runtime.**

## Kapan dipakai

Gunakan saat pekerjaan melibatkan perubahan kode, prototype, otomasi, atau deploy—termasuk addon Odoo, skrip, pipeline data, dan alat internal. Tidak dipakai untuk naskah, tinjauan literatur, atau laporan akademik murni; itu tetap di `tridharma-office-routing`.

## Posisi dan handoff

Skill ini **sejajar** dengan `tridharma-office-routing`, bukan sub-prosesnya. HUGINN melakukan triage awal dan memutus jalur:

- Akademik murni → `tridharma-office-routing` saja.
- Dev murni (misalnya AgroWaste ERP, otomasi internal) → skill ini langsung.
- Akademik dengan prototype → tridharma memberi kerangka riset (hipotesis terpisah dari requirement, batas synthetic-user, disiplin bukti), lalu menyerahkan eksekusi ke skill ini. Hasil dan buktinya dikembalikan ke tridharma untuk pencatatan dan klaim naskah.
- Handoff dilakukan oleh HUGINN dengan mendelegasikan eksekusi ke agen dev (misalnya EITRI) yang memuat skill ini; agen akademik tidak perlu memuat skill ini secara lokal. Nyatakan handoff di brief penerima sebelum eksekusi dimulai.
- Campuran → jalankan kedua jalur secara berurutan; nyatakan jalur mana yang memegang keputusan akhir.

Aturan bersama tidak disalin ke sini: evidence level, laporan penyelesaian, dan SOP pencatatan Obsidian tetap mengacu ke `tridharma-office-routing` bagian *Second Brain documentation and checkpointing* dan *Completion report*.

## Pemicu dan pemilihan router

Deskripsi frontmatter adalah kunci aktivasi, sedangkan HUGINN memutus jalur secara eksplisit di intake—sebelum klasifikasi internal dan sebelum G1/P0. Nyatakan router yang dipakai di brief sebagai jejak audit; jangan mengandalkan auto-match saja.

- Sinyal kode/repo/bug/deploy → router ini. Sinyal naskah/sitasi/Tri Dharma → `tridharma-office-routing`.
- Prototype teknis murni → router ini lewat P0. Prototype untuk riset → tridharma memberi kerangka, lalu router ini menguasai P0–P2 dan G1–G6.
- Jangan biarkan skill tahap tunggal (misalnya `superior-delivery`) memenangkan kecocokan pada brief handoff: deskripsi router harus menyebut bahwa ia menguasai **seluruh** rangkaian gerbang, bukan satu tahap. Perkuat deskripsi bila uji pemicu memilih skill tahap.
- Uji pemicu di dalam OpenBot: kirim brief dev, brief prototype riset, dan brief handoff ke agen yang relevan, lalu bandingkan jalur yang dipilih dengan jalur yang diharapkan. Verifikasi dari jawaban dan jejak alat di OpenBot; jangan bergantung pada pengujian di luar OpenBot.

Saat user meminta review dahulu atau mengatakan untuk tidak menulis apa pun dulu, hasilkan draf/rencana dan berhenti. Pemasangan skill, perubahan konfigurasi, dan penulisan catatan baru dilakukan hanya setelah persetujuan eksplisit.

## Klasifikasi pekerjaan

| Jenis | Ciri | Jalur |
|---|---|---|
| Dev normal | Perubahan kode dengan tujuan produksi/rilis | G1–G6 |
| Research prototype | Artefak untuk menjawab pertanyaan riset; berasal dari tridharma | P0 → G1–G6 bila dipromosikan |
| Engineering spike | Eksperimen buang-buang untuk validasi teknis | P0 → P2; tidak otomatis jadi produksi |
| Perbaikan kecil | Perubahan jelas, satu file, tanpa keputusan desain | Catatan scope ringkas → G4 → G5 → G6, dengan alasan tercatat |

Prototype yang diserahkan oleh tridharma selalu diklasifikasikan **research prototype**, bukan engineering spike—kecuali user menyatakan eksperimen teknis buang-buang; jalurnya P0 → G1–G6 bila dipromosikan.

Klasifikasi ini dilakukan **setelah router dipilih dan sebelum G1 atau P0**, lalu hasilnya dicatat di brief. G1 menghasilkan dokumen desain sebagai artefak pertama; persetujuan G1 terjadi sebelum artefak lanjutan (G2–G4) dibuat.

## Gerbang jalur dev

| Gerbang | Artefak wajib | Penyetuju |
|---|---|---|
| G1 Brainstorming | Dokumen desain: masalah, tujuan, scope, non-goals, acceptance criteria | User |
| G2 Desain teknis | Arsitektur modul, model data, kontrak antar-addon, risiko | User |
| G3 UI spec (jika ada UI) | Spesifikasi view, state, aksesibilitas | User |
| G4 Writing-plans | Task kecil berisi path file, perubahan, langkah verifikasi | User (`go`) |
| Eksekusi | TDD RED→GREEN→REFACTOR, code review per task | Test hijau, temuan blocking selesai |
| G5 Verifikasi | Bukti runtime + review independen | HEIMDALL (`REVIEW PENDING` bila belum ada) |
| G6 Rilis | CI/CD, changelog, rollback plan, Definition of Done | User |

EITRI tidak menulis kode produksi sebelum G4 disetujui. HEIMDALL hanya masuk di G5 agar review tetap independen. Setiap delegasi harus mencantumkan objective, input/path, operasi yang diizinkan dan dilarang, format keluaran, bukti, kriteria selesai, dan fallback bila provider gagal.

## Jalur prototype

Prototype bukan kode produksi. Ia boleh memakai workspace terpisah dan boleh dibuang; aturan ini mengatur agar tidak bocor ke produksi tanpa keputusan.

**P0 — Piagam prototype (wajib, sebelum eksperimen):**
- Pertanyaan yang ingin dijawab dan kriteria go/no-go yang terukur.
- Pembedaan eksplisit: hipotesis riset vs requirement perangkat lunak.
- Jenis: research prototype atau engineering spike; workspace path; batas waktu dan scope.
- Aturan data: tidak memakai data peserta nyata secara default; keluaran simulasi diberi label `synthetic=true`; tidak menyimpulkan sikap atau efektivitas populasi manusia dari hasil sintetis.
- Pemeriksaan awal sebelum adopsi repo/model/layanan: lisensi, dependensi, privasi, jaringan, biaya. Kredensial tidak pernah ditulis ke artefak.

**P1 — Eksekusi prototype:**
- Eksperimen boleh melangkah ringkas (tanpa G1–G4 penuh), tetapi tetap mencatat perubahan, perintah yang dijalankan, dan hasil mentah yang bisa diperiksa.
- Kode spike tidak boleh dijadikan baseline produksi langsung.

**P2 — Keputusan akhir:**
- `discard`: simpan hasil dan alasan, hapus atau arsipkan workspace sesuai izin user.
- `promote`: masuk ke G1 dengan dokumen desain baru; tulis ulang di bawah TDD. Kode prototype menjadi referensi, bukan bukti produksi.
- `hold`: nyatakan yang belum terjawab dan syarat untuk melanjutkan.

## Mekanisme pencatatan

Pencatatan mengikuti SOP Obsidian yang dirujuk di atas; skill ini hanya menentukan **kapan** dan **apa** yang dicatat.

**Trigger wajib:** P0 disetujui; P2 diputuskan; setiap gerbang G1–G6; temuan HEIMDALL; dan Definition of Done. Checkpoint menengah dicatat juga saat ada keputusan reusable atau saat user meminta.

**Isi catatan:**
- Keputusan dipisahkan dari pengetahuan/observasi; jangan menjadikan narasi percakapan sebagai catatan.
- Status, evidence level (`VERIFIED`/`REPORTED`/`UNVERIFIED`/`FAILED`), fakta terverifikasi, item belum terjawab, risiko, path artefak, dan next action.
- Untuk prototype: sertakan jenis P0, kriteria go/no-go, hasil P2, serta label `synthetic=true` bila ada data simulasi. Pisahkan klaim riset dari requirement perangkat lunak.
- Sertakan status review HEIMDALL; bila belum ada, tulis `REVIEW PENDING`, jangan menyatakan review selesai.

**Tata cara:** sebelum menulis, baca panduan vault yang berlaku, tentukan folder yang sudah ada, dan tunjukkan path serta ringkasan yang akan dicatat bila belum ada izin tertulis. Setelah menulis, buka lagi catatan dan verifikasi isi serta wikilink. Jangan memasukkan secret atau data privat yang tidak perlu.

## Definition of Done

Sebelum menyatakan selesai, cek: test relevan lulus; review independen hadir atau status `REVIEW PENDING` dinyatakan; bukti runtime tersedia; artefak dan catatan checkpoint dapat dibuka; perubahan dokumentasi sesuai; risiko dan next action tercantum. Jangan klaim deploy bila baru sampai tahap rencana atau scaffold.

## Integrasi skill (rujukan; ketersediaan runtime diverifikasi)

| Tahap | Skill | Catatan |
|---|---|---|
| G1 | `brainstorming` | Terpasang dari superpowers |
| G4 | `writing-plans` | Terpasang |
| G2 | `superior-architecture` | Terpasang lengkap dengan `references/` |
| G3 | `superior-ui`, `superior-ux`, `odoo-view-spec` | Terpasang; untuk Odoo pakai `odoo-view-spec` |
| Eksekusi | `test-driven-development`, `requesting-code-review`, `subagent-driven-development` | Sudah ada; `executing-plans` terpasang tetapi helper `scripts/sdd-workspace` dan `review-package` tidak ikut terpasang—pakai `subagent-driven-development` bila helper diperlukan |
| G5 | `verification-before-completion` + review HEIMDALL | Terpasang |
| G6 | `superior-delivery`, `docker-management` | Terpasang |

Status pemasangan dan ketersediaan runtime tiap skill harus diverifikasi sebelum dipakai; nama skill dalam dokumen ini bukan bukti bahwa skill terbaca pada sesi agent.
