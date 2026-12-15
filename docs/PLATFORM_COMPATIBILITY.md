# Kompatibilitas Platform

## ChatGPT dan GitHub

Paket ini menyediakan instruksi kerja untuk ChatGPT, bukan pemasangan otomatis seperti skill pada lingkungan coding agent tertentu.

Cara yang disarankan:
1. Unggah proyek ini ke repository GitHub.
2. Buat Project di ChatGPT.
3. Salin `docs/CHATGPT_PROJECT_INSTRUCTIONS.md` ke Project Instructions.
4. Isi URL repository dan branch utama pada instruksi tersebut.
5. Berikan URL repository kepada ChatGPT dan minta ChatGPT memeriksa file terbaru sebelum mengerjakan tugas.
6. Gunakan `docs/GITHUB_WORKFLOW.md` sebagai prosedur akses dan perubahan repository.

Repository publik dapat dibaca melalui akses GitHub atau penelusuran web yang tersedia. Repository privat memerlukan integrasi GitHub yang sudah terhubung dan memiliki izin, atau pengguna perlu mengunggah file terkait. URL privat saja tidak memberikan akses. Akses baca tidak otomatis mengizinkan commit atau push.

Jika ChatGPT tidak memiliki terminal atau lingkungan Node.js, ChatGPT tetap dapat menyiapkan dan mengedit source code. Pengguna perlu menjalankan render pada komputer.

## Komputer desktop

Target utama adalah Windows, macOS, dan Linux dengan Node.js 18 atau lebih baru. Jalankan `npm install` di root proyek, lalu gunakan perintah pada README.

## Android dan Acode

Acode dapat digunakan untuk membaca dan mengedit source code. Namun, Remotion menggunakan browser headless untuk render. Proses ini belum diverifikasi pada Android dan tidak dijamin berjalan hanya dengan Acode.

Jika pengguna bekerja dari Android saja, ChatGPT dapat menyiapkan file proyek ZIP. Proses render perlu dilakukan pada lingkungan Node.js yang kompatibel, misalnya komputer desktop atau lingkungan cloud yang memang menyediakan Node.js dan browser yang dibutuhkan.
