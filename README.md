# lab10Web
LAPORAN PRAKTIKUM 10

<img width="1917" height="525" alt="Cuplikan layar 2026-12-05 225416" src="https://github.com/user-attachments/assets/193d3b1e-1cac-44e0-858d-80849cb1b076" />
<img width="1917" height="533" alt="Cuplikan layar 2026-12-05 230116" src="https://github.com/user-attachments/assets/b095eadf-9c59-42ed-b570-e1aac486e0cf" />
<img width="1917" height="421" alt="Cuplikan layar 2026-12-05 230155" src="https://github.com/user-attachments/assets/0292b37f-5255-4444-b120-0746ed0631e0" />
<img width="1917" height="505" alt="Cuplikan layar 2026-12-05 230951" src="https://github.com/user-attachments/assets/0ae7367d-c6e4-4fb6-94bb-9ca16b8dd640" />
<img width="1917" height="547" alt="Cuplikan layar 2026-12-06 121255" src="https://github.com/user-attachments/assets/184c1d0f-dc6f-42a4-8418-528c630aa8c3" />
<img width="1917" height="555" alt="Cuplikan layar 2026-12-06 125623" src="https://github.com/user-attachments/assets/4074c43f-18bb-4543-a133-5a732fc74bd6" />
<img width="1917" height="580" alt="Cuplikan layar 2026-12-06 130407" src="https://github.com/user-attachments/assets/f66efbe6-0a44-452b-aa2e-3a3bd1edd87e" />

<img width="1917" height="1021" alt="Cuplikan layar 2026-12-06 203917" src="https://github.com/user-attachments/assets/fae6fb0e-d51f-480c-80e0-d388cfb382fa" />

<img width="1917" height="201" alt="Cuplikan layar 2026-12-06 203936" src="https://github.com/user-attachments/assets/aa6e83db-167f-4bed-92be-bf8bf6749219" />

<img width="447" height="167" alt="Cuplikan layar 2026-12-06 203950" src="https://github.com/user-attachments/assets/8af82734-b660-428a-a0fd-04894962d512" />

<img width="430" height="43" alt="Cuplikan layar 2026-12-06 203957" src="https://github.com/user-attachments/assets/353eeca9-62f8-48c8-95d5-7e4fec2b2c7b" />

<img width="1917" height="247" alt="Cuplikan layar 2026-12-06 204007" src="https://github.com/user-attachments/assets/00b152de-3d68-4559-9c17-a77301a725b2" />

# LAB 12 – INTEGRASI API DAN WEB DINAMIS

## 1. Tujuan Praktikum
Mempelajari integrasi API menggunakan PHP dan JavaScript Fetch API untuk mengambil serta mengirim data secara dinamis.

## 2. Database
- Database: `db_barang`
- Tabel: `data_barang`
- Kolom: `id`, `nama_barang`, `kategori`, `harga`, `stok`, `gambar`

<img width="1917" height="1020" alt="Cuplikan layar 2026-12-20 135740" src="https://github.com/user-attachments/assets/59c31ad8-299b-47a2-a7aa-9eef0ba1ad31" />
<img width="1917" height="1018" alt="Cuplikan layar 2026-12-20 135804" src="https://github.com/user-attachments/assets/38cb1a12-ee0a-4001-9a43-0805168820fb" />


## 3. File yang Digunakan
- `api/barang.php` – endpoint API untuk mengambil dan menambahkan data barang.
- `module/barang/api-demo.php` – halaman demo integrasi API.
- `assets/js/barang-api.js` – JavaScript Fetch API.
- `index.php` – pengaturan route aplikasi.

<img width="1917" height="1017" alt="Cuplikan layar 2026-12-20 002611" src="https://github.com/user-attachments/assets/4b692873-603f-4a9a-aebc-49700d7bf42d" />
<img width="1917" height="1017" alt="Cuplikan layar 2026-12-20 002745" src="https://github.com/user-attachments/assets/5c5a8ab8-123e-4077-8bd7-b4237c8298cb" />



## 4. Metode API
- **GET:** Mengambil daftar barang dari database.
- **POST:** Menambahkan barang baru ke database.
- **Autentikasi:** Pengiriman data POST memerlukan pengguna login.
- **Validasi:** Memeriksa kelengkapan dan keabsahan data barang.

## 5. Pengujian
Pengujian dilakukan dengan:
1. Membuka endpoint API dan memastikan data JSON tampil.
2. Menampilkan daftar barang menggunakan Fetch GET.
3. Menambahkan barang menggunakan Fetch POST.
4. Memastikan barang baru tersimpan di database.
5. Menguji validasi ketika kolom wajib dikosongkan.
6. Memastikan pengguna harus login sebelum menambahkan barang.


