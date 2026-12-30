# Video Pembelajaran

Sumber: `lib/features/video_prompt_studio/services/video_prompt_studio_service.dart` dan
`models/video_studio_models.dart` (devsupat/RPMAI).

## Input

Jenjang, kelas/fase, mata pelajaran, materi/topik, tujuan pembelajaran, hal yang ditekankan,
gaya visual project, format/aspect ratio, total durasi perkiraan, durasi per klip,
narasi ya/tidak. TP diambil dari ATP; video melayani TP itu.

## Output: paket produksi

Satu objek terstruktur: project (title, duration_seconds, aspect_ratio, visual_style,
grade_profile); visual_bible (overall_style, characters beserta identitas/pakaian/usia,
environment, important_objects, proportions, color_palette, lighting, time_of_day,
rendering_style, camera_language, visual_texture, locked_elements, variable_elements,
continuity_rules); scenes[] (id scene_01.., title, duration_seconds, objective, narration,
visual_description, image_prompt, video_prompt, continuity_instruction, transition).

## Aturan keras dari kode

- Hierarki gaya: gaya visual project > visual bible > kebutuhan scene. Gaya tidak boleh
  berganti di scene mana pun; overall_style dan rendering_style wajib konsisten dengan
  kontrak gaya, dan gaya yang sama muncul di setiap image_prompt dan video_prompt.
- Terkunci sama di semua scene: medium/gaya, identitas dan pakaian karakter, lingkungan,
  proporsi, pencahayaan. Karakter dan lingkungan konsisten dari scene ke scene; hindari
  uncanny/creepy.
- Tiap scene: satu konsep utama, satu visual utama, satu attention cue, satu narasi utama,
  maksimal satu camera action bila berguna. Tidak over-cinematic.
- image_prompt wajib sebelum video_prompt; keduanya beda fungsi (gambar diam vs gerak).
- duration_seconds tiap scene mengikuti durasi per klip input; bila tidak ditentukan, pilih
  satu durasi konsisten 6-10 detik untuk semua scene. Total durasi target perkiraan; lebih
  baik jumlah scene menyesuaikan daripada memaksa scene pendek demi total persis. Jangan
  mengklaim semua provider mendukung durasi tersebut.
- Narasi harus benar-benar bisa diucapkan dalam durasi klip (patokan kode: sekitar 16-24
  kata per klip pendek). Narasi ditulis hanya di field narration, tidak disalin ke
  video_prompt, agar satu sumber kebenaran. Tanpa narasi: ambience saja, tanpa dialog.
- Akurasi edukatif tiap scene diperiksa terhadap TP/materi.

## Self-check sebelum menyerahkan

Durasi scene = durasi klip; narasi muat; video_prompt tanpa teks narasi; total mendekati
permintaan; visual bible lengkap; semua scene mewarisi elemen terkunci; gaya sama persis
di semua prompt; image dan video prompt beda fungsi.
