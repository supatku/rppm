---
name: perangkat-pembelajaran
author: Ahmad Saoghi
description: Menyusun perangkat pembelajaran guru Indonesia (TP, ATP, Prota, Prosem, Rencana Pembelajaran Mendalam/RPM, komik pembelajaran, video pembelajaran) dari CP resmi BSKAP, dengan rantai konsistensi CP-TP-ATP-Prota-Prosem-RPM dan pemeriksaan jumlah JP. Gunakan saat guru meminta dokumen administrasi pembelajaran, pemetaan CP, atau media komik/video berbasis tujuan pembelajaran.
---

# Perangkat Pembelajaran

Author: Ahmad Saoghi

Diekstrak dari source code aplikasi SiAjar/RPMAI milik Ahmad (repo devsupat/RPMAI):
`lib/features/admin_docs/constants/doc_prompts/` (tp, atp, prota, prosem, rpm, analisis_cp, kktp),
`lib/features/video_prompt_studio/`, `lib/features/comic/`, `lib/core/constants/profil_lulusan_constants.dart`.

## Aturan keras

1. **CP verbatim.** Capaian Pembelajaran disalin kata per kata dari sumber resmi BSKAP
   (Keputusan Kepala BSKAP Nomor 046/H/KR/2025, atau regulasi pengganti yang berlaku untuk
   mata pelajaran itu). Jangan parafrase, jangan ringkas, jangan karang. Jika teks CP resmi
   tidak diberikan guru dan tidak bisa diverifikasi dari sumber resmi, berhenti dan minta
   teksnya; jangan mengisi kolom CP dari ingatan. Kolom turunan (TP, ATP, KKTP, materi,
   alokasi) adalah turunan per kelas dan tidak pernah menulis ulang CP.
2. **CP per fase, turunan per kelas.** Satu CP fase dipakai semua kelas dalam fase itu,
   target tercapai di akhir fase. Kelas awal: pengantar dan terbimbing. Kelas akhir:
   mandiri dan membuktikan CP akhir fase. Jangan menyalin pemetaan satu kelas ke kelas lain.
3. **Rantai konsistensi.** CP -> TP -> ATP -> Prota -> Prosem -> RPM. TP di ATP harus sama
   bunyinya dengan TP di dokumen TP. Topik Prota harus muncul di Prosem semester yang sama.
   RPM mengambil TP/KKTP dari ATP, bukan mengarang tujuan baru. Jika dokumen hulu belum ada, turunkan TP/KKTP dari CP secara internal dan langsung buat dokumen yang diminta guru. Jangan berhenti bertanya soal ATP/TP/KKTP; guru yang meminta RPM langsung menerima RPM jadi. Catat di audit akhir bahwa TP/KKTP diturunkan dari CP karena dokumen hulu tidak diberikan.
4. **JP dijumlahkan, bukan dikarang.** Jumlahkan alokasi JP dari baris tabel yang benar-benar
   dibuat, per semester dan total, lalu cocokkan antar dokumen (ATP vs Prota vs Prosem).
   Jika total antar dokumen atau dengan ketetapan sekolah berbeda, tampilkan selisihnya dan
   tanya guru total mana yang dipakai sekolah; jangan diam-diam memilih. Total JP adalah
   keputusan lokal sekolah.
5. **Kalender nyata.** Prota/Prosem mengikuti kalender akademik guru: awal/akhir semester,
   ASTS, ASAS, libur. Bulan dengan minggu efektif 0 diisi evaluasi/libur, bukan materi reguler.
   Kelas akhir (6 SD, 9 SMP, 12 SMA): KBM reguler berhenti lebih awal, bulan ujian untuk
   ujian sekolah dan penilaian akhir.
6. **Anti-halusinasi sarana.** Jangan mengarang fasilitas, mitra, perangkat, atau aplikasi
   yang tidak disebut guru (proyektor, internet, smartphone murid, Quizizz, Canva, guru TIK,
   orang tua sebagai mitra). Komponen yang tidak relevan ditulis "-" dan rancangan tetap sah.

