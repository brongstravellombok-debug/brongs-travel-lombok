BRONGS TRAVEL LOMBOK — WEBSITE SIMULASI BIAYA

File utama: index.html

CARA MENJALANKAN:
1. Ekstrak file ZIP.
2. Buka index.html menggunakan browser (Chrome/Edge/Safari).
3. Website bisa diuji secara lokal tanpa instalasi atau server.
4. Nomor WhatsApp bisnis (0851-3730-2795) sudah terpasang langsung di website.

PUBLIKASI GRATIS:
- GitHub Pages: buat repository publik, upload index.html, aktifkan Settings > Pages > Deploy from branch.
- Netlify: drag-and-drop folder hasil ekstrak ke Netlify Drop.
Keduanya dapat memberikan URL publik HTTPS gratis. Domain sendiri bersifat opsional dan biasanya berbayar.

CATATAN PENTING:
- Harga sewa mobil dan paket wisata dalam demo diambil sebagai harga referensi yang terlihat pada situs The Langkah Travel saat pengembangan. Brongs Travel Lombok harus memverifikasi, menyetujui, dan menyesuaikan harga/fasilitas sebelum dipublikasikan.
- Logo ada di folder assets/ (logo-brongs.png).
- Harga paket wisata menyesuaikan jumlah peserta (1–15 orang). Faktor pengali per jumlah peserta ada di variabel paxFactor pada index.html dan bisa disesuaikan.
- Saat paket tour harian dipilih (tab "Tour harian" atau tombol pada kartu paket),website menampilkan rencana perjalanan (itinerary) lengkap dengan jam, daftar "Sudah termasuk", dan "Belum termasuk". Detail tersebut juga ikut terkirim saat tombol "Kirim Simulasi ke WhatsApp" ditekan.
- Data itinerary dan fasilitas tour harian ada di variabel dayDetails pada index.html. Isinya diadaptasi sebagai referensi dari The Langkah Travel dan harus diverifikasi/disetujui Brongs Travel Lombok sebelum dipublikasikan.
- Gambar kartu tour harian diambil otomatis dari GitHub API (repo brongstravellombok-debug/brongs-travel-lombok, folder assets/tours, branch main). Nama file gambar dipetakan pada variabel tourImageFiles. Jika API tidak dapat diakses, gambar tetap tampil memakai URL cadangan (Unsplash). Untuk mengganti gambar, cukup timpa file dengan nama sama di folder tersebut lalu commit & push.
- Pada tab "Paket 3–5 hari", setiap pilihan paket menampilkan tautan referensi ke halaman detail masing-masing di The Langkah Travel (variabel multiRefs) dan tautan ke halaman daftar paket (MULTI_LIST_URL). Rencana perjalanan per paket ada di variabel multiDaySets, sedangkan fasilitas "Sudah termasuk"/"Belum termasuk" dan contoh itinerary lengkap diadaptasi dari halaman paket 3 hari 2 malam type A (variabel multiIncluded, multiExclude, multiRefItinerary). Semua detail ini ikut terkirim ke WhatsApp dan wajib diverifikasi Brongs Travel Lombok sebelum dipublikasikan.
- Tarif antar jemput (bandara/pelabuhan) ada di variabel transferRoutes pada index.html.
- Ini adalah website statis: tidak memiliki database, login admin online, atau penyimpanan booking terpusat.
- Foto membutuhkan koneksi internet. Font Google juga dimuat secara online.
