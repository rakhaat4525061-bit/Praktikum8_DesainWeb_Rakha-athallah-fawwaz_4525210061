# Form Pendaftaran Seminar Web Development

Proyek ini adalah halaman **form pendaftaran seminar** yang dibuat dengan **HTML5** dan **CSS3**. Fokus tugasnya adalah memakai berbagai elemen form HTML beserta validasi bawaan browser, lalu menatanya dengan CSS agar rapi dan responsif. Tidak ada JavaScript yang dipakai.

## Identitas Pembuat

| | |
|---|---|
| **Nama** | Rakha Athallah Fawwaz |
| **NPM** | 4525210061 |
| **Mata Kuliah** | Desain Web |
| **Tugas** | Praktikum 8 (Form) |

## Struktur Folder

```text
Prak8/
│
├── Hasil Output/      # Tangkapan layar hasil tampilan website
│   ├── 1.png
│   ├── 2.png
│   └── 3.png
│
├── index.html         # Halaman form pendaftaran (struktur dan elemen form)
├── style.css          # Seluruh styling dan responsivitas
└── README.md          # Dokumentasi proyek
```

`index.html` memanggil CSS lewat tag berikut. Pastikan `href`-nya berupa path relatif supaya tetap berjalan saat folder dipindah ke komputer lain:

```html
<link rel="stylesheet" href="style.css">
```

## Penjelasan Website

Halaman ini berisi satu form pendaftaran yang dibagi menjadi dua bagian (`fieldset`), ditambah tombol kirim dan reset.

### 1. Data peserta

| Kolom | Elemen | Aturan validasi |
|---|---|---|
| Nama lengkap | `input type="text"` | Wajib, 3 sampai 60 karakter |
| NIM | `input type="text"` | Wajib, tepat 10 digit angka |
| Tanggal lahir | `input type="date"` | Wajib, maksimal 31 Desember 2010 |
| Email | `input type="email"` | Wajib, harus berformat email |
| Nomor telepon | `input type="tel"` | Opsional, 9 sampai 15 digit angka |
| Jenis kelamin | `input type="radio"` | Wajib pilih salah satu |
| Jenis peserta | `input type="radio"` | Wajib pilih salah satu (Mahasiswa atau Umum) |

### 2. Detail kegiatan

| Kolom | Elemen | Aturan validasi |
|---|---|---|
| Program studi | `select` | Wajib pilih salah satu |
| Jumlah tiket | `input type="number"` | Wajib, 1 sampai 5 |
| Website / portofolio | `input type="url"` | Opsional, harus berformat URL |
| Topik yang diminati | `input type="checkbox"` | Opsional, boleh pilih lebih dari satu (HTML, CSS, JavaScript) |
| Upload CV | `input type="file"` | Wajib, hanya PDF |
| Upload portofolio | `input type="file"` | Opsional, PDF, PNG, atau JPG |
| Alasan mengikuti kegiatan | `textarea` | Wajib, 20 sampai 300 karakter |
| Pernyataan data benar | `input type="checkbox"` | Wajib dicentang |

### 3. Tombol

- **Kirim pendaftaran** mengirim data ke `/daftar-kegiatan` dengan method `POST`. Atribut `enctype="multipart/form-data"` dipakai karena form menyertakan upload file.
- **Kosongkan form** mengembalikan semua isian ke kondisi awal.

Ada juga satu input tersembunyi (`type="hidden"`, nama `sumber`) yang menandai asal data pendaftaran.

## Fitur Tampilan

- Dua kartu putih di atas latar abu-biru muda, dengan lebar maksimal 760px dan rata tengah.
- Kolom yang berpasangan ditampilkan dua kolom di desktop dan satu kolom di layar kecil.
- Border input berubah biru saat difokus, merah saat isian tidak valid, dan hijau saat valid. Warna validasi baru muncul setelah pengguna mengisi kolom (`:user-invalid` dan `:user-valid`).
- Tombol upload file diberi gaya sendiri dengan `::file-selector-button`.
- Radio dan checkbox berwarna biru dengan `accent-color`.
- Efek hover dan transisi pada tombol dan input, yang dimatikan jika pengguna memilih `prefers-reduced-motion`.
- Atribut aksesibilitas: `label` terhubung ke input lewat `for` dan `id`, grup radio dan checkbox memakai `role` dan `aria-labelledby`.

## Teknologi

- **HTML5** untuk struktur dan elemen form semantik (`form`, `fieldset`, `legend`, `label`).
- **CSS3** untuk tata letak (Flexbox dan Grid), variabel warna (`:root`), pseudo-class validasi, dan media query.

## Cara Menjalankan

1. Salin semua file ke satu folder.
2. Buka `index.html` dengan browser (Chrome, Edge, Firefox, dan sejenisnya).
3. Isi form untuk mencoba validasinya. Tombol kirim akan menahan pengiriman selama ada kolom wajib yang belum valid.
4. Karena belum ada server yang menerima `/daftar-kegiatan`, pengiriman data yang valid hanya akan menghasilkan halaman error dari browser. Ini wajar untuk tugas yang hanya menilai tampilan dan validasi.

## Hasil Output

Tangkapan layar tampilan website tersimpan di folder `Hasil Output/` (`1.png`, `2.png`, dan `3.png`).