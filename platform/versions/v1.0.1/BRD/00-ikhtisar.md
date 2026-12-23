> Versi: v1.0.1 | Status: draft | Menggantikan: bagian yang disebut di bawah dari v1.0.0 `BRD/00-ikhtisar.md`

# BRD 00 — Ikhtisar Lumbung

Kategori: **Supply & Distribution**

## Core bisnis

Lumbung mengumpulkan hasil panen petani, menyortirnya, lalu mendistribusikannya.

## Masalah yang diselesaikan

Petani kecil sulit menjual panen dengan harga adil, sedangkan pembeli butuh pasokan yang mutunya jelas dan datang tepat waktu.

## Pengguna

| Pengguna | Manfaat |
|---|---|
| Petani mitra | menjual panen dengan acuan harga terbuka dan dibayar H+1 |
| Pembeli: dapur, pedagang pasar, dan vendor | mendapat pasokan tersortir sesuai jadwal |
| Tim gudang dan sopir | menimbang, menyortir, dan mengantar dengan catatan yang bisa diaudit |

## Kebutuhan bisnis inti

- CB-001 Lumbung wajib mengumpulkan panen dari petani mitra dengan harga yang mengacu papan harga mingguan terbuka.
- CB-002 Setiap lot wajib disortir ke grade sebelum disalurkan, sehingga pembeli tahu mutu yang dibayar.
- CB-003 Lumbung wajib mendistribusikan hasil sortir lewat trip terjadwal yang bisa dilacak.
- CB-004 Pendapatan Lumbung berasal dari fee logistik per kg yang ditagih ke pembeli, bukan dari selisih harga.

Kode `CB` (core bisnis) dipakai agar tidak bentrok dengan nomor `BR` di v1.0.0.

## Batas fase MVP

- 3 komoditas pilot: cabai rawit merah, bawang merah, kangkung.
- 40 petani mitra, radius 25 km, target 2 ton per hari di akhir pilot 90 hari.

Core bisnis mencakup hasil bumi secara umum. Tiga komoditas dan radius 25 km adalah batas fase pilot, bukan batas bisnis.

## Sumber pendapatan

Fee logistik Rp1.500/kg (kurang dari 15 km) dan Rp2.500/kg (15 sampai 25 km). Rinciannya di v1.0.0 `BRD/30-keuangan-fee.md`.

## Hubungan dengan divisi lain

- TitipO dan Pasaree memakai pasokan serta trip Lumbung.
- Pawonee memakai pasokan grade-2.
- Titeny membaca data panen, stok, dan harga, lalu memberi prediksi kembali.

Lumbung tetap punya core bisnis sendiri. Hubungan antar-divisi memperkuat layanannya, bukan menggantikannya.

## Belum diputuskan

- Harga papan memakai median pasar dikurangi 10% buffer logistik, sedangkan pembeli juga membayar fee logistik. Perlu pembanding dengan harga yang biasa diterima petani dari tengkulak.

## Yang tetap berlaku dari v1.0.0

Semua nomor `BR`, angka, metrik, dan aturan autentikasi v1.0.0 tetap berlaku sebagai batas MVP. Dokumen ini hanya menggantikan cara menjelaskan core bisnis dan penggunanya di bagian Konteks.
