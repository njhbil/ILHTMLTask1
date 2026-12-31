# Tugas IL

Kumpulan tugas latihan dari Infinite Learning: satu halaman HTML tentang tabel, dan dua latihan JavaScript tentang olah string dan array.

## Isi repo

| File | Isi |
|------|-----|
| `index.html` | Tugas HTML Tables: tabel Grade A, B, dan C |
| `user-data-cleaner.js` | Case 1: membersihkan data nama user |
| `product-filter.js` | Case 2: filter produk e-commerce |

## Tugas HTML Tables (`index.html`)

Halaman berisi tiga tabel dengan CSS internal:

- **Grade A**: nilai ujian HTML, CSS, dan JavaScript (Initial dan Final), memakai `rowspan` dan `colspan` bertingkat di header.
- **Grade B**: laporan mahasiswa (nama, alamat, hasil studi, catatan) dalam satu tabel dengan sel yang digabung.
- **Grade C**: jadwal kuliah per hari.

## Case 1: Bersihkan data user (`user-data-cleaner.js`)

Input berupa string kotor dari form, lalu dibersihkan:

1. `trim()` untuk menghapus spasi di depan dan belakang
2. `split(",")` untuk mengubahnya jadi array
3. `map()` + `trim()` + `toLowerCase()` untuk merapikan tiap nama
4. `join(" | ")` untuk menggabungkan lagi

Ada dua contoh input di file ini. Output:

```
riyanda_azis | arifian_saputra | hasan_harahap
nabil_akbar | budi_santoso | siti_aminah
```

## Case 2: Filter produk (`product-filter.js`)

Array `products` diolah dengan `filter`, `map`, dan `reduce`:

1. `filter()` untuk mengambil produk yang `active: true`
2. `map()` untuk mengambil nama produk dalam huruf kapital
3. `reduce()` untuk menjumlahkan harga produk aktif

Output untuk data pertama (array produk aktif, nama, total harga), lalu data kedua (nama, total harga):

```
[
  { name: 'Laptop', price: 1000, active: true },
  { name: 'Keyboard', price: 50, active: true }
]
[ 'LAPTOP', 'KEYBOARD' ]
1050
[ 'HP', 'CHARGER' ]
3150
```

## Cara menjalankan

Halaman HTML cukup dibuka langsung di browser (`index.html`).

Latihan JavaScript dijalankan dengan Node.js:

```bash
node user-data-cleaner.js
node product-filter.js
```
