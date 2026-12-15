# Alur Kerja GitHub untuk ChatGPT Animation Studio

Dokumen ini menetapkan cara ChatGPT membaca dan bekerja dengan repository GitHub proyek ini.

## 1. Tetapkan repository sebagai sumber kebenaran

- Gunakan repository GitHub yang URL-nya diberikan pengguna atau dicantumkan dalam Project Instructions.
- Catat branch utama yang digunakan, biasanya `main`.
- Anggap isi repository pada branch tersebut sebagai sumber kebenaran terbaru.
- Jangan menganggap salinan ZIP atau konteks percakapan lama lebih baru daripada repository.

## 2. Urutan pemeriksaan sebelum mengerjakan tugas

Saat pengguna meminta melanjutkan, memeriksa, atau mengubah proyek:

1. Buka repository dan pastikan nama repository serta branch sesuai.
2. Baca `README.md` dan `SKILL.md`.
3. Baca `docs/CHATGPT_PROJECT_INSTRUCTIONS.md` dan dokumen teknis yang relevan.
4. Baca `src/catalog.ts` untuk daftar gaya resmi.
5. Baca file implementasi gaya dan helper yang terkait dengan tugas.
6. Jika tugas berkaitan dengan film yang sudah dibuat, baca `src/films/index.ts` dan file film terkait.
7. Periksa struktur folder dan isi file sebelum menentukan perubahan.

Jangan membaca seluruh repository jika tugas hanya menyentuh beberapa file. Ambil file yang relevan, lalu perluas pemeriksaan jika dependensi atau import mengharuskannya.

## 3. Cara mengakses repository

### Repository publik

- Gunakan akses GitHub atau penelusuran web untuk membuka halaman repository dan file yang diperlukan.
- Pastikan URL mengarah ke repository dan branch yang benar.
- Jika tampilan file GitHub tidak dapat dibaca, coba URL file mentah (`raw.githubusercontent.com`) atau metode GitHub lain yang tersedia.

### Repository privat

- URL saja tidak memberikan akses ke repository privat.
- Pengguna harus menghubungkan GitHub melalui integrasi yang tersedia dan memberikan izin yang diperlukan, atau mengunggah file terkait ke percakapan/Project.
- Jika akses belum tersedia, jelaskan keterbatasannya. Jangan mengklaim telah membaca file privat.

## 4. Aturan perubahan file

- Baca versi terbaru file sebelum mengubahnya.
- Jangan menimpa pekerjaan terbaru yang ada di GitHub dengan salinan lama dari ZIP.
- Pertahankan struktur, penamaan, gaya kode, dan file yang tidak terkait.
- Jangan mengubah 39 gaya bawaan kecuali pengguna secara eksplisit meminta perubahan pada katalog atau gaya bawaan.
- Untuk film baru, tambahkan file di `src/films/` dan daftarkan di `src/films/index.ts`.
- Setelah perubahan, tampilkan daftar file baru, file yang diubah, alasan perubahan, dan pemeriksaan yang sudah dilakukan.

## 5. Mengirim perubahan ke GitHub

- Jangan mengklaim sudah melakukan commit atau push jika tindakan tersebut belum berhasil.
- Jika integrasi GitHub yang terhubung mendukung penulisan repository, gunakan hanya setelah pengguna meminta atau menyetujui tindakan tersebut.
- Jika tidak ada akses tulis, berikan file hasil perubahan atau ZIP delta yang hanya berisi file baru dan file yang diperbarui. Sertakan path tujuan setiap file.
- Jangan pernah meminta pengguna menaruh token atau password GitHub di chat.

## 6. Ketika akses gagal atau hasil tidak lengkap

- Sebutkan file atau folder yang tidak dapat dibaca.
- Minta pengguna mengunggah hanya file yang diperlukan, atau mengaktifkan akses GitHub yang sesuai.
- Bedakan fakta yang telah diverifikasi dari dugaan atau rekomendasi.
- Jangan menebak isi file berdasarkan nama file, commit lama, atau jawaban terdahulu.
