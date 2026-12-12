# Handling Toolbox — Lite

Versi ringan dari Handling Toolbox: internal web toolbox untuk membantu proses handling case secara lebih cepat, konsisten, dan praktis.

Versi **Lite** hanya berisi 2 tools — **Voucher Leniency** dan **SLA Calculator** — dan dirancang bisa berjalan **100% offline**, tanpa internet, tanpa library eksternal, dan tanpa langkah download tambahan.

Dibuat dengan HTML, CSS, dan JavaScript vanilla tanpa framework. Struktur kode dipisahkan per fitur supaya mudah dikembangkan dan di-debug.

---

## Tools

### 1. Voucher Leniency

Menghitung nominal voucher kompensasi berdasarkan:

- Nominal kendala (paste bebas, misal `Rp25.000` — otomatis difilter jadi angka saja)
- Jenis user: VIP / Reguler
- Persentase voucher
- Minimal voucher
- Maksimal voucher

Nilai default:

| Jenis user | Persentase | Minimal | Maksimal |
|------------|-----------:|--------:|---------:|
| VIP        | 20%        | Rp10.000 | Rp50.000 |
| Reguler    | 10%        | Rp5.000  | Rp20.000 |

Persentase, minimal, dan maksimal terisi otomatis sesuai jenis user, tetapi tetap bisa diedit manual.

Aturan perhitungan:

- Hasil = nominal × persentase, lalu dibatasi minimal & maksimal
- Hasil **dibulatkan ke bawah** (bukan ke nilai terdekat). Contoh: 148.848 × 20% = 29.769,6 → **29.769**

Fitur tambahan:

- Template internal notes otomatis terisi:

  ```text
  Case ID: #{Case ID}
  Amount: 29769
  Seller/Buyer: Buyer
  User ID: XXX
  Voucher type: Voucher MP
  Jenis Voucher (VIP/E2E/Non E2E): VIP
  ```

  `Amount` berupa angka polos (tanpa "Rp" dan tanpa titik); `Jenis Voucher` mengikuti dropdown jenis user; baris lain tetap.
- Tombol **Salin Template**

File terkait: `js/voucher.js`, `css/voucher.css`

---

### 2. SLA Calculator

Menghitung tenggat (due date) penanganan case.

Jenis SLA (urutan dropdown):

1. Hari kalender
2. Hari kerja
3. 24 Jam
4. Jam
5. Menit

Opsi pengecualian (checkbox terpisah): **Sabtu**, **Minggu**, **Libur nasional**. Checkbox selalu tampil di semua jenis SLA, tetapi default tercentang **hanya** saat memilih "Hari kerja".

Aturan tampilan:

- Field **Jam mulai** hanya muncul untuk "24 Jam", "Jam", dan "Menit"
- Hari kalender / Hari kerja → tenggat ditampilkan sebagai tanggal lengkap tanpa jam
- 24 Jam / Jam / Menit → tenggat ditampilkan lengkap beserta jam dan akhiran **WIB**
- **Sisa waktu** mengikuti satuan jenis SLA yang dipilih

Fitur tambahan:

- Status SLA: Aman / Mendekati deadline / Lewat SLA
- Tombol **Salin** tenggat
- Daftar hari libur nasional **2026 & 2027** (data resmi SKB Tiga Menteri) dengan tab per tahun
- Tombol **+ Tambah tanggal libur / cuti bersama** — tanggal tambahan muncul di bagian bawah tabel dengan warna berbeda dan langsung ikut dihitung

> Data hari libur ditanamkan langsung di `index.html`. Tanggal tambahan yang dimasukkan lewat aplikasi hanya berlaku selama sesi browser dan belum disimpan permanen (belum memakai `localStorage`).

File terkait: `js/sla.js`, `css/sla.css`

---

## Tampilan

- Sidebar kiri berisi daftar tools (Voucher Leniency lebih dulu, lalu SLA Calculator)
- Halaman default saat dibuka: **Voucher Leniency**
- Dark mode — tema awal otomatis mengikuti pengaturan sistem/browser, bisa diganti lewat toggle di sidebar

---

## Mode Offline

Versi Lite tidak membutuhkan koneksi internet untuk berjalan:

- Tidak ada CDN, tidak ada library pihak ketiga
- Font teks memakai font bawaan sistem (`-apple-system`, `Segoe UI`, dst)
- Font angka/tanggal (**IBM Plex Mono**) sudah disertakan lokal di folder `fonts/` (lisensi SIL OFL, lihat `fonts/OFL.txt`)

