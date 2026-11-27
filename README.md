# openbot-skills

Paket tiga skill yang dipakai bersama oleh agen OpenBot:

- **`dev-delivery-routing`** — jalur pengembangan perangkat lunak dan prototype, menguasai gerbang `G1–G6` dan `P0–P2`. Berkas utama ada di akar repo: [`SKILL.md`](SKILL.md).
- **`tridharma-office-routing`** — jalur kerja akademik Tri Dharma (pendidikan, riset, pengabdian, laporan), termasuk aturan sumber, peran agen, batas data sintetis, dan pencatatan Second Brain. Berkas utama: [`tridharma-office-routing/SKILL.md`](tridharma-office-routing/SKILL.md).
- **`figure-intake-gate`** — gerbang cek sebelum diagram/figure dibuat: klasifikasi tujuan, pemilihan tema, dan verifikasi aturan publisher. Berkas utama: [`figure-intake-gate/SKILL.md`](figure-intake-gate/SKILL.md).

Keduanya saling melengkapi: skill akademik menentukan kerangka dan bukti, lalu menyerahkan eksekusi prototype ke skill dev. Gate figure dipanggil sebelum salah satu router menghasilkan atau memesan visual. Aturan bersama seperti evidence level, format laporan penyelesaian, dan pencatatan Obsidian tidak disalin antarfile; tetap mengacu ke skill yang bersangkutan.

Bahasa isi: `dev-delivery-routing` berbahasa Indonesia; `tridharma-office-routing` dan `figure-intake-gate` berbahasa Inggris. Versi kedua router: **v6**; gate figure **v1**.

---

## Isi paket

| Skill | Versi | Berkas | Hash `SKILL.md` | Pemasangan terverifikasi |
|---|---|---|---|---|
| `dev-delivery-routing` | v6 (`revisi 6`) | `SKILL.md` | `06eb9dca8daed21b02c3e3985a483dea41d92296e7b2539fdd4d1a82648f9708` | HUGINN, EITRI, HEIMDALL |
| `tridharma-office-routing` | v6 (`revisi 6`) | `tridharma-office-routing/SKILL.md` | `bbba5fe0bb6e72eaa9c0449bc6d59c9a9177a86dd95e41d73871e11cc12d1473` | SAGA, HEIMDALL, EITRI, MIMIR; HUGINN masih v5 karena salinan lokalnya ditolak diganti oleh OpenBot |
| `figure-intake-gate` | v1 | `figure-intake-gate/SKILL.md` | `118a60b96173431c8e13dbb9a9e979ca216658157aa0f83d999b68ac5456de16` | HUGINN, SAGA, EITRI, HEIMDALL |

Versi dan hash di atas berasal dari `.openbot/skills-lock.json` agen dan dicocokkan dengan berkas di disk. Batas yang masih terbuka: salinan `tridharma-office-routing` pada agen HUGINN tetap v5 (`e98ad50ae2e1…`) karena `install_local_skill` menolak menimpa salinan yang memiliki perubahan lokal; ini memerlukan konfirmasi pengguna di OpenBot, bukan cacat isi paket. Salinan Hermes CLI sudah diperbarui ke draf v6 untuk kedua router.

---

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

---

# 1. dev-delivery-routing

## Ringkasan

| Field | Nilai |
|---|---|
| Nama | `dev-delivery-routing` |
| Versi | v6 (`revisi 6`) |
| Jenis | Skill routing / proses |
| Berkas utama | `SKILL.md` |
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
| `G5` Verifikasi | Bukti runtime + review independen | HEIMDALL; `REVIEW PENDING` bila belum ada |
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
| `G5` | `verification-before-completion` + review HEIMDALL | Terpasang |
| `G6` | `superior-delivery`, `docker-management` | Terpasang |

Nama skill di tabel ini adalah rujukan; ketersediaan runtime tetap diverifikasi sebelum dipakai.

## Riwayat versi

