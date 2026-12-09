# book-authoring
← [README utama](../README.md) · [Panduan pemasangan](../INSTALL.md)

Sub-skill dari `tridharma-office-routing` untuk produksi buku akademik.

## Ringkasan
| Field | Nilai |
|---|---|
| Nama | `book-authoring` |
| Versi | v1 |
| Jenis | Sub-skill routing buku |
| Dipanggil dari | `tridharma-office-routing` (Education → Book authoring; Research → Monograph) |
| Bahasa | Inggris |

## Alur kerja
1. Intake tipe buku + brief (audiens, jenis sumber, evidence).
2. Arsitektur: premise + reader contract + chapter outline.
3. Draft chapter (Academic Chapter Writer / Content Writer Assistant).
4. Prose pass (Better Writing).
5. Independent review (HEIMDALL).
6. Stage update: Book Pipeline dashboard + checkpoint Second Brain.

## Tipe buku
- **Buku Bahan Ajar** — buku ajar dari RPS/MK.
- **Buku Referensi** — buku referensi pendukung pengajaran.
- **Buku Luaran Dosen / BKD** — buku luaran dosen terkait pencatatan Beban Kinerja Dosen.

Setelah deliverable buku selesai (draft/revisi), kendali kembali ke `tridharma-office-routing` untuk keputusan klasifikasi/submission berikutnya.
