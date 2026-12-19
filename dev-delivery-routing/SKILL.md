---
name: dev-delivery-routing
description: Route software development and prototype work through planning gates, implementation evidence, and release checkpoints. Use for code changes, prototypes, automation, deployment, and when tridharma-office-routing hands off prototype execution; govern the G1-G6 and P0-P2 gates rather than a single stage skill. Second Brain notes are written by the second-brain-doc skill (this router triggers, it does not write).
---

# Dev Delivery Routing

**Status: aktif.** Template gerbang dan standard quality bar tersedia di `/home/bsp/OpenBot/Shared/AcademicOffice/templates/dev`. Pemasangan skill pendukung ke agen OpenBot mengikuti penugasan dan harus dibuktikan dari `skills-lock.json` serta uji pemicu runtime.

## Kapan dipakai

Gunakan saat pekerjaan melibatkan perubahan kode, prototype, otomasi, atau deploy—termasuk addon Odoo, skrip, pipeline data, dan alat internal. Tidak dipakai untuk naskah, tinjauan literatur, atau laporan akademik murni; itu tetap di `tridharma-office-routing`.

## Posisi dan handoff

Skill ini **sejajar** dengan `tridharma-office-routing`, bukan sub-prosesnya. HUGINN melakukan triage awal dan memutus jalur:

- Akademik murni → `tridharma-office-routing` saja.
- Dev murni (misalnya AgroWaste ERP, otomasi internal) → skill ini langsung.
- Akademik dengan prototype → tridharma memberi kerangka riset (hipotesis terpisah dari requirement, batas synthetic-user, disiplin bukti), lalu menyerahkan eksekusi ke skill ini. Hasil dan buktinya dikembalikan ke tridharma untuk pencatatan dan klaim naskah.
- Handoff dieksekusi oleh HUGINN dengan mendelegasikan ke agen dev (misalnya EITRI) yang memuat skill ini; agen akademik tidak perlu memuat skill ini secara lokal. Nyatakan handoff di brief penerima sebelum eksekusi dimulai.
- Campuran → jalankan kedua jalur secara berurutan; nyatakan jalur mana yang memegang keputusan akhir.

Aturan bersama tidak disalin ke sini: evidence level, laporan penyelesaian, dan SOP pencatatan Obsidian tetap mengacu ke `tridharma-office-routing` bagian *Second Brain documentation and checkpointing* dan *Completion report*.

## Template gerbang dan standard

Template ada di `/home/bsp/OpenBot/Shared/AcademicOffice/templates/dev`. **Skill ini tidak menyalin isi template**; ia hanya menunjuk path. Template diperbarui di satu tempat dan dipakai semua agen.

| Gerbang | Template | Standard quality bar |
|---|---|---|
| G1 Brainstorming | `PRD-template.md` | `standards/heilmeier-standard.md` |
| G2 Desain teknis | `ARCHITECTURE-template.md` | `standards/feature-spec-standard.md` |
| G3 UI spec | `UI-SPEC-template.md` | `standards/zoom-out-standard.md` (a11y sendiri: WCAG 2.1 AA di template) |
| G4 Writing-plans | `TASKS-template.md` + `TESTS-template.md` | `standards/implementation-readiness-standard.md` |
| G5 Verifikasi | `HEIMDALL-5STAGE-REVIEW-template.md` | `standards/zoom-out-standard.md`, `standards/comprehension-standard.md`, `standards/feature-spec-standard.md`, `standards/implementation-readiness-standard.md` |
| G6 Rilis | `DEPLOY-template.md` + `DRIFT-REPORT-template.md` | — |

**Satu set template untuk semua project.** Template punya section `Framework-Specific Notes` yang diisi sesuai stack (Odoo, web, service, general). Jangan membuat set template terpisah per framework: maintenance menjadi dua kali dan cepat menyimpang.

Gerbang belum lulus selama ada kriteria standard yang gagal. Alasannya harus disebut di laporan gerbang, bukan sekadar "sudah dicek".

## Pembagian peran antar-agen

Batas lima agen: HUGINN, EITRI, SAGA, HEIMDALL, MIMIR. Agen Hermes di luar jalur routing.

