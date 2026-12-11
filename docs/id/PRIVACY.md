# HiberCat · Kebijakan privasi

Terakhir diperbarui pada 11 Desember 2026

Kebijakan ini berlaku untuk aplikasi HiberCat untuk Android (`app.hibercat`) yang disediakan oleh Seoki Apps.

## Informasi yang diproses di perangkat

- **Aplikasi dan penyimpanan** — HiberCat memeriksa nama, ikon, nama paket dan status berjalan aplikasi terinstal, pengenal penyimpanan, jalur dan ukuran file. Informasi ini digunakan untuk menampilkan daftar aplikasi dan penggunaan ruang, membuka aplikasi, dan beralih penyimpanan atas permintaan Anda.
- **File yang dipindahkan** — Saat Anda meminta pemindahan, HiberCat membaca dan menyalin file. Hash file dan status operasi disimpan di perangkat untuk memverifikasi salinan dan melanjutkan pemindahan yang terputus. Pengelola paket Android menangani pemindahan aplikasi dan data privatnya.
- **Proses debug nirkabel dan Shizuku** — Jika Anda memilih proses debug nirkabel, HiberCat terhubung ke layanan Android di perangkat ini. Kode penyambungan digunakan untuk membuat koneksi dan kunci autentikasi disimpan di Android Keystore. Jika Anda memilih Shizuku, HiberCat menggunakan layanan Shizuku lokal yang Anda izinkan.

## Pengiriman dan pemberian informasi ke luar perangkat

Anda dapat menggunakan HiberCat tanpa membuat akun HiberCat. Fungsi pengelolaan file tidak mengirim daftar aplikasi terinstal, riwayat peluncuran atau pemindahan yang mengidentifikasi game, isi, jalur atau hash file, maupun kode penyambungan ke luar perangkat. Tautan dokumen publik membuka GitHub melalui browser default. Pertanyaan diterima melalui sarana komunikasi yang Anda pilih.

**Iklan dan pilihan privasi iklan** — Versi dengan iklan aktif menggunakan Google AdMob. Untuk menayangkan iklan, melakukan analisis, dan mencegah penipuan, Google Mobile Ads SDK dapat memproses alamat IP dan perkiraan lokasi berdasarkan alamat tersebut, interaksi dengan iklan dan aplikasi, informasi diagnostik, serta pengenal perangkat atau akun seperti ID iklan. Data dikirim melalui koneksi terenkripsi. Di wilayah yang mewajibkan pilihan privasi iklan, Anda dapat memilih di layar yang ditampilkan Google dan, jika berlaku, mengubahnya di **Dukung pengembang · Hapus iklan / Premium → Privasi iklan**. [Privasi dan Persyaratan Google](https://policies.google.com/technologies/partner-sites)

**Pembelian untuk menghapus iklan** — Google Play memproses pembayaran satu kali. HiberCat memverifikasi informasi produk dan status pembelian dari Play dan menyimpan status penghapusan iklan di perangkat. Anda tidak perlu memasukkan nomor kartu atau sandi pembayaran di HiberCat. Anda dapat memulihkan penghapusan iklan melalui riwayat pembelian akun Google Play yang sama.

**Laporan error beta** — Jika Anda mengirim laporan atau secara tegas menyetujui laporan otomatis, HiberCat mengirim versi aplikasi, level API Android, model umum perangkat, tahap operasi terbaru, kode error dan lokasinya dalam kode internal HiberCat melalui HTTPS ke seokiapps.com untuk mengatasi error. Anda dapat menarik persetujuan di **Laporkan masalah** dan pengiriman otomatis dalam antrean juga dibatalkan. Hanya administrator situs yang dapat membaca laporan asli. Koneksi jaringan tunduk pada pemrosesan keamanan dan operasional penyedia hosting.

## Penyimpanan dan penghapusan

Setelan aplikasi, lokasi peluncuran dan riwayat pemindahan disimpan di perangkat. Setelah pemindahan selesai, salinan sementara dan hash operasi tersebut dihapus. File sementara dari operasi yang terputus dapat dipertahankan agar pemindahan bisa dilanjutkan. Lihat file yang dapat dibersihkan di **Kelola penyimpanan → Kelola salinan sementara**.

Menghapus data HiberCat dari setelan Android menghapus setelan aplikasi dan riwayat pemindahan. Sebelum menghapus data, selesaikan pemindahan yang terputus atau bersihkan salinan sementara. File game yang sudah dipindahkan dan folder kerja disimpan terpisah dari setelan aplikasi. Anda dapat membatalkan penyambungan di setelan proses debug nirkabel Android dan mencabut izin Shizuku di setelan Shizuku.

Jika Anda menyetujui laporan otomatis dalam uji terbuka, kondisi yang teramati saat ADB terputus dan catatan diagnostik tepat sebelum kegagalan disimpan di perangkat lalu dikirim. Jika aplikasi tertutup saat penyiapan kartu SD atau pemindahan, pada peluncuran berikutnya tahap terakhir dan progres tahap itu dicatat. Saat operasi yang sama dicoba lagi, nomor acak yang dibuat khusus untuk setiap operasi menghubungkan catatan gangguan dengan hasilnya.

Diagnostik perangkat dibatasi pada 7 hari terakhir dengan maksimal 96 catatan per laporan. Menghapus data aplikasi juga menghapusnya. Situs menampilkan laporan asli 30 hari terakhir. Laporan asli yang kedaluwarsa dibersihkan saat laporan baru masuk atau administrator membuka daftar. ID tanda terima, aplikasi, waktu dan hash laporan disimpan terpisah dari laporan asli untuk mencegah duplikasi dan menghitung jumlah laporan. Anda dapat meminta penghapusan laporan yang diterima melalui pusat dukungan di bawah.

## Pertanyaan tentang privasi

Gunakan formulir dukungan Seoki Apps atau kontak dukungan aplikasi HiberCat di Google Play.

- [Dukungan Seoki Apps](https://seokiapps.com/ko/support/)
