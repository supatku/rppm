# TP dan ATP

Sumber: `lib/features/admin_docs/constants/doc_prompts/tp_prompt.dart`,
`atp_prompt.dart`, `analisis_cp_prompt.dart`, `kktp_prompt.dart` (devsupat/RPMAI).

## Dokumen TP

Struktur: judul + tahun ajaran; 1. Identitas dokumen (sekolah, mapel, kelas/fase, semester);
2. Capaian Pembelajaran (tabel Elemen | Deskripsi CP, verbatim dari data resmi);
3. Tujuan Pembelajaran (tabel No | Tujuan Pembelajaran | Dimensi Profil Lulusan, 5-7 baris);
4. Alur Tujuan Pembelajaran ringkas (Urutan | TP | Estimasi Waktu).

Aturan TP: spesifik, terukur, selaras CP; format "Murid mampu ..."; satu TP satu kemampuan
yang bisa diamati/dinilai; turunkan dari kata kerja dan lingkup CP per elemen, jangan menambah
lingkup di luar CP. KKTP menyertai TP: kriteria terukur ("Murid dapat ... sebanyak minimal
... dengan tepat"), bukan pengulangan TP.

## Dokumen ATP

Struktur: identitas (termasuk Total JP); CP verbatim (Elemen | Deskripsi CP);
tabel ATP (No | Tujuan Pembelajaran | Estimasi Waktu (JP) | Dimensi Profil), 8-12 baris;
tabel Dimensi Profil Lulusan (Dimensi | Deskripsi Pengembangan, 2-3 baris relevan); pengesahan.

Aturan ATP: urutan logis dari prasyarat ke capaian akhir fase, bukan urutan bab buku semata;
estimasi JP per baris realistis (contoh pola aplikasi 2-4 JP) dan totalnya dijumlahkan dari
baris, lalu dicocokkan dengan total JP semester/tahun ketetapan sekolah. Bunyi TP di ATP sama
persis dengan dokumen TP. Penomoran ATP konsisten (mis. 5.1.1-5.1.18 semester 1) bila sekolah
memakai kode; jangan mengganti sistem kode di tengah dokumen.

## Pemeriksaan

CP verbatim terverifikasi; semua elemen CP tercakup TP; tidak ada TP tanpa induk elemen CP;
jumlah JP ATP = total yang dinyatakan; dimensi terhubung aktivitas nyata.
