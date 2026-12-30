# RPM — Rencana Pembelajaran Mendalam

Sumber: `lib/features/admin_docs/constants/doc_prompts/rpm_prompt.dart` (devsupat/RPMAI).

## Struktur wajib

- Cover: identitas lengkap + model pembelajaran.
- Bagian I: Identitas RPM dan Dimensi Profil Lulusan.
- Bagian II: Tujuan Pembelajaran (4 item, format "Murid mampu ...") dan KKTP (4 item terukur).
  TP/KKTP diambil dari ATP, bukan tujuan baru.
- Bagian III: Kerangka Pembelajaran, tepat 4 baris dengan label persis dan urutan ini:
  A. Praktik Pedagogis; B. Kemitraan Pembelajaran; C. Lingkungan Pembelajaran;
  D. Pemanfaatan Teknologi Digital. Dilarang mengganti baris dengan "Media Pembelajaran"
  atau "LKM"; keduanya boleh disebut sebagai isi baris A atau D, tidak pernah sebagai nama baris.
- Bagian IV: Materi Pembelajaran (4 sub-bagian).
- Bagian V: Langkah-langkah per pertemuan. Setiap pertemuan: Pendahuluan, tiga Pengalaman
  Belajar (Memahami -> Mengaplikasikan -> Merefleksikan), Penutup, dengan alokasi menit.
- Bagian VI: Media dan Sumber Belajar Digital dengan URL konkret yang benar-benar ada;
  jangan mengarang URL. Tanpa info sarana dari guru, jangan mengarang media digital.
- Lampiran asesmen: 3 jalur penilaian + rubrik 4 poin. Refleksi diri murid: 3 pertanyaan
  terstruktur di jurnal belajar.

## Prinsip dan model

- Berkesadaran (mindful): Pendahuluan, Refleksi, Penutup.
- Bermakna (meaningful): semua Pengalaman Belajar.
- Menggembirakan (joyful): Pengalaman Belajar 1 dan 2.
- Model PBL atau PjBL, dipilih sesuai tujuan dan materi; tiap Pengalaman Belajar mencantumkan
  label sintaks persis: PBL = Orientasi Masalah; Mengorganisasi Murid & Membimbing
  Penyelidikan; Mengembangkan & Menyajikan serta Menganalisis & Mengevaluasi.
  PjBL = Penentuan Proyek; Perancangan Langkah, Penyusunan Jadwal & Penyelesaian Proyek;
  Presentasi Proyek. Guru fasilitator, murid aktif; jangan mendaftar model tanpa kaitan aktivitas.

## Anti-halusinasi

Tanpa data guru, jangan asumsikan proyektor/PID, komputer, internet, smartphone murid,
aplikasi tertentu, guru mitra, atau orang tua mitra. Kemitraan dan Pemanfaatan Teknologi
Digital yang tidak relevan/tidak ada datanya ditulis tepat satu karakter "-"; RPM tetap sah.
Dimensi Profil Lulusan terhubung ke aktivitas/asesmen nyata, bukan sekadar disebut.

## Logika cetak/ekspor (dari SiAjar RPMAI, lib/core/services/pdf_service.dart)

- SiAjar merender HTML ke PDF (flutter_html_to_pdf) dan Word .doc dari HTML yang sama.
- @page A4 portrait, margin 18mm atas/bawah, 20mm kiri/kanan. Lebar konten 170mm.
- Font Arial, body 12pt line-height 1.6, tabel 11pt, h1 17pt, h2 14pt, h3 12.5pt.
- Tabel: width 100%, border-collapse, table-layout fixed, border 1px #444,
  header background #f0f4ff, th padding 7px 9px, td padding 6px 9px, overflow-wrap anywhere,
  tr page-break-inside avoid.
- Tabel identitas (identity_table.dart): dua kolom 35%/65%, header #d0e8ff,
  label background #f0f0f0, padding 6px 10px.
- Kop surat: tabel layout tanpa border 12%/76%/12%, Times New Roman, garis bawah 2.5px.
- Tabel sumber belajar Word dipaksa width 100% + fixed + kolom 20/30/50 (_prepareWordHtml).
- Untuk docx: WAJIB tblW eksplisit 9638 twips (170mm), tblInd 0, tblLayout fixed,
  tcW tiap sel sesuai rasio, gridCol sama. tblW=0/auto membuat Word mobile menggeser
  tabel keluar margin kiri (bug RPM Variabel dan Data, 30 Des 2026).