| Versi | Perubahan |
|---|---|
| v3 | Versi awal yang terpasang; belum memuat bagian pemicu dan logika router. |
| v4 | Menambahkan bagian pemicu: aktivasi berdasarkan deskripsi, keputusan HUGINN di intake, aturan kode vs naskah, penjaga agar skill tahap tunggal tidak memenangkan brief handoff, serta aturan berhenti saat pengguna minta review. |
| v5 | Menegaskan handoff oleh HUGINN ke agen dev; agen akademik tidak perlu memuat skill dev secara lokal; prototype dari tridharma tetap `research prototype` dengan gerbang `P0 → G1–G6`. |
| v6 | Menambahkan gerbang gambar dan diagram: jalankan `figure-intake-gate`, spesifikasi `tujuan · tema · venue`, tema A gelap-lengkung untuk sosmed/slide, tema B putih-siku untuk paper, serta kewajiban membaca guideline publisher sebelum menggambar. Diagram arsitektur/peta proses masuk ke `G2/G3`; HEIMDALL tetap review di `G5`. |

## Verifikasi dan batas

- Review independen HEIMDALL atas v4 dan v5: **PASS WITH LIMITATIONS**; atas v6: **PASS** setelah dua kondisi terpenuhi.
- Hash `SKILL.md` v6 `06eb9dca…` cocok antara draf staging, berkas di HUGINN, EITRI, dan HEIMDALL, serta berkas repo.
- Batas review: HEIMDALL tidak menemukan `skills-lock.json` pada pencariannya, sehingga klaim pemasangan ditandai tidak didukung. Pemeriksaan ulang menemukan berkas tersebut di `.openbot/skills-lock.json` pada ketiga agen dengan versi dan hash yang cocok.
- Uji pemicu v6: EITRI awalnya salah pada tiga brief, lalu mengoreksi setelah membaca `SKILL.md`; SAGA sesuai untuk jalur akademik. Perilaku runtime gate saat produksi figure masih **NEEDS RUNTIME VALIDATION**.

---

# 2. tridharma-office-routing

## Ringkasan

| Field | Nilai |
|---|---|
| Nama | `tridharma-office-routing` |
| Versi | v6 (menurut `.openbot/skills-lock.json`; `SKILL.md` tidak memuat penanda versi di dalam teks) |
| Jenis | Skill routing akademik |
| Berkas utama | `tridharma-office-routing/SKILL.md` |
| Bahasa | Inggris |
| Status | Aktif; terpasang di HUGINN, SAGA, HEIMDALL, EITRI, dan MIMIR |

Deskripsi frontmatter: *"Route lecturer work across education, research, and community service; choose source types, handoffs, and evidence gates. Use for academic outputs and research reports; hand off prototype execution to dev-delivery-routing."*

## Kapan dipakai dan klasifikasi

Pada awal tugas yang cocok, baca model operasi dan templat brief di `AcademicOffice`: `01-Operating-Model.md`, `templates/brief-tri-dharma.md`, `03-Agent-and-Skill-Routing.md`, dan `02-Research-Prototype-and-Synthetic-User-MVP.md`.

Pilih satu atau lebih: Education, Research, Community Service, Administrative Report, Research Prototype, atau Synthetic-User Test. Catat keluaran, topik/domain, audiens, deadline, jenis sumber, bukti yang tersedia, kriteria selesai, serta venue atau protokol yang diwajibkan. Tanya hanya informasi yang mengubah pekerjaan; selain itu nyatakan asumsi aman.

Sebelum figure, flowchart, atau peta proses dibuat, jalankan `figure-intake-gate` dan catat `purpose · theme · venue`. Paper memakai tema B (putih, panah siku) dan guideline publisher dicek lebih dulu; sosmed memakai tema A. Bila guideline tidak mengatur bentuk simbol, notasi konvensional adalah asumsi, bukan aturan publisher.

## Aturan sumber

