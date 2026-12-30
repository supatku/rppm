# Prota dan Prosem

Sumber: `lib/features/admin_docs/constants/doc_prompts/prota_prompt.dart`,
`prosem_prompt.dart` (devsupat/RPMAI), kalender dari `lib/core/models/academic_calendar.dart`
dan `lib/core/utils/effective_week_calculator.dart`.

## Prota (Program Tahunan)

Struktur: identitas; CP verbatim; tabel program tahunan
(No | Semester | Topik/Materi Pembelajaran | Alokasi Waktu | Dimensi Profil Lulusan),
10-16 baris terdistribusi Semester 1 dan 2, nomor urut menerus; pengesahan.
Distribusi mengikuti kalender akademik tahun itu (awal/akhir tiap semester) dan urutan ATP.
Total alokasi realistis untuk satu tahun ajaran dan sama dengan jumlah JP ATP tahun itu.

## Prosem (Program Semester)

Struktur: identitas + ringkasan total alokasi waktu semester (dihitung dari baris tabel,
bukan dikarang); CP verbatim; tabel program semester
(No | Bulan | Minggu Ke | Materi Pembelajaran | Alokasi Waktu | Dimensi Profil Lulusan),
12-18 baris terdistribusi per bulan. Semester 1: Juli-Desember. Semester 2: Januari-Juni.

Aturan kalender (dari prosem_prompt.dart):
- Distribusikan JP sesuai hari/minggu efektif per bulan dari kalender akademik guru.
- Bulan minggu efektif 0 wajib diisi evaluasi/libur, bukan materi reguler.
- Bulan berisi ASTS/ASAS atau libur semester tidak berisi materi reguler.
- Kelas akhir SD (kelas 6): KBM reguler hanya sampai April; Mei ujian sekolah dan penilaian
  akhir. Pola sama untuk kelas 9 SMP dan 12 SMA. Juni: penilaian akhir semester, remedial,
  pengolahan nilai, pembagian rapor (kelas reguler).
- Jika kalender guru belum tersedia, nyatakan asumsi kalender yang dipakai dan tandai
  bagian yang harus disesuaikan; jangan menyajikan asumsi sebagai kalender resmi.

## Pemeriksaan

Topik Prosem semester itu = topik Prota semester itu, urutan sama dengan ATP; jumlah JP
Prosem = JP Prota semester itu = JP ATP semester itu; tidak ada materi reguler di bulan
ujian/libur; total di ringkasan sama dengan jumlah baris.