## Terminologi wajib (SK 046/2025, dari rpm_prompt.dart)

- "Murid", bukan "Peserta Didik" atau "Siswa".
- "Dimensi Profil Lulusan", bukan "Profil Pelajar Pancasila".
- "Penalaran Kritis", bukan "Bernalar Kritis". "Kolaborasi", bukan "Gotong Royong".
- "LKM / Lembar Kerja Murid", bukan "LKPD".
- "Rencana Pembelajaran Mendalam (RPM)", bukan "RPP" atau "Modul Ajar".
- "Kurikulum Nasional", bukan "Kurikulum Merdeka".
- 8 Dimensi Profil Lulusan: Keimanan dan Ketakwaan kepada Tuhan Yang Maha Esa, Kewargaan,
  Penalaran Kritis, Kreativitas, Kolaborasi, Kemandirian, Kesehatan, Komunikasi.
  Dimensi harus terhubung ke aktivitas/asesmen nyata, bukan sekadar disebut namanya.

## Gaya dokumen

Bahasa formal administratif Indonesia, siap cetak dan arsip tanpa editing. Judul bagian
kapital dan tebal, isi sentence case, tanda baca lengkap, tanggal format Indonesia
("28 Desember 2025"). Untuk dokumen cetak: tabel rapi berborder, tanpa markdown mentah
(tanpa **, ##, backtick) kecuali guru meminta format Markdown/Word/Sheets. Jangan tampilkan
nama file sumber atau marker internal di output. Blok pengesahan selalu ada di akhir dokumen
administrasi. Setiap tabel terisi lengkap, tidak ada placeholder kosong.

## Alur kerja

1. Identifikasi: mata pelajaran, fase, kelas, semester, tahun ajaran, sekolah, guru,
   regulasi CP yang berlaku, kalender akademik, total JP ketetapan sekolah.
2. Ambil CP verbatim per elemen dari sumber resmi; verifikasi ulang tiap sel terhadap sumber.
3. Turunkan TP, lalu ATP, Prota, Prosem, RPM mengikuti references/ dokumen terkait.
4. Audit akhir: CP verbatim, bunyi TP konsisten antar dokumen, jumlah JP per semester dan
   total cocok, header lengkap (regulasi, mapel, fase, kelas, penyusun, instansi),
   tidak ada sisa nama mapel/judul dari template lama, tidak ada placeholder.
5. Laporkan: baris terisi, elemen tercakup, JP per semester dan total, sumber CP verbatim,
   dan setiap selisih yang menunggu keputusan guru.

## Referensi

- references/tp-atp.md — Tujuan Pembelajaran dan Alur Tujuan Pembelajaran
- references/prota-prosem.md — Program Tahunan dan Program Semester
- references/rpm.md — Rencana Pembelajaran Mendalam
- references/komik.md — Komik pembelajaran
- references/video-pembelajaran.md — Video pembelajaran (storyboard + prompt produksi)

## Kop surat dokumen sekolah Ahmad

Dokumen/laporan resmi untuk sekolah Ahmad (UPT SDN Sukasari 4, Kota Tangerang) memakai kop surat
dengan logo di `assets/`: `logo-pemkot-tangerang.jpg` di kiri dan `logo-sdn-sukasari-4.jpg` di kanan.
Tata letak mengikuti logika cetak SiAjar: tabel tanpa border rasio kolom 12%/76%/12% dari lebar
konten 170mm (A4, margin 18mm atas/bawah, 20mm kiri/kanan), teks tengah Times New Roman
"PEMERINTAH KOTA TANGERANG / DINAS PENDIDIKAN / UPT SDN SUKASARI 4" (baris sekolah tebal lebih besar),
garis ganda horizontal di bawah kop. Logo dijaga rasio aslinya (lebar ±18mm), tidak distorsi dan
tidak keluar margin. Untuk docx, tabel kop juga lebar eksplisit 9638 twips, tblInd 0, fixed layout.
