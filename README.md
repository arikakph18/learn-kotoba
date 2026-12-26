# Kotoba Journey

## Menjalankan di laptop
1. Ekstrak ZIP.
2. Buka folder dengan VS Code.
3. Jalankan menggunakan ekstensi Live Server (disarankan), atau server lokal lain.
4. Buka URL localhost yang diberikan.

PWA/service worker membutuhkan localhost atau HTTPS. Jangan hanya double-click index.html jika ingin mencoba instalasi/offline.

## Install di Android
1. Upload folder ini ke hosting HTTPS (misalnya GitHub Pages, Netlify, atau Vercel).
2. Buka URL website melalui Chrome Android.
3. Pilih menu browser > Install app / Add to Home screen.

## Fitur versi awal
- 10 contoh kotoba sesi pagi dan 10 sesi malam.
- Kanji, kana, romaji, arti Indonesia dan English.
- Contoh kalimat tiga bahasa.
- Penanda sudah/belum hafal.
- Night Quiz dari kosakata hari ini.
- Review, level filter, latihan tulis kanji pada canvas.
- Penyimpanan progres lokal di browser (localStorage).
- PWA cache dasar untuk akses offline setelah dibuka online.

## Batasan penting
- Data belum tersinkron antar perangkat. Firebase/login belum dipasang.
- Data kosakata yang disertakan hanya 20 contoh awal, bukan 20 kata baru otomatis setiap tanggal. Pengembangan berikutnya perlu database kosakata lebih besar dan mekanisme rotasi harian.
- Daftar level N5-N2 adalah contoh belajar, bukan daftar resmi lengkap JLPT.
- Konten Minna no Nihongo harus dimasukkan berdasarkan daftar kosakata/bab dari buku yang kamu gunakan; aplikasi ini tidak menyalin isi buku.
- Latihan kanji menerima goresan jari/mouse, tetapi belum mengoreksi urutan stroke secara otomatis.
- Audio menggunakan Japanese speech synthesis dari browser jika tersedia.

## Pengembangan selanjutnya
1. Tambahkan database kosakata harian yang lebih besar dan rotasi tanggal.
2. Integrasi Firebase Authentication + Firestore untuk sinkronisasi HP/laptop.
3. Tambahkan audio native dan pemeriksaan stroke order.
4. Tambahkan impor kosakata Minna no Nihongo dari daftar yang kamu miliki.
