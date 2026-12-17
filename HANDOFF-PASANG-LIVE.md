# HANDOFF — pasang zip terbaru ke server live (untuk chat lain)

Tulis 2026-12-10. Tempel isi file ini sebagai pesan pertama di chat baru yang
punya akses browser (Claude in Chrome / browser di samping / computer use).
Baca juga `SESSION-HANDOFF.md` di repo untuk konteks penuh.

## Tujuan (satu-satunya tugas)
Pasang paket terbaru ke hosting cPanel `factory.amorgroup.id`, lalu cek bahwa
akun driver bisa masuk. Pengguna (bahasa Indonesia, pesan singkat) sudah/akan
login cPanel SENDIRI di browser. **Jangan minta atau menyimpan password
cPanel/aplikasi di chat.**

## Kenapa
Akun `Driver1` login di halaman Admin/Divisi (`/api/_admin-login/`) dan
ditolak ("login berhasil, tapi bukan ADMIN, PPIC, …"). Perbaikan: akun driver
di halaman itu kini diarahkan otomatis ke Portal Driver `/api/_driver-uat/`.
Tes OPLOGIN-20 lolos (20 tes login operator, 0 gagal). Hanya file PHP, **tanpa
migrasi**.

## Berkas yang dipasang
- Repo `fitriiisatya-rgb/Factory`, branch **`claude/gracious-heisenberg-m16irt`**
  (tidak ada `master`/`main`), commit **`1db2a0f`** atau yang lebih baru (memuat dua perbaikan login: driver di halaman Admin → Portal Driver, dan Admin di halaman login Driver → Admin UI; tes OPLOGIN-20/21).
- Zip: **`dist/amor-factory-retur-toko.zip`** di commit itu (sha256 diawali
  `6a8352d7519ec83d`, ~1,2 MB, 353 berkas). Akar zip = folder `api/`.
  Salinan lama `amor-factory-2026-12-10-login-driver.zip` (hanya perbaikan pertama) dan `amor-factory-2026-12-17-login-admin-driver.zip` (keduanya) pernah dikirim ke
  pengguna di chat sebelumnya (mungkin sudah ada di Downloads mereka).
- Zip tidak berisi `config.php` (sengaja). **Jangan hapus/timpa
  `api/app/config/config.php` di server.**

## Langkah (cPanel → File Manager)
1. Buka `public_html/factory` (docroot = folder ini; `api/` adalah subfolder).
2. Upload zip. Pilih zip → **Extract** ke `/public_html/factory`, timpa file lama.
3. Hapus file zip dari server.
4. Verifikasi: `public_html/factory/api/_admin-login/index.php` memuat
   `Location: /api/_driver-uat/`; lalu minta pengguna/driver login `Driver1`
   lewat `/api/_admin-login/` — hasil benar: langsung masuk Portal Driver.
5. Kalau tampilan lama masih muncul: cache browser (hard refresh).

## Larangan
- Tulis ke server live hanya untuk pemasangan ini. Jangan jalankan alat reset
  (`_reset-transaksi`, `_hapus-uji-retur`), jangan ubah data/pengaturan.
- Jangan unggah file kunci (`*.p12`, keystore) ke `public_html`.
- Jangan cetak/simpan password, token, atau kunci API.

## Belum selesai / jangan lupa
- Hari ini, di sesi asal, pemasangan **belum terkonfirmasi** (sesi itu tidak
  punya browser). Pastikan hasil cek di langkah 4.
- Setelah itu: saran ke pengguna untuk menghapus zip dari server.
- Di luar tugas ini (jangan dikerjakan tanpa diminta): ganti password Admin1,
  cabut kunci API finhub yang pernah terekspos, pertanyaan "di master"
  (tidak ada branch master).
