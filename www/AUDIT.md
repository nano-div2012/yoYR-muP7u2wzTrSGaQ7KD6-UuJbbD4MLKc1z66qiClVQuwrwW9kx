# NEXORA MUSIC: Audit V3/V4 dan log pengembangan V5 (21 Des 2026)

## 1. Perbandingan
V3 dan V4 sama-sama satu file index.html (HTML/CSS/JS). Tidak ada proyek native. V4 dipilih sebagai basis; UI-nya dipertahankan.

| Uji otomatis (Chromium headless, WAV hening) | V3 | V4 | V5 |
|---|---|---|---|
| Auto-next | FAIL | PASS | PASS |
| Next/Previous | FAIL | PASS | PASS |
| Pause | PASS | PASS | PASS |
| Seek | FAIL | PASS | PASS |
| Autoplay off dihormati | PASS* | FAIL | PASS |
| Library bertahan setelah reload | FAIL | PASS | PASS |
| Hapus file lokal permanen | FAIL (tidak ada tombol) | PASS | PASS |
| Queue lalu kembali ke daftar asal | NOT TESTED | NOT TESTED | PASS |

*V3 lolos hanya untuk kasus ini; auto-next V3 sendiri gagal.

## 2. Berfungsi di kode (belum tentu diuji)
Import lokal, favorit, riwayat, playlist (buat/hapus/tambah), lirik manual, sleep timer, backup JSON, tema.

## 3. Rusak atau belum ada di V4 (dari pembacaan kode)
- Toggle autoplay mati (regresi).
- Daftar playback tertimpa oleh pencarian/trending, sehingga Next melompat ke daftar lain.
- Lagu di playlist bisa "Track tidak ditemukan" setelah restart.
- Favorit menimpa hasil pencarian dengan daftar yang salah.
- Crossfade, EQ, visualizer hanya preferensi tanpa efek. Album/artis/genre belum ada.

## 4. Playback (V4)
Tidak ada penjaga race saat ganti lagu cepat; queue menghapus konteks daftar; shuffle tanpa urutan (Previous acak, tak pernah selesai); hapus lagu menggeser indeks; listener timeupdate ganda; crossorigin="anonymous" berisiko menggagalkan stream.

## 5. Penyimpanan (V4)
store.clear() lalu tulis ulang: import saat restore belum selesai (atau restore gagal) dapat menghapus library. Kegagalan simpan diam-diam. Queue/shuffle/repeat tidak disimpan. Restore backup tidak memvalidasi tipe.

## 6. Kompatibilitas Android (NOT TESTED di perangkat)
Bergantung pada wrapper Web2APK: pemilih file, unduhan blob (backup), tautan luar, ketahanan IndexedDB. Tanpa native: tidak ada notifikasi, lock screen, Bluetooth, audio focus, overlay; background playback tidak terjamin.

## Perbaikan V5
Akar masalah di atas (bagian 3-5): konteks playback terpisah dari tampilan, urutan shuffle, token anti-race, queue persisten + naikkan urutan, tulis/hapus per item (nama database sama), autoplay dipulihkan, validasi backup.
File diubah: index.html, README.txt. Dependensi baru: tidak ada.

Status: perbaikan race, playlist setelah restart, favorit, validasi backup, sleep timer, shuffle/repeat: NOT TESTED. Audius stream: NOT TESTED (tanpa internet). APK/Gradle: BLOCKED (belum ada proyek native).

## 7. Arsitektur yang disarankan
Kotlin: Media3 ExoPlayer + MediaSessionService sebagai satu-satunya pemilik queue dan state; Room untuk library; SAF dengan izin URI persisten (tanpa menyalin blob); UI WebView lewat bridge, atau Compose.

## 8. Rencana berikutnya
1. Uji V5 di ponsel.
2. Proyek native: service Media3, notifikasi, audio focus, SAF.
3. Metadata/artwork, album/artis, kelola isi playlist, play next.
4. EQ, crossfade, lirik LRC; lalu polesan UI.
