# Desain Database Relasional
Dokumen ini menjelaskan bagaimana Desain database yang baik. Seperti fondasi dari aplikasi yang efisien, skalabel, dan terhindar dari anomali data. Panduan ini mengulas kembali konsep-konsep inti yang wajib diterapkan saat merancang database relasional.

## 1. Schema Design (Desain Skema)
Skema adalah cetak biru (blueprint) logis yang mendefinisikan bagaimana data diorganisasikan. Skema mencakup tabel, kolom, tipe data, dan aturan keterkaitan antar entitas.
* Tujuan: Memastikan integritas data, menghindari duplikasi, dan mempermudah akses query.
* Prinsip Utama: Setiap tabel harus mewakili satu subjek/entitas spesifik (misalnya: tabel Users khusus untuk data pengguna, bukan dicampur dengan data transaksi).
<img  width="704.8" height="532.5" alt="image" src="https://github.com/user-attachments/assets/1e1a81fa-69ec-451a-ac06-ac1527149de6" />

_*Contoh Skema Database Kompleks. Sumber: traffic_analyzer / Getty Images_

## 2. Keys (Kunci Identifikasi)
Kunci (keys) digunakan untuk mengidentifikasi baris data secara unik dan membangun relasi antar tabel.
* Primary Key (PK): Kolom (atau kombinasi kolom) yang menjadi identitas unik untuk setiap baris dalam tabel. Nilainya tidak boleh kosong (NULL) dan tidak boleh duplikat. (Contoh: user_id).
* Foreign Key (FK): Kolom dalam suatu tabel yang merujuk ke Primary Key di tabel lain. FK berfungsi sebagai jembatan yang menghubungkan kedua tabel.
<img width="678" height="452" alt="image" src="https://github.com/user-attachments/assets/28f13da9-1334-4e97-aa41-7f76d162d86e" />

_*Relasi Primary Key dan Foreign Key. Sumber: Unstop_

## 3. Relationships (Relasi Antar Tabel)
Karena tabel menyimpan entitas yang terpisah, kita menggunakan relasi untuk menyatukannya kembali saat dibutuhkan.


| Tipe relasi | Penjelasan | Contoh kasus |
| -------- | -------- | -------- |
| One-to-One (1:1) | Satu baris di Tabel A hanya terhubung dengan satu baris di Tabel B. | Tabel Karyawan dan tabel Detail_Kontrak_Karyawan. |
| One-to-Many (1:N) | Satu baris di Tabel A terhubung dengan banyak baris di Tabel B. (Ini adalah relasi paling umum). | Satu Pengguna memiliki banyak Pesanan. |
| Many-to-Many (N:N) | Banyak baris di Tabel A terhubung dengan banyak baris di Tabel B. Harus dipecah menggunakan Tabel Perantara (Junction Table). | Siswa dan Kelas. (Dibutuhkan tabel perantara Jadwal_Siswa). |

## 4. Constraints (Batasan Data)
Constraints adalah aturan tingkat database untuk memastikan validitas dan keamanan data sebelum masuk ke tabel.
* NOT NULL: Memastikan kolom tidak boleh kosong.
* UNIQUE: Memastikan semua nilai dalam kolom berbeda satu sama lain (seperti email atau username).
* CHECK: Memastikan nilai yang dimasukkan memenuhi kondisi tertentu (contoh: umur >= 18).
* DEFAULT: Memberikan nilai standar jika pengguna tidak memasukkan nilai (contoh: status default "active").

## 5. Normalization vs Denormalization
Dua strategi bertolak belakang dalam mengelola struktur tabel, digunakan sesuai dengan kebutuhan bisnis.

Karakteristik | Normalisasi | Denormalisasi
-------- | -------- | --------
Definisi | Memecah data ke banyak tabel agar tidak ada duplikasi data. | Menggabungkan data (menambahkan redundansi) ke dalam satu tabel.
Tujuan | Menjaga integritas data (menghindari anomali saat Insert/Update/Delete). | Mempercepat kecepatan baca (mengurangi JOIN yang berat).
Kapan Digunakan? | Sistem transaksional (OLTP) yang banyak melakukan proses simpan/ubah data, seperti sistem kasir atau perbankan. | Sistem analitik (OLAP) atau aplikasi read-heavy seperti feed media sosial atau data warehouse.
Contoh | Memisahkan nama Kota dan Provinsi ke tabel Lokasi tersendiri. | Menyimpan nama Kota dan Provinsi langsung di dalam tabel Transaksi.