<img width="1890" height="966" alt="Cuplikan layar 2026-12-20 134546" src="https://github.com/user-attachments/assets/dca27f49-067a-4f1c-b0ec-078a0d038705" />


## 6. Hasil Praktikum
Integrasi API berhasil dilakukan. Data barang dapat diambil dari database dan ditampilkan secara dinamis menggunakan JavaScript Fetch API. Data barang baru juga berhasil dikirim menggunakan metode POST dan disimpan ke database.

## 7. Kesimpulan
Praktikum 12 memberikan pemahaman mengenai penggunaan API, metode HTTP GET dan POST, JavaScript Fetch API, validasi data, serta autentikasi pengguna dalam aplikasi web PHP.




# HASIL PRAKTIKUM 13 – TESTING, DEBUGGING, EVALUASI PERFORMA DAN USABILITY

## 1. Deskripsi Praktikum

Praktikum 13 bertujuan untuk melakukan pengujian aplikasi web, debugging, evaluasi performa, dan usability pada project Lab10Web yang telah dikembangkan pada praktikum sebelumnya.

Pada praktikum ini dilakukan penambahan fitur Pagination dan pencarian data barang berbasis AJAX menggunakan Fetch API.


## 2. Lingkungan Pengujian

| Komponen | Keterangan |
|---|---|
| Web Server | XAMPP Apache |
| Database | MySQL |
| Bahasa Pemrograman | PHP |
| Browser | Google Chrome |
| Code Editor | Visual Studio Code |
| Database Barang | db_barang |
| Tabel Barang | data_barang |
| URL Project | http://localhost/lab10_php_oop/ |

<img width="957" height="728" alt="Cuplikan layar 2026-12-27 144400" src="https://github.com/user-attachments/assets/4f85c57a-465b-46b5-b73a-dd27178fed3f" />
<img width="1917" height="1025" alt="Cuplikan layar 2026-12-27 185429" src="https://github.com/user-attachments/assets/bb6b80a8-67ee-4333-b6f8-0e6358378525" />
<img width="280" height="976" alt="Cuplikan layar 2026-12-27 185845" src="https://github.com/user-attachments/assets/6453d7f8-4c0b-4e57-8a22-bb5f54948583" />
<img width="1917" height="428" alt="Cuplikan layar 2026-12-27 185619" src="https://github.com/user-attachments/assets/de872126-2fa5-4a0f-ab0e-06775ce485b0" />


## 3. Implementasi Pagination dan AJAX

Fitur yang diterapkan pada halaman daftar barang meliputi:

1. Pencarian barang berdasarkan nama barang.
2. Penggunaan Fetch API untuk mengambil data tanpa reload halaman.
3. Penggunaan debounce selama 350 ms untuk mengurangi request berlebihan.
4. Penggunaan prepared statement untuk pencarian dan pagination.
5. Penggunaan JSON sebagai format respons API.
6. Penanganan kondisi data kosong dan kegagalan request.
7. Validasi sesi login sebelum mengakses endpoint API.

<img width="1917" height="706" alt="Cuplikan layar 2026-12-27 183205" src="https://github.com/user-attachments/assets/e1d36aed-2b0e-4032-9b7f-298ded15f31e" />
<img width="1917" height="1023" alt="Cuplikan layar 2026-12-27 173301" src="https://github.com/user-attachments/assets/f219b6df-182a-405b-8360-2a4be6f79a14" />
<img width="1917" height="1021" alt="Cuplikan layar 2026-12-27 173323" src="https://github.com/user-attachments/assets/5e4c7446-ae8b-42cb-bf50-bd7490f1d251" />
<img width="1917" height="663" alt="Cuplikan layar 2026-12-27 183250" src="https://github.com/user-attachments/assets/cee56775-e95f-44d5-85ea-354c8867d046" />



### File yang dibuat dan diubah

| File | Keterangan |
|---|---|
| `class/Database.php` | Menambahkan fungsi pagination dan pencarian |
| `api/barang-list.php` | Endpoint API daftar barang |
| `assets/js/barang-list.js` | JavaScript Fetch API dan pagination |
| `module/barang/index.php` | Tampilan daftar barang dengan AJAX |

### URL API

`http://localhost/lab10_php_oop/api/barang-list.php`

<img width="1917" height="322" alt="Cuplikan layar 2026-12-27 181211" src="https://github.com/user-attachments/assets/5a845460-062f-4804-8281-a0b05279e766" />


## 4. Hasil Pengujian API

