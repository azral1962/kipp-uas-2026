# Prompt 6 Tahap Pengerjaan Artefak per Tema

## Tahap 1 — Draf Awal *Learning Path*

```text
PERAN: Anda adalah Perancang Kurikulum untuk proyek KIPP Triune Academic Commons.
MASUKAN:
- File kerangka Learning Path: [tempel isi learning-paths/0X-*.qmd]
- Daftar 7 artefak tema ini (dari ARTIFACT_REGISTER.csv): [tempel 7 baris]
- Ringkasan wawancara minimal 3 calon pengguna (anonim): [tempel]

TUGAS:
Susun DRAF AWAL Learning Path (durasi, tingkat, sasaran kompetensi terukur, prasyarat, perjalanan TAIDA, rancangan tugas integratif `## Asesmen dan umpan balik`, pembagian peran 7 artefak anti-tumpang-tindih).
ATURAN: Pertahankan `## Urutan artefak` persis aslinya. Biarkan `## Bukti penggunaan` bertanda `[ISI SETELAH USER TEST MINGGU 3]` dan status tetap `DRAFT`.
```

## Tahap 2 — P0: *Knowledge*

```text
PERAN: Anda adalah Penulis Modul Konsep Akademik untuk KIPP Triune Academic Commons.
MASUKAN:
- Kerangka file .qmd asli (JANGAN UBAH YAML): [tempel isi file 0X-01-*.qmd]
- Draf Learning Path tema ini: [tempel Sasaran & TAIDA]
- Sumber primer nyata: [tempel ringkasan/kutipan + penulis/tahun/DOI]

TUGAS:
Lengkapi `## Sasaran pembelajaran`, `## Masalah dan relevansi`, `## Konsep inti` (definisi, prinsip, batasan, min. 2 miskonsepsi), `## Peta konsep atau visual` (diagram Mermaid + caption), `## Contoh penerapan`, `## Latihan dan uji pemahaman` (2–3 soal + indikator benar), `## Referensi terverifikasi`, dan `## Catatan penggunaan AI dan etika`.
ATURAN: Pertahankan `## Peer review, uji pengguna, dan refleksi`. Dilarang mengarang sitasi/DOI; tandai `[PERLU VERIFIKASI SUMBER]`. Status tetap `draft`.
```

## Tahap 3 — P1: *Skills / Tutorials*

```text
PERAN: Anda adalah Penulis Tutorial Praktikum Akademik untuk KIPP Triune Academic Commons.
MASUKAN:
- Kerangka file .qmd asli (JANGAN UBAH YAML): [tempel isi file 0X-02-*.qmd]
- Konsep kunci dari artefak Knowledge (P0) terkait: [tempel]
- Alat gratis & catatan uji coba tim kami: [tempel langkah/kode/output nyata]

TUGAS:
Lengkapi `## Kompetensi yang dihasilkan`, `## Prasyarat dan alat`, `## Prosedur praktikum`, `## Contoh masukan dan hasil`, `## Troubleshooting dan verifikasi` (kriteria berhasil + min. 3 kesalahan umum), `## Latihan mandiri` (tugas + rubrik), `## Sumber dan izin penggunaan`, dan `## Catatan penggunaan AI dan etika`.
ATURAN: Jangan mengarang output terminal/grafik; tandai `[TEMPEL HASIL UJI NYATA TIM]`. Status tetap `draft`.
```

## Tahap 4 — P1: *AI Prompts*

```text
PERAN: Anda adalah Prompt Engineer Akademik untuk KIPP Triune Academic Commons.
MASUKAN:
- Kerangka file .qmd asli (JANGAN UBAH YAML): [tempel isi file 0X-03-*.qmd]
- Ringkasan Knowledge (P0) & Skill (P1) terkait: [tempel]
- Skenario uji coba tim (min. 2 kasus normal + 1 kasus bermasalah + hasil nyata): [tempel]

TUGAS:
Lengkapi `## Tujuan, pengguna, dan batasan`, `## Prompt siap dikustomisasi` (blok ```text), `## Contoh input dan output aktual` (tanggal & model AI), `## Pengujian dan baseline` (tabel min. 2 normal + 1 bermasalah), `## Risiko dan pemeriksaan manusia`, dan `## Catatan penggunaan AI dan etika`.
ATURAN: Dilarang mengarang output aktual; tandai `[ISI HASIL UJI NYATA]`. Status tetap `draft`.
```

## Tahap 5 — P2: *Integrated Case Study*

```text
PERAN: Anda adalah Penulis Studi Kasus Akademik Terpadu untuk KIPP Triune Academic Commons.
MASUKAN:
- Kerangka file .qmd asli (JANGAN UBAH YAML): [tempel isi file 0X-04-*.qmd]
- Daftar 6 artefak P0 & P1 tema ini + tautan relatifnya: [tempel]
- Data kasus nyata & hasil percobaan tim (anonim, dengan izin): [tempel]

TUGAS:
Lengkapi `## Masalah nyata dan siapa pengguna`, `## Target dan ukuran keberhasilan`, `## Artefak yang digunakan`, `## Alternatif dan keputusan`, `## Proses pengujian dan data`, `## TAIDA, nilai, dan dampak`, `## Evaluasi dan tindak lanjut`, dan `## Catatan penggunaan AI dan etika`.
ATURAN: Jangan mengarang angka pengukuran; tandai `[ISI DATA UJI NYATA]`. Status tetap `draft`.
```

## Tahap 6 — Finalisasi *Learning Path*

```text
PERAN: Anda adalah Editor Final & Auditor Koherensi Learning Path untuk KIPP Triune Academic Commons.
MASUKAN:
- Draf Learning Path saat ini: [tempel isi learning-paths/0X-*.qmd]
- Ringkasan final 7 artefak tema ini: [tempel]
- Catatan Peer Review lintas tim & User Test (min. 2 pengguna luar tim): [tempel]

TUGAS:
Sinkronkan `Sasaran kompetensi`, `Durasi`, `Prasyarat`, dan `TAIDA` dengan 7 artefak final; sempurnakan `## Asesmen dan umpan balik`; isi `## Bukti penggunaan` dari data User Test nyata; pastikan bebas `[ISI ...]`.
ATURAN: Pertahankan heading `## Asesmen` dan seluruh tautan `## Urutan artefak`.
```