Satu-satunya hal yang butuh internet hanyalah link eksternal yang sifatnya klik-untuk-buka (misalnya link GitHub di watermark) — bukan bagian dari fungsi aplikasi.

---

## Struktur Project

```text
handling-toolbox-lite/
├── index.html
├── README.md
├── css/
│   ├── base.css        ← tema, dark mode, layout, komponen umum, @font-face
│   ├── voucher.css     ← style khusus Voucher Leniency
│   └── sla.css         ← style khusus SLA Calculator
├── js/
│   ├── common.js       ← utility bersama (namespace HT), page switching, theme toggle
│   ├── voucher.js      ← logic Voucher Leniency
│   └── sla.js          ← logic SLA Calculator
└── fonts/
    ├── IBMPlexMono-Regular.woff
    ├── IBMPlexMono-Bold.woff
    └── OFL.txt
```

Urutan load JavaScript (penting, jangan dibalik):

```text
common.js → voucher.js → sla.js
```

`common.js` harus dimuat pertama karena berisi fungsi yang dipakai tool lain.

---

## Menambahkan Fitur Baru

1. Tambahkan nav item di sidebar `index.html`:

   ```html
   <div class="nav-item" data-page="nama-fitur"><span class="ic">🧩</span> Nama Fitur</div>
   ```

2. Tambahkan page container:

   ```html
   <div class="page" id="page-nama-fitur"> ... </div>
   ```

3. Buat `css/nama-fitur.css` dan `js/nama-fitur.js` sendiri, lalu daftarkan di `index.html` (CSS di `<head>`, JS di bawah setelah `common.js`).
4. Taruh logic fitur di file JS-nya sendiri — jangan dicampur ke tool lain.

---

## Cache Busting

File CSS dan JS dimuat dengan query version:

```html
<link rel="stylesheet" href="css/sla.css?v=1">
<script src="js/sla.js?v=1" defer></script>
```

Kalau perubahan sudah di-deploy tapi browser masih menampilkan versi lama, naikkan nomor versinya (`?v=1` → `?v=2`). Cukup naikkan untuk file yang berubah saja.

---

## Menjalankan Secara Lokal

Project ini static website — tidak butuh backend atau database.

Cara paling sederhana: download / clone repository, lalu buka `index.html` langsung di browser (double-click, tanpa internet).

Alternatif dengan local server:

```bash
python -m http.server 8000
```

lalu buka `http://localhost:8000`.

---

## Deploy ke GitHub Pages

1. Buat repository GitHub (atau pakai yang sudah ada).
2. Upload seluruh isi folder ini — struktur folder harus tetap sama.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**: Source `Deploy from a branch`, Branch `main`, Folder `/ (root)`.
5. Simpan. GitHub Pages akan memberikan URL deployment.

---

## Troubleshooting

**Perubahan kode tidak muncul setelah commit**
Biasanya karena cache browser. Coba hard refresh (`Ctrl+Shift+R` / `Cmd+Shift+R`), atau buka di jendela Incognito, lalu naikkan nomor `?v=` file yang berubah. GitHub Pages juga kadang butuh beberapa menit untuk propagasi CDN.

**Fitur tidak berjalan sama sekali**
Buka DevTools → Console dan cek error merah. Penyebab paling umum: urutan script salah (`common.js` harus pertama) atau struktur folder `css/` `js/` `fonts/` berubah.

**Font angka terlihat beda**
Pastikan folder `fonts/` ikut ter-upload dan sejajar dengan `css/`. Kalau file font tidak terbaca, tampilan otomatis memakai font monospace bawaan sistem — fungsi tetap normal.

---

## Perbedaan dengan Versi Lengkap

| | Lite | Lengkap |
|---|---|---|
| Voucher Leniency | ✅ | ✅ |
| SLA Calculator | ✅ | ✅ |
| Retry & Reallocate | ❌ | ✅ |
| Library eksternal (SheetJS) | tidak perlu | perlu `js/vendor/xlsx.full.min.js` |
| Langkah setup offline | tidak ada | download 1 file library |

---

## Lisensi & Kredit

- Dibuat oleh [Danendra](https://github.com/danendrafau) · 2026
- Font IBM Plex Mono — © IBM Corp., lisensi SIL Open Font License 1.1 (`fonts/OFL.txt`)
