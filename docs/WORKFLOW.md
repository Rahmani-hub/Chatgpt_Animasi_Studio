# Alur Kerja Teknis

## Arsitektur

Paket ini memakai Remotion sebagai renderer video. Kode React menghasilkan komponen visual, sementara Remotion menghitung frame dan mengekspor MP4.

Pisahkan tanggung jawab menjadi tiga lapisan:

| Lapisan | Tanggung jawab | Contoh isi |
|---|---|---|
| Story | Waktu dan gerakan | posisi, rotasi, progres, urutan aksi |
| Shape | Bentuk objek | path SVG, bentuk wadah, karakter, properti |
| Style | Tampilan visual | palet, tekstur, filter, pencahayaan, gerak khas media |

Prinsip utama: satu cerita dapat memakai beberapa gaya. Story dan Shape digunakan ulang. Setiap gaya memiliki komponen render tersendiri.

## Prosedur membuat film pertama

1. Baca `src/catalog.ts`.
2. Pilih satu gaya dan baca komponen pada file yang dirujuk katalog.
3. Buat storyboard enam beat.
4. Buat shape file untuk semua objek.
5. Buat story file yang mengembalikan state untuk setiap frame.
6. Buat komponen gaya baru di `src/films/`.
7. Daftarkan komposisi di `src/films/index.ts`.
8. Jalankan `npm run check`.
9. Render frame pemeriksaan dan lihat hasilnya.
10. Render preview.
11. Perbaiki masalah.
12. Render final.

## Pola timeline standar

- 30 frame per detik.
- 150 frame untuk video 5 detik.
- Aktor masuk pada frame 0 sampai 24.
- Persiapan berlangsung pada frame 24 sampai 42.
- Aksi utama berlangsung pada frame 42 sampai 96.
- Hasil berkembang pada frame 44 sampai 100.
- Aktor keluar pada frame 96 sampai 126.
- Efek akhir muncul pada frame 104 sampai 150.

Pola ini cocok untuk satu aksi utama. Jika cerita memerlukan beberapa aksi, dialog, perubahan kamera, atau durasi lebih panjang, buat story file dengan timeline baru.

## Membuat versi gaya kedua

Jangan menggambar ulang cerita dari awal jika gerak dan objeknya sama.

1. Gunakan shape file yang sudah ada.
2. Gunakan story file yang sudah ada.
3. Baca komponen gaya baru dari `src/styles/`.
4. Buat komponen baru di `src/films/`.
5. Daftarkan ID baru.
6. Render frame dan preview.
7. Jangan menimpa versi pertama.

## Perintah

```bash
npm install
npm run list
npm run check
npm run render -- <film-id> --frames
npm run render -- <film-id>
npm run render -- <film-id> --final
```

Untuk melihat gaya bawaan, ganti `<film-id>` dengan nomor atau slug, misalnya `33` atau `ukiyo-e`.

## Quality control

Pada enam frame pemeriksaan, periksa:
- frame 0: panggung dan awal masuk;
- frame 20: aktor sedang masuk;
- frame 50: aksi utama sudah terbaca;
- frame 75: hasil aksi terlihat berkembang;
- frame 105: aktor mulai menyelesaikan aksi;
- frame 149: efek akhir terlihat.

Periksa juga preview secara utuh. Enam frame saja tidak cukup untuk menemukan semua masalah timing.
