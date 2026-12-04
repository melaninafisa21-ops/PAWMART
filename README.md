Nama: (nama Anda), NIM: (NIM Anda)

# PawMart — Perlengkapan Hewan Kesayangan
Tugas Pemrograman Web I (INF2511) Pertemuan 13 · ES6, Modular JavaScript & Fetch API (Sub-CPMK06.1.2)

Tema: katalog toko perlengkapan hewan. Struktur folder mengikuti demo/praktikum; tema dan judul diganti.

## Cara menjalankan
```
python3 -m http.server 8013
# buka http://localhost:8013
```
Jangan buka index.html lewat file:// (modul ES6 diblokir CORS/MIME).

## Struktur
```
index.html
css/style.css
js/ utils.js api.js galeri.js form.js newsletter.js app.js
data/ produk.json produk-kosong.json
img/ 6 gambar SVG produk
```

## Fitur ES6 (berkas:baris)
| Fitur | Lokasi | Alasan |
|---|---|---|
| const | galeri.js:5 | Binding tetap untuk elemen DOM |
| Arrow function | galeri.js:31 | Callback event ringkas |
| Template literal | galeri.js:28 | Menyusun teks UI dinamis |
| Destructuring objek | utils.js:6 | Mengambil field dari objek |
| Destructuring array | form.js:31 | Membongkar pasangan [kunci, fungsi] |
| Spread objek | api.js:3 | Menggabung opsi tanpa mutasi |
| Spread argumen | galeri.js:65 | Memasang banyak kartu sekaligus |
| Default parameter | utils.js:10 | Nilai bawaan parameter |
| async/await, try/catch/finally | galeri.js:52 | Alur asinkron dan pembersihan aria-busy |

## Mengapa fetch tidak melempar error untuk 404
fetch hanya reject saat jaringan gagal. Status 404/500 tetap resolve, sehingga dicek manual di api.js baris 6 lewat respons.ok.

## Empat state
| State | Pemicu | Tampilan |
|---|---|---|
| loading | permintaan berjalan | "Memuat produk…", aria-busy="true" |
| empty | data/produk-kosong.json | "Belum ada produk untuk ditampilkan." |
| success | data/produk.json | "6 produk berhasil dimuat." + 6 kartu |
| error | data/tidak-ada.json | "Gagal memuat data: HTTP 404 Not Found…" + tombol Coba lagi |

## Aksesibilitas
role="status" dan aria-live="polite" pada status; role berubah menjadi "alert" saat error; aria-busy diatur di blok finally; fokus tombol terlihat (focus-visible); semua gambar punya alt.

## Bukti
![success](bukti/1-success.png)
*success*

![empty](bukti/2-empty.png)
*empty*

![error](bukti/3-error.png)
*error*

![loading](bukti/4-loading.png)
*loading*

![console](bukti/5-console.png)
*console*

[Lembar observasi](bukti/lembar-observasi.md)
