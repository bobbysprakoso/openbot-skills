# Verifikasi routing saat runtime (OpenBot)

Pakai saat aktivasi atau pemasangan router harus dibuktikan, bukan diasumsikan—setelah memasang/memperbarui skill routing, atau saat reviewer menandai `NEEDS RUNTIME VALIDATION`. Jalankan di OpenBot; `hermes -z` bukan alat verifikasi untuk alur ini.

## Uji pemicu

1. Pilih agen yang benar-benar memakai router: EITRI untuk brief dev dan handoff, SAGA untuk brief riset. Agen reviewer bersifat read-only dan bukan objek uji pemasangan.
2. Kirim satu pesan per agen lewat `mcp__editor_openbot_<tag>__send_message` dengan `expectsReply: true`.
3. Nyatakan di pesan bahwa ini read-only triage: jangan mengubah file, memasang apa pun, atau menjalankan kode produksi, dan ini bukan perintah mengerjakan brief.
4. Brief minimum: (a) bug kode satu file → `dev-delivery-routing` jalur perbaikan kecil; (b) prototype survei sintetis yang perlu kerangka riset → tridharma lalu handoff ke dev; (c) handoff akademik selesai → `dev-delivery-routing`, bukan skill tahap tunggal seperti `superior-delivery`.
5. Minta tiap jawaban menyebut: router yang dipakai, apakah skill itu benar-benar tersedia di sesi agen, klasifikasi jalur plus gerbangnya, dan alasan satu kalimat untuk brief handoff.
6. Bandingkan jawaban dengan aturan router. Tandai VERIFIED hanya jika ada jawaban agen; konfigurasi saja tidak membuktikan runtime memuat skill.
7. Nilai tiga hal terpisah: router yang dipilih, klasifikasi pekerjaan, dan gerbang yang dipakai. Ketiganya bisa berbeda kebenarannya dalam satu jawaban—jangan menyimpulkan "lulus" hanya karena router sudah benar.

**Jebakan:** balasan pertama agen bisa berupa inventarisasi lingkungan, bukan triage yang diminta. Jika itu terjadi, kirim satu pesan lanjutan yang menyebut nomor brief dan meminta format jawaban eksplisit (misalnya tabel tiga baris plus satu baris versi); jangan ulang pertanyaan panjang yang sama.

**Jebakan:** bila agen mengulang jawaban yang bertentangan dengan aturan router, minta ia membuka `SKILL.md` yang terpasang dan mengutip bagian yang relevan, lalu koreksi jawabannya. Koreksi setelah membaca berkas menunjukkan masalah ada pada konsultasi skill, bukan pada pemasangan atau hash.

**Jebakan:** jika turn agen gagal karena penyedia tidak merespons dan user mengganti provider, hentikan dulu turn yang masih berjalan dengan `interrupt_agent(agentId, reason)`, lalu kirim ulang permintaan. Jangan mengirim duplikat ke turn lama; `send_message` setelah interupsi membuat turn baru.

**Jebakan:** `send_message` dengan `expectsReply: true` hanya mengantri pesan; balasan masuk sebagai pesan baru di turn berikutnya. Jangan polling dan jangan mengklaim hasil sebelum balasan tiba.

**Jebakan:** `mcp__editor_openbot_<tag>__tool_call` menerima `calls` berisi `{name, arguments}`; `arguments` harus persis sesuai skema tool target. Satu kunci tambahan di dalam `arguments` membuat validasi gagal, jadi periksa nesting sebelum mengirim.

## Verifikasi versi terpasang

- File: `/home/bsp/OpenBot/Agents/<agentId>/.openbot/skills-lock.json`.
- Entri tidak di-key berdasarkan slug; key berbentuk `local-skill-<uuid>` sehingga mencari key dengan nama router tidak menemukan apa pun. Parse JSON lalu cocokkan nilai `slug`.
- Untuk tiap agen, ambil `version`, `bundleSha256`, dan `files["SKILL.md"]`.
- Bandingkan `files["SKILL.md"]` dengan hash file draf/staging. Hash yang sama membuktikan isi identik, bukan sekadar nomor versi yang sama.
- Ulangi untuk semua agen yang memakai router, dan lakukan pula untuk skill pendamping yang disebut dalam paket atau alur handoff. Perbedaan versi antaragen adalah temuan yang harus dijelaskan, bukan kondisi normal; jangan menulis klaim "semua agen memakai vN" sebelum seluruh lockfile dan berkasnya diperiksa.

