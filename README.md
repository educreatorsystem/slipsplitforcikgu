# Pemisah Slip Keputusan V3

Sistem GitHub Pages (statik) untuk pecahkan PDF keputusan pukal kepada PDF individu.

**Nama fail:** `NoKP_Pentaksiran_Tahun.pdf`

Contoh:
- `120101011234_UASA_2026.pdf`
- `120101011234_UPSA_2026.pdf`
- `090811050418_PERCUBAAN_SPM_2026.pdf`

## Cara guna
1. Buka `index.html` melalui GitHub Pages.
2. Muat naik PDF pukal yang mempunyai teks boleh dipilih.
3. Pilih 1 atau 2 halaman setiap slip, kemudian Analisis PDF.
4. Semak/betulkan No. KP, pentaksiran dan tahun pada setiap baris.
5. Muat turun PDF individu atau ZIP.

Sistem mengesan pentaksiran popular: UASA, UPSA, PBD, PAT, PPT, Percubaan SPM/STPM, SPM, STPM dan Ujian bernombor. Jenis lain boleh diisi manual. Pengesanan tahun mengutamakan label TAHUN/SESI pada tajuk. Entri tanpa pentaksiran atau tahun tidak dimuat turun sehingga diisi. Kombinasi NoKP+Pentaksiran+Tahun yang berulang disekat daripada ZIP untuk mengelakkan fail tertimpa.

**Privasi:** PDF murid diproses pada pelayar pengguna; hanya `index.html` diterbitkan ke GitHub. **Had:** PDF imbasan tanpa teks tidak menyokong pengesanan automatik (masukkan maklumat manual). Format yang menggunakan jumlah halaman berubah-ubah untuk setiap murid perlu diasingkan dahulu atau gunakan mod tetap dengan teliti.

## Publish
Upload `index.html` ke repositori dan aktifkan GitHub Settings > Pages > Deploy from a branch > main / root.
