# Session Backup — Handling Toolbox

Catatan requirement, keputusan, dan riwayat perubahan dari seluruh sesi chat pengembangan "Handling Toolbox" oleh Danendra bersama Claude. Dipakai sebagai referensi kalau mau lanjut development atau buka sesi baru.

Live preview (artifact, versi awal 2 tool): https://claude.ai/artifact/X8q1Q4AgnSQNeeCSPDF3Fz
Repo GitHub: `CS-Handling-Toolbox` (MIT) · Developer: Danendra Fahar Utama — https://github.com/danendrafau

---

## 1. Gambaran umum

- Website internal untuk membantu handling case CS, vanilla HTML/CSS/JS tanpa framework, static, di-host di GitHub Pages.
- Sidebar kiri berisi daftar tools, area kanan berganti sesuai tool yang dipilih.
- Urutan menu: **Voucher Leniency** → **SLA Calculator** → (versi lengkap) **Retry & Reallocate**.
- Halaman default saat dibuka: **Voucher Leniency**.
- Dark mode: toggle di sidebar (di atas daftar tools); tema awal mengikuti preferensi sistem/browser, dideteksi lewat script kecil inline di `<head>` supaya tidak ada kedipan tema.
- Judul: **Handling Toolbox**. Watermark di sidebar, di bawah list tools dan dipisah garis tipis: *"made with ☕ by Danendra · 2026"* (nama di-link ke GitHub).
- Favicon bertema toolbox (kotak hijau aksen `#2F6F4F` + ikon toolbox putih): `favicon.svg`, `.ico`, 16/32 px PNG, `apple-touch-icon.png`.

## 2. Varian project

| Varian | Isi | Catatan |
|---|---|---|
| **Lengkap** | Voucher, SLA, Retry & Reallocate | Perlu 1 file manual: `js/vendor/xlsx.full.min.js` (SheetJS) |
| **Lite** | Voucher, SLA | 100% offline tanpa langkah tambahan; README ada di dalam zip |

## 3. Struktur file (setelah dipecah per tool)

```text
index.html
css/  base.css · voucher.css · sla.css · retry-reallocate.css (lengkap saja)
js/   common.js · voucher.js · sla.js · retry-reallocate.js (lengkap saja)
js/vendor/xlsx.full.min.js   (lengkap saja, diunduh manual)
fonts/ IBMPlexMono-Regular.woff · IBMPlexMono-Bold.woff · OFL.txt
```

- `common.js` = utility bersama (namespace `HT`: copyText, pasteText, flashButton, page switching, theme). **Harus dimuat pertama.**
- Cache busting: `?v=N` di link CSS/JS; naikkan hanya untuk file yang berubah.
- Struktur awal (satu file → HTML/CSS/JS terpisah) dibuat Claude; pemecahan lebih lanjut per tool + `common.js` dilakukan Danendra sendiri.

---

## 4. Tool 1 — Voucher Leniency

- **Nominal kendala**: paste bebas (`Rp25.000`), otomatis difilter jadi angka saja (`25000`); tampil dengan prefix "Rp" dan gaya sama seperti field angka lain.
- **Jenis user** VIP / Reguler → mengisi otomatis persentase, minimal, maksimal (tetap bisa diedit):
  - VIP: 20%, min Rp10.000, max Rp50.000
  - Reguler: 10%, min Rp5.000, max Rp20.000
- **Hasil** = nominal × persentase, dibatasi min/max, **dibulatkan ke bawah (floor)**. Contoh 148.848 × 20% = 29.769,6 → **29.769**.
- **Template internal notes** otomatis (versi terbaru):

```text
Case ID: #{Case ID}
Amount: [hasil, angka polos tanpa "Rp" dan tanpa titik]
Seller/Buyer: Buyer
User ID: XXX
Voucher type: Voucher MP
Jenis Voucher (VIP/E2E/Non E2E): [mengikuti dropdown jenis user]
```

- Ada petunjuk di atas kotak template (tempel ke internal notes sistem CS) + tombol **Salin Template**.

## 5. Tool 2 — SLA Calculator

- Dropdown jenis SLA (urutan): **Hari kalender → Hari kerja → 24 Jam → Jam → Menit**. Tanpa preset, semua input custom.
- **Jam mulai** hanya tampil untuk "24 Jam" / "Jam" / "Menit". Ketiganya dihitung dalam satuan menit (skip Sabtu/Minggu/libur sesuai checkbox); sisa waktu untuk Menit tampil dalam menit ("X menit" / "X jam Y menit" / "X hari Y jam").
- 3 checkbox terpisah: **Sabtu, Minggu, Libur nasional** — selalu tampil di semua jenis, default tercentang **hanya** untuk "Hari kerja" (jenis lain default kosong; berpindah jenis mengatur ulang default ini).
- Catatan perilaku: untuk "Hari kalender", checkbox tampil tetapi tidak mempengaruhi hitungan (hari kalender = semua hari dihitung). Belum ada keputusan untuk mengubahnya.
- **Tenggat**: tanggal lengkap tanpa singkatan; hari kalender/kerja tanpa jam; 24 Jam/Jam disertai jam + akhiran **WIB**. Tombol **Salin** tenggat.
- **Sisa waktu** memakai satuan sesuai jenis SLA (hari kerja → hari kerja, dst). Status: Aman / Mendekati deadline / Lewat SLA.
- **Hari libur**: data resmi SKB Tiga Menteri **2026 & 2027** (dari screenshot yang diberikan Danendra), tab per tahun.
- **Tambah tanggal libur/cuti bersama**: pilih tanggal (+ keterangan opsional); ditaruh di bawah tabel (tidak diurutkan) dengan warna berbeda + label "Custom"; langsung mempengaruhi hitungan. Validasi: tanggal kosong → border merah. Hanya berlaku selama sesi browser.

