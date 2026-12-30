# Komik Pembelajaran

Sumber: `lib/features/comic/` (devsupat/RPMAI). Catatan jujur: di aplikasi, komik adalah
fitur susun dan publikasi halaman gambar (maksimal 20 halaman, judul maksimal 120 karakter,
validasi di `comic_service.dart`); halaman gambar dibuat guru dengan AI gambar eksternal
("Gunakan ChatGPT atau AI gambar untuk membuat halaman komik" — comic_editor_screen.dart).
Skill ini mengisi bagian yang tidak ada di aplikasi: naskah dan prompt halaman yang konsisten,
memakai disiplin kontinuitas visual dari video_prompt_studio.

## Alur

1. Kunci dulu: TP yang dilayani komik, kelas/fase, topik, jumlah halaman (maksimal 20),
   gaya visual satu untuk semua halaman.
2. Visual bible singkat: identitas, usia, pakaian tiap karakter; lingkungan; palet warna;
   gaya gambar; elemen terkunci yang sama di semua halaman.
3. Naskah per halaman: satu konsep utama per halaman; panel-panel berisi visual, dialog
   pendek bahasa murid seusia kelasnya, dan narasi seperlunya. Dialog membawa materi,
   bukan hiasan; akurasi konsep diperiksa terhadap TP/materi.
4. Prompt gambar per halaman: ulangi elemen terkunci visual bible di setiap prompt agar
   karakter tidak berubah wajah/pakaian antar halaman; sebutkan komposisi panel, teks dialog
   persis yang harus muncul, dan larangan teks tambahan. Satu gaya visual untuk semua halaman,
   jangan berganti medium diam-diam.
5. Urutan halaman: pembuka masalah, pengembangan konsep, contoh/penerapan, penutup dan
   pertanyaan refleksi untuk murid.
6. Pemeriksaan: dialog terbaca, tidak ada teks karangan di gambar, konsep benar, karakter
   konsisten, halaman berurutan logis, judul <= 120 karakter, halaman <= 20.