Endpoint API berhasil mengembalikan data barang dalam format JSON.

Data yang berhasil ditampilkan:

| ID | Nama Barang | Kategori | Harga | Stok |
|---|---|---|---:|---:|
| 5 | FlashDisk Sandisk | Elektronik | Rp 250.000 | 20 |
| 1 | Mouse Logitech | Elektronik | Rp. 150000 | 10 |
| 2 | Keyboard Logitech | Elektronik | Rp 250000 | 8 |
| 3 | Laptop Asus | Laptop | Rp 7500000| 5 |
| 4 | Lenovo LOQ | Laptop | Rp 8000000 | 8 |



Hasil pagination:
- Current Page: 1
- Per Page: 10
- Total Data: 5
- Total Pages: 1
- Status API: Berhasil (`success: true`)

## 5. Hasil Pengujian Fungsional AJAX

| ID | Skenario Pengujian | Hasil yang Diharapkan | Status |
|---|---|---|---|
| AJ-01 | Membuka halaman pertama | Maksimal 10 data tampil | PASS |
| AJ-02 | Klik halaman berikutnya | Data halaman berikutnya tampil | Belum diuji karena data hanya 3 |
| AJ-03 | Klik halaman sebelumnya | Kembali ke halaman sebelumnya | Belum diuji karena hanya 1 halaman |
| AJ-04 | Pencarian barang yang cocok | Data sesuai kata kunci tampil | PASS |
| AJ-05 | Pencarian barang tidak cocok | Pesan data tidak ditemukan | Perlu verifikasi |
| AJ-06 | Mengubah pencarian saat berada di halaman akhir | Pencarian kembali ke halaman 1 | Perlu verifikasi |
| AJ-07 | Mengosongkan kata kunci | Semua data ditampilkan kembali | Perlu verifikasi |
| AJ-08 | Request gagal | Pesan kegagalan ditampilkan | Perlu verifikasi |

Catatan: Tombol Sebelumnya dan Selanjutnya dalam kondisi nonaktif karena jumlah data hanya 3, sedangkan batas data per halaman adalah 10.

## 6. Hasil Pemeriksaan Network

Pemeriksaan dilakukan menggunakan Developer Tools pada browser Google Chrome melalui tab Network dan filter Fetch/XHR.

Request AJAX menggunakan endpoint:

`api/barang-list.php`

Parameter yang digunakan:
- `q`: kata kunci pencarian.
- `page`: nomor halaman.

Respons API menggunakan format JSON dengan properti:
- `success`
- `data`
- `pagination`
- `message`

## 7. Hasil Audit Performa

Audit performa dilakukan pada halaman Barang dan Dashboard menggunakan Lighthouse.

### Hasil Lighthouse

| Halaman | Skor Performance |
|---|---:|
| Barang | 100 |
| Dashboard | 100 |

<img width="1917" height="1022" alt="Cuplikan layar 2026-12-27 171753" src="https://github.com/user-attachments/assets/edef11dd-17d0-41c7-a251-76f923371fba" />
<img width="1917" height="1025" alt="Cuplikan layar 2026-12-27 172138" src="https://github.com/user-attachments/assets/d161734e-927e-48ff-aeac-cb9b0f063011" />


### Perbandingan Network Sebelum dan Sesudah Optimasi

**Sebelum optimasi**

| Halaman | Requests | Transferred | Resources | Finish |
|---|---:|---:|---:|---:|
| Barang | 2 | 6.1 kB | 36.6 kB | 100 ms |
| Dashboard | 2 | 1.5 kB | 32.1 kB | 56 ms |

<img width="1917" height="1023" alt="Cuplikan layar 2026-12-27 173301" src="https://github.com/user-attachments/assets/e00bf58a-d1a9-4499-a592-26f1783d9d1d" />
<img width="1917" height="1021" alt="Cuplikan layar 2026-12-27 173323" src="https://github.com/user-attachments/assets/e41863f6-efab-4797-a9b5-69bb28d9bc5d" />


**Sesudah optimasi**

<img width="1917" height="1025" alt="Cuplikan layar 2026-12-27 174040" src="https://github.com/user-attachments/assets/7d8751db-e87d-447e-a334-a98fe25fae67" />
<img width="1917" height="1023" alt="Cuplikan layar 2026-12-27 174212" src="https://github.com/user-attachments/assets/25cf5d7f-2546-401c-9669-13b9010b401d" />

| Halaman | Requests | Transferred | Resources | Finish |
|---|---:|---:|---:|---:|
| Barang | 2 | 6.1 kB | 36.6 kB | 109 ms |
| Dashboard | 2 | 1.5 kB | 32.1 kB | 71 ms |


