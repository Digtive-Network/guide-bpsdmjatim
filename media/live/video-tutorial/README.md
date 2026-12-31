# Video tutorial membuat kursus

Aset video tutorial untuk halaman panduan pengajar. Semua berkas ditempatkan di `media/live/video-tutorial/` agar dapat diakses publik dari situs panduan di `/media/live/video-tutorial/<nama-berkas>`. Poster berupa WebP diambil dari bingkai video dan dipakai sebagai `poster` pada pemutar video.

Video berasal dari folder Google Drive `14dyBxc46b9BXbBXLu-8sijDV0-jpHJdx` (`Guide Legendbos`). Berkas MP4 disalin tanpa diubah dan checksum SHA-256 setiap berkas cocok dengan sumbernya.

| No | Judul | Berkas MP4 | Durasi | Ukuran | Halaman panduan |
|---|---|---|---|---|---|
| 01 | Membuka halaman kelola kursus | `01-membuka-halaman-kelola-kursus.mp4` | 32 detik | 1,7 MB | `content/01-pengajar/03-kursus/02-kelola-kursus` |
| 02 | Membuat kategori pelatihan | `02-membuat-kategori-pelatihan.mp4` | 50 detik | 2,7 MB | `content/01-pengajar/03-kursus/02-kelola-kursus` |
| 03 | Membuat kursus baru | `03-membuat-kursus-baru.mp4` | 49 detik | 3,2 MB | `content/01-pengajar/03-kursus/02-kelola-kursus` |
| 04 | Mode edit dan menata topik | `04-mode-edit-dan-menata-topik.mp4` | 56 detik | 3,4 MB | `content/01-pengajar/03-kursus/01-mode-edit-struktur` |
| 05 | Membuat grup peserta | `05-membuat-grup-peserta.mp4` | 46 detik | 2,7 MB | `content/01-pengajar/04-peserta/02-grup-penilaian-kelompok` |
| 06 | Menambahkan presensi dan sesi | `06-menambahkan-presensi-dan-sesi.mp4` | 76 detik | 4,4 MB | `content/01-pengajar/05-materi/03-presensi` |
| 07 | Mengunggah materi pembelajaran | `07-mengunggah-materi-pembelajaran.mp4` | 66 detik | 3,8 MB | `content/01-pengajar/05-materi/01-menambahkan-materi` |
| 08 | Menambahkan video pembelajaran | `08-menambahkan-video-pembelajaran.mp4` | 67 detik | 4,0 MB | `content/01-pengajar/05-materi/01-menambahkan-materi` |
| 09 | Membuat kuis dan soal evaluasi | `09-membuat-kuis-dan-soal-evaluasi.mp4` | 146 detik | 10,6 MB | `content/01-pengajar/06-penilaian/03-membuat-kuis` |
| 10 | Membuat sertifikat dan batasan akses | `10-membuat-sertifikat-dan-batasan-akses.mp4` | 92 detik | 6,3 MB | `content/01-pengajar/05-materi/05-sertifikat` |
| 11 | Verifikasi akhir dan penutup | `11-verifikasi-akhir-dan-penutup.mp4` | 37 detik | 2,2 MB | `content/01-pengajar/07-laporan/02-checklist-mutu` |
| 12 | Cara ubah data sertifikat | `12-cara-ubah-data-sertifikat.mp4` | 65 detik | 8,0 MB | `content/01-pengajar/05-materi/05-sertifikat` |

**Total:** 52,9 MB untuk 12 MP4 (total durasi sekitar 13 menit) dan 0,4 MB untuk 12 poster WebP. Semua video sudah berukuran kecil sehingga tidak perlu dikompres ulang. Setiap berkas berada di bawah batas 100 MB GitHub.

Setiap video disematkan di halaman panduan yang sesuai melalui daftar `videos` pada metadata YAML halaman tersebut. Pemutar video dirender oleh `themes/legendbos/pages/page.twig`. Setiap video memiliki poster WebP dengan nama yang sama di folder ini.
