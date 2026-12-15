# ChatGPT Animation Studio

Paket ini mengadaptasi proyek **Animation Styles** menjadi paket kerja yang dapat digunakan bersama ChatGPT. Isinya mencakup 39 gaya animasi, source code Remotion, preview MP4, thumbnail WebP, dan instruksi khusus ChatGPT.

## Apa yang tersedia

- 39 gaya animasi yang sudah dibuat dengan kode.
- Mesin animasi berbasis React dan Remotion.
- Template untuk membuat cerita baru dan menerapkannya ke gaya visual pilihan.
- Pemisahan Story, Shape, dan Style agar cerita yang sama dapat dibuat dalam beberapa gaya.
- Panduan ChatGPT melalui `SKILL.md`.
- Instruksi ringkas untuk ChatGPT Project melalui `docs/CHATGPT_PROJECT_INSTRUCTIONS.md`.
- Katalog gaya dan pustaka prompt.

## Hal penting tentang ChatGPT dan GitHub

Paket ini **bukan plugin yang otomatis terpasang di ChatGPT**. File `SKILL.md` adalah panduan kerja. Untuk menggunakannya secara berulang dengan GitHub sebagai sumber kebenaran:

1. Unggah repository ini ke GitHub.
2. Buat Project baru di ChatGPT, misalnya `Animation Studio`.
3. Salin isi `docs/CHATGPT_PROJECT_INSTRUCTIONS.md` ke bagian Project Instructions.
4. Ganti placeholder URL GitHub di instruksi tersebut dengan URL repository dan branch yang benar.
5. Berikan URL repository kepada ChatGPT di dalam Project. Minta ChatGPT membaca `README.md`, `SKILL.md`, `src/catalog.ts`, dan file terkait sebelum mengerjakan perubahan.
6. Mulai dengan permintaan seperti: `Baca repository GitHub Animation Studio terlebih dahulu. Buat video animasi 5 detik tentang tanaman yang tumbuh setelah disiram, gunakan gaya Watercolour.`

Untuk repository publik, ChatGPT dapat membacanya melalui akses GitHub atau penelusuran web yang tersedia. Untuk repository privat, pengguna harus menghubungkan GitHub melalui integrasi yang memiliki izin akses, atau mengunggah file yang diperlukan. URL repository privat saja tidak memberikan akses.

ChatGPT dapat merancang cerita, menulis dan mengubah source code, serta menyiapkan ZIP jika alat file tersedia. Namun, MP4 hanya dapat dihasilkan jika tersedia lingkungan yang dapat menjalankan Node.js dan Remotion. Akses baca ke GitHub juga tidak otomatis memberi ChatGPT izin untuk melakukan commit atau push. Jika akses tulis tidak tersedia, ChatGPT harus memberikan file perubahan atau ZIP delta untuk diunggah pengguna.

Lihat `docs/GITHUB_WORKFLOW.md` untuk aturan pemeriksaan dan perubahan repository.

## Persyaratan render

- Node.js 18 atau lebih baru.
- npm.
- Internet saat proses awal untuk mengunduh browser headless dan font.
- Ruang kosong yang cukup untuk dependensi dan hasil render.

Windows, macOS, dan Linux menjadi target utama. Acode di Android dapat dipakai untuk mengedit file, tetapi proses render Remotion di Android belum diverifikasi dan tidak dijamin berjalan.

## Menjalankan proyek

Buka terminal pada folder proyek ini.

```bash
npm install
npm run list
```

Contoh render gaya bawaan:

```bash
npm run render -- 33
npm run render -- 33 --frames
npm run render -- 33 --final
```

Contoh gaya:
- `33` atau `ukiyo-e`
- `02` atau `chalkboard`
- `64` atau `pixel-art-rpg`
- `11` atau `watercolour`

Hasil render disimpan di folder `out/`.

## Membuat film baru

1. Tentukan satu ide cerita dan satu gaya.
2. Susun storyboard enam beat.
3. Buat file bentuk objek di `src/films/`.
4. Buat file timeline cerita di `src/films/`.
5. Salin atau adaptasikan komponen gaya ke file film baru.
6. Daftarkan komposisi di `src/films/index.ts`.
7. Jalankan pemeriksaan, render frame, preview, lalu final.

Gunakan `SKILL.md` untuk aturan lengkap. Gunakan `docs/WORKFLOW.md` untuk urutan kerja teknis.

## Perintah penting

| Kebutuhan | Perintah |
|---|---|
| Menampilkan semua gaya | `npm run list` |
| Preview gaya | `npm run render -- 33` |
| Memeriksa enam frame | `npm run render -- 33 --frames` |
| Render kualitas final | `npm run render -- 33 --final` |
| Memeriksa TypeScript | `npm run check` |
| Membuka Remotion Studio | `npm run studio` |

## Batasan

- Video bawaan tidak memiliki musik atau suara.
- Gaya 3D-look adalah simulasi visual berbasis kode, bukan model 3D realistis.
- Render MP4 membutuhkan Node.js dan Remotion.
- ChatGPT tidak boleh mengklaim MP4 sudah selesai jika proses render belum benar-benar berhasil.
- ImageGen dapat digunakan untuk aset gambar diam jika pengguna memintanya. ImageGen tidak menggantikan mesin render video Remotion.

## Lisensi dan atribusi

Source code dan gaya visual dalam paket ini berasal dari proyek **Animation Styles** karya Deenu Khan, yang didistribusikan dengan lisensi MIT. Lisensi asli tetap disertakan di `LICENSE`. Lihat `docs/UPSTREAM_ATTRIBUTION.md` untuk keterangan adaptasi.
