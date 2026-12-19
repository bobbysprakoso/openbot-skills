# Pemasangan di environment baru

Panduan ini mengasumsikan repo sudah tersedia dan Anda menentukan sendiri agen atau direktori tujuan. Pasang **seluruh folder skill yang tercantum dalam repo ini**, termasuk `references/`, bukan hanya `SKILL.md`. `independent-review` adalah skill terpisah dari paket ini; tabel penempatan di bawah mendokumentasikan integrasi environment dan bukan artefak yang dapat dipasang dari repo ini.

## 1. Prasyarat dan clone

```bash
git clone git@github.com:bobbysprakoso-upnvj/openbot-skills.git
cd openbot-skills
```

Untuk OpenBot: agen lokal harus tersedia dan tool `list_agents`, `list_local_skills`, serta `install_local_skill` bisa dipanggil. Untuk Hermes CLI: direktori `~/.hermes/skills` harus bisa ditulis.

## 2. Pasang ke agen OpenBot (cara disarankan)

Gunakan tool OpenBot agar `.openbot/skills-lock.json` ikut terbarui. Menyalin berkas saja **tidak** mendaftarkan skill sebagai pemasangan OpenBot.

| Skill | `skillId` | Revisi |
|---|---|---|
| `dev-delivery-routing` | `local-skill-d2c2d0c4-f0df-4984-8c8a-d489d0b499ff` | 11 |
| `tridharma-office-routing` | `local-skill-6521d52c-2781-4683-994d-6085875dd0d6` | 14 |
| `figure-intake-gate` | `local-skill-3fc49312-bec1-4dec-8b9b-25e4023eb60f` | 3 |

Langkahnya:

1. `list_agents` untuk mendapatkan `agentId` tujuan.
2. `list_local_skills` untuk memastikan skill dan revisi tersedia di library lokal.
3. `install_local_skill` dengan `agentId`, `skillId`, dan `revision` dari tabel di atas.
4. Periksa `.openbot/skills-lock.json` agen tersebut.

Penempatan yang dipakai saat ini. `figure-intake-gate` ikut dipasang ke MIMIR karena ia sering menyiapkan bahan figure untuk SAGA, tetapi ia tidak menggambar.

| Agen | dev-delivery | tridharma | independent-review | gate |
|---|---|---|---|---|
| HUGINN | ✓ | ✓ | ✓ | ✓ |
| EITRI | ✓ | ✓ | — (independensi) | ✓ |
| HEIMDALL | ✓ | ✓ | ✓ | ✓ |
| SAGA | — | ✓ | — | ✓ |
| MIMIR | — | ✓ | — | ✓ |
| Hermes (`agent-090e2653…`) | — | ✓ | — | — |

`dev-delivery-routing` sengaja tidak dipasang ke agen akademik (SAGA, MIMIR) maupun Hermes: memasangnya di sana mengaburkan pemicu dan melanggar pemisahan jalur. MIMIR masuk jalur dev hanya lewat brief di G1–G2. `independent-review` sengaja tidak dipasang ke EITRI: penulis desain tidak boleh menjadi reviewer karyanya sendiri; EITRI menjalankan `egm-resolve`, bukan verdict.

### Fallback salin berkas

Bila tool tidak tersedia, salin isi folder skill ke kedua lokasi berikut di workspace agen:

```text
<workspace agen>/.agents/skills/<nama-skill>/SKILL.md
<workspace agen>/.agents/skills/<nama-skill>/references/
<workspace agen>/.claude/skills/<nama-skill>/SKILL.md
<workspace agen>/.claude/skills/<nama-skill>/references/
```

Perbarui juga `.openbot/skills-lock.json` agar versi dan hash sesuai. Ini hanya fallback: pemasangan yang benar tetap lewat `install_local_skill`.

## 3. Pasang ke Hermes CLI

Salin folder skill — termasuk `references/` — ke direktori skill Hermes:

```bash
cp -r dev-delivery-routing ~/.hermes/skills/
cp -r figure-intake-gate  ~/.hermes/skills/
cp -r tridharma-office-routing ~/.hermes/skills/
```

Di environment ini `~/.hermes/skills` memuat `dev-delivery-routing`, `figure-intake-gate` v3, dan `tridharma-office-routing` v14. Perbarui salinan Hermes setiap kali revisi diterbitkan, karena direktori itu tidak ikut berubah lewat `install_local_skill` agen lain. Pastikan struktur akhirnya seperti:

```text
~/.hermes/skills/dev-delivery-routing/SKILL.md
~/.hermes/skills/dev-delivery-routing/references/runtime-verification.md
~/.hermes/skills/tridharma-office-routing/SKILL.md
~/.hermes/skills/tridharma-office-routing/references/paper-lifecycle-patterns.md
~/.hermes/skills/figure-intake-gate/SKILL.md
```

## 4. Verifikasi

Cocokkan hash berkas:

```bash
sha256sum dev-delivery-routing/SKILL.md \
          tridharma-office-routing/SKILL.md \
          figure-intake-gate/SKILL.md
```

Nilai yang diharapkan:

```text
64a00a25a5ddbfc351ba0c032ea63dddb3cb6b2501227e5eef0723b62c361bcb  dev-delivery-routing/SKILL.md
28f9f5b54c697340ef5f4998f1724766f40aebe51f6759b1a9adccda4c74f189  tridharma-office-routing/SKILL.md
28750d98c51b3d89639277823a6a50d4c1992268957d88955be86e997733d43f  figure-intake-gate/SKILL.md
```

Untuk OpenBot, periksa di `.openbot/skills-lock.json`: `version` dan `files["SKILL.md"]` harus sama dengan tabel di atas. Terakhir, lakukan uji pemicu runtime menurut [`dev-delivery-routing/references/runtime-verification.md`](dev-delivery-routing/references/runtime-verification.md). Keberadaan berkas atau lockfile **tidak** membuktikan sesi agen benar-benar memuat skill; hanya uji pemicu yang membuktikannya.

## 5. Masalah umum

- **Hash tidak cocok.** Berkas berubah dari rilis; jangan dipakai sebelum src/sumber diperbaiki dan hash diverifikasi ulang.
- **`install_local_skill` menolak berkas ditandai berubah.** Minta konfirmasi overwrite dari pengguna, lalu periksa lockfile. Jangan menghapus cadangan yang sudah dibuat.
- **Referensi tidak ditemukan saat runtime.** Folder `references/` ikut tersalin? `SKILL.md` merujuk `references/runtime-verification.md` dan `references/paper-lifecycle-patterns.md`.
- **Agen menjawab tapi router salah.** Minta agen membuka `SKILL.md` yang terpasang dan mengutip bagian yang relevan; koreksi setelah membaca berkas menunjukkan masalah konsultasi, bukan hash.
- **Jangan menaruh kredensial** di `SKILL.md`, `references/`, lockfile, atau artefak verifikasi.
