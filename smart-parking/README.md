# 🅿️ Smart Parking Digital Twin Kampus

![Animasi petak parkir](public/assets/smart-parking.gif)

Proyek Rekayasa Perangkat Lunak Universitas Samudra, Langsa. Pengunjung melihat denah 10 petak mobil dan 10 petak motor tanpa akun. Setiap browser membaca status yang sama dari MySQL, dengan pembaruan sekitar dua detik.

## Pemasangan sekali di Laragon (Windows)

1. Ekstrak folder **smart-parking** ke **C:\laragon\www**. Pastikan ada file **C:\laragon\www\smart-parking\index.php**. Gunakan Apache dan MySQL lalu klik **Start All**. Jika Laragon dipasang di drive lain, gunakan folder www pada instalasi tersebut.
2. Gunakan database **smart_parking** yang sudah ada. Untuk pemasangan pertama, buat database kosong bernama smart_parking di phpMyAdmin. Tutup worker versi lama jika sebelumnya dijalankan. Simpan cadangan database sebelum peningkatan versi.
3. Pada laptop pengelola buka **http://localhost/smart-parking/public/pasang.php**. Masukkan kredensial MySQL lokal (ikuti pengaturan Laragon) serta password yang dipilih untuk login Muhammad Nabil. Klik **Aktifkan admin utama**. Pemasang mengimpor skema, menambahkan tabel persetujuan, dan menyimpan konfigurasi lokal secara otomatis. Jika menyalin config.php lama, gunakan akun database dengan izin membuat tabel saat peningkatan.
4. Klik **Buka Smart Parking**, pilih **Login Admin**, lalu gunakan **nabildafran@gmail.com** dan password admin tadi. Pemasangan hanya dapat dilakukan melalui localhost dan aktivasi terkunci setelah berhasil.
5. Untuk menjalankan simulasi walaupun semua tab ditutup, klik dua kali **Aktifkan-Simulasi-Latar.vbs** di File Explorer sekali pada laptop Laragon. Ini memasang pintasan **Smart Parking Worker** di folder Startup pengguna Windows dan menjalankan worker tanpa jendela terminal. Untuk membatalkan mulai otomatis, hapus pintasan melalui **Win + R → shell:startup**. Tanpa worker latar, simulasi masih berjalan saat halaman terbuka melalui permintaan pembaruan browser. Tanpa browser dan worker, kejadian baru akan menunggu hingga pembaruan berikutnya.

## Pemakaian sehari-hari

Hidupkan Laragon, klik **Start All**, lalu buka **http://localhost/smart-parking/**. Simpan alamat ini sebagai bookmark. Admin menekan **Mulai Simulasi** untuk memulai pergerakan kendaraan. Perangkat lain pada Wi-Fi yang sama dapat mengakses **http://IP-LAPTOP/smart-parking/** jika jaringan dan firewall mengizinkan akses ke Apache. Ganti IP-LAPTOP dengan alamat IPv4 laptop Laragon.

## Akun dan persetujuan

- **Admin utama** adalah Muhammad Nabil. Jika emailnya sudah terdaftar pada versi sebelumnya, pemasang menggunakan kembali ID akun itu dan mengatur password yang dimasukkan saat pemasangan. Password disimpan sebagai hash.
- **Register** meminta username, email, password, dan konfirmasi. Setelah pendaftaran tersimpan di MySQL, statusnya **menunggu**. Pendaftaran baru maupun akun lama selain Nabil membutuhkan persetujuan.
- Hanya Nabil yang melihat **Permintaan Admin** dan dapat **Setujui** atau **Tolak**. Anggota yang disetujui bisa langsung login dan mengelola parkir. Pemohon yang ditolak atau menunggu tidak memperoleh sesi admin. Persetujuan dilakukan di dashboard.

## Denah dan laporan

Hijau menandakan kosong, merah terisi, dan oranye menunjukkan perbaikan selama 5–7 menit. Admin dapat mendemonstrasikan perbaikan melalui detail petak kosong. Peluang perbaikan otomatis dijadwalkan setiap 20–30 menit selama simulasi aktif. Simulasi menjaga maksimal satu perbaikan sekaligus. Laporan tanggal WIB dan ekspor CSV menyertakan kejadian sepanjang hari. Reset mengosongkan slot dan mempertahankan riwayat.

## Uji demo

Buka denah publik di jendela privat. Daftarkan akun anggota. Sebelum persetujuan, login akan menampilkan status menunggu. Masuk sebagai Nabil di jendela lain, setujui anggota, lalu coba login anggota kembali. Uji juga penolakan menggunakan akun berbeda. Setelah admin memulai simulasi, perhatikan perubahan kode slot yang sama di kedua jendela.

## Tim

| Nama | NIM | GitHub |
| --- | --- | --- |
| Muhammad Nabil | 240504087 | [@ABIEL050](https://github.com/ABIEL050) |
| Yana Putra Hamdalah | 240504079 | [@yanpha30](https://github.com/yanpha30) |
| Ariel Rizky Ardiansyah | 240504082 | [@arielrizky](https://github.com/arielrizky) |

Untuk GitHub, unggah sumber proyek. File server/config.php berisi konfigurasi lokal dan dikecualikan oleh .gitignore. Gunakan PHP 8.1+ dengan PDO MySQL dan MySQL 8. Folder docs/prototipe-awal berisi dokumen iterasi pertama.
