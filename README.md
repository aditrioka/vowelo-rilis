# Vowelo untuk komputer (Windows dan Mac)

Tempat mengunduh Vowelo versi komputer. Repo ini hanya berisi berkas rilis; kode sumbernya tidak ada di sini.

## Windows

### Memasang pertama kali

1. Unduh installer terbaru: **[Vowelo.msi](https://github.com/aditrioka/vowelo-rilis/releases/latest/download/Vowelo.msi)**
2. Microsoft Edge biasanya menahan unduhannya dengan pesan "Vowelo.msi isn't commonly downloaded". Di daftar unduhan, arahkan kursor ke baris itu, klik tombol "…", lalu pilih "Keep". Di jendela "Make sure you trust Vowelo.msi before you open it", klik panah di samping tombol "Delete", lalu pilih "Keep anyway".
3. Buka berkas yang terunduh ("Open file" di daftar unduhan, atau klik dua kali di folder Downloads). Kalau Windows menampilkan "Windows protected your PC", klik "More info", lalu "Run anyway".
4. Ikuti langkahnya: Next, Next, Install, lalu Finish. Tidak perlu kata sandi administrator.
5. Buka Vowelo dari pintasan di desktop atau dari menu Start, lalu masuk dengan Google.

### Memperbarui

Tidak perlu mengunduh lagi dari sini. Saat ada versi baru, Vowelo menawarkannya sendiri waktu dibuka: tekan "Perbarui sekarang", tunggu unduhannya, lalu ikuti jendela pemasangan yang terbuka.

## Mac

Hanya untuk Mac dengan chip Apple (M1 atau yang lebih baru). Mac dengan prosesor Intel belum didukung.

### Memasang pertama kali

1. Unduh: **[Vowelo.dmg](https://github.com/aditrioka/vowelo-rilis/releases/download/v0.10.0/Vowelo.dmg)** (versi 0.10.0)
2. Klik dua kali berkas yang terunduh, lalu seret ikon Vowelo ke folder Applications.
3. Buka Vowelo dari folder Applications. Karena aplikasinya belum bertanda tangan Apple, Mac akan menolak membukanya pada kali pertama. Tutup pesannya, buka System Settings > Privacy & Security, gulir ke bawah, klik "Open Anyway" di samping pesan tentang Vowelo, lalu konfirmasi dengan kata sandi Mac atau Touch ID.
4. Sesudah itu Vowelo terbuka seperti aplikasi lain.

Di Finder, nomor versi aplikasi Mac tertulis 1.0.0. Nomor yang sebenarnya ada di dalam aplikasi, di bawah tombol Keluar pada menu Lainnya.

### Memperbarui

Versi Mac belum bisa memperbarui dirinya sendiri. Kalau ada versi baru, unduh lagi `Vowelo.dmg` dari halaman ini dan seret ke Applications untuk menggantikan yang lama. Data dan sesi masuk tidak ikut terhapus.

## Untuk aplikasi

Tiap rilis memuat `Vowelo.msi` dan `versi.json`, yang menyebut versi terbaru, alamat installer Windows, dan sidik SHA-256-nya. Vowelo di Windows membaca `versi.json` rilis terbaru dan mencocokkan sidik itu sebelum menjalankan installer. `Vowelo.dmg` hanya ada di rilis yang dibangun untuk Mac.
