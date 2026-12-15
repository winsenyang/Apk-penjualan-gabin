# Stok dan Penjualan (APK)

Cara mendapatkan file APK:

1. Ekstrak file zip ini di komputer.
2. Buka github.com, klik New repository, beri nama (misalnya stok-penjualan), lalu Create repository.
3. Klik "uploading an existing file", seret SEMUA isi folder hasil ekstrak (termasuk folder .github, www, package.json, capacitor.config.json), lalu klik Commit changes.
   Jika folder .github tidak ikut terunggah: Add file > Create new file, ketik nama
   .github/workflows/build-apk.yml lalu tempel isi file tersebut dan Commit.
4. Buka tab Actions. Proses "Build APK" berjalan otomatis (sekitar 5-10 menit).
   Jika belum jalan: pilih Build APK > Run workflow.
5. Setelah centang hijau, klik proses tersebut, turun ke bagian Artifacts, unduh stok-penjualan-apk.
6. Ekstrak unduhan itu, kirim app-debug.apk ke HP, buka, dan izinkan "Instal dari sumber tidak dikenal".

Data aplikasi tersimpan di HP yang memasangnya.
