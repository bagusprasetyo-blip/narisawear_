# NARISA WEAR — Katalog Loose Pants (v3)

Website katalog sederhana untuk brand **NARISA WEAR**. Pelanggan bisa melihat produk,
memilih warna dan ukuran, menyimpan pilihan di keranjang, lalu memesan lewat WhatsApp
dengan pesan yang sudah terisi otomatis.

🔗 **Demo online:** https://delsiethanaalfafa-hue.github.io/narisawear/

## Tampilan v3

Revisi tampilan dari v2:
- Palet warna dibuat lebih tenang: espresso, bone, dan camel sebagai aksen.
- Beranda gelap dengan foto berbentuk lengkung, dan produk dibuat berdampingan.
- Galeri warna memakai slider dengan judul dan tombol "Pilih warna ini".
- Cara memesan ditampilkan dalam 4 kolom, tentang kami memakai logo, dan footer dibuat lebih rapi.

## Fitur

**Katalog & tampilan**
- Beranda dengan identitas dan gaya visual NARISA WEAR
- Galeri 9 warna berbentuk slider: satu foto per layar, bisa digeser dengan panah, titik, atau swipe
- Kartu produk dengan foto dan harga; foto berganti sesuai warna yang dipilih
- Responsif untuk HP, tablet, dan desktop

**Pemesanan**
- Pilih warna dan ukuran (M / L / XL); ukuran wajib dipilih sebelum memesan
- **Keranjang belanja (CRUD):** tambah item (create), lihat isi keranjang (read), ubah jumlah (update), hapus item atau kosongkan semua (delete). Data disimpan di localStorage browser.
- **Form pemesanan dengan validasi:** nama minimal 3 karakter, nomor WhatsApp diawali 08 atau 62 (10–14 digit), kota, warna, ukuran, dan jumlah 1–20. Pesan error muncul di bawah tiap kolom.
- Pesan WhatsApp terisi otomatis, lalu terbuka di aplikasi WhatsApp
- Tombol **Lihat Toko NarisaWear** menuju TikTok Shop
- Langkah "Cara Memesan" dalam 4 kolom

**Navigasi & footer**
- Menu atas: Collection, Colors, How to Order, About, serta Keranjang dengan jumlah item
- Footer berisi tautan cepat, layanan pelanggan, dan media sosial

## Teknologi

HTML5, CSS3 (Grid & Flexbox), dan JavaScript (tanpa framework). Font dari Google Fonts
(Cormorant Garamond dan Jost).

## Struktur Folder

```
.
├── index.html        # halaman utama
├── css/
│   └── style.css     # seluruh gaya tampilan
├── js/
│   └── script.js     # pilih warna, keranjang, validasi, slider, link WhatsApp
├── images/           # foto produk dan logo
├── docs/             # screenshot untuk README
├── .gitignore
└── README.md
```

## Cara Menjalankan

1. Clone repo ini:
   ```bash
   git clone https://github.com/delsiethanaalfafa-hue/narisawear.git
   ```
2. Buka foldernya di VS Code.
3. Klik kanan `index.html` lalu pilih **Open with Live Server**
   (atau buka `index.html` langsung di browser).

Tidak perlu instalasi tambahan.

## Cara Kerja Keranjang

Keranjang disimpan di `localStorage` dengan kunci `narisa-cart`. Data hanya tersimpan di browser tempat pengguna membuka website, dan akan hilang jika data browser dihapus. Semua akses dibungkus `try/catch`, sehingga halaman tetap berjalan meski penyimpanan diblokir.

## Mengubah Data Produk

- Harga: ubah `PRODUCT_PRICE` di `js/script.js` dan teks harga (`.price`) di `index.html`.
- Nomor WhatsApp: ubah `WHATSAPP_NUMBER` di `js/script.js`.
- Warna: ubah palet di blok `:root` pada `css/style.css`.
- Foto warna: taruh di folder `images/` dan sesuaikan atribut `data-image` pada tombol warna di `index.html`.

## Catatan

Ini katalog statis tanpa server. Ketersediaan stok dikonfirmasi manual oleh penjual lewat WhatsApp.
Pengembangan berikutnya: dashboard admin, database pesanan, dan sinkronisasi stok.

## Pembuat

Delsie Thana Alfafa — 60225069 — UTS Pemrograman Website