| Agen | Peran di G1–G6 | Memuat `dev-delivery-routing` |
|---|---|---|
| HUGINN | triage intake, memutus jalur, mengonsolidasi hasil | ya |
| EITRI | penulis dokumen G1–G4, eksekutor TDD, G6, **dan `egm-resolve`** | ya |
| HEIMDALL | pemilik G5: dispatch 8 lensa goldfish + verdict, dan 5-check evidence review | ya |
| SAGA | di luar G5; hanya bila PRD butuh penulisan eksternal | tidak |
| MIMIR | di luar jalur dev; dipanggil lewat brief di G1–G2 untuk prior art, perbandingan framework, atau cek lisensi | tidak |

**`egm-resolve` milik penulis dokumen, bukan reviewer.** EGM mensyaratkan resolve dijalankan di sesi persisten yang menghasilkan dokumen. Kalau HEIMDALL mengadili temuannya sendiri, independensi hilang. Alur: EITRI menulis desain → HEIMDALL dispatch lensa → EITRI resolve (CONTEST/ESCALATE/PROPOSE FIX/DECLINE) → HEIMDALL re-audit maksimal 1× → verdict.

MIMIR masuk jalur dev hanya lewat brief, bukan router. Memasang router dev di SAGA atau MIMIR mengaburkan pemicu dan melanggar `INSTALL.md`.

## Pemicu dan pemilihan router

Deskripsi frontmatter adalah kunci aktivasi, sedangkan HUGINN memutus jalur secara eksplisit di intake—sebelum klasifikasi internal dan sebelum G1/P0. Nyatakan router yang dipakai di brief sebagai jejak audit; jangan mengandalkan auto-match saja.

- Sinyal kode/repo/bug/deploy → router ini. Sinyal naskah/sitasi/Tri Dharma → `tridharma-office-routing`.
- Prototype teknis murni → router ini lewat P0. Prototype untuk riset → tridharma memberi kerangka, lalu router ini menguasai P0–P2 dan G1–G6.
- Jangan biarkan skill tahap tunggal (misalnya skill yang hanya mengatur satu fase) memenangkan kecocokan pada brief handoff: deskripsi router harus menyebut bahwa ia menguasai **seluruh** rangkaian gerbang. Perkuat deskripsi bila uji pemicu memilih skill tahap.
- Uji pemicu dilakukan di OpenBot, bukan lewat `hermes -z`: kirim brief dev, brief prototype riset, dan brief handoff ke agen yang relevan, minta agen menyebut router yang benar-benar dipakai, lalu bandingkan dengan jalur yang diharapkan. Prosedur lengkap ada di `references/runtime-verification.md`.

Saat user meminta review dahulu atau mengatakan untuk tidak menulis apa pun dulu, hasilkan draf/rencana dan berhenti. Pemasangan skill, perubahan konfigurasi, dan penulisan catatan baru dilakukan hanya setelah persetujuan eksplisit.

## Gerbang gambar dan diagram

Sebelum membuat atau memesan diagram arsitektur, flowchart, peta proses, atau visualisasi lain, jalankan `figure-intake-gate` dan catat spesifikasi satu baris `tujuan · tema · venue` di brief.

- Sosmed, slide, atau penjelasan internal cepat → tema A (gelap, screen-first); panah lengkung boleh.
- Jurnal, skripsi, paper, atau submission ke venue apa pun → tema B (figure cetak putih); panah siku, tanpa Bézier.
- Tujuan belum jelas → tanya; jangan memilih tema default untuk submission.

Untuk tema B, ambil author guideline publisher tujuan sebelum menggambar, lalu catat URL dan tanggal akses. Cek penempatan caption, format dan dpi berkas, jenis dan ukuran font, warna/aksesibilitas, anonimitas, dan konvensi simbol flowchart. Bila guideline tidak mengatur bentuk simbol, pakai notasi konvensional dan tandai sebagai asumsi. Pakai hanya guideline resmi terkini dari venue yang dikonfirmasi untuk submission ini; APJITM/UKM bukan acuan utama. Bila venue belum dikonfirmasi, tahan gambar dan tanya.

Diagram arsitektur atau peta proses masuk ke G2/G3 dengan spec card ini; HEIMDALL tetap review di G5.

