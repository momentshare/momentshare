# MOMENT SHARE V2.0 PRO — 2.0.0-rc.1
Paket kumulatif dari V1.1 yang sudah terpasang. Ini release candidate, bukan rilis produksi terverifikasi.

## Instalasi
1. Selesaikan semua antrean foto di setiap perangkat. Tutup penerimaan foto sementara selama migrasi. Salin Spreadsheet dan folder Drive secara privat; simpan source V1.1 dan versi deployment lama. Catat pengaturan penerimaan sebelumnya.
2. Di project Apps Script yang sama, ganti seluruh Code.gs dengan apps-script/Code.gs. Simpan, jalankan setupMomentShareV2. Ini menambah kolom Moderation dan Quality score ke setiap sheet acara; tidak menghapus data lama. Password lama dipertahankan. Jika lupa password, jalankan resetAdminPassword, baca Execution log secara privat. Jangan membagikan password.
3. Deploy > Manage deployments > Edit > New version > Execute as Me > Anyone. Pertahankan URL /exec yang sama. Buka URL /exec: version harus 2.0.0-rc.1. Jangan menaruh password di GitHub.
4. Upload seluruh 6 file di folder github/ ke root branch main pada https://github.com/momentshare/momentshare/upload/main. File config.js, qr.js, manifest.webmanifest, icon-192.png, icon-512.png, admin.css yang lama tetap dipertahankan. Jika URL berubah, edit config.js. Jangan unggah ZIP atau backend ke repo publik.
5. Cek Actions dan buka https://momentshare.github.io/momentshare/ serta admin.html. Refresh halaman setelah deployment selesai. Jangan hapus data situs karena antrean IndexedDB dapat hilang.
6. Buka kembali penerimaan foto sesuai pengaturan sebelumnya, lakukan UAT di acara percobaan: kode/QR, capture normal dan cepat, offline/reload/retry, dua HP, moderasi, filter tanggal UTC, slideshow disetujui, ekspor video, ZIP, backup hingga selesai, uji restore pada salinan data, logout dan pembatasan akses. Periksa Drive dan Spreadsheet sebelum menyatakan 100% sukses.

## Fitur dan batasan
- Capture dan upload memiliki progress terpisah; 100% capture berarti tersimpan lokal, 100% upload berarti server mengonfirmasi Drive dan sheet serta antrean lokal dihapus. Persentase adalah milestone, bukan byte transfer. Dua permintaan upload bersamaan; lock backend tetap serial untuk write. Benchmark API galeri dan durasi batch upload ditampilkan, belum ada pengukuran produksi.
- Galeri privat: filter moderasi/tanggal, skor highlight heuristik lokal; foto lama berstatus pending sampai disetujui. Moderasi bukan penghapusan dari Drive. ZIP admin memuat seluruh foto termasuk pending/hidden. Slideshow/video hanya foto disetujui. Video hingga 20 foto, 2 detik/foto, tanpa audio, WebM/MP4 sesuai MediaRecorder, tab harus terbuka, belum diuji pada HP.
- Auto Enhance opsional dengan kontras/saturasi ringan; skor pencahayaan dan perbedaan luminans lokal bukan AI terlatih. Tidak ada layanan AI eksternal.
- Backup per acara: manifest metadata privat dan batch 5 foto, verifikasi SHA256. Backup terbaru disimpan sebagai referensi; folder lama tetap di Drive. Restore hanya memperbaiki file hilang jika metadata masih ada. Pemulihan total database/properties manual; backup satu akun bukan perlindungan penuh terhadap kehilangan akun. Lakukan backup terpisah.
- Offline: IndexedDB, retry, permintaan persistent storage; tidak menjamin browser tidak menghapus data. Tidak ada sinkronisasi setelah tab ditutup. Kode acara lokal tidak terenkripsi. Login throttling global berbasis cache bersifat best effort, bukan perlindungan DoS. Apps Script memiliki kuota dan lock; maksimum 3000 foto/acara. Jangan memakai sebagai satu-satunya arsip momen penting sebelum UAT.
- Rollback: deploy versi Apps Script V1.1 sebelumnya dan pulihkan file frontend V1.1 dari commit sebelumnya; kolom tambahan tidak harus dihapus. Pastikan antrean selesai sebelum rollback. Jangan menimpa data baru dengan backup lama tanpa rekonsiliasi.

## Pengujian aktual
PASS node --check semua JavaScript dan Code.gs; backend.test.cjs (mock), frontend.test.cjs (mock), pro.test.cjs (mock termasuk moderasi dan isolasi), qr_test.py (matriks pembanding), audit ID DOM unik dan referensi literal. Browser Playwright gagal membuka localhost karena ERR_BLOCKED_BY_ADMINISTRATOR. Kamera, MediaRecorder, backup Drive/restore, migrasi produksi, performa nyata, audit keamanan penuh belum terverifikasi. Tidak ada deployment otomatis.

Untuk menjalankan ulang tes QR dan browser, gabungkan file GitHub yang tidak berubah dari instalasi V1.1 ke salinan lokal terlebih dahulu.