## 6. Tool 3 — Retry & Reallocate (dibuat Danendra sendiri, versi lengkap saja)

- Menghasilkan file untuk proses **Retry Pick Up (.xlsx)** dan **Reallocate (.csv)** sesuai template resmi tim.
- Input: **IDSLSTN** (wajib untuk keduanya) dan **Case ID** (wajib hanya untuk Retry Pick Up); masing-masing punya tombol paste dari clipboard; normalisasi input (trim, uppercase).
- Retry Pick Up xlsx: sheet `LM-template` + sheet referensi (time zone, tracking code); timestamp dihitung dalam WIB (+30 menit dari sekarang) dengan konversi timezone yang benar.
- Ada card "Referensi" berisi link ke slide tutorial dan 2 template Google Sheets asli.
- **Proteksi CSV/Excel formula injection** ditambahkan Claude: fungsi `rrSanitizeCell()` memberi prefix `'` pada value yang diawali `= + - @ tab CR` sebelum ditulis ke cell (nama file & field input tidak berubah). Setelah mengganti `js/retry-reallocate.js`, naikkan `?v=1` → `?v=2` di `index.html`.

---

## 7. Keputusan teknis & riwayat perubahan penting

1. Dark mode awalnya tidak jalan karena atribut `data-theme` di-set ke `<body>` sedangkan CSS membaca `:root` → dipindah ke `<html>`.
2. Sidebar tidak ikut memanjang saat konten panjang karena `height: 100%` → diganti `min-height`.
3. Teks di elemen berwarna (status pill, checkbox aktif, tab aktif, badge Custom, tombol "Disalin") dibuat putih saat dark mode.
4. Tambah-libur sempat terasa tidak jalan karena gagal diam-diam saat tanggal kosong → ditambah validasi visual; baris custom dibuat tidak diurutkan + highlight.
5. Cache GitHub Pages: ditambahkan cache busting `?v=N`.
6. Repo dibersihkan manual oleh Danendra: file lama `css/style.css` & `js/script.js` dihapus, `<title>` diperbaiki.
7. **Offline**: Google Fonts CDN dihapus; font UI → system-font stack; IBM Plex Mono di-embed lokal (`.woff`, lisensi OFL). SheetJS dipindah ke `js/vendor/` (harus diunduh manual karena sandbox Claude tidak bisa mengunduh file pihak ketiga). Versi Lite menghapus dependensi ini sepenuhnya.
8. Link eksternal yang tersisa (GitHub di watermark, link Referensi Google Docs/Sheets) hanya klik-untuk-buka, bukan resource yang dimuat aplikasi.

## 8. Status & item terbuka

- [x] Voucher Leniency, SLA Calculator, Retry & Reallocate berfungsi
- [x] Versi Lite offline siap pakai
- [x] README Lite dan session backup ini
- [ ] Versi Lengkap: unduh `xlsx.full.min.js` ke `js/vendor/` agar Retry & Reallocate jalan offline
- [ ] Versi Lengkap: ganti `js/retry-reallocate.js` (proteksi injection) + naikkan `?v=2`
- [ ] Pasang tag favicon di `<head>` `index.html` dan upload file favicon ke root repo (kalau belum)
- [ ] Opsional: simpan tanggal libur custom ke `localStorage` (saat ini hilang saat refresh)
- [ ] Opsional: perbarui README versi Lengkap bila ada perubahan offline/fonts
- [ ] Konfirmasi: baris `Jenis Voucher (VIP/E2E/Non E2E)` saat ini mengikuti dropdown apa adanya (VIP / Reguler). Kalau "Reguler" harus jadi E2E atau Non E2E, atau dropdown diganti jadi VIP/E2E/Non E2E (dengan persentase/min/max masing-masing), perlu diatur ulang.
- [ ] Ide tool berikutnya: belum ditentukan

## 9. Catatan untuk sesi berikutnya

- Bahasa komunikasi: Indonesia, santai tapi jelas.
- Danendra aktif mengembangkan sendiri di luar chat; kalau mengunggah zip terbaru, analisa dulu sebelum mengubah, dan hindari menimpa perubahan manual (misalnya `<title>`) dengan mengirim ulang file utuh — lebih aman kirim patch per file.
- Batasan sandbox Claude: tidak bisa mengunduh library/font pihak ketiga; tidak ada rasterizer SVG (preview ikon dilakukan lewat Pillow).