## Klasifikasi pekerjaan

| Jenis | Ciri | Jalur |
|---|---|---|
| Dev normal | Perubahan kode dengan tujuan produksi/rilis | G1–G6 |
| Research prototype | Artefak untuk menjawab pertanyaan riset; berasal dari tridharma | P0 → G1–G6 bila dipromosikan |
| Engineering spike | Eksperimen buang-buang untuk validasi teknis | P0 → P2; tidak otomatis jadi produksi |
| Perbaikan kecil | Perubahan jelas, satu file, tanpa keputusan desain | catatan scope ringkas → G4 → G5 → G6, dengan alasan tercatat |

Prototype yang diserahkan tridharma selalu diklasifikasikan **research prototype**, bukan engineering spike—kecuali user menyatakan eksperimen teknis buang-buang; jalurnya `P0 → G1–G6` bila dipromosikan.

Klasifikasi dilakukan **setelah router dipilih dan sebelum G1 atau P0**, lalu dicatat di brief. G1 menghasilkan dokumen desain sebagai artefak pertama; persetujuan G1 terjadi sebelum artefak lanjutan (G2–G4) dibuat.

## Gerbang jalur dev

| Gerbang | Artefak wajib | Penyetuju |
|---|---|---|
| G1 Brainstorming | `specs/<slug>/requirements.md` dari `PRD-template.md`: masalah, tujuan, scope, non-goals, acceptance criteria, jawaban Heilmeier | User |
| G2 Desain teknis | `specs/<slug>/design.md` dari `ARCHITECTURE-template.md`: arsitektur modul, model data, kontrak, minimal 2 alternatif, risiko | User |
| G3 UI spec (jika ada UI) | `specs/<slug>/ui-spec.md` dari `UI-SPEC-template.md`: view, state per komponen, WCAG 2.1 AA, breakpoint | User |
| G4 Writing-plans | `specs/<slug>/tasks.md` + `tests.md`: path file, perubahan, langkah verifikasi, zero-decision | User (`go`) |
| Eksekusi | TDD RED→GREEN→REFACTOR, code review per task | Test hijau, temuan blocking selesai |
| G5 Verifikasi | Bukti runtime + review independen: 8 lensa goldfish + 5-check evidence | HEIMDALL (`REVIEW PENDING` bila belum ada) |
| G6 Rilis | `specs/<slug>/deploy.md` + `DRIFT-REPORT-template.md` | User |

EITRI tidak menulis kode produksi sebelum G4 disetujui. HEIMDALL hanya masuk di G5 agar review tetap independen. Setiap delegasi harus mencantumkan objective, input/path, operasi yang diizinkan dan dilarang, format keluaran, bukti, kriteria selesai, dan fallback bila provider gagal.

### G5 — dua lapis review

1. **Review desain (5 stage, 8 lensa)** — `HEIMDALL-5STAGE-REVIEW-template.md`.
2. **Review bukti (`independent-review`, 5 check)** — evidence location, accessibility, sufficiency, distinction, reproducibility.

Review desain tanpa review bukti belum cukup, dan sebaliknya. Tanpa review valid, tulis `REVIEW PENDING`.

#### Dua mode, dua jaminan berbeda

| Mode | Bentuk | Yang boleh diklaim |
|---|---|---|
| **Consolidated** | Stage 5→9 sekali jalan; tiap stage satu pass lensa paralel | "Tidak ada temuan pada satu sampel". **Bukan** "dokumen bersih" |
| **Interactive** | Stage 7 & 9 memakai pola `egm-review-loop`: lensa → resolve → putaran ulang sampai konvergen | "Konvergen" hanya setelah **dua** putaran bersih berturut-turut |

Pilih consolidated untuk dokumen pendek dan review rutin. Pilih interactive bila dokumen akan mengikat implementasi atau baru selesai resolve besar. Mode interactive menambah putaran percakapan — hitung biayanya sebelum memilih.

Aturan loop dari `upstream/egm-review-loop/SKILL.md`:

