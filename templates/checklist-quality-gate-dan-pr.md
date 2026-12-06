# Checklist Gabungan: Quality Gate, Peer Review, User Test, & Pull Request

## 1. Checklist Quality Gate & Pra-PR (Ketua Kelompok)

- [ ] ID, `index_code` (`TT.JJ.NN`), dan pemilik sesuai `ARTIFACT_REGISTER.csv`.
- [ ] Tidak ada placeholder `[ISI ...]` pada bagian inti.
- [ ] Seluruh definisi dan klaim terverifikasi ke sumber primer nyata.
- [ ] Contoh input-output / kode / prompt telah diuji pada kondisi nyata.
- [ ] Hasil AI diperiksa manusia; peran AI dan batasannya dinyatakan di `ai_usage` dan `## Catatan penggunaan AI dan etika`.
- [ ] Bebas data pribadi responden, API key, token, atau materi berhak cipta tanpa izin.
- [ ] `python scripts/check_artifacts.py` dan `python scripts/check_portal.py` lulus (`PASS`).
- [ ] Meminta minimal 1 reviewer dari **tim berbeda**.

## 2. Format Peer Review Lintas Tim

```markdown
# Peer Review — [ID Artefak]
Reviewer: [Nama] | Tim: [Tim XX] | Tanggal: [YYYY-MM-DD]

- Kebenaran dan referensi: [temuan dan bukti]
- Kemudahan dipahami & TAIDA: [temuan]
- Reproduksibilitas / uji: [langkah yang dicoba]
- Kegunaan bagi sasaran: [umpan balik]
- Privasi, etika, dan penggunaan AI: [risiko]
- Keputusan: Approve / Request changes
- Tautan revisi yang merespons temuan: [tautan commit/PR]
```

## 3. Format User Test (Minimal 2 Pengguna Luar Tim)

```markdown
# User Test — [ID Artefak]
Penguji luar tim (boleh anonim): [Inisial/Peran] | Tanggal: [YYYY-MM-DD]

- Tujuan tugas: [ISI]
- Kondisi awal (baseline): [ISI]
- Langkah yang diuji: [ISI]
- Hasil dan bukti: [ISI]
- Apa yang membingungkan: [ISI]
- Perubahan yang dilakukan: [ISI]
- Izin untuk mendokumentasikan: [Ya/Tidak]
```
