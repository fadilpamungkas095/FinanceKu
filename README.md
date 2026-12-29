# DompetKu

Aplikasi pencatatan keuangan pribadi berbasis HTML, CSS, dan JavaScript. Bisa di-host gratis dengan GitHub Pages.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub.
2. Upload `index.html`, `manifest.json`, dan `sw.js` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu Save.
5. Tunggu proses selesai, lalu buka URL GitHub Pages yang diberikan. Buka lewat browser HP dan pilih **Add to Home Screen / Install app** jika tersedia.

## Penyimpanan dan privasi
- Transaksi disimpan di `localStorage` browser pada perangkat tersebut.
- Tidak membutuhkan akun atau server. HP/browser berbeda mempunyai data terpisah.
- Menghapus data browser dapat menghapus catatan. Gunakan tombol **Backup** untuk mengunduh JSON dan **Impor** untuk memulihkan.
- Data tidak otomatis tersinkron antarperangkat. Login dan sinkronisasi lintas perangkat memerlukan backend/database serta autentikasi, yang belum disertakan pada versi ini.

## Fitur
- Catat pendapatan dan pengeluaran, tanggal, kategori, sumber, dan keterangan.
- Edit dan hapus transaksi.
- Ringkasan per bulan, rasio sisa uang, grafik arus kas enam bulan.
- Pencarian, filter, saran pengelolaan sederhana.
- Tampilan Spreadsheet seperti Excel: edit sel langsung, tambah baris transaksi, dan tambah kolom catatan khusus.
- Analisis pendapatan vs pengeluaran, persentase uang terpakai, rata-rata pengeluaran harian aktif, dan rincian kategori.
- Tampilan Spreadsheet seperti Excel: edit sel langsung, tambah baris transaksi, dan tambah kolom catatan khusus.
- Analisis pendapatan vs pengeluaran, persentase uang terpakai, rata-rata pengeluaran harian aktif, dan rincian kategori.
- Backup/impor JSON dan dukungan offline setelah aplikasi pernah dibuka online.