- **Settled** — temuan yang di-contest atau diterima sebagai risiko tidak dibuka lagi bila scope dan isu sama.
- **Fixed** — fix yang diterapkan **tidak** menyelesaikan temuan; kalau reviewer berikutnya mengangkat isu sama di scope sama, buka lagi.
- **Clean round** — tidak ada Blocker/Major yang belum settled. Nit tidak menghalangi. Reviewer `not run` membuat putaran **tidak** bersih.
- **Converged** — dua putaran bersih berturut-turut. Satu tidak cukup.
- **Cap** — 5 putaran; pada cap atau churn, tulis temuan terbuka lalu minta user memutuskan.
- **Turn-taking** — setelah resolve, driver menganggur sampai user menyatakan lanjut.

#### Komposisi 8 lensa (10 dispatch per putaran)

Lensa dijalankan **paralel per stage**, bukan berurutan dalam satu konteks.

| Stage | Lensa | Standar | Mode khusus | Report |
|---|---|---|---|---|
| 5 Initial Zoom Out | `egm-zoom-out` + `egm-inventive-catalyst` | zoom-out | — | `zoom_out_report.md` |
| 6 Comprehension | `egm-comprehension` **sendirian** | — | tanpa synthesizer, tanpa standar | `comprehension_report.md` |
| 7 Critic | `egm-design` + `egm-structural` + `egm-style` | feature-spec | interactive: loop + resolve | `critic_report.md` |
| 8 Intermediate Zoom Out | `egm-zoom-out`, **diberi path `zoom_out_report.md`** | zoom-out | — | `intermediate_zoom_out_report.md` |
| 9 Implementation Readiness | `egm-implementation-readiness` + `egm-codebase-details` + `egm-style` | implementation-readiness | interactive: loop + resolve | `implementation_readiness_report.md` |

Nama subagent di tabel adalah isi frontmatter `name:` di file persona, dan **tidak selalu sama dengan nama file**: `design_critic.md` berisi `name: egm-design`. Peta lengkap ada di template.

Dua aturan wajib, karena tanpanya 8 lensa menjadi mesin pengeluh:

- `egm-inventive-catalyst` harus mengeluarkan **"No false compromise detected"** bila arsitektur sudah seimbang. Dilarang mengarang transformasi.
- Stage 6 dijalankan **tanpa synthesizer**: synthesizer meringkas dan membuang paraphrase, padahal paraphrase adalah inti ujiannya.

#### Mekanisme dispatch (OpenBot)

HEIMDALL memakai tool `subagent` dengan tipe `general`. Satu dispatch = satu sesi anak = satu goldfish. Prompt dispatch berisi path absolut persona, path absolut standard, path absolut target, dan instruksi `Mode: REVIEW`. Satu putaran G5 = 10 dispatch.

Batasan yang harus dinyatakan, bukan disembunyikan:

- **Skill dan konteks file agen induk ikut terbawa.** Sesi anak membaca `AGENTS.md` dan daftar skill induk. Yang benar-benar bersih hanya riwayat percakapan: sesi anak tidak menerima history chat, reasoning, atau pesan sebelumnya.
- **Kontaminasi yang perlu dijaga bukan tool, tapi narasi.** Karena riwayat bersih, reviewer tidak bisa "melihat" temuan stage lain—selama prompt tidak merangkumnya. Dilarang menuliskan temuan stage sebelumnya ke prompt stage berikutnya; satu-satunya pengecualian sah adalah Stage 8 yang memang menerima path `zoom_out_report.md`.
- **Isolasi tulis hanya oleh instruksi, bukan mesin.** EGM memaksa reviewer read-only lewat permission (`*: deny`, hanya `read`+`glob`, `grep` dimatikan). OpenBot tidak punya mekanisme itu. Sesi anak masih bisa menulis di workspace agen induk. Karena itu persona wajib menyatakan read-only secara eksplisit, dan hasil review harus diperiksa: bila seorang reviewer mengubah file, verdict stage itu dibatalkan.
- **Nested subagent tidak tersedia.** `egm-synthesizer` upstream tidak bisa direplikasi; pakai direct dispatch untuk setiap lensa.
- **Hasil kembali sebagai pesan terpisah**, bukan nilai balik langsung. Satu putaran berarti beberapa putaran percakapan.
- **Tidak ada "new thread" terpisah untuk goldfish.** `start_new_chat` hanya mengurangi konteks chat sendiri, dan `subagent` sudah merupakan sesi baru. Jangan membuat agen baru per stage: agen adalah sesi persisten dengan riwayat dan skill, sehingga justru merusak isolasi.

