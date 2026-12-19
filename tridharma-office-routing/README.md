# tridharma-office-routing

← [README utama](../README.md) · [Panduan pemasangan](../INSTALL.md)

## Ringkasan

| Field | Nilai |
|---|---|
| Nama | `tridharma-office-routing` |
| Versi | v14 (menurut `.openbot/skills-lock.json`; `SKILL.md` tidak memuat penanda versi di dalam teks) |
| Jenis | Skill routing akademik |
| Berkas utama | [`SKILL.md`](SKILL.md) |
| Referensi | [`references/paper-lifecycle-patterns.md`](references/paper-lifecycle-patterns.md) — checklist Introduction, benchmark, rebuttal (CC BY-NC-SA 4.0) |
| Sub-skill | [`book-authoring`](../book-authoring/README.md) — produksi buku akademik (Bahan Ajar, Referensi, Luaran Dosen/BKD) |
| Bahasa | Inggris |
| Status | Aktif; terpasang di HUGINN, SAGA, HEIMDALL, EITRI, MIMIR, dan agen Hermes (`agent-090e2653…`) |

Deskripsi frontmatter: *"Route lecturer work across education, research, and community service; choose source types, handoffs, and evidence gates. Use for academic outputs and research reports; hand off prototype execution to dev-delivery-routing."*

## Kapan dipakai dan klasifikasi

Pada awal tugas yang cocok, baca model operasi dan templat brief di `AcademicOffice`: `01-Operating-Model.md`, `templates/brief-tri-dharma.md`, `03-Agent-and-Skill-Routing.md`, dan `02-Research-Prototype-and-Synthetic-User-MVP.md`.

Pilih satu atau lebih: Education, Research, Community Service, Administrative Report, Research Prototype, atau Synthetic-User Test. Catat keluaran, topik/domain, audiens, deadline, jenis sumber, bukti yang tersedia, kriteria selesai, serta venue atau protokol yang diwajibkan. Tanya hanya informasi yang mengubah pekerjaan; selain itu nyatakan asumsi aman.

**Klasifikasi adalah baseline utama sebelum brainstorming baru.** Bila klasifikasi tugas ambigu, konfirmasi ke pengguna sebelum menetapkannya.

### Sub-routing Education

- **Paket materi kuliah** (RPS/PDF/topik → slide `deckcraft`, glosarium, kuis formatif + rubrik, atau infografis konsep lewat `figure-intake-gate` tema A) → delegasikan ke **`teaching-studio`**.
- **Media pembelajaran interaktif / simulator konsep** (satu halaman HTML/CSS/JS statis, client-side, tanpa login/DB/API/data PII mahasiswa) → delegasikan ke **`teaching-simulator`** (jalur ringan di luar `dev-delivery-routing` G1–G6). Bila butuh auth, database, API eksternal, atau data mahasiswa nyata, tolak dari jalur ringan dan serahkan ke `dev-delivery-routing`.
- **Book authoring** (Buku Bahan Ajar, Buku Referensi, Buku Luaran Dosen/BKD) → delegasikan ke sub-skill **`book-authoring`**.

### Sub-routing Research

- **Jurnal** → alur submission jurnal (`references/paper-lifecycle-patterns.md`).
- **Prosiding** → alur prosiding.
- **Hibah penelitian** → alur grant-oriented.
- **Monograf / buku sebagai luaran riset** → sub-skill `book-authoring`.

### Handoff book authoring dan loop-back

Bila deliverable berupa buku, delegasikan ke sub-skill **`book-authoring`**, yang menjalankan: premise/architecture (Book Writing) → drafting bab (Academic Chapter Writer / Content Writer) → prose pass (Better Writing) → review HEIMDALL → update stage (Book Pipeline / Second Brain). Setelah deliverable buku keluar dari draft, kendali kembali ke router ini untuk keputusan klasifikasi/submission berikutnya; sebelum brainstorming deliverable baru, jalankan ulang klasifikasi dengan konfirmasi pengguna bila ambigu.

Sebelum figure, flowchart, atau peta proses dibuat, jalankan `figure-intake-gate` dan catat `purpose · theme · venue`. Paper memakai tema B (putih, panah siku) dan guideline publisher dicek lebih dulu; sosmed memakai tema A. Venue baru menjadi acuan setelah dikonfirmasi pengguna untuk submission ini; APJITM/UKM bukan acuan utama. Bila guideline tidak mengatur bentuk simbol, notasi konvensional adalah asumsi, bukan aturan publisher.

Untuk tema B, router mewajibkan empat hal sebelum figure diserahkan (aturan lengkap ada di `figure-intake-gate` v3):

1. **Venue terkonfirmasi dan spec card** dengan URL guideline serta tanggal akses.
2. **Dua varian** yang ditampilkan berdampingan (maksimal empat untuk Figure 1 atau bila pengguna minta lebih banyak), tanpa menyebut mana yang terbaik.
3. **Rencana semua display sebagai satu set** di `figures/display-plan.md` bila paper punya dua display atau lebih.
4. **Status per display** `draft → picked → installed → accepted`; `installed` bukan `accepted`.

Cacat cetak diperiksa pada PDF hasil ekspor dengan `figcheck.py` dan lebar slot yang benar, bila perkakasnya tersedia. Bila tidak tersedia, agen tidak memasangnya sendiri dan melaporkan bahwa cek tidak dijalankan.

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

- Versi v7 dan hash `956fbb7b…` cocok antara lockfile dan berkas di HUGINN, SAGA, HEIMDALL, EITRI, MIMIR, dan agen Hermes (`agent-090e2653…`), serta berkas repo.
- Overwrite HUGINN sudah dikonfirmasi pengguna dan diterapkan; salinan lama v5 disimpan sebagai cadangan di `cache/scratch`.
- Verdict review independen HEIMDALL atas draf v6: **PASS** (sebelumnya PASS WITH CONDITIONS, dua kondisi sudah terpenuhi).
- Perilaku handoff gabungan setelah pemasangan v7 belum diuji ulang; uji pemicu EITRI dan SAGA dilakukan sebelum pemasangan.
- v14 (2026-12-18): bagian figure diganti pointer ringkas ke `figure-intake-gate` v3 (varian, rencana set, status display, cek cacat cetak). Dipasang ke HUGINN, SAGA, HEIMDALL, EITRI, MIMIR, Hermes. Review independen HEIMDALL atas v14: **REVIEW PENDING**. Uji runtime belum dijalankan.
