# Pemisah Slip Keputusan V4 — PBD & Peperiksaan

Sistem HTML statik untuk GitHub Pages. PDF diproses pada peranti pengguna (PDF.js + pdf-lib + JSZip dari CDN); PDF murid tidak dihantar ke server atau GitHub.

## Ciri utama
- Muat naik satu fail PDF pukal.
- Mod **Automatik** (disyorkan): setiap halaman yang bermula dengan No. KP / ID PENGENALAN memulakan slip murid baharu. Halaman sambungan tanpa pengenalan digabungkan dengan murid sebelumnya, termasuk halaman tandatangan PBD.
- Mod manual 1 atau 2 halaman setiap murid untuk fail yang tidak mengikuti corak di atas.
- Mengesan No. KP 12 digit atau ID dokumen alfanumerik, serta nama murid, jenis pentaksiran dan tahun.
- Mengenali tajuk `PELAPORAN PENTAKSIRAN BILIK DARJAH AKHIR TAHUN 2026` sebagai `PBD` (bukan UASA walaupun terdapat lajur UASA di dalam jadual).
- Sokong UASA, UPSA, PBD, PAT, PPT, Percubaan SPM, Percubaan STPM dan lain-lain jenis peperiksaan.
- Semak atau ubah maklumat secara manual sebelum jana PDF, dan elak nama fail pendua.
- Format `NoKP_Pentaksiran_Tahun.pdf`, contohnya `110720101457_PBD_2026.pdf`.
- Muat turun PDF individu atau semua slip dalam ZIP.

## Pasang pada GitHub
1. Buat repositori baharu.
2. Muat naik `index.html` sahaja (README boleh disertakan).
3. `Settings > Pages > Deploy from a branch > main > /(root) > Save`.
4. Buka URL GitHub Pages; perlukan Internet untuk memuatkan pustaka CDN.

## Penggunaan
1. Pilih PDF dan kekalkan `Automatik (ikut No. KP / ID Pengenalan)`.
2. Klik `Analisis PDF`.
3. Semak jumlah murid dan halaman setiap murid (contoh PBD: halaman 5–6 untuk seorang murid).
4. Pastikan label dan nama fail betul, kemudian klik `Muat turun semua (ZIP)`.

## Perhatian
- PDF imbasan tanpa lapisan teks memerlukan OCR terlebih dahulu (tiada OCR dalam aplikasi ini).
- Jika satu murid mempunyai dua slip dengan pentaksiran dan tahun sama, sistem akan meminta pembetulan supaya fail tidak saling menimpa.
- Jika PDF mengandungi muka surat tanpa ID pada permulaan fail, semak secara manual sebelum muat turun.
- Pemisahan menyalin halaman PDF asli tanpa merender semula.
- Jangan muat naik fail keputusan murid ke repositori GitHub awam.