#### Aset upstream yang menjadi rujukan perilaku

Tiga skill upstream di-vendor byte-identik ke `templates/dev/upstream/`. Mereka **aset rujukan, bukan skill terpasang**, dan tidak dipanggil sebagai skill:

| File | Yang mengikat dari isinya |
|---|---|
| `upstream/egm-review/SKILL.md` | Pembagian stage dan lensa; larangan standard di Stage 6; checkpoint per stage |
| `upstream/egm-review-loop/SKILL.md` | Aturan konvergensi loop (settled/fixed/clean round/converged/cap/churn/turn-taking) |
| `upstream/egm-resolve/SKILL.md` | Empat kategori resolve; "contest harus bisa dicek"; larangan contest kesenjangan pemahaman |

Sebelum aset ini ada, klaim "Stage 7/9 bisa interactive" tidak punya dasar. Jangan mengulang klaim tanpa memeriksa file di `upstream/`.

#### Protokol resolve (EITRI, bukan HEIMDALL)

Setelah temuan keluar, EITRI mengklasifikasi tiap temuan ke tepat satu kategori:

- `CONTEST` — kritik tidak akurat, dan bukti bisa dibaca reviewer (path file + simbol, atau keputusan yang tercatat di dokumen).
- `ESCALATE` — kritik tidak akurat tetapi buktinya di luar jangkauan reviewer (konvensi tim, keputusan lisan). Jangan diperbaiki; serahkan ke user.
- `PROPOSE FIX` — kritik valid; tentukan penggantian teks yang presisi.
- `DECLINE` — temuan bersifat nit; catat, jangan perbaiki.

Aturan: `CONTEST` harus bisa dicek (bilang "ini memang disengaja" bukan bukti); jangan menambah konteks hanya untuk memuaskan reviewer; **jangan meng-contest kesenjangan pemahaman** (kalau pembaca baru tidak paham, dokumennya yang kurang); jangan menurunkan severity. Item `ESCALATE` ditulis paling atas di laporan karena butuh pengetahuan user, bukan sekadar persetujuan. Laporan disimpan sebagai `goldfish_review_report.md` dengan `Status: resolved` setelah fix. Re-audit maksimal 1× per stage; bila batas tercapai, sisa temuan dicatat sebagai accepted trade-off.

### G6 — drift report sebelum rilis

Sebelum Definition of Done dinyatakan lengkap, jalankan `DRIFT-REPORT-template.md`: bandingkan dokumen di `specs/<slug>/` dengan kode hasil implementasi. Kategori: missing feature, incomplete model, logic shortcut, architectural divergence, undocumented addition/removal.

Setiap drift harus punya keputusan: fix code, update doc, atau accept as trade-off dengan alasan tercatat. Drift blocking yang belum diputuskan menahan G6.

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
- `promote`: masuk ke G1 dengan dokumen desain baru; tulis ulang di bawah TDD.
- `hold`: nyatakan yang belum terjawab dan syarat untuk melanjutkan.

## Mekanisme pencatatan

Pencatatan mengikuti SOP Obsidian yang dirujuk di atas; skill ini hanya menentukan **kapan** dan **apa** yang dicatat.

**Trigger wajib:** P0 disetujui; P2 diputuskan; setiap gerbang G1–G6 (termasuk G6 setelah drift report dan Definition of Done); temuan HEIMDALL; dan Definition of Done. Checkpoint menengah dicatat juga saat ada keputusan reusable atau saat user meminta.

**Isi catatan:**
- Keputusan dipisahkan dari pengetahuan/observasi; jangan menjadikan narasi percakapan sebagai catatan.
- Status, evidence level (`VERIFIED`/`REPORTED`/`UNVERIFIED`/`FAILED`), fakta terverifikasi, item belum terjawab, risiko, path artefak, dan next action.
- Untuk prototype: sertakan jenis P0, kriteria go/no-go, hasil P2, serta label `synthetic=true` bila ada data simulasi.
- Sertakan status review HEIMDALL; bila belum ada, tulis `REVIEW PENDING`.
- Untuk G6: ringkasan drift report (verdict + jumlah drift per kategori), bukan isi penuh; path changelog, rollback plan, dan artefak deploy.

