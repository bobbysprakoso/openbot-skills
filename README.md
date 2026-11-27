# dev-delivery-routing

Skill routing untuk mengelola pekerjaan pengembangan perangkat lunak dan prototype dari intake sampai rilis. Skill ini menguasai **seluruh** gerbang `G1–G6` dan `P0–P2`, bukan satu tahap saja, sehingga tidak kalah saat brief handoff mencocokkan skill tahap tunggal.

Bahasa isi skill: Bahasa Indonesia. Versi saat ini: **v5**.

---

## Ringkasan

| Field | Nilai |
|---|---|
| Nama | `dev-delivery-routing` |
| Versi | v5 (`revisi 5`) |
| Jenis | Skill routing / proses |
| Berkas utama | `SKILL.md` |
| Hash `SKILL.md` | `26dd7ea33628e924229fcb49d915febe12724332c0b7b0463414fe88a7bdeb36` |
| Status | Aktif; pemasangan per agen mengikuti penugasan dan perlu diverifikasi saat runtime |

Skill ini tidak berdiri sendiri. Ia sejajar dengan `tridharma-office-routing` (skill routing akademik Tri Dharma) dan menerima handoff eksekusi prototype darinya. Aturan bersama seperti evidence level, format laporan penyelesaian, dan pencatatan Obsidian tidak disalin; tetap mengacu ke skill akademik tersebut.

---

## Kapan dipakai

Gunakan untuk:

- perubahan kode, addon Odoo, skrip, pipeline data, dan alat internal;
- otomasi dan deploy;
- prototype teknis maupun prototype riset yang diserahkan dari jalur akademik.

Jangan dipakai untuk naskah, tinjauan literatur, atau laporan akademik murni. Itu tetap menjadi wilayah `tridharma-office-routing`.

---

## Pemicu dan pemilihan router

Deskripsi frontmatter adalah kunci aktivasi. HUGINN memutus jalur secara eksplisit di intake, sebelum klasifikasi internal dan sebelum gerbang `G1` atau `P0`. Router yang dipilih harus dinyatakan di brief sebagai jejak audit; auto-match saja tidak cukup.

| Sinyal pada brief | Router |
|---|---|
| Kode, repo, bug, deploy | `dev-delivery-routing` |
| Naskah, sitasi, Tri Dharma | `tridharma-office-routing` |
| Prototype teknis murni | Router ini lewat `P0` |
| Prototype untuk riset | Tridharma memberi kerangka, lalu router ini menguasai `P0–P2` dan `G1–G6` |
| Campuran | Kedua jalur berurutan; nyatakan mana yang memegang keputusan akhir |

Handoff dilakukan oleh HUGINN dengan mendelegasikan eksekusi ke agen dev (misalnya EITRI) yang memuat skill ini. Agen akademik tidak perlu memuat skill ini secara lokal; handoff harus dinyatakan di brief penerima sebelum eksekusi.

Aturan berhenti: bila pengguna meminta review terlebih dahulu atau mengatakan untuk tidak menulis apa pun dulu, hasilkan draf/rencana lalu berhenti. Pemasangan skill, perubahan konfigurasi, dan penulisan catatan baru hanya dilakukan setelah persetujuan eksplisit.

---

## Klasifikasi pekerjaan

Klasifikasi dilakukan setelah router dipilih dan sebelum `G1` atau `P0`, lalu dicatat di brief.

| Jenis | Ciri | Jalur |
|---|---|---|
| Dev normal | Perubahan kode untuk produksi/rilis | `G1–G6` |
| Research prototype | Artefak untuk menjawab pertanyaan riset, berasal dari tridharma | `P0 → G1–G6` bila dipromosikan |
| Engineering spike | Eksperimen buang-buang untuk validasi teknis | `P0 → P2`, tidak otomatis produksi |
| Perbaikan kecil | Satu file, tanpa keputusan desain | Catatan scope ringkas → `G4 → G5 → G6` |

Prototype yang diserahkan oleh tridharma **selalu** diklasifikasikan `research prototype`, bukan `engineering spike`, kecuali pengguna menyatakan eksperimen teknis buang-buang.

---

## Gerbang jalur dev

