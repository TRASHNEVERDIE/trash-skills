---
name: qris-warung-rekonsiliasi-harian
description: Accept QRIS at a warung with correct merchant setup, daily settlement checks, and scam-proof confirmation.
---

# Qris Warung Rekonsiliasi Harian

QRIS membuat warung menerima semua e-wallet dan m-banking, tetapi bukti bayar palsu dan settlement yang tidak dicek bisa menggerus kas. Konfirmasi dari aplikasi merchant adalah satu-satunya bukti yang sah.

## When to use

- Warung atau kedai ingin menerima pembayaran QRIS
- Pelanggan menunjukkan screenshot bayar yang meragukan
- Uang QRIS masuk rekening tetapi tidak cocok dengan penjualan

## Workflow

1. **Daftar merchant resmi**
   - Gunakan penyedia QRIS resmi atas nama usaha, pajang kode statis yang benar, dan uji pembayaran kecil.
2. **Konfirmasi dari aplikasi, bukan screenshot**
   - Kasir menunggu notifikasi atau cek riwayat merchant; screenshot pelanggan saja tidak cukup.
3. **Nominal dinamis untuk transaksi besar**
   - Gunakan QRIS dinamis berisi nominal agar pelanggan tidak salah ketik dan kasir mudah mencocokkan.
4. **Pisahkan penjualan QRIS di catatan**
   - Tandai metode bayar tiap transaksi agar rekonsiliasi tidak mencampur tunai.
5. **Rekonsiliasi settlement harian**
   - Cocokkan total QRIS aplikasi, potongan biaya layanan, dan uang masuk rekening keesokan harinya.
6. **Tangani pembayaran ganda atau gagal**
   - Catat waktu, nominal, dan ID transaksi; arahkan pelanggan ke penyedia dompetnya dengan bukti dari merchant.
7. **Jaga kode QR dari penempelan palsu**
   - Periksa stiker QRIS berkala agar tidak ditimpa kode milik orang lain.

## Costing and records

- Biaya layanan QRIS dihitung per transaksi ke margin, terutama untuk barang margin tipis
- Contoh generik: penjualan QRIS Rp1.000.000 dengan biaya 0,7 persen berarti Rp7.000 biaya yang harus tercatat
- Harga jual sama untuk tunai dan QRIS lebih sederhana dan dipercaya pelanggan

## Quality checks

- [ ] Pembayaran dikonfirmasi di aplikasi merchant
- [ ] Total QRIS harian cocok dengan settlement
- [ ] Stiker QRIS asli dan tidak tertimpa
- [ ] Kasir tahu prosedur pembayaran gagal atau ganda

## Pitfalls

- Melepas barang hanya berdasarkan screenshot pelanggan
- QRIS masuk ke rekening pribadi karyawan tanpa catatan
- Tidak pernah mencocokkan settlement sampai selisih besar
- Menambah biaya QRIS ke pelanggan tanpa dasar dan pemberitahuan
