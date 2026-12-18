## v5.1.8 — Klasifikasi Protect MASTER PB berdasarkan SUPCO CMO

- Menambahkan sumber `CMO.csv` ke daftar file Inventory pada kategori **Bahan**.
- MASTER PB mewajibkan file CMO.csv dan membaca daftar kode pada kolom `SUPCO`.
- Kolom `Protect` pada MASTER PB menjadi `Protect HO` jika SUPCO item terdaftar di CMO.csv; selain itu `Non Protect`.
- Klasifikasi MASTER PB tidak lagi menggunakan daftar PRDCD dari file PROTECT. File PROTECT tetap tersedia untuk modul Inventory lainnya.
- Rumus perhitungan PB PCS, PB CTN, dan RP tidak diubah.

## v5.1.7 — 4 file USULAN PB BARKOS dari MASTER PB
- Setelah MASTER PB selesai, aplikasi ikut mengunduh 4 file untuk item dengan PB PCS > 0:
  - Non Protect: `BGR1 - USULAN PB BARKOS YYYY - DD MMMM YYYY.xlsx` dan `G113 Usulan PB DDMMYYYY.csv`.
  - Protect HO: `BGR1 - (CMO) USULAN PB BARKOS YYYY - DD MMMM YYYY.xlsx` dan `G113 Usulan PB DDMMYYYY (CMO).csv`.
- Urutan baris: nilai Rp PB terbesar dulu. LEADTIME diambil dari SUPMAST (kolom LEAD). File SUPMAST kini wajib untuk MASTER PB.
- Penanda versi halaman, JavaScript, manifest, dan cache Service Worker dinaikkan ke v5.1.7.

## v5.1.6 — Kolom Protect pada MASTER PB
- Menambahkan kolom "Protect" di paling akhir sheet DATA (kolom AI). Isinya "Protect HO" jika PRDCD ada di Protect.csv, dan "Non Protect" jika tidak ada.
- File PROTECT kini termasuk file wajib MASTER PB.
- Penanda versi halaman, JavaScript, manifest, dan cache Service Worker dinaikkan ke v5.1.6.

## v5.1.5 — Perbaikan kotak pada teks glitch header
- Menghilangkan kotak di belakang teks COMMAND CENTER. Penyebabnya garis scan yang menutupi seluruh kotak teks dan glow teks yang ikut membentuk pecahan warna. Sekarang garis scan hanya berada di dalam huruf dan glow dibuat dengan drop-shadow yang mengikuti bentuk huruf.
- Penanda versi halaman, JavaScript, manifest, dan cache Service Worker dinaikkan ke v5.1.5.

## v5.1.4 — Pembersihan CSS
- Menghapus aturan CSS peninggalan versi lama yang sudah tidak punya elemen di halaman maupun skrip, serta deklarasi yang sepenuhnya tertimpa aturan lebih baru dengan selector yang sama. Ukuran styles.css turun dari sekitar 167 KB menjadi sekitar 122 KB.
- Tampilan tidak berubah: gaya komputasi seluruh elemen dibandingkan sebelum dan sesudah pembersihan (layar login, halaman utama, dan semua dialog, pada lima ukuran layar) dan hasilnya identik.
- Penanda versi halaman, JavaScript, manifest, dan cache Service Worker dinaikkan ke v5.1.4.

## v5.1.3 — Urutan tabel Barang Baru & Open TAG
- Urutan tabel (termasuk export Excel dan JPG) kini: KET1 (Belum pernah NPB ke toko paling atas, Stock exist masih >50% dari BPB paling bawah), lalu KET2, kemudian Hari terbanyak. Urutan PRDCD tidak lagi dipakai; baris dengan Hari yang sama tetap pada urutan sumber.
- Penanda versi halaman, JavaScript, manifest, dan cache Service Worker dinaikkan ke v5.1.3.
