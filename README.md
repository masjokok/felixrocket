# FelixRocket

Download manager untuk Windows, pendamping ekstensi **FelixRocket Connect**.

## Download

**[Download FelixRocketSetup.exe (versi 2.0.0)](https://github.com/masjokok/felixrocket/raw/rilis/FelixRocketSetup.exe)**

- Gratis dicoba **30 hari** dengan semua fitur. Setelah itu masukkan kunci lisensi.
- Beli lisensi (QRIS, e-wallet, transfer bank, kartu lewat Midtrans): https://felixrocket.blogspot.com/#pricing
- Ekstensi Chrome: https://chromewebstore.google.com/detail/felixrocket-connect/jigdjpaedoopncjkiniahnlpajokgfhe
- Website: https://felixrocket.blogspot.com/

Windows bisa memberi peringatan "penerbit tidak dikenal" karena installer belum ditandatangani.
Pilih **More info → Run anyway**.

## Perubahan 2.0.0

- Edisi baru FelixRocket Premium dalam satu aplikasi dan satu installer. Pengguna biasa dan trial tetap memakai tampilan 1.8; kunci Premium (FRP-...) membuka tampilan gelap Premium dengan sidebar: Downloads, Speed Test, Cleaner, Security, Apps, Media Player, Smart Shutdown dan Settings.
- Paket Premium 1 Tahun (Rp100.000) dan Premium Lifetime (Rp200.000), satu kunci untuk 2 PC, dicek online setiap aplikasi dibuka. Kunci FR- dan paket lama tidak berubah.
- Options > License menampilkan nama paket dan jumlah PC yang memakai kunci.
- Speed Test (speedometer, ping, download, upload, penilaian koneksi; maksimal 10 detik per tes), Cleaner + Duplicate Finder, Security (mesin Microsoft Defender, Force Delete), Apps + Startup Manager, Smart Shutdown, dan Media Player + Converter.
- Diperbaiki: Microsoft Defender salah mendeteksi FelixRocketSetup.exe dan Uninstall.exe sebagai Trojan:Win32/Ulthar.A!ml. Installer dan uninstaller kini memakai API Windows langsung, tanpa PowerShell, cmd, reg, taskkill atau skrip di folder Temp.
- Uninstall.exe baru yang kecil (sekitar 3 MB) dan hanya menghapus berkas FelixRocket sendiri. Unduhan dan pengaturan tidak pernah dihapus.
- Semua exe membawa info versi lengkap; Settings > Apps menampilkan Team Felix sebagai penerbit.
- Jendela About: "Made by Team Felix", daftar fitur teks biasa tanpa emoji.

## Perubahan 1.8.8

- Delete Completed → "Select all completed" tidak lagi membuat aplikasi macet (Not Responding) walau ada ribuan unduhan. Yang dihapus tetap masuk Trash 30 hari.
- Nomor versi tampil di judul jendela dan di jendela Options.
- Kunci lisensi kini dimasukkan di Options → tab License, lengkap dengan masa berlaku dan link situs.
- Ekstensi 1.8.5: aplikasi versi lama wajib update; pilihan kualitas video langsung menutup panel tanpa kotak "Added to queue"; halaman setelan ekstensi lebih rapi.

## Perubahan 1.8.7

- Unduhan dari Chrome mulai lebih cepat: pengecekan link maksimal 7 detik, situs lambat tidak lagi membuat Chrome ikut mengunduh saat jendela "Start download" muncul.
- Ekstensi 1.8.4: tombol Download YouTube tidak lagi memanjang, animasi unduhan cukup sekali.

## Perubahan 1.8.6

- Perlindungan lisensi lebih ketat: lisensi bulanan/6 bulan/tahunan dicek online setiap aplikasi dibuka, dan memundurkan jam PC tidak lagi memperpanjang masa aktif.
- Lisensi yang habis, di-refund, atau dinonaktifkan saat aplikasi terbuka akan meminta kunci baru dalam beberapa menit.
- Lisensi berbayar yang habis tidak diam-diam kembali ke trial; aplikasi menjelaskan masa lisensi sudah habis.

FelixRocket by Team Felix · Buleleng, Bali, Indonesia · jokobrig@gmail.com

## Perubahan 1.8.5

- Beli lisensi langsung di situs resmi (QRIS, e-wallet, transfer bank, kartu): kunci langsung tampil dan dikirim ke email.
- Lisensi 1 bulan, 6 bulan, 1 tahun, atau permanen. Kalau habis, aplikasi memberi tahu dan menautkan ke halaman perpanjangan.

## Perubahan 1.8.4

- Installer lebih aman: isi installer dikompres biasa (tidak disamarkan) dan semua exe punya info penerbit FelixRocket. Mengurangi peringatan palsu antivirus.

## Perubahan 1.8.3

- Update wajib: kalau penerbit menandai versi baru sebagai wajib, aplikasi meminta update dan membuka situs resmi.
- Menu Bantuan > Situs resmi FelixRocket.
- Ekstensi 1.8.3 meminta aplikasi lama untuk update.

## Perubahan 1.8.2

- Trial 30 hari per PC.
- Unduhan yang butuh sesi login (kode pemulihan GitHub, form, halaman akun) tidak lagi "Gagal".
- Unduhan dobel hanya masuk sekali.
- Ekstensi tersambung otomatis, tanpa pengaturan koneksi.