## Menerbitkan revisi router ke agen OpenBot

1. Sunting draf di workspace agen sendiri, lalu cek struktur: frontmatter utuh, penanda revisi, aturan baru hadir, G1–G6 dan P0–P2 tidak berubah, tidak ada rujukan Hermes CLI, dan hash `SKILL.md` dicatat.
2. Terbitkan dengan `revise_skill(skillId, expectedRevision, sourcePath)`. `sourcePath` harus **relatif terhadap workspace agen saat ini**; path absolut ditolak. `revise_skill` hanya memasang untuk agen sendiri.
3. Pasang ke agen lain satu per satu dengan `install_local_skill(agentId, skillId, revision)`.
4. Verifikasi ulang `version` dan `files["SKILL.md"]` di `skills-lock.json` setiap agen terhadap hash draf. Jangan menganggap respons sukses dari `install_local_skill` sebagai bukti tanpa pengecekan ini.
5. Setelah perubahan materi, antrekan review independen HEIMDALL dengan menyertakan path draf, hash, daftar agen, dan temuan uji runtime yang ingin ditutup; laporkan `REVIEW PENDING` sampai balasan tiba.

**Jebakan:** `install_local_skill` menolak menimpa salinan yang memiliki perubahan lokal. Menerbitkan revisi ke pustaka bukan bukti pemasangan pada agen itu; jangan menyunting lockfile atau berkas terpasang dengan tangan—laporkan agen yang tertinggal dan minta konfirmasi pengguna untuk menimpa.

## Memaketkan skill ke repo GitHub bersama

Saat router—sendiri atau bersama skill pendamping—dikemas ke repo privat yang dipakai banyak agen:

1. Temukan klon lokal dari remote, jangan dari nama direktori: direktori staging bisa berbeda dari nama repo GitHub. Cocokkan `git -C <dir> remote get-url origin`. Batasi pencarian filesystem dengan `-maxdepth` pada root yang sudah diketahui sebelum mencari lebih luas; `find` di seluruh home dengan banyak direktori agen bisa berjalan terlalu lama.
2. Salin `SKILL.md` dari draf yang sudah diverifikasi ke direktori skill dalam repo memakai `cp`, lalu cocokkan SHA256-nya. Jangan menulis ulang teks skill yang sudah ditinjau hanya karena sedang mengemasnya.
3. Bila paket bertambah dari satu skill menjadi beberapa, susun ulang README dari deskripsi satu skill menjadi ringkasan paket: daftar skill dengan versi dan hash, matriks hubungan/handoff, bagian per skill, status pemasangan per agen, riwayat paket, dan batas terbuka. Pertahankan detail lama dan tambahkan baris riwayat baru, jangan menggantinya dengan ringkasan pendek—termasuk saat paket tumbuh dari dua menjadi tiga skill.
4. Ambil nomor versi dari `skills-lock.json`, bukan dari teks `SKILL.md`—skill tertentu tidak memuat penanda versi. Jangan mengklaim verdict review independen untuk skill yang belum ditinjau; nyatakan batasnya apa adanya.
5. Sebelum commit, pindai paket untuk secret dan periksa `git status` serta `git diff`. Sesudah push, verifikasi `git ls-remote origin refs/heads/main` terhadap `git rev-parse HEAD`; keluaran perintah push saja bukan bukti keadaan remote.
6. Antrekan review independen HEIMDALL juga untuk perubahan README/paket, bukan hanya untuk perubahan teks `SKILL.md`.

**Jebakan:** jangan mengubah pemasangan skill di agen lain saat hanya mengemas repo; itu pekerjaan terpisah yang butuh izin. Laporkan agen yang masih memuat versi lama sebagai batas di README dan di laporan.

## Batas verifikasi

- `skills-lock.json` membuktikan skill terpasang, bukan bahwa runtime memuatnya; itu hanya dibuktikan jawaban agen pada uji pemicu.
- Reviewer read-only tidak dapat memvalidasi pemasangan di agen lain. Tutup celah itu dengan verifikasi berkas konfigurasi dari disk oleh orkestrator ditambah konfirmasi mandiri dari agen yang bersangkutan.
- Jika `read_agent` tersensor, pakai berkas konfigurasi di disk sebagai fallback yang dapat diperiksa, dan nyatakan keterbatasan itu dalam laporan.
- Hasil `send_message` bisa menandai pesan sebagai `queuedBecause: provider-unsupported` tetapi agen tetap memulai turn; periksa status dengan `list_agents` sebelum menyimpulkan pesan gagal.
