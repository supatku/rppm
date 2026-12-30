# Install Skill Perangkat Pembelajaran

Author: Ahmad Saoghi

Isi paket: SKILL.md (aturan inti) + references/ (tp-atp, prota-prosem, rpm, komik,
video-pembelajaran). Prinsip yang tidak boleh hilang di platform mana pun: CP disalin
verbatim dari sumber resmi BSKAP dan tidak pernah dikarang/diparafrase; rantai
CP-TP-ATP-Prota-Prosem-RPM konsisten; jumlah JP dijumlahkan dan dicocokkan antar dokumen.

## Muse (Muse / Muse app)

- Muse: salin folder ini ke direktori skills proyek atau personal
  (mis. .claude/skills/perangkat-pembelajaran/ di repo, atau ~/.claude/skills/).
  SKILL.md dengan frontmatter name+description sudah sesuai format Agent Skills;
  references/ dibaca saat dibutuhkan.
- Muse app (claude.ai): Settings -> Capabilities -> Skills -> Upload skill, unggah
  perangkat-pembelajaran-skill.zip. Bila menu Skills tidak tersedia di akun/plan Anda,
  pakai cara ChatGPT di bawah: tempel isi SKILL.md sebagai instruksi project.

## ChatGPT

- Custom GPT: Create GPT -> Configure -> Instructions: tempel isi SKILL.md.
  Knowledge: unggah file-file references/*.md. Aktifkan Code Interpreter bila ingin
  ChatGPT menjumlahkan JP dan membuat file dokumen.
- Tanpa Custom GPT: buat Project, tempel SKILL.md di project instructions, unggah
  references/*.md sebagai file project. Atau tempel SKILL.md di awal chat untuk sekali pakai.

## Gemini

- Gem: Gemini -> Gems -> New Gem -> Instructions: tempel isi SKILL.md; tambahkan
  references/*.md sebagai knowledge/files bila tersedia di akun Anda.
- Tanpa Gem: tempel SKILL.md sebagai instruksi di awal chat, lalu lampirkan file
  reference yang relevan (mis. rpm.md) saat meminta dokumen itu.

## Muse

Sudah terpasang sebagai custom skill di ~/workspace/custom-skills/perangkat-pembelajaran/.
Muse membaca SKILL.md saat tugas perangkat pembelajaran muncul dan membuka references/
sesuai jenis dokumen. Zip yang sama bisa diberikan ke agent lain.

## Catatan

Skill ini tidak membawa teks CP. Guru/agent harus mengambil CP verbatim dari dokumen resmi
BSKAP (046/H/KR/2025 atau penggantinya) atau dari teks yang diberikan guru. Agent yang
tidak bisa memverifikasi CP wajib berhenti dan memintanya, bukan mengarang.
