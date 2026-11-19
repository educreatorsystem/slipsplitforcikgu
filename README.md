# Pemisah Slip Keputusan PDF

Aplikasi HTML statik untuk GitHub Pages. Memisahkan PDF pukal kepada slip individu, dengan nama fail menggunakan No. KP atau nombor dokumen.

## Cara menerbitkan
1. Buat repositori GitHub baharu (contoh `pemisah-slip`).
2. Muat naik fail `index.html` pada root repositori.
3. Buka Settings → Pages → Build and deployment → Deploy from a branch → `main` dan folder `/(root)` → Save.
4. Buka `https://USERNAME.github.io/pemisah-slip/`.

## Cara guna
1. Muat naik PDF pukal.
2. Pilih `1 halaman = 1 murid` atau `2 halaman = 1 murid`.
3. Klik `Analisis PDF`.
4. Semak dan betulkan nama fail pada jadual.
5. Klik `PDF` untuk fail individu atau `Muat turun semua (ZIP)`.

### Nota penting
- Aplikasi memerlukan Internet untuk memuatkan perpustakaan JavaScript dari CDN tetapi dokumen murid diproses **di pelayar**, bukan dimuat naik ke pelayan aplikasi.
- Pemprosesan bergantung pada teks boleh pilih dalam PDF. Dokumen imbasan tanpa lapisan teks memerlukan semakan/input nombor secara manual.
- Mod 2 halaman menggabungkan pasangan halaman berurutan menjadi satu slip; semak susunan PDF dahulu.
- PDF contoh pengguna mempunyai 30 halaman slip dan 1 halaman kosong. Terdapat juga nombor dokumen bukan 12 digit, jadi medan menyokong huruf dan nombor.
- Jangan muat naik PDF keputusan sebenar ke repositori awam GitHub.

## Pembetulan pengesanan No. KP
Versi ini mengutamakan No. KP Malaysia **12 digit tepat**, supaya label berikutnya (seperti `Jantina`) tidak terserap ke dalam nama fail. Sila muat naik semula `index.html` dan refresh halaman selepas kemas kini.
