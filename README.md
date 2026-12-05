# SIM-Kos — Sistem Informasi Manajemen Kos

Prototipe web interaktif berbasis mobile-first untuk tugas besar Rekayasa Perangkat Lunak, Program Studi Teknik Informatika, Universitas Dian Nusantara. SIM-Kos dirancang untuk membantu pengelolaan kamar, kontrak sewa, pembayaran, tunggakan, dan pengaduan fasilitas kos.

## Akses

- [Demo SIM-Kos](https://ichtiar-adz.github.io/sim-kos/)
- [Dokumen Spesifikasi Kebutuhan Perangkat Lunak (SKPL)](./docs/SKPL-SIM-Kos.pdf)

## Fitur prototipe

| Aktor | Fungsi yang dapat diperagakan |
| --- | --- |
| Pemilik | Dasbor okupansi, pendapatan terverifikasi, tunggakan, dan ringkasan laporan operasional. |
| Pengelola | Filter dan detail kamar, simulasi penempatan penghuni, pemindahan kamar, verifikasi pembayaran penuh atau sebagian, pemantauan tunggakan, dan penyelesaian pengaduan. |
| Penghuni | Informasi hunian aktif, rincian dan progres tagihan, simulasi pengajuan pembayaran, riwayat verifikasi, serta pengajuan dan pemantauan pengaduan. |

Prototipe mendukung validasi nominal pembayaran, pembaruan data antar-mode aktor, penyimpanan lokal melalui `localStorage`, dan tombol **Reset Demo**. Antarmuka responsif menggunakan HTML5, Tailwind CSS, JavaScript, dan ikon SVG.

## Cara menjalankan

1. Buka tautan demo atau jalankan `index.html` melalui peramban.
2. Pilih mode aktor pada bagian atas aplikasi.
3. Gunakan **Reset Demo** untuk mengembalikan data contoh ke kondisi awal.

Koneksi internet diperlukan untuk memuat aset eksternal, termasuk Tailwind CSS CDN dan font Inter.

## Batasan

Aplikasi ini merupakan prototipe akademik, bukan sistem produksi. Data yang digunakan adalah data contoh dan perubahan disimpan secara lokal pada peramban. Pemilih mode aktor mensimulasikan peran, bukan autentikasi atau otorisasi server. Basis data server, kontrak lengkap, penerbitan tagihan terjadwal, unggah berkas nyata, pengubahan tarif, ekspor PDF/Excel, kuitansi, dan pengiriman WhatsApp belum menjadi layanan nyata. Grafik pendapatan historis menggunakan data contoh.

## Struktur proyek

```text
sim-kos/
├── index.html
├── README.md
└── docs/
    └── SKPL-SIM-Kos.pdf
```
