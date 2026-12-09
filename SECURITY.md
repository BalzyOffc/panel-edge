# Kebijakan Keamanan

## Versi yang didukung
Hanya versi terbaru (saat ini 1.18.x) yang diperbaiki bila ada celah.

## Melaporkan celah
Jangan membuka issue publik untuk celah keamanan. Gunakan fitur **Private vulnerability reporting** di tab Security repository ini (Security > Report a vulnerability). Sertakan:
- versi Glass Edge dan versi Android,
- langkah untuk mengulang masalahnya,
- dampak yang kamu lihat.

Laporan ditanggapi sebisanya; ini proyek pribadi tanpa jaminan waktu respons.

## Yang termasuk
- Kebocoran isi notifikasi, ketikan, atau gambar layar ke luar aplikasi.
- Komponen yang bisa dipanggil aplikasi lain tanpa izin semestinya.
- Data sensitif yang tersimpan di tempat yang tidak seharusnya.

## Yang diketahui dan disengaja
- `app/debug.keystore` ada di repository dan kuncinya publik. Ini hanya untuk pemakaian pribadi, bukan untuk rilis publik.
- Teks yang disematkan di papan klip keyboard disimpan tanpa enkripsi di penyimpanan aplikasi.
- Pencarian lirik mengirim judul, artis, album, dan durasi lagu ke lrclib.net (bisa dimatikan).

Lihat bagian "Keamanan dan privasi" di [README.md](README.md) untuk rincian lengkap.
