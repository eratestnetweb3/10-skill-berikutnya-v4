# 10 Skill AI Berikutnya (Batch 4) — Animasi 3D, Gambar Teknik & Video dengan Kode

Sepuluh skill AI berikutnya dari seri **Berbagi Skill AI** oleh eratestnet — batch ke-4. Semuanya soal bikin gambar dan video yang bergerak: film pendek bergaya sinema yang dibuat sepenuhnya dengan kode, video 3D yang menjelaskan cara kerja mesin, gambar teknik isometrik yang bisa dibedah per bagian, sampai bikin video dengan kode lewat Remotion. Semuanya bisa langsung kamu coba.

> Video pembahasannya: seri tutorial eratestnet "Berbagi Skill AI" (Episode 8, Episode 9, dan Episode 10 sebagian).

## Daftar skill

| No | Skill | Isinya | Satu contoh konkret |
|----|-------|--------|---------------------|
| 1 | `lemo-opuscar` | Mengarahkan dan memproduksi film pendek yang dibuat sepenuhnya dengan kode, dalam 99 gaya film dari library Lemo-Opuscar (misalnya cat minyak, cat air, Ukiyo-e, teardown produk) — untuk film, promo, explainer, dan dokumenter dari arsip nyata. | Film 30 detik gaya cat minyak, dibuat sepenuhnya dengan kode. |
| 2 | `3d-engineering-video` | Bikin video vertikal 3D pendek yang menjelaskan cara kerja mesin atau sistem teknik (kode Blender, narasi AI, caption kata per kata) dari naskah, topik, atau video referensi. | Video vertikal 3D yang menjelaskan cara kerja mesin. |
| 3 | `higgsfield-blender-render` | Merender animasi Blender (bpy, Cycles) di GPU sewaan Higgsfield sampai jadi video, lengkap dengan pemindaian frame, caption, encoding, cek warna dan audio, dan aturan kredit yang ketat. | Render animasi Blender di GPU sewaan sampai jadi video. |
| 4 | `motion-design` | Panduan desain gerak: prinsip animasi ala Disney, easing, transisi antarmuka, loading, dan ekspor file — supaya gerakan di layar terasa halus dan hidup. | Transisi tombol dan loading yang halus pakai prinsip Disney. |
| 5 | `anatomy` | Membangun gambar isometrik SVG interaktif yang sangat detail untuk menjelaskan ide teknis sebagai benda fisik nyata (mesin, alat ukur, loker, plotter) — banyak bagian kecil yang presisi, bayangan empat nada, dan gerakan yang tenang. | Gambar isometrik mesin kopi yang bisa dibedah per bagian. |
| 6 | `anatomy-reveal` | Membangun objek apa pun (produk, alat, furnitur, kendaraan, bahkan buah) sebagai gambar anatomi isometrik dari banyak bagian kecil, lalu mengubahnya jadi halaman bedah interaktif yang bisa diseret dan film reveal produk (MP4, 10 detik default). | Satu objek diurai jadi puluhan bagian kecil yang bisa diseret. |
| 7 | `hairline-adopt` | Mengubah SVG yang sudah ada (ikon, logo, ilustrasi) menjadi figur garis isometrik gaya Hairline yang merespons pointer, dibangun di atas engine @lucasmarkes/hairline. | Logo SVG diubah jadi figur garis isometrik Hairline. |
| 8 | `hairline-create` | Menggambar satu figur garis isometrik Hairline baru dari sebuah ide, yang merespons pointer, dan diserahkan sebagai satu file HTML mandiri tanpa perlu instalasi. | Minta figur baru, jadilah file HTML interaktif. |
| 9 | `remotion-create` | Membuat proyek video Remotion baru dari nol (scaffold) dalam semenit, lengkap dengan dependensi dan preview sebelum video dibangun. | Scaffold proyek video Remotion baru dalam semenit. |
| 10 | `remotion-studio` | Membuka dan memakai Remotion Studio untuk melihat preview video secara langsung, menguji perubahan, dan memeriksa hasil sebelum render. | Preview video langsung di Remotion Studio. |

