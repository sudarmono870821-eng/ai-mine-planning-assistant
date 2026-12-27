# AI Mine Planning Assistant — MVP 0.1

## Fitur yang sudah tersedia
- Dashboard ringkasan OB, coal tonnage, SR, jumlah record.
- Input dan penyimpanan lokal data OB.
- Input coal volume, density, recovery factor dan perhitungan tonase.
- Plan vs Actual OB dan coal.
- Ekspor backup JSON dan CSV.
- Impor backup JSON dan CSV OB/coal.
- PWA installable dan cache offline setelah pertama kali dibuka melalui HTTPS.

## Cara menjalankan
PWA memerlukan hosting HTTPS atau server lokal. Membuka index.html langsung dari file manager tidak mengaktifkan service worker/offline install.

Cara sederhana untuk uji di komputer:
1. Ekstrak ZIP.
2. Jalankan server lokal pada folder ini, misalnya `python -m http.server 8000`.
3. Buka `http://localhost:8000` di browser.

Untuk dipasang di Android:
1. Deploy folder ini ke hosting internal/perusahaan yang menggunakan HTTPS.
2. Buka URL tersebut di Chrome Android.
3. Pilih menu browser > Install app / Add to Home screen.
4. Buka sekali saat online agar file aplikasi tersimpan untuk penggunaan offline.

## Keamanan dan batasan
- Data aplikasi disimpan di localStorage browser pada perangkat tersebut; tidak ada cloud/sinkronisasi tim di MVP ini.
- Ekspor backup JSON secara rutin. Menghapus data browser/uninstall dapat menghapus data lokal.
- Jangan masukkan data rahasia perusahaan ke perangkat pribadi tanpa izin.
- Perhitungan OB di MVP menerima angka volume hasil MineScape; belum menghitung triangulasi atau geometri langsung dari DXF/DWG/DTM.
- Coal tonnage = coal volume × density × recovery factor. Pastikan basis density dan recovery factor sesuai standar perusahaan.
- Strip ratio dashboard = total OB tersimpan / total coal tonnage tersimpan; gunakan rekap periode dan area sebanding untuk analisis operasional.
- Hasil aplikasi adalah alat bantu. Engineer wajib memeriksa input, metode, batas area, satuan, koordinat, dan hasil sebelum digunakan untuk keputusan.

## Langkah pengembangan berikutnya
1. Validasi dengan satu dataset dummy yang diketahui hasilnya.
2. Definisikan format export MineScape 5.x yang akan dipakai.
3. Bangun parser data dan kontrol kualitas.
4. Tambahkan perhitungan surface/triangulation setelah spesifikasi data dan metode volume disetujui.
5. Tambahkan login, role, audit trail, dan sinkronisasi server bila dibutuhkan tim.
6. Integrasi AI dilakukan setelah kebijakan keamanan data dan API disepakati.
