STOK TOKO — PWA versi awal

ISI FOLDER
- index.html: aplikasi stok dan harga jual
- manifest.json: pengaturan instalasi PWA
- sw.js: cache agar aplikasi bisa dibuka offline setelah kunjungan pertama
- icon-192.png dan icon-512.png: ikon aplikasi

FITUR
- Tambah, edit, dan hapus barang
- Kategori bahan kue, sembako harian, plastik & kemasan, lainnya
- Satuan berbeda untuk tiap barang
- Harga jual
- Stok masuk dan stok keluar
- Peringatan stok menipis
- Cari dan filter kategori
- Backup dan pulihkan data JSON

CARA MENJALANKAN
PWA membutuhkan alamat HTTPS atau localhost. Jangan membuka index.html langsung dari file manager jika ingin instalasi/offline PWA bekerja.

CARA PALING MUDAH UNTUK PEMULA: GITHUB PAGES
1. Buat akun di https://github.com/ jika belum punya.
2. Buat repository baru, misalnya bernama stok-toko.
3. Unggah semua file dari folder ini ke repository (index.html harus berada di folder utama/root).
4. Di repository, buka Settings > Pages.
5. Pada Build and deployment, pilih Deploy from a branch.
6. Pilih branch main dan folder /(root), lalu Save.
7. Tunggu proses publikasi. GitHub akan memberi alamat HTTPS untuk website.
8. Buka alamat itu di Chrome Android. Pilih menu Chrome (titik tiga) > Tambahkan ke layar utama / Install app.

CATATAN DATA DAN PRIVASI
- Data disimpan di localStorage browser/perangkat. Data tidak otomatis tersinkron antara HP dan laptop.
- Buat backup secara berkala melalui tombol Backup / Unduh backup.
- Simpan file backup di tempat aman.
- Jika membersihkan data browser, mengganti browser, atau menghapus data situs, data lokal bisa hilang.
- Jangan gunakan perangkat bersama untuk data toko pribadi.
- Untuk versi berikutnya, kita bisa menambahkan PIN, riwayat stok, dan sinkronisasi cloud jika diperlukan.

PENTING
Ini adalah versi awal untuk dicoba. Sebelum memasukkan seluruh data toko, uji dahulu dengan beberapa barang contoh dan lakukan backup.