| Gerbang | Artefak wajib | Penyetuju |
|---|---|---|
| `G1` Brainstorming | Dokumen desain: masalah, tujuan, scope, non-goals, acceptance criteria | User |
| `G2` Desain teknis | Arsitektur modul, model data, kontrak antar-addon, risiko | User |
| `G3` UI spec (jika ada UI) | Spesifikasi view, state, aksesibilitas | User |
| `G4` Writing-plans | Task kecil berisi path file, perubahan, langkah verifikasi | User (`go`) |
| Eksekusi | TDD `RED→GREEN→REFACTOR`, code review per task | Test hijau, temuan blocking selesai |
| `G5` Verifikasi | Bukti runtime + review independen | HEIMDALL; `REVIEW PENDING` bila belum ada |
| `G6` Rilis | CI/CD, changelog, rollback plan, Definition of Done | User |

EITRI tidak menulis kode produksi sebelum `G4` disetujui. HEIMDALL hanya masuk di `G5` agar tetap independen. Setiap delegasi mencantumkan objective, input/path, operasi yang diizinkan dan dilarang, format keluaran, bukti, kriteria selesai, dan fallback bila provider gagal.

---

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

---

## Pencatatan dan Definition of Done

Trigger wajib pencatatan: `P0` disetujui, `P2` diputuskan, setiap gerbang `G1–G6`, temuan HEIMDALL, dan Definition of Done. Catatan memisahkan keputusan dari pengetahuan/observasi, memuat evidence level (`VERIFIED` / `REPORTED` / `UNVERIFIED` / `FAILED`), fakta terverifikasi, item belum terjawab, risiko, path artefak, dan next action.

Sebelum dinyatakan selesai: test relevan lulus, review independen hadir atau `REVIEW PENDING` dinyatakan, bukti runtime tersedia, artefak dan catatan checkpoint dapat dibuka, dokumentasi sesuai, serta risiko dan next action tercantum. Jangan klaim deploy bila baru sampai tahap rencana atau scaffold.

---

## Integrasi skill

| Tahap | Skill | Catatan |
|---|---|---|
| `G1` | `brainstorming` | Dari superpowers |
| `G2` | `superior-architecture` | Lengkap dengan `references/` |
| `G3` | `superior-ui`, `superior-ux`, `odoo-view-spec` | Untuk Odoo pakai `odoo-view-spec` |
| `G4` | `writing-plans` | Terpasang |
| Eksekusi | `test-driven-development`, `requesting-code-review`, `subagent-driven-development` | `executing-plans` terpasang tetapi helper tidak ikut; pakai `subagent-driven-development` bila helper diperlukan |
| `G5` | `verification-before-completion` + review HEIMDALL | Terpasang |
| `G6` | `superior-delivery`, `docker-management` | Terpasang |

Nama skill di tabel ini adalah rujukan; ketersediaan runtime tetap diverifikasi sebelum dipakai.

---

## Riwayat versi

| Versi | Perubahan |
|---|---|
| v3 | Versi awal yang terpasang; belum memuat bagian pemicu dan logika router. |
| v4 | Menambahkan bagian pemicu: aktivasi berdasarkan deskripsi, keputusan HUGINN di intake, aturan kode vs naskah, penjaga agar skill tahap tunggal tidak memenangkan brief handoff, serta aturan berhenti saat pengguna minta review. |
| v5 | Menegaskan handoff oleh HUGINN ke agen dev; agen akademik tidak perlu memuat skill dev secara lokal; prototype dari tridharma tetap `research prototype` dengan gerbang `P0 → G1–G6`. |

---

## Verifikasi dan batas

- Review independen HEIMDALL atas v4 dan v5: **PASS WITH LIMITATIONS**.
- Hash `SKILL.md` v5 cocok antara draf staging dan berkas yang terpasang di HUGINN, EITRI, dan HEIMDALL.
- Batas review: HEIMDALL tidak menemukan `skills-lock.json` pada pencariannya, sehingga klaim pemasangan ditandai tidak didukung. Pemeriksaan ulang menemukan berkas tersebut di `.openbot/skills-lock.json` pada ketiga agen dengan versi dan hash yang cocok.
- Perilaku runtime v5 setelah pemasangan **belum diuji ulang**. Uji runtime sebelumnya dijalankan pada v4 dan menjadi dasar perbaikan v5.

---

## Pemasangan

Salin `SKILL.md` ke direktori skill agen, misalnya:

```text
.agents/skills/dev-delivery-routing/SKILL.md
```

Pemasangan di OpenBot dicatat juga di `.openbot/skills-lock.json` per agen. Skill ini sengaja tidak dipasang ke agen akademik (SAGA, MIMIR). Verifikasi pemasangan harus memeriksa versi dan hash, bukan hanya keberadaan berkas; keberadaan berkas tidak membuktikan runtime memuatnya.

---

## Lisensi

Belum ditentukan dalam paket ini. Tambahkan berkas lisensi bila akan dipublikasikan ulang oleh pihak lain.
