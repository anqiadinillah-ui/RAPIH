# RAPIH.

**Ruang Arsip, Persuratan, Informasi, dan Histori Sekolah**

RAPIH adalah aplikasi web untuk tata kelola administrasi sekolah. Aplikasi ini membantu tata usaha mencatat surat, kepala sekolah memberi persetujuan dan disposisi, dan wakasek menindaklanjuti tugas, semuanya dalam satu ruang kerja.

## Fitur

| Fitur | Fungsi |
|---|---|
| Dashboard | Ringkasan aktivitas administrasi |
| Persuratan | Semua surat, surat masuk, dan surat keluar, masing-masing dengan kategori (undangan, pemberitahuan, tugas, keterangan, dan kategori buatan sendiri) |
| Surat masuk | Unggah atau foto surat, baca otomatis (OCR) nomor, tanggal, pengirim, tujuan, perihal, lampiran, dan ringkasan isi |
| Surat keluar | Pilih jenis surat, isi tujuan, perihal, tanggal, dan isi, lalu RAPIH menyusunnya dengan template otomatis |
| Pengajuan & Persetujuan | Konsep diperiksa kepala sekolah (setuju atau revisi), keputusan dicatat admin beserta tanggal dan metodenya |
| Unduh PDF | Surat yang disetujui diunduh sebagai PDF lengkap dengan kop dan tanda tangan |
| Disposisi | Arahan kepala sekolah dan tindak lanjut wakasek |
| Arsip Digital | Penyimpanan dan pencarian dokumen terpusat |
| Pengingat Dokumen | Pengingat masa berlaku dokumen |
| Histori Aktivitas | Catatan aktivitas pengguna |
| Laporan | Filter periode (harian, mingguan, bulanan, tahunan, rentang tanggal), jenis, kategori, dan status |
| Pengaturan | Identitas sekolah, manajemen pengguna, hak akses, kategori arsip, backup data, tentang RAPIH |

## Pengguna dan hak akses

| Pengguna | Hak akses |
|---|---|
| Admin | Mengelola surat, arsip, pencatatan, dan laporan |
| Kepala sekolah | Melihat seluruh data, memberi disposisi, menyetujui surat, dan memantau laporan |
| Wakasek | Mengakses surat dan dokumen sesuai kewenangannya, memberi tindak lanjut, dan mengajukan konsep surat |

### Akun percobaan

| Username | Password | Peran |
|---|---|---|
| `admin` | `rapih123` | Admin |
| `kepsek` | `rapih123` | Kepala sekolah |
| `wakasek` | `rapih123` | Wakasek |

> Ganti akun bawaan ini lewat **Pengaturan, Manajemen Pengguna** sebelum dipakai sungguhan.

## Alur persetujuan surat keluar

1. Admin membuat konsep surat di RAPIH. Statusnya menjadi **Menunggu Pemeriksaan**.
2. Admin menyampaikan konsep kepada kepala sekolah, bisa lewat dokumen cetak, bertemu langsung, atau cara yang biasa dipakai sekolah.
3. Kepala sekolah memeriksa dan memutuskan: setuju atau minta revisi.
4. Admin memperbarui status di RAPIH dan mencatat hasil, tanggal, dan metode persetujuannya.
5. Surat final bisa diunduh sebagai PDF, lalu diarsipkan di arsip surat keluar.

## Cara menjalankan

Seluruh aplikasi ada dalam satu berkas, `index.html`.

- **Penuh (disarankan):** buka lewat tautan RAPIH di claude.ai oleh pemiliknya. Semua fitur berjalan, termasuk penyimpanan permanen, unggah berkas, OCR, dan unduhan.
- **Lokal atau GitHub Pages:** buka `index.html` di peramban. Fitur dasar berjalan dan data disimpan di `localStorage` peramban itu saja. Unggah berkas, OCR, unduh PDF, dan unduh cadangan **tidak tersedia** di luar claude.ai.

## Keterbatasan saat ini

- Login masih berupa pemilahan peran di dalam halaman, belum pengamanan sungguhan. Jangan menyimpan data sensitif di versi ini.
- OCR dilakukan oleh Claude dari foto atau gambar surat. Hasilnya harus diperiksa manusia sebelum disimpan. PDF diarsipkan tanpa dibaca otomatis.
- Data di `localStorage` hilang jika cache peramban dihapus. Gunakan **Backup Data** secara rutin.

## Rencana pengembangan

Agar RAPIH bisa dipakai sekolah tanpa bergantung pada claude.ai:

- [ ] Backend dan database (misalnya PostgreSQL atau Supabase)
- [ ] Login sungguhan dengan pemeriksaan peran di server
- [ ] Penyimpanan berkas di storage server
- [ ] OCR di server
- [ ] Notifikasi pengingat dokumen lewat email atau WhatsApp

## Palet warna

| Nama | Kode |
|---|---|
| Cream | `#F7F0E8` |
| Terracotta | `#B96843` |
| Caramel | `#C9824A` |
| Honey | `#E9B44C` |
| Espresso | `#30231D` |
| Warm White | `#FFFDF9` |

## Struktur repositori

```
rapih/
├── index.html   # aplikasi RAPIH (satu berkas)
└── README.md    # dokumen ini
```

## Menautkan repositori di RAPIH

Salin alamat repositori ini (misalnya `https://github.com/namakamu/rapih`), lalu tempel di **Pengaturan, Tentang RAPIH, Tautan repositori**.
