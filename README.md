# Simulasi CND x Aladin — Aplikasi Android

Kalkulator kredit pensiun (Product 5 · Fronting) untuk mitra Bank Aladin Syariah, dengan rumus yang dicocokkan
dengan kalkulator mitra Aladin di calc.capbnk.net. Data tersimpan di Firebase proyek `cnd-aladin` (terpisah dari
aplikasi Simulasi CND x Capital) dan tersinkron ke semua perangkat.

## Rumus Aladin (ringkas)
- Rate 10%/tahun anuitas, alokasi gaji 90%, biaya dimuka/admin/koordinasi 5/5/5%, lain-lain 6% (Pensiun) atau 5% (Pra Pensiun).
- Semua nominal dibulatkan ke bawah ke rupiah penuh. Sisa pembulatan biaya masuk ke biaya lain-lain.
- Blokir = bulan s.d. TMT (Pra Pensiun) + 2 bulan; bulan grace membayar bunga, sisanya angsuran.
  Pra Pensiun: blokir dikurangi (30 − hari bulan pertama) × plafon × 0,00027775.
- Status pensiun: Pensiun sendiri (plafon maks 600 jt) atau Janda (plafon maks 100 jt).
- Kode: fungsi `calc()` di `app/src/main/assets/www/index.html`. Uji: 61 pengecekan lawan kalkulator server, selisih 0 rupiah.

## Cara membuat APK
Push ke GitHub: workflow **Build APK** berjalan otomatis. Unduh artifact **SimulasiAladin-debug-apk** di tab Actions.
Tanpa keystore, APK memakai kunci debug dan tidak diterbitkan ke Releases.

### Kunci tanda tangan tetap (supaya update bisa dipasang di atas versi lama)
1. Buat keystore sekali saja dan simpan cadangannya di tempat aman (kehilangan keystore = tidak bisa update):
   `keytool -genkeypair -v -keystore aladin.jks -alias cnd -keyalg RSA -keysize 2048 -validity 10000`
2. Di GitHub: Settings › Secrets and variables › Actions, tambahkan
   `CND_KEYSTORE_B64` (isi: `base64 -w0 aladin.jks`) dan `CND_KEYSTORE_PASS` (password keystore).
3. Setelah itu build di cabang `main` menerbitkan `SimulasiAladin.apk` ke Releases, dipakai tombol "Unduh & pasang" di aplikasi.

## Server (Firebase proyek `cnd-aladin`)
1. Authentication › Sign-in method: aktifkan **Email/Password**.
2. Firestore Database (lokasi Jakarta) › Rules: tempel isi [`firebase/firestore.rules`](firebase/firestore.rules), lalu **Publish**.
3. Pertama kali aplikasi dibuka, layar login menampilkan **"Buat akun admin pertama"**. Staff lain ditambahkan dari menu Admin › Kelola Pengguna.
   Login memakai username; di Firebase Authentication tercatat sebagai `username@cnd-aladin.firebaseapp.com`.
4. Alternatif tanpa layar itu: isi secret `ADMIN_NAME`, `ADMIN_USERNAME`, `ADMIN_PASSWORD`, lalu jalankan workflow **Buat Admin Pertama** secara manual.

Firebase SDK diunduh otomatis saat build di GitHub Actions.

## Catatan
- Staff hanya melihat simulasinya sendiri; admin melihat semua simulasi, pengguna, dan log.
- Parameter produk bisa diubah admin di menu Parameter Produk (termasuk plafon maksimal status Janda).
- Portal calc.capbnk.net di dalam aplikasi (admin): pengajuan TIF, Data Approval, dan Pencairan Mitra memakai akun mitra Aladin.
- Kode aplikasi web ada di `app/src/main/assets/www/index.html`.