- Ikuti kategori sumber di brief: artikel jurnal, prosiding konferensi, buku/bab, dokumentasi teknis resmi, dan bukti kegiatan dari pengguna.
- Untuk systematic review, catat protokol serta aturan inklusi/eksklusi sebelum mencari. Jangan mengecualikan prosiding secara default.
- Catat judul, penulis/organisasi, jenis sumber, tahun/edisi/versi, DOI atau URL, tanggal akses, dan status verifikasi. Tandai `unresolved` bila metadata tidak jelas.
- Jurnal dan prosiding: temukan lewat indeks akademik (misalnya OpenAlex, Crossref, Semantic Scholar), lalu verifikasi jenis publikasi dan venue di laman penerbit atau prosiding. Preprint tetap preprint kecuali ada catatan jurnal/prosiding terverifikasi.
- Buku/bab: cari katalog penerbit dan bedakan edisi memakai ISBN, edisi, penulis, dan tahun. Metadata indeks hanya petunjuk, bukan verifikasi akhir.
- Prosedur teknis: utamakan dokumentasi resmi vendor, manual versi spesifik, catatan rilis, atau API docs. Catat produk/versi dan tanggal akses; pakai sumber itu hanya untuk perilaku produk.
- Regulasi/standar atau requirement institusi: pakai publikasi resmi badan penerbit. Ringkasan pihak ketiga tidak boleh jadi satu-satunya otoritas.
- Penemuan topik umum digerakkan agen dari kategori sumber di brief; skrip AgriIT di server bukan backend pencarian generik.
- Manual vendor mendukung klaim tentang produk/versi yang terdokumentasi, bukan efektivitas riset.
- Jangan mengarang sitasi, fakta kegiatan, hasil, jumlah peserta, atau klaim dampak.

## Guardrails lingkungan

- Pipeline `research-agri` di server memakai query tetap dan filter judul pertanian yang ketat. Jangan menjalankannya untuk bidang lain atau mengklaimnya mencari topik yang diminta tanpa perubahan dan verifikasi konfigurasi query.
- Cron 15 menit menyinkronkan `~/.hermes/memories`, bukan keluaran run riset. Anggap berkas run VPS tidak tersedia lokal sampai transfer khusus selesai dan manifest/checksum terverifikasi.
- Tiga salinan skill `academic-workflow` berbeda. Pakai dokumen Shared AcademicOffice sebagai prosedur kerja mutakhir; jangan mengubah atau menggabungkan salinan terpasang tanpa rencana perubahan yang disetujui.
- Nama skill Hermes dalam dokumentasi adalah rujukan, bukan bukti skill dimuat di sesi OpenBot ini. Nyatakan apa yang benar-benar dipakai.

## Peran agen

| Agen | Peran |
|---|---|
| HUGINN | Klasifikasi, membuat brief, mendelegasikan, melacak bukti dan item belum terjawab, mengonsolidasi untuk pengguna |
| MIMIR | Mencari dan menyaring sumber; mengembalikan query, metadata, bukti, serta alasan inklusi/eksklusi. Tidak menulis deliverable akhir |
| SAGA | Menulis deliverable dari brief, sumber terverifikasi, dan bukti yang disediakan; menandai klaim tanpa dukungan |
| EITRI | Membangun prototype riset dan otomasi teknis dalam workspace dan scope eksplisit; menyediakan sumber, cara menjalankan, konfigurasi tanpa secret, dan bukti verifikasi |
| HEIMDALL | Meninjau artefak dan bukti secara independen. Bila tidak ada tinjauan sah, nyatakan `REVIEW PENDING` |

Setiap tugas delegasi wajib memuat objective, input/path, operasi yang diizinkan dan dilarang, format keluaran, bukti, kriteria selesai, dan fallback bila provider gagal. Pesan status saja bukan bukti penyelesaian.

## Batas prototype dan data sintetis

Untuk eksekusi prototype, gerbang perencanaan, dan alur rilis, serahkan ke `dev-delivery-routing` (skill paralel). Kerangka riset dan aturan data sintetis tetap di sini; bukti yang dihasilkan dikembalikan ke routing ini untuk pelaporan dan checkpoint.