**Tata cara:** sebelum menulis, baca panduan vault yang berlaku, tentukan folder yang sudah ada, dan tunjukkan path serta ringkasan yang akan dicatat bila belum ada izin tertulis. Setelah menulis, buka lagi catatan dan verifikasi isi serta wikilink. Jangan memasukkan secret atau data privat yang tidak perlu.

### Delegation to `second-brain-doc` (anti-duplikasi)

Skill ini **tidak** menulis note Second Brain sendiri. Setiap trigger di atas mendelegasikan ke skill `second-brain-doc`, satu-satunya penulis note Second Brain.

Aturan stop-rule & evidence gate dari `tridharma-office-routing` tetap berlaku: jika user minta "review dulu / jangan tulis", hasilkan draf & tabel dan berhenti; jangan `brain_create_note`. Jangan mempromosikan `REPORTED`/`UNVERIFIED` menjadi `VERIFIED`; jangan mengubah `planned` → `implemented` tanpa bukti.

## Definition of Done

Sebelum menyatakan selesai, cek: test relevan lulus; review independen hadir atau status `REVIEW PENDING` dinyatakan; bukti runtime tersedia; artefak dan catatan checkpoint dapat dibuka; perubahan dokumentasi sesuai; drift report selesai dengan setiap drift diputuskan; risiko dan next action tercantum. Jangan klaim deploy bila baru sampai tahap rencana atau scaffold.

## Integrasi skill

Status pemasangan tiap skill harus diverifikasi di agen yang menjalankannya sebelum dipakai; nama skill dalam dokumen ini bukan bukti bahwa skill terbaca pada sesi agent.

| Tahap | Skill | Catatan |
|---|---|---|
| G1 | `brainstorming`, `dev-workflow-prd` | `brainstorming` untuk eksplorasi; `dev-workflow-prd` untuk PRD |
| G2 | `superior-architecture` | Ada di library Hermes, **tidak terpasang** ke agen mana pun. Rujuk sebagai pembanding, jangan andalkan. Fallback: `ARCHITECTURE-template.md` + `feature-spec-standard.md` |
| G3 | `superior-ui`, `superior-ux`, `odoo-view-spec` | `superior-ui`/`superior-ux` ada di library Hermes, belum terpasang. Fallback: `UI-SPEC-template.md` |
| G4 | `writing-plans` | Bila tidak ada, pakai `TASKS-template.md` langsung |
| Eksekusi | `test-driven-development`, `requesting-code-review`, `subagent-driven-development` | `executing-plans` terpasang tetapi helper tidak ikut |
| G5 | `independent-review` + `HEIMDALL-5STAGE-REVIEW-template.md` | Tiga lapis: 8 lensa goldfish, resolve (EITRI), 5-check bukti |
| G6 | `docker-management`, `DEPLOY-template.md`, `DRIFT-REPORT-template.md` | `superior-delivery` **ada** di library Hermes (`~/.hermes/skills/superior-delivery`), tetapi **tidak terpasang** ke agen mana pun. Jangan menyebutnya "tidak ada"; jangan juga mengandalkannya sebelum dipasang |
| Pencatatan | `second-brain-doc` | Satu-satunya penulis note Second Brain |

Bila sebuah skill dipakai sebagai quality bar, pasang dulu ke agen yang membutuhkannya, lalu buktikan dari `skills-lock.json`. Skill yang hanya dikutip tetapi tidak terpasang bukan quality bar.

## Evidence gate

- `REPORTED`/`UNVERIFIED` tidak dipromosikan menjadi `VERIFIED`.
- `planned` tidak diubah menjadi `implemented` tanpa bukti.
- Tanpa review HEIMDALL → `REVIEW PENDING`.
- Drift report belum dijalankan → G6 belum selesai.
- Reviewer goldfish mengubah file → verdict stage dibatalkan.
