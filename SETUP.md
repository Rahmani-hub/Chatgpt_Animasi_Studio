# Panduan Setup ChatGPT Animation Studio

## 1. Hubungkan proyek GitHub dengan ChatGPT

1. Unggah folder proyek ini ke repository GitHub.
2. Pastikan repository memiliki `README.md`, `SKILL.md`, `src/`, `docs/`, dan `media/`.
3. Buat Project baru di ChatGPT.
4. Buka `docs/CHATGPT_PROJECT_INSTRUCTIONS.md`.
5. Salin seluruh isinya ke Project Instructions.
6. Ganti placeholder URL repository dengan URL GitHub yang benar dan pastikan nama branch utama sesuai.
7. Berikan URL repository kepada ChatGPT dan minta ChatGPT memeriksa file terbaru sebelum mengerjakan tugas.

Repository publik dapat dibaca melalui akses GitHub atau penelusuran web yang tersedia. Repository privat memerlukan integrasi GitHub yang sudah terhubung dan memiliki izin, atau unggah file terkait ke Project. URL privat saja tidak memberikan akses.

File `SKILL.md` adalah pedoman lengkap. File Project Instructions merupakan versi ringkas untuk dipasang pada Project ChatGPT. Lihat `docs/GITHUB_WORKFLOW.md` untuk aturan membaca, mengubah, dan mengirim perubahan ke repository.

## 2. Siapkan renderer pada komputer

Instal Node.js versi 18 atau lebih baru dari situs resmi Node.js. Buka terminal baru dan periksa:

```bash
node -v
npm -v
```

Masuk ke folder proyek, lalu jalankan:

```bash
npm install
npm run list
```

Jika daftar gaya tampil, dependensi proyek dapat dipanggil.

## 3. Buat preview

Contoh gaya Ukiyo-e:

```bash
npm run render -- 33
```

Preview akan disimpan di `out/`.

## 4. Periksa frame

```bash
npm run render -- 33 --frames
```

Enam frame pemeriksaan akan disimpan di folder `out/33-ukiyo-e_frames/`. Jika FFmpeg tersedia, skrip juga membuat contact sheet.

## 5. Render final

```bash
npm run render -- 33 --final
```

File final disimpan di `out/33-ukiyo-e.mp4`.

## 6. Membuat film dari cerita sendiri

Minta ChatGPT membuat storyboard dan file film baru. Setelah file masuk ke proyek, jalankan:

```bash
npm run check
npm run render -- <film-id> --frames
npm run render -- <film-id>
npm run render -- <film-id> --final
```

Pastikan ID yang digunakan sama dengan ID pada `src/films/index.ts`.