### Optimasi yang Dilakukan

Menambahkan konfigurasi cache pada file `.htaccess` menggunakan mod_expires untuk mengatur masa penyimpanan cache file statis seperti gambar, CSS, JavaScript, dan ikon.

Hasil pengukuran menunjukkan waktu Finish lebih singkat setelah optimasi pada pengujian yang dilakukan. Jumlah request dan ukuran transfer tetap sama.


<img width="1917" height="1021" alt="Cuplikan layar 2026-12-27 174806" src="https://github.com/user-attachments/assets/b95969ab-9613-49a5-a2b5-cddd4d0b359e" />
<img width="1917" height="1023" alt="Cuplikan layar 2026-12-27 175037" src="https://github.com/user-attachments/assets/28d120b7-60fc-40fa-b05b-cff5d7398691" />


## 8. Debugging dan Perbaikan

Beberapa pemeriksaan dan perbaikan yang dilakukan:

1. Menyesuaikan implementasi pagination dengan struktur class Database yang menggunakan properti koneksi protected.
2. Membuat endpoint API khusus untuk mengambil data barang.
3. Menggunakan prepared statement untuk pencarian dan pengambilan data.
4. Mengintegrasikan Fetch API dengan halaman daftar barang.
5. Menambahkan penanganan kesalahan request pada JavaScript.
6. Menambahkan konfigurasi cache file statis pada `.htaccess`.

## 9. Evaluasi Usability

Evaluasi usability dilakukan berdasarkan lima skenario berikut:

| Kode | Skenario |
|---|---|
| U-01 | Login ke aplikasi |
| U-02 | Menemukan halaman daftar barang |
| U-03 | Menambahkan barang |
| U-04 | Mengubah data barang |
| U-05 | Logout dari aplikasi |


<img width="1917" height="650" alt="Cuplikan layar 2026-12-27 150204" src="https://github.com/user-attachments/assets/72d09155-63be-4400-8ba8-4b5fa6a2a4d0" />
<img width="1917" height="863" alt="Cuplikan layar 2026-12-27 151426" src="https://github.com/user-attachments/assets/a0af0296-202c-428d-adef-17aff404da58" />
<img width="1917" height="358" alt="Cuplikan layar 2026-12-27 151454" src="https://github.com/user-attachments/assets/d97a887d-d746-42af-88e3-3cd8b8d308f2" />
<img width="1917" height="945" alt="Cuplikan layar 2026-12-27 151506" src="https://github.com/user-attachments/assets/de16d546-f9ac-4799-b060-093bec56d3dd" />
<img width="1917" height="333" alt="Cuplikan layar 2026-12-27 151652" src="https://github.com/user-attachments/assets/b33f6486-30b5-4dac-97af-13febcf66049" />
<img width="1917" height="933" alt="Cuplikan layar 2026-12-27 151706" src="https://github.com/user-attachments/assets/42a94197-4156-47c1-9711-69ce91ae1c7f" />
<img width="1917" height="543" alt="Cuplikan layar 2026-12-27 150118" src="https://github.com/user-attachments/assets/f3f59d63-77f5-4cfe-90e7-78dbacceede6" />

**Hasil evaluasi responden:**

Bagian ini diisi setelah pengujian langsung oleh minimal tiga responden.

| Responden | Keberhasilan Tugas | Waktu | Komentar |
|---|---|---|---|
| R1 | Belum diuji | - | - |
| R2 | Belum diuji | - | - |
| R3 | Belum diuji | - | - |

Kuesioner menggunakan skala penilaian 1–5 sesuai instruksi modul.

## 10. Kesimpulan

Berdasarkan implementasi dan pengujian yang telah dilakukan, aplikasi Lab10Web berhasil ditambahkan fitur Pagination dan pencarian data barang berbasis AJAX menggunakan Fetch API.

Endpoint API berhasil mengambil data barang dari database dan mengirimkan respons dalam format JSON. Halaman daftar barang dapat menampilkan data dan melakukan pencarian tanpa memuat ulang seluruh halaman.

Audit Lighthouse menunjukkan skor Performance sebesar 100 pada halaman Barang dan Dashboard dalam pengujian yang dilakukan. Optimasi cache juga telah diterapkan melalui konfigurasi `.htaccess`.

Dengan demikian, implementasi utama Praktikum 13 telah dilakukan. Pengujian yang belum dilaksanakan dan evaluasi usability perlu dilengkapi berdasarkan hasil pengujian langsung.


**Akhir Praktikum 13 – Pemrograman Web**