## Cara pakai

1. Unduh atau clone repo ini.
2. Salin folder skill yang kamu butuhkan ke direktori skill AI-agent kamu (misalnya `~/.claude/skills/` untuk Claude Code).
3. Ikuti instruksi di `SKILL.md` masing-masing skill.

## Catatan penting — baca dulu sebelum pakai

Beberapa skill di sini **tidak bisa langsung jalan begitu saja** — ada yang butuh CLI, akun, atau kredit vendor. Baca `SKILL.md`-nya dulu sebelum dipakai:

- `lemo-opuscar` adalah plugin untuk Claude: instal lewat plugin, lalu jalankan `setup.sh deps` dari folder skill — butuh Node, FFmpeg, dan Python di komputer kamu. Beberapa gaya butuh image generator dari kamu, dan paket yang dibutuhkan tiap gaya diinstal ke folder proyek.
- `3d-engineering-video` butuh Blender (modul Python `bpy`), FFmpeg, Python 3.13, dan paket pillow + numpy (sekitar 1 GB). Jalankan selftest kit-nya sampai muncul `SELFTEST PASSED` sebelum mulai.
- `higgsfield-blender-render` merender di GPU sewaan Higgsfield — butuh akun dan kredit Higgsfield. Ikuti aturan kredit di `SKILL.md` supaya kredit tidak habis sia-sia.
- `motion-design` adalah panduan desain gerak; untuk ekspor file dalam format tertentu, skill ini menyarankan Creator MCP (sekali saja, kalau kamu memintanya).
- `anatomy` dan `anatomy-reveal` bekerja framework-free (TypeScript/JS yang menulis SVG dan HTML) dan juga di React/Next.js; `anatomy` memakai Node untuk build dan audit (`node build.mjs --audit`), `anatomy-reveal` mulai dari folder `template/` yang sudah jadi.
- `hairline-adopt` dan `hairline-create` memakai engine @lucasmarkes/hairline; hasil `hairline-create` adalah satu file HTML mandiri — tidak ada yang perlu diinstal untuk membukanya.
- `remotion-create` dan `remotion-studio` butuh Node.js dan Git terinstal; `create-video` menginstal dependensi proyek secara otomatis (`npm i` kalau ada error saat instalasi).

Harga dan syarat tiap vendor bisa berubah — yang tertulis di `SKILL.md` adalah acuan saat skill ini dikumpulkan.

## Seri Berbagi Skill AI

Repo ini bagian dari seri tutorial eratestnet yang membahas semua skill AI satu per satu.

- Batch sebelumnya (10 skill, Episode 6–7): [10-skill-berikutnya-v3](https://github.com/eratestnetweb3/10-skill-berikutnya-v3)
- Batch ke-2 (10 skill, Episode 4–5): [10-skill-berikutnya-v2](https://github.com/eratestnetweb3/10-skill-berikutnya-v2)
- Batch pertama (10 skill, Episode 1–3): [10-Skill-Ai-new](https://github.com/eratestnetweb3/10-Skill-Ai-new)
- Semua 57 skill bisa dicari di [Ruang Tool AI](https://muse.ai/s/ruang-tool-ai-zxd6xrth5xj637/hhDjW_1LWFsfHUH4QC_qal643KIGAbIbRTKQAAfKJ14)

## Catatan

Skill-skill di sini dikumpulkan dari berbagai sumber (termasuk Lemo-Opuscar, Higgsfield, Remotion, dan kontributor komunitas) untuk dipakai bersama AI-agent. Periksa lisensi masing-masing skill sebelum dipakai untuk keperluan komersial.

## File yang tidak ikut ter-upload

12 file contoh/demo berupa biner (9 PDF contoh di `anatomy/examples/` dan 3 file demo di `anatomy-reveal/demo/` — 2 PNG + 1 MP4) tidak ikut ter-upload karena batasan teknis pengunggah (hanya file teks). Isi skill-nya lengkap; yang ketinggalan hanya file contoh visual tersebut.
