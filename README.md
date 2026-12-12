# My Personal Desktop

Dashboard produktivitas pribadi yang tenang: jam, to-do, jadwal, kalender (harian/mingguan/bulanan),
habit, pomodoro, catatan, syukur & refleksi, serta riwayat lengkap per tanggal.
Semua data tersimpan di Mac Anda sendiri (IndexedDB di browser). Tidak ada data yang dikirim ke mana pun.

## Isi folder
- `index.html` – seluruh aplikasi
- `manifest.webmanifest`, `sw.js`, `icons/` – agar bisa di-install dan jalan offline

---

## LANGKAH 1 – Online-kan aplikasinya (sekali saja, gratis)
Aplikasi perlu alamat web `https://`, bukan file yang di-double-click.

1. Buka **github.com** → login (atau daftar gratis).
2. Klik **+** (kanan atas) → **New repository**.
3. Nama repository: `my-desktop` → pilih **Public** → klik **Create repository**.
4. Klik link **uploading an existing file**.
5. Ekstrak `my-desktop.zip` di Mac, lalu seret **semua isinya** (index.html, manifest.webmanifest,
   sw.js, README.md, dan folder icons) ke halaman upload → klik **Commit changes**.
   - Pastikan folder `icons` ikut terunggah. Kalau tidak, unggah isinya lewat
     **Add file → Upload files** dan beri nama `icons/` sebelum nama file.
6. Masuk ke **Settings** (di repository) → menu kiri **Pages**.
7. Di bagian *Branch*, pilih **main** dan **/(root)** → klik **Save**.
8. Tunggu 1–2 menit, lalu refresh. Alamat aplikasi akan muncul:
   `https://NAMA-USER-ANDA.github.io/my-desktop/`
9. Buka alamat itu di browser untuk memastikan aplikasinya tampil.

---

## LANGKAH 2 – Jadikan wallpaper interaktif
1. Buka **App Store** → cari **Plash** → install (gratis).
2. Buka Plash. Ikonnya muncul di **menu bar** (pojok kanan atas layar).
3. Klik ikon Plash → **Add Website**.
4. Masukkan alamat dengan tambahan `?wallpaper` di akhir:
   `https://NAMA-USER-ANDA.github.io/my-desktop/?wallpaper`
5. Dashboard sekarang menjadi wallpaper desktop Anda.
6. Untuk **mengklik/mengetik** di wallpaper: klik ikon Plash → nyalakan **Browsing Mode**.
   Matikan lagi jika ingin memakai desktop seperti biasa.
   - Tips: di pengaturan Plash, buat *keyboard shortcut* untuk Browsing Mode agar cepat.
7. Agar Plash otomatis berjalan saat Mac menyala: di pengaturan Plash, aktifkan **Launch at Login**.
8. Jika ada bagian yang tertutup menu bar atau Dock: buka dashboard → **Settings** →
   **Wallpaper mode** → ubah **Menu bar space** (atas) dan **Dock space** (bawah).

---

## (Opsional) Pakai sebagai aplikasi biasa
- **Chrome:** buka alamatnya → klik ikon *Install* di address bar → **Install**.
- **Safari (macOS Sonoma ke atas):** buka alamatnya → menu **File → Add to Dock**.
- Agar terbuka otomatis: **System Settings → General → Login Items** → tambahkan "My Desktop".

---

## PENTING soal data
- Setiap tempat menyimpan datanya **sendiri-sendiri**: Plash, Chrome, dan Safari **tidak berbagi data**.
  Pilih **satu** tempat untuk dipakai setiap hari (misalnya Plash sebagai wallpaper).
- Buat cadangan rutin (misalnya seminggu sekali): **Settings → Export JSON**.
  File cadangan bisa dipulihkan kapan saja lewat **Settings → Import JSON**.
- Item contoh bisa dihapus lewat **Settings → Remove sample items**.

## Pintasan keyboard
`1` `2` `3` pindah halaman · `N` tugas baru · `E` acara baru · `P` mulai/jeda pomodoro ·
`←` `→` geser kalender · `T` hari ini · `D` `W` `M` tampilan hari/minggu/bulan · `Esc` tutup dialog
