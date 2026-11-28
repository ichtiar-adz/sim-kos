# SIM-Kos — Sistem Informasi Manajemen Kos

Prototipe antarmuka (*mobile-first*) dan dokumen Spesifikasi Kebutuhan Perangkat Lunak (SKPL) untuk **SIM-Kos**, sistem manajemen operasional kos berbasis web yang dirancang untuk mendigitalisasi pengelolaan kamar, siklus kontrak sewa, verifikasi pembayaran, pemantauan tunggakan, hingga pelaporan kerusakan fasilitas.

🔗 **Live Demo Prototipe UI:** [https://<username-github-lu>.github.io/sim-kos/]([https://github.com/ichtiar-adz/sim-kos](https://ichtiar-adz.github.io/sim-kos/))  
📄 **Dokumen Spesifikasi (SKPL):** [Lihat Dokumen PDF](./docs/SKPL-SIM-Kos.pdf)

---

## Fitur Utama per Aktor (RBAC)

- **Pengelola Kos**
  - Dasbor ringkasan okupansi, pendapatan berjalan, tunggakan, dan aduan terbuka.
  - Manajemen unit kamar berbasis status (`Kosong`, `Terisi`, `Perbaikan`) serta fitur **Pindah Kamar** untuk kontrak aktif.
  - Verifikasi bukti transfer penghuni (terima cicilan/lunas atau tolak dengan alasan) & pengingat tunggakan.
  - Penanganan tiket pengaduan fasilitas penghuni.
- **Pemilik Kos**
  - Pemantauan performa bisnis melalui grafik pendapatan 6 bulan dan laporan operasional (PDF/Excel).
  - Pengaturan tarif dasar tipe kamar dan manajemen akun pengelola.
- **Penghuni Kos**
  - **Beranda:** Informasi kamar aktif, ringkasan tagihan berjalan, dan status aduan terakhir.
  - **Tagihan Saya:** Rincian nominal pokok, cicilan masuk, sisa tagihan, serta unggah bukti pembayaran.
  - **Riwayat Pembayaran:** Log transaksi penyetoran, status verifikasi, unggah ulang bukti ditolak, dan unduh kuitansi PDF.
  - **Pengaduan:** Pelaporan kerusakan fasilitas beserta pelacakan progres perbaikan.

## Struktur Proyek

```text
sim-kos/
├── index.html          # Prototipe antarmuka interaktif (HTML5, Tailwind CSS, Vanilla JS)
├── README.md           # Dokumentasi proyek
└── docs/               # Dokumen SKPL & pemodelan diagram UML# SIM-Kos — Sistem Informasi Manajemen Kos

Prototipe antarmuka (*mobile-first*) dan dokumen Spesifikasi Kebutuhan Perangkat Lunak (SKPL) untuk **SIM-Kos**, sistem manajemen operasional kos berbasis web yang dirancang untuk mendigitalisasi pengelolaan kamar, siklus kontrak sewa, verifikasi pembayaran, pemantauan tunggakan, hingga pelaporan kerusakan fasilitas.

🔗 **Live Demo Prototipe UI:** [https://<username-github-lu>.github.io/sim-kos/](https://<username-github-lu>.github.io/sim-kos/)  
📄 **Dokumen Spesifikasi (SKPL):** [Lihat Dokumen PDF](./docs/SKPL-SIM-Kos.pdf)

---

## Fitur Utama per Aktor (RBAC)

- **Pengelola Kos**
  - Dasbor ringkasan okupansi, pendapatan berjalan, tunggakan, dan aduan terbuka.
  - Manajemen unit kamar berbasis status (`Kosong`, `Terisi`, `Perbaikan`) serta fitur **Pindah Kamar** untuk kontrak aktif.
  - Verifikasi bukti transfer penghuni (terima cicilan/lunas atau tolak dengan alasan) & pengingat tunggakan.
  - Penanganan tiket pengaduan fasilitas penghuni.
- **Pemilik Kos**
  - Pemantauan performa bisnis melalui grafik pendapatan 6 bulan dan laporan operasional (PDF/Excel).
  - Pengaturan tarif dasar tipe kamar dan manajemen akun pengelola.
- **Penghuni Kos**
  - **Beranda:** Informasi kamar aktif, ringkasan tagihan berjalan, dan status aduan terakhir.
  - **Tagihan Saya:** Rincian nominal pokok, cicilan masuk, sisa tagihan, serta unggah bukti pembayaran.
  - **Riwayat Pembayaran:** Log transaksi penyetoran, status verifikasi, unggah ulang bukti ditolak, dan unduh kuitansi PDF.
  - **Pengaduan:** Pelaporan kerusakan fasilitas beserta pelacakan progres perbaikan.

## Struktur Proyek

```text
sim-kos/
├── index.html          # Prototipe antarmuka interaktif (HTML5, Tailwind CSS, Vanilla JS)
├── README.md           # Dokumentasi proyek
└── docs/               # Dokumen SKPL & pemodelan diagram UML
