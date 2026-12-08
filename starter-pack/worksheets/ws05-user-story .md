## WORKBOOK: LEMBAR KERJA MAHASISWA WS05

## Formulasi Kebutuhan Fungsional: User Story & Acceptance Criteria

Mata Kuliah: Konsep Sistem Informasi (KSI)

Kerangka Kerja: Project-Based Learning (PBL) Level 1

Fase Learning Spine: Fase 3 — Define (Minggu 3)

Sub-CPMK / SFIA: S-01.1 (Intermediate - Problem Framing) & S-03.1 (Intermediate -

Pemetaan SI) | SFIA BUSA L1, REQM L2

Keterkaitan Deliverable: Bahan Utama Deliverable D2 (System & Solution Design - TPL-02)

## 1. Identifikasi Kelompok & Rotasi Kepemimpinan

● Nama Kelompok: Four Souls

● Objek UMKM Mitra: Laundry Que

● Phase Lead 3 (Define): Najma Zahrani Salsabila

● Anggota Tim: 1. Hanasyah Syuhara Ratu 2. Rifda Muthia Asysyifa 3. Salsabila Prasong

## 2. Landasan Konseptual: Analisis Sistem "What" vs "How"

Dalam tahap Systems Analysis, fokus utama tim adalah menentukan APA (What) yang dibutuhkan pengguna bisnis untuk memecahkan masalahnya, BUKAN BAGAIMANA (How) sistem dibangun secara teknis (Marakas & O'Brien, 2013).

- User Story merepresentasikan kebutuhan fungsional dari sudut pandang pengguna bisnis dengan pola: \$\$\text{"Sebagai [Peran Pengguna], Saya ingin [Kemampuan/Fitur], Sehingga [Manfaat Bisnis Nyata]"}\$\$

- Acceptance Criteria (Given-When-Then) mendefinisikan batas kondisi kapan sebuah fitur dinyatakan selesai dan memenuhi syarat penerimaan pengguna (Rainer et al., 2021).


## 3. Workspace A: Formulasi User Story Fungsional

Petakan minimal 3 User Story Utama yang langsung menjawab akar masalah pada D1 / WS04:

User Story 1 (Prioritas Utama / Core Feature)

- Sebagai (As a): Karyawan dan Admin laundry que.

- Saya ingin (I want to): Terdapat pemantauan stok dan mendapatkan notifikasi otomatis melalui aplikasi serta langsung mengirimkan pesan pengajuan stok ke admin ketika stok sudah menipis berdasarkan pelanggan yang dilayani per harinya.

- Sehingga (So that): Admin dapat segera mengetahui keadaan stok dan melakukan pengisian sebelum stok benar benar habis agar operasional laundry tidak terganggu.

## User Story 2 (Fitur Penyimpanan Data)

- Sebagai (As a): Karyawan laundry que.

- Saya ingin (I want to): Menginput data pelanggan yang ingin melaundry seperti nama pelanggan, nomor telepon pelanggan, jumlah transaksi, dan jenis pelayanan yang akan digunakan.

- Sehingga (So that): Proses pencatatan laundry mejadi lebih mudah dan terstruktur, data transaksi yang lengkap dapat digunakan sebagai dasar perhitungan penggunaan kebutuhan stok serta memprediksi waktu habisnya stok bahan.

## User Story 3 (Fitur Pelaporan / Informasi)

- Sebagai (As a): Karyawan laundry que.

- Saya ingin (I want to): Mengawasi kerusakan mesin cuci berdasarkan frekuensi penggunaannya melalui aplikasi.

- Sehingga (So that): Potensi kerusakan mesin dapat diketahui lebih awal sehingga perawatan dapat dilakukan sebelum mesin benar benar rusak dan mengganggu operasional laundry

## 4. Workspace B: Acceptance Criteria Berbasis Skenario (Given-When- Then)

Susun kriteria penerimaan terstruktur untuk User Story 1 (mencakup Skenario Sukses dan Skenario Penanganan Eror):

Skenario 1A: Prediksi dan Peringatan Stok (Happy Path)

- Diberikan (Given): Karyawan melihat data transaksi dan persediaan kebutuhan stok melalui aplikasi.

- Ketika (When): Sistem mendeteksi stok mendekati batas minimum sesuai data pelanggan yang sudah dilayani melalui data transaksi.


- Maka (Then): Sistem otomatis mengirim notifikasi peringgatan dan menggirim ke admin untuk segera mengisi persediaan stok kembali.

Skenario 1B: Prediksi dan Peringatan Stok (Exception Path)

- Diberikan (Given): Data transaksi gagal diproses atau tidak berhasil disimpan.

- Ketika (When): Sistem mencoba menghitung perkiraan penggunaan kebutuhan stok apa sudah mencapai batas minimum.

- Maka (Then): Sistem menampilkan pesan kegagalan memprediksi penghitungan penggunaan stok

## Skenario 2A: Pendaftaran Pelanggan Berhasil (Happy Path)

- Diberikan (Given): Karyawan menerima pelanggan yang ingin me-laundry dan harus memasukkan data ke aplikasi.

- Ketika (When): Karyawan memasukkan data pelanggan seperti nama pelanggan, nomor whatsapp dan layanan yang ingin di gunakan serta data transaksi pelanggan

- Maka (Then): Sistem menyimpan data pelanggan untuk digunakan dalam perhitungan prediksi penggunaan stok.

Skenario 2B: Pendaftaran Data Pelanggan Tidak Lengkap (Exception Path)

- Diberikan (Given): Karyawan menginput data pelanggan melalui aplikasi tanpa memasukkan data transaksi pelanggan.

- Ketika (When): Sistem melakukan validasi data.

- Maka (Then): Sistem menampilkan agar karyawan menginput data transaksi pelanggan.

## Skenario 3A: Pemantauan Potensi Kerusakan Mesin Berhasil (Happy Path)

- Diberikan (Given): Karyawan sedang menggunakan aplikasi, dan sistem memiliki data frekuensi penggunaan setiap mesin.

- Ketika (When): Karyawan membuka fitur monitoring kondisi mesin untuk melihat riwayat dan jumlah penggunaan mesin melalui aplikasi.

- Maka (Then): Sistem menampilkan frekuensi penggunaan mesin dan memberikan peringatan kepada admin apabila mesin mendekati batas penggunaan yang berpotensi menyebabkan kerusakan agar segera dilakukan pemeriksaan atau perawatan.

Skenario 3B: Data Penggunaan Mesin Tidak Tersedia (Exception Path)

- Diberikan (Given): Karyawan sedang membuka fitur monitoring kondisi mesin melalui aplikasi.

- Ketika (When): Sistem tidak memiliki data frekuensi penggunaan salah satu mesin.

- Maka (Then): Sistem menampilkan pemberitahuan bahwa data penggunaan mesin belum tersedia sehingga potensi kerusakan belum dapat dipantau.


## 5. Workspace C: Catatan Validasi Kebutuhan dengan Mitra (Field Confirmation)

- Tanggal Validasi: 11 November 2026

- Narahubung Mitra: Ratih Oktafiani (Staf)

- Hasil Konfirmasi User Story:

[ ] Seluruh User Story disetujui mitra

[ ] Terdapat penyesuaian/revisi kebutuhan (Tuliskan revisi jika ada):

- 6. Verifikasi Integritas AI (TPL-07) & Pengesahan

- Penggunaan AI Co-pilot:

Apakah tim menggunakan AI untuk membantu merumuskan skenario Given-When- Then? Tidak

(Jika Ya, wajib melampirkan formulir TPL-07: AI Usage Disclosure & Verification Note).

## Tanda Tangan Tim & Pengesahan Dosen:

- Phase Lead 3: Najma Zahrani Salsabila (Tanggal: 7 November 2026)

- Dosen Coach: Faturahman Saputra (Tanggal: 7 November 2026) [ ] Approved
