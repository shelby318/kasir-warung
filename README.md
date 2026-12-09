# Kasir Warung + Catat Utang Pelanggan

Aplikasi web mobile Bahasa Indonesia untuk warung kecil: kasir sederhana sekaligus buku utang pelanggan. Siap dipakai sebagai Telegram Mini App.

## Fitur

- **Ringkasan hari ini**: penjualan hari ini, jumlah transaksi, total utang belum lunas, jumlah pelanggan berutang.
- **Produk**: daftar produk + harga, ketuk untuk masuk keranjang. Tambah dan hapus produk sendiri.
- **Keranjang kasir**: tambah/kurang jumlah, total otomatis, uang dibayar, kembalian otomatis (peringatan bila uang kurang).
- **Simpan transaksi tunai**: tercatat di daftar transaksi hari ini.
- **Catat utang pelanggan**: dari keranjang langsung, atau manual (nama, nominal, tanggal). Tandai **Lunas** atau hapus catatan.
- **Data contoh fiktif** untuk mencoba, bisa dikosongkan dengan tombol "Kosongkan Data Contoh".
- **Telegram Mini App**: memuat script resmi Telegram, nama pengguna Telegram tampil di header bila dibuka dari bot. Di web biasa tampil tombol "Masuk dengan Telegram" ke bot `@kasir_warung_bot`.

## Data & privasi

- Semua data (produk, transaksi, utang) tersimpan lokal di perangkat pengguna lewat `localStorage` kunci `kasir_warung_v1`. Tidak dikirim ke server.
- Menghapus data browser / cache Telegram dapat menghapus catatan. Cadangkan catatan penting secara berkala.
- Tidak ada data pribadi pemilik aplikasi di dalam berkas; data awal adalah contoh fiktif.

## Cara menjalankan

Buka `index.html` di browser, atau host sebagai situs statis (mis. GitHub Pages repo `shelby318/kasir-warung` → https://shelby318.github.io/kasir-warung/).

Untuk Telegram: buat bot `@kasir_warung_bot` lewat BotFather, aktifkan Mini App / tombol menu dengan URL GitHub Pages di atas.

## Uji

Diuji otomatis di Chromium headless viewport mobile 412×915:

- Total keranjang (Beras Rp14.000 + Mie Instan 2×Rp3.500 = Rp21.000) benar.
- Kurang item, kembalian (bayar Rp50.000 → kembali Rp29.000) benar.
- Simpan transaksi memperbarui ringkasan penjualan hari ini.
- Utang manual, utang dari keranjang, dan tandai lunas memperbarui total utang dengan benar.
- Tambah/hapus produk bekerja; data tersimpan di `localStorage`.
- Screenshot mobile diperiksa: tampilan rapi, tidak ada teks terpotong.
