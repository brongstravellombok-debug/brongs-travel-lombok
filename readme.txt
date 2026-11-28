BRONGS TRAVEL LOMBOK — WEBSITE SIMULASI BIAYA

File utama: index.html

CARA MENJALANKAN:
1. Ekstrak file ZIP.
2. Buka index.html menggunakan browser (Chrome/Edge/Safari).
3. Website bisa diuji secara lokal tanpa instalasi atau server.
4. Nomor WhatsApp bisnis (0851-3730-2795) sudah terpasang langsung di website.

PUBLIKASI GRATIS (AKTIF):
- Hosting saat ini: GitHub Pages dari repository publik brongstravellombok-debug/brongs-travel-lombok, branch main, folder root (/).
- URL bawaan: https://brongstravellombok-debug.github.io/brongs-travel-lombok/
- Domain kustom: brongstravellombok.com (file CNAME ada di root repo, disertai file .nojekyll agar GitHub Pages tidak memproses Jekyll).
- DNS di Hostinger (nameserver ns1.dns-parking.com / ns2.dns-parking.com):
  A    @    185.199.108.153
  A    @    185.199.109.153
  A    @    185.199.110.153
  A    @    185.199.111.153
  CNAME www brongstravellombok-debug.github.io
- Cara update website: edit file di folder ini, lalu commit & push ke branch main. GitHub Pages otomatis publish dalam beberapa menit. Tidak perlu lagi membuat/mengupload ZIP ke Netlify.
- Repository harus tetap publik agar API gambar GitHub (https://api.github.com/repos/brongstravellombok-debug/brongs-travel-lombok/contents/assets/tours) bisa diakses tanpa login.

CATATAN PENTING:
- Harga sewa mobil dan paket wisata dalam demo diambil sebagai harga referensi yang terlihat pada situs The Langkah Travel saat pengembangan. Brongs Travel Lombok harus memverifikasi, menyetujui, dan menyesuaikan harga/fasilitas sebelum dipublikasikan.
- Logo ada di folder assets/ (logo-brongs.png).
- Harga paket wisata menyesuaikan jumlah peserta (1–15 orang). Faktor pengali per jumlah peserta ada di variabel paxFactor pada index.html dan bisa disesuaikan.
- Saat paket tour harian dipilih (tab "Tour harian" atau tombol pada kartu paket),website menampilkan rencana perjalanan (itinerary) lengkap dengan jam, daftar "Sudah termasuk", dan "Belum termasuk". Detail tersebut juga ikut terkirim saat tombol "Kirim Simulasi ke WhatsApp" ditekan.
- Data itinerary dan fasilitas tour harian ada di variabel dayDetails pada index.html. Isinya diadaptasi sebagai referensi dari The Langkah Travel dan harus diverifikasi/disetujui Brongs Travel Lombok sebelum dipublikasikan.
- Setiap kartu tour harian menampilkan galeri 3 foto aktivitas, dan galeri yang sama tampil lebih besar di panel detail saat paket dipilih. File gambar ada di folder assets/tours/gallery dengan pola nama <nama-tour>-1.jpg sampai -3.jpg. Nama file dipetakan di variabel tourGalleryFiles, keterangan aktivitas di galleryCaptions, dan URL cadangan Unsplash di tourGalleryPhotos. Gambar diambil dari GitHub API. URL gambar memakai SHA commit terbaru pada jalur URL (bukan branch "main") beserta SHA file agar perubahan langsung tampil dan tidak tertahan cache browser/proxy.
- Gambar kartu tour harian diambil otomatis dari GitHub API (repo brongstravellombok-debug/brongs-travel-lombok, folder assets/tours, branch main). Nama file gambar dipetakan pada variabel tourImageFiles. Jika API tidak dapat diakses, gambar tetap tampil memakai URL cadangan (Unsplash). Untuk mengganti gambar, timpa file dengan nama PERSIS sama termasuk ekstensi dan hurufnya (misalnya kuta-mandalika-sasak.jpg, bukan .JPG), lalu commit & push. URL gambar otomatis memakai SHA commit terbaru pada jalur URL beserta SHA file agar perubahan langsung tampil tanpa tertahan cache browser/proxy. Pastikan ekstensi tidak berubah karena Windows tidak membedakan huruf besar/kecil, sementara GitHub membedakannya.
- Pada tab "Paket 3–5 hari", rencana perjalanan per paket ada di variabel multiDaySets, sedangkan fasilitas "Sudah termasuk"/"Belum termasuk" dan contoh itinerary lengkap ada di variabel multiIncluded, multiExclude, dan multiRefItinerary. Semua detail ini ikut terkirim ke WhatsApp dan wajib diverifikasi Brongs Travel Lombok sebelum dipublikasikan.
- Tarif antar jemput (bandara/pelabuhan) ada di variabel transferRoutes pada index.html.
- Ini adalah website statis: tidak memiliki database, login admin online, atau penyimpanan booking terpusat.
- Foto membutuhkan koneksi internet. Font Google juga dimuat secara online.