- Pisahkan hipotesis riset dari requirement perangkat lunak. Tentukan kriteria penerimaan MVP dan metadata reproduksibilitas sebelum implementasi.
- Responses sintetis hanya untuk dry run instrumen, pemeriksaan kode/format, dan penemuan tugas prototype, kecuali riset memang mempelajari perilaku LLM.
- Selalu beri label keluaran `synthetic=true`. Jangan menyembunyikan bahwa responden disimulasikan atau melaporkannya sebagai sampel manusia. Jangan menyimpulkan sikap, prevalensi, atau efektivitas populasi dari respons sintetis saja.
- Jangan kirim respons sintetis ke survei, polling, atau panel pihak ketiga. Jangan teruskan data peserta nyata ke simulator secara default.
- Untuk repo, model, dataset, atau layanan yang diadopsi, periksa lisensi, dependensi, privasi, jaringan, dan biaya sebelum memakai. Jangan pernah menaruh kredensial di berkas atau keluaran.

## Pencatatan Second Brain dan checkpoint

Bila tugas mencapai checkpoint yang disepakati, menghasilkan keputusan yang bisa dipakai ulang, atau pengguna meminta pencatatan ke vault Obsidian Second Brain:

1. Sebelum menulis, baca petunjuk vault mutakhir: `Prompt - Dokumentasi Percakapan ke Obsidian Second Brain.md`, `Panduan Penggunaan Obsidian Second Brain.md`, dan `Panduan Properties dan Vocabulary.md`. Ikuti `SOP Identifikasi dan Registrasi Project.md` bila catatan berpotensi menjadi project baru. Periksa pula indeks dan catatan kandidat memakai aturan pencarian berlapis vault.
2. Catat checkpoint sebagai catatan ringkas yang bisa dipakai ulang, bukan transkrip mentah. Pisahkan keputusan dari pengetahuan/observasi. Pakai klasifikasi, properti, format tanggal, vocabulary, dan konvensi `[[Wikilink]]` vault. Sertakan status, evidence level, fakta terverifikasi, item belum terjawab, risiko, path artefak, dan next action. Jangan menaikkan klaim `REPORTED` atau `UNVERIFIED` menjadi `VERIFIED`.
3. Simpan di folder vault yang sudah tepat; jangan membuat folder atau identitas project baru. Bila klasifikasi, kaitan project, atau kecocokan catatan masih ambigu, siapkan draf dan tanya pengguna sebelum menulis.
4. Jangan masukkan secret, kredensial, atau data privat yang tidak perlu. Jangan menyimpan percakapan mentah kecuali diminta eksplisit.
5. Sebelum menulis, tunjukkan path catatan yang diusulkan dan ringkasan isinya bila penulisan belum diizinkan. Setelah penulisan diizinkan, buka lagi catatan dan verifikasi isi serta tautannya. Laporkan path, evidence level, dan item belum terjawab.

Prompt dan panduan vault adalah otoritas struktur dan penempatan catatan; skill ini menyediakan konten checkpoint dan evidence gates AcademicOffice. Jangan mengubah panduan vault itu sebagai bagian dari pencatatan checkpoint kecuali diminta terpisah.

## Completion report

Laporkan apa yang dikerjakan, siapa yang mengerjakan, status, evidence level (`VERIFIED`, `REPORTED`, `UNVERIFIED`, atau `FAILED`), path artefak, keterbatasan, dan next action. Bedakan inspeksi sumber dari validasi runtime. Jangan klaim deploy bila baru ada rencana atau scaffold.

## Verifikasi dan batas

- Versi v6 dan hash `bbba5fe0…` cocok antara lockfile dan berkas di SAGA, HEIMDALL, EITRI, dan MIMIR, serta berkas repo.
- Salinan agen HUGINN masih v5 (`e98ad50a…`) karena OpenBot menolak menimpa salinan dengan perubahan lokal; perlu konfirmasi pengguna. Salinan Hermes CLI sudah v6.
- Verdict review independen HEIMDALL atas draf v6: **PASS** (sebelumnya PASS WITH CONDITIONS, dua kondisi sudah terpenuhi).
- Perilaku handoff gabungan setelah pemasangan v6 belum diuji ulang; uji pemicu EITRI dan SAGA dilakukan sebelum pemasangan.

