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
