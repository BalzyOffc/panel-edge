# Glass Edge

Panel Edge, Dynamic Island, dan keyboard bergaya *liquid glass* untuk Android 8.0+.
Ditulis dengan Java, satu-satunya library tambahan adalah ZXing core (untuk pemindai QR).

Versi saat ini: **1.18.1**

## Daftar isi
- [Fitur](#fitur)
- [Memasang](#memasang)
- [Izin yang dipakai](#izin-yang-dipakai)
- [Keamanan dan privasi](#keamanan-dan-privasi)
- [Catatan](#catatan)
- [Lisensi](#lisensi)

## Fitur

### Panel Edge
- Alat: Senter, Screenshot, Home, Volume -/+, Riwayat notifikasi, Pengaturan. Urutan dan pilihan alat bisa diatur.
- Semua ikon berupa SVG vector (sumber di `icons-svg/`, versi Android di `res/drawable/i_*.xml`).

### Dynamic Island
- **25 model notifikasi**, ukuran bisa diatur, status pengisian daya.
- 16 model dasar: Kaca Gelap, Kaca Terang, Hitam Pekat, Samudra, Neon Ungu, Mint Segar, Senja, Kartu Putih, Satu Baris, Garis Aksen, Titik Aksen, Ikon Kanan, Tanpa Ikon, Neon Garis, Kapsul Mungil, Terminal, dan Rose.
- 9 model gaya EdgeMask (v1.18): **Liquid Glass, Apple, Apple 15, Dynamic Island, Dynamic Island 2, Ikon Besar, Ripple, Ripple 2, Samsung**.
  - Apple, Apple 15, dan Dynamic Island memakai foto kontak bila ada, dengan lencana ikon aplikasi di pojoknya.
  - Ripple dan Ripple 2 punya gelombang animasi di latar.
  - Samsung berupa kapsul satu baris dengan teks berjalan.
- **Efek lensa kaca** (model Liquid Glass): isi layar di belakang island diperbesar, tepi lebih kuat dan bagian tengah lebih lembut. Butuh Aksesibilitas dan Android 11+; tanpa itu tampil sebagai kaca biasa.
- Pemilih model berupa daftar langsung di halaman, tanpa dialog.
- Notifikasi dengan aksi balas (WhatsApp dan sejenisnya): tombol **Balas** dan **Tandai dibaca** langsung di island dan di Riwayat.
- Kode OTP di notifikasi bisa disalin otomatis (bisa dimatikan).
- Musik: ikon aplikasi pemutar berputar, equalizer bergerak, ketuk untuk kontrol dan lirik.

### Keyboard (v1.17)
- Tampilan kaca dengan ikon SVG; tombol alat (papan klip, emoji, simbol, seni teks, pengaturan) kecil di baris atas dan berganti jadi saran kata saat mengetik.
- Ukuran bebas: seret garis kecil di atas keyboard, atau pakai slider di Pengaturan.
- Foto latar dari galeri, tingkat redup bisa diatur.
- Autocorrect: membetulkan huruf tertukar, berlebih, hilang, dan salah tombol. Ketuk kata asli di baris saran untuk mempertahankannya; hapus sekali setelah koreksi untuk membatalkan.
- Pratinjau huruf saat ditekan, tahan huruf untuk karakter lain, geser di spasi untuk memindah kursor.
- Papan klip bisa menyematkan teks; emoji punya 8 kategori plus "terbaru".
- Huruf besar otomatis di awal kalimat, spasi dua kali jadi titik, dua kali Shift untuk kunci.

## Memasang

### Build dari HP lewat GitHub
1. Buat repository baru di github.com.
2. Add file > Upload files: unggah file zip proyek (jangan diekstrak; nama bebas, mis. "GlassEdge (1).zip"), lalu Commit.
3. Add file > Create new file, nama: `.github/workflows/build.yml`, tempel isi `build.yml`, Commit.
4. Tab Actions > Build APK > tunggu centang hijau.
5. Buka hasil run > Artifacts > GlassEdge-apk. Ekstrak, pasang APK-nya.

### Pertama kali dipakai
Buka aplikasi, baca halaman **Panduan** (muncul otomatis saat pertama dibuka), ikuti langkah 1 sampai 4, lalu tekan "Mulai".

### Memperbarui dari versi sebelum 1.18.1
Matikan lalu nyalakan lagi layanan Aksesibilitas Glass Edge. Izin ambil gambar layar untuk efek lensa baru berlaku setelah layanan dinyalakan ulang.

## Izin yang dipakai

Aplikasi hanya meminta izin yang dipakai fiturnya.

| Izin | Untuk apa |
|---|---|
| Tampil di atas aplikasi lain (`SYSTEM_ALERT_WINDOW`) | Menggambar panel dan island |
| Akses notifikasi (listener) | Membaca notifikasi untuk ditampilkan di island dan Riwayat, serta kontrol musik |
| Aksesibilitas | Island di atas status bar, tombol Screenshot dan Home, serta foto layar bagian atas untuk efek lensa. Tidak membaca teks layar. |
| Jangan Ganggu (`ACCESS_NOTIFICATION_POLICY`) | Mode "notifikasi hanya di island" |
| Kamera | Pemindai QR |
| Internet | Hanya untuk mencari lirik (lihat bagian keamanan) |
| Layanan latar, notifikasi, mulai saat boot, getar | Menjaga island tetap hidup dan memberi getaran |
| Metode input (keyboard) | Keyboard Glass Edge, aktif hanya bila kamu memilihnya |

## Keamanan dan privasi

Ringkasan: tidak ada akun, tidak ada iklan, tidak ada analitik, dan tidak ada server milik proyek ini. Isi notifikasi dan ketikan tidak dikirim ke mana pun.

**Satu-satunya koneksi internet** adalah pencarian lirik ke `lrclib.net`. Yang dikirim hanya judul, artis, album, dan durasi lagu yang sedang diputar. Fitur ini bisa dimatikan di pengaturan.

**Notifikasi**
- Riwayat notifikasi hanya disimpan di memori dan tidak ditulis ke penyimpanan. Riwayat hilang saat aplikasi berhenti.
- Kode OTP yang disalin otomatis ditandai sebagai konten sensitif agar tidak muncul di pratinjau papan klip (Android 13+).

**Foto layar untuk efek lensa**
- Hanya terjadi bila model Liquid Glass dipilih dan Aksesibilitas menyala.
- Yang disimpan hanya bagian atas layar (tempat island), hanya di memori, dan dibuang saat notifikasi selesai. Tidak pernah ditulis ke penyimpanan dan tidak dikirim ke mana pun.
- Layanan Aksesibilitas dikonfigurasi tanpa izin membaca isi jendela (`canRetrieveWindowContent="false"`).

**Keyboard**
- Kolom sandi, email, URL, kolom bukan teks, dan kolom dengan opsi tanpa personalisasi: tanpa saran, koreksi, maupun belajar kata.
- Kata yang dipelajari untuk autocorrect hanya berupa kata huruf kecil 3-20 huruf, maksimal sekitar 500, disimpan di penyimpanan aplikasi. Bisa dihapus lewat "Hapus kata yang dipelajari".
- Teks yang kamu sematkan di papan klip disimpan di penyimpanan aplikasi tanpa enkripsi. Jangan menyematkan sandi atau data rahasia.

**Komponen yang bisa dipanggil dari luar**
Layanan listener notifikasi, Aksesibilitas, dan keyboard memang `exported`, tetapi masing-masing dilindungi izin sistem (`BIND_*`) sehingga hanya sistem Android yang bisa mengikatnya. Halaman pengaturan, Riwayat, dan Panduan tidak `exported`.

**Tanda tangan APK**
`app/debug.keystore` hanya untuk pemakaian pribadi supaya APK versi baru bisa menimpa yang lama. Kuncinya publik di repository, jadi **jangan dipakai untuk rilis publik**. Buat keystore sendiri bila ingin membagikan APK.

Melaporkan celah keamanan: lihat [SECURITY.md](SECURITY.md).

## Catatan
- Screenshot dan Home memakai layanan Aksesibilitas. Screenshot butuh Android 9+.
- Android 13+: bila sakelar Aksesibilitas abu-abu, izinkan "Setelan dibatasi" di Info aplikasi.
- Blur latar asli hanya di Android 12+; di bawahnya efek kaca disimulasikan.
- Efek lensa butuh Android 11+ dan Aksesibilitas.
- Kalau service sering mati: Setelan > Aplikasi > Glass Edge > Baterai > jangan optimalkan.
- Model Bookmark dan Super Slim milik EdgeMask belum ada.

## Lisensi

Kode Glass Edge dirilis dengan lisensi **MIT**, teks lengkap di [LICENSE](LICENSE).

Pihak ketiga:
- **ZXing core** 3.5.3 (pemindai QR), lisensi Apache 2.0.
- Layanan lirik: [lrclib.net](https://lrclib.net), tunduk pada ketentuan layanannya sendiri.

Glass Edge **tidak berafiliasi** dengan EdgeMask maupun pengembangnya. Model notifikasi bergaya EdgeMask dibuat ulang dari pengamatan ukuran dan susunan tampilannya; tidak ada kode atau aset EdgeMask yang disalin. Nama Apple, Samsung, dan Dynamic Island hanya dipakai untuk menggambarkan gaya tampilan dan merupakan milik pemegang mereknya masing-masing.