---

# 3. figure-intake-gate

## Ringkasan

| Field | Nilai |
|---|---|
| Nama | `figure-intake-gate` |
| Versi | v1 |
| Jenis | Skill gerbang / intake |
| Berkas utama | `figure-intake-gate/SKILL.md` |
| Bahasa | Inggris |
| Status | Aktif; terpasang di HUGINN, SAGA, EITRI, HEIMDALL |

Dijalankan sebelum diagram atau figure dibuat: klasifikasi tujuan, pilih tema, dan cek aturan venue.

| Tujuan | Tema | Panah |
|---|---|---|
| Sosmed, slide, penjelasan internal | A — gelap, screen-first | lengkung boleh |
| Jurnal, skripsi, paper, submission | B — putih, cetak | siku, tanpa Bézier |
| Tujuan tidak jelas | tanya | jangan menggambar dulu |

Untuk tema B, guideline publisher diambil dan dicatat URL serta tanggal aksesnya. Cek caption, format/dpi, font, warna/aksesibilitas, anonimitas, dan konvensi simbol. Bila guideline sunyi soal bentuk simbol, pakai notasi konvensional (keputusan = belah ketupat, proses = persegi panjang, terminator = persegi panjang membundar) dan tandai sebagai asumsi. Guideline APJITM/UKM yang dicek 27 Nov 2026 mengatur caption tetapi tidak mengatur bentuk simbol.

## Verifikasi dan batas

- Review independen HEIMDALL atas draf integrasi: **PASS**.
- Render SVG/PNG/PDF dengan headless Chrome dan inspeksi PNG pada warna serta grayscale sudah dijalankan secara lokal.
- Perilaku gate pada brief runtime berikutnya tetap **NEEDS RUNTIME VALIDATION**.

---

## Pemasangan

Salin `SKILL.md` ke direktori skill agen yang sesuai:

```text
.agents/skills/dev-delivery-routing/SKILL.md
.agents/skills/tridharma-office-routing/SKILL.md
.agents/skills/figure-intake-gate/SKILL.md
```

Pemasangan di OpenBot dicatat pula di `.openbot/skills-lock.json` per agen. `dev-delivery-routing` sengaja tidak dipasang ke agen akademik (SAGA, MIMIR); `tridharma-office-routing` dipasang ke agen akademik maupun agen dev karena aturannya dipakai saat riset dan handoff. Verifikasi pemasangan harus memeriksa versi dan hash, bukan hanya keberadaan berkas; keberadaan berkas tidak membuktikan runtime memuatnya.

---

## Riwayat paket

| Perubahan | Ringkasan |
|---|---|
| `dev-delivery-routing` v4→v5 | Dua kesenjangan hasil uji runtime v4 diperbaiki: handoff dinyatakan dilakukan HUGINN ke agen dev, dan prototype dari tridharma diklasifikasikan `research prototype` dengan gerbang `P0 → G1–G6`. Review HEIMDALL: PASS WITH LIMITATIONS. |
| Paket ini | `tridharma-office-routing` v5 ditambahkan ke repo tanpa mengubah isi `SKILL.md`-nya; README disusun ulang dari deskripsi satu skill menjadi deskripsi dua skill beserta hubungan handoff, status pemasangan per agen, dan batas yang terbuka. |
| v6 + gate | Kedua router mendapat gerbang gambar dan diagram; `figure-intake-gate` v1 ditambahkan; README diperluas menjadi tiga skill, matriks handoff, status pemasangan, dan batas. Review HEIMDALL: PASS. |

---

## Lisensi

Belum ditentukan dalam paket ini. Tambahkan berkas lisensi bila akan dipublikasikan ulang oleh pihak lain.
