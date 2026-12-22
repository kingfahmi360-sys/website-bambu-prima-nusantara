PT BAMBU PRIMA NUSANTARA — CLOUDFLARE PAGES STATIC STARTER

ISI PAKET
- index.html: website BPN versi statis, siap disajikan oleh Cloudflare Pages.
- assets/: logo dan foto sumber yang dipakai/disimpan bersama proyek.
- _headers: header keselamatan dan cache untuk Cloudflare Pages.
- robots.txt dan sitemap.xml: file dasar untuk mesin pencari.

PENTING TENTANG VERSI INI
- Berdasarkan desain website Prototype 07 yang disetujui.
- Website ini statis; tidak membutuhkan WordPress, PHP, atau database.
- Katalog publik hanya menampilkan jenis/kategori, foto, dan nama produk.
- Harga, MOQ, kode produk, ukuran dan kemasan internal tidak ditampilkan.
- Kontak ditampilkan sebagai +62 851-7440-8055.
- Link WhatsApp menggunakan nomor internasional 6285174408055.
- Formulir calon pelanggan menyiapkan pesan WhatsApp; data belum disimpan ke database.
- Galeri saat ini masih 9 contoh penggunaan pada Prototype 07. Perluasan ke seluruh jenis produk sesuai daftar PL masih merupakan pekerjaan lanjutan.
- Foto galeri selain foto referensi Yakitori yang diberikan pengguna merupakan ilustrasi penggunaan, bukan dokumentasi pelanggan BPN.
- Nama domain sudah disiapkan dalam sitemap, tetapi belum dipasang ke Cloudflare Pages. Domain bambuprimanusantara.my.id tetap dikelola melalui Rumahweb.

CARA UPLOAD KE CLOUDFLARE PAGES (DASHBOARD)
1. Login ke https://dash.cloudflare.com/
2. Buka Workers & Pages.
3. Pilih Create application > Get started > Drag and drop your files.
4. Buat nama proyek, misalnya: bpn-corporate.
5. Upload ZIP ini (atau ekstrak lalu upload isi folder ini). Pastikan index.html berada di root proyek.
6. Klik Deploy site.
7. Cloudflare akan memberikan alamat sementara seperti https://bpn-corporate.pages.dev.
8. Uji website pada alamat pages.dev terlebih dahulu.
9. Setelah website lolos pemeriksaan, barulah tambahkan custom domain bambuprimanusantara.my.id melalui pengaturan Pages > Custom domains.

JANGAN UBAH NAMESERVER RUMAHWEB SEBELUM:
- Domain ditambahkan ke akun Cloudflare.
- Daftar DNS yang ditampilkan Cloudflare diperiksa.
- Record email (jika ada) disalin dan dipastikan benar.
- Cloudflare memberi nameserver yang dituju.

Catatan Direct Upload: proyek Pages yang dibuat dengan Direct Upload tidak dapat diubah menjadi proyek Git integration kemudian. Jika ingin deployment otomatis dari GitHub, buat proyek terpisah menggunakan Git integration sejak awal.

DOKUMENTASI RESMI CLOUDFLARE
https://developers.cloudflare.com/pages/get-started/direct-upload/
https://developers.cloudflare.com/pages/platform/limits/
