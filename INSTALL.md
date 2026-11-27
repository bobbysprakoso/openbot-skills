# Pemasangan di environment baru

Panduan ini mengasumsikan repo sudah tersedia dan Anda menentukan sendiri agen atau direktori tujuan. Pasang **seluruh folder skill**, termasuk `references/`, bukan hanya `SKILL.md`.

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
| `dev-delivery-routing` | `local-skill-d2c2d0c4-f0df-4984-8c8a-d489d0b499ff` | 7 |
| `tridharma-office-routing` | `local-skill-6521d52c-2781-4683-994d-6085875dd0d6` | 7 |
| `figure-intake-gate` | `local-skill-3fc49312-bec1-4dec-8b9b-25e4023eb60f` | 2 |

Langkahnya:

1. `list_agents` untuk mendapatkan `agentId` tujuan.
2. `list_local_skills` untuk memastikan skill dan revisi tersedia di library lokal.
3. `install_local_skill` dengan `agentId`, `skillId`, dan `revision` dari tabel di atas.
4. Periksa `.openbot/skills-lock.json` agen tersebut.

Penempatan yang dipakai saat ini:

| Agen | dev | tridharma | gate |
|---|---|---|---|
| HUGINN | ✓ | ✓ | ✓ |
| EITRI | ✓ | ✓ | ✓ |
| HEIMDALL | ✓ | ✓ | ✓ |
| SAGA | — | ✓ | ✓ |
| MIMIR | — | ✓ | — |
| Hermes (`agent-090e2653…`) | — | ✓ | — |

`dev-delivery-routing` sengaja tidak dipasang ke agen akademik (SAGA, MIMIR); `tridharma-office-routing` dipasang ke agen akademik maupun agen dev karena aturannya dipakai saat riset dan handoff. Sesuaikan dengan penugasan environment Anda.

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

Di environment ini yang sudah terpasang di `~/.hermes/skills` adalah `dev-delivery-routing` dan `figure-intake-gate`; `tridharma-office-routing` tersedia di workspace agen OpenBot dan repo ini, jadi salin juga bila sesi Hermes memerlukannya. Pastikan struktur akhirnya seperti:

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
584859a1a6d2803c0c72e79520f4f2ad2989776934a25357a167271b23ffdfbc  dev-delivery-routing/SKILL.md
956fbb7b0ec116a3a79731c7cb8b00596a0dcaf5d65967180ccc18186a0f377f  tridharma-office-routing/SKILL.md
169c2d6514cd7c8f91edab8a4668059674161a9042c6e27181f67ededc44ba1b  figure-intake-gate/SKILL.md
```

Untuk OpenBot, periksa di `.openbot/skills-lock.json`: `version` dan `files["SKILL.md"]` harus sama dengan tabel di atas. Terakhir, lakukan uji pemicu runtime menurut [`dev-delivery-routing/references/runtime-verification.md`](dev-delivery-routing/references/runtime-verification.md). Keberadaan berkas atau lockfile **tidak** membuktikan sesi agen benar-benar memuat skill; hanya uji pemicu yang membuktikannya.

## 5. Masalah umum

- **Hash tidak cocok.** Berkas berubah dari rilis; jangan dipakai sebelum src/sumber diperbaiki dan hash diverifikasi ulang.
- **`install_local_skill` menolak berkas ditandai berubah.** Minta konfirmasi overwrite dari pengguna, lalu periksa lockfile. Jangan menghapus cadangan yang sudah dibuat.
- **Referensi tidak ditemukan saat runtime.** Folder `references/` ikut tersalin? `SKILL.md` merujuk `references/runtime-verification.md` dan `references/paper-lifecycle-patterns.md`.
- **Agen menjawab tapi router salah.** Minta agen membuka `SKILL.md` yang terpasang dan mengutip bagian yang relevan; koreksi setelah membaca berkas menunjukkan masalah konsultasi, bukan hash.
- **Jangan menaruh kredensial** di `SKILL.md`, `references/`, lockfile, atau artefak verifikasi.
