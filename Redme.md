PENJELASAN SISTEM JADWAL PEMBERSIHAN AC DI SEKOLAH
1. Penjelasan Studi Kasus

Sistem Jadwal Pembersihan AC di Sekolah merupakan sistem informasi yang dirancang untuk membantu pihak sekolah dalam mengatur proses perawatan dan pembersihan AC secara terjadwal. Sistem ini dibuat karena proses penjadwalan yang dilakukan secara manual sering menimbulkan berbagai permasalahan, seperti terlambatnya pembersihan AC, tidak adanya pencatatan riwayat perawatan, serta kesulitan dalam memantau petugas yang bertanggung jawab terhadap pekerjaan tersebut.

Dengan adanya sistem ini, seluruh data mengenai ruangan, AC, petugas, dan jadwal pembersihan dapat tersimpan dalam database sehingga lebih mudah dikelola. Selain itu, pihak sekolah dapat mengetahui kapan AC terakhir dibersihkan dan kapan jadwal pembersihan berikutnya harus dilakukan.

2. Penjelasan Activity Diagram

Activity Diagram digunakan untuk menggambarkan alur aktivitas atau proses bisnis yang terjadi dalam sistem jadwal pembersihan AC.

Alur Proses:

Start

Proses dimulai ketika admin akan menggunakan sistem.

Admin Login

Admin memasukkan username dan password untuk masuk ke dalam sistem. Login diperlukan untuk menjaga keamanan data.

Input Data Ruangan dan AC

Admin memasukkan data ruangan yang memiliki AC beserta informasi AC, seperti merk, kapasitas, dan tahun pemasangan.

Membuat Jadwal Pembersihan

Setelah data tersedia, admin menentukan tanggal pelaksanaan pembersihan AC.

Menentukan Petugas

Admin memilih petugas yang akan bertanggung jawab melakukan pembersihan.

Simpan Jadwal

Jadwal yang telah dibuat disimpan ke dalam database.

Petugas Melihat Jadwal

Petugas login ke sistem untuk mengetahui tugas yang harus dikerjakan.

Melakukan Pembersihan AC

Petugas melakukan pembersihan sesuai jadwal yang telah ditentukan.

Mengisi Catatan Hasil Pembersihan

Setelah pekerjaan selesai, petugas mengisi catatan mengenai kondisi AC atau tindakan yang dilakukan.

Admin Memverifikasi

Admin memeriksa hasil pekerjaan yang telah dilaporkan oleh petugas.

Status Selesai

Jika pekerjaan telah diverifikasi, status jadwal berubah menjadi "Selesai".

Stop

Proses berakhir.

Tujuan Activity Diagram

Activity Diagram membantu menggambarkan urutan pekerjaan secara jelas sehingga pengguna dapat memahami proses bisnis dari awal hingga akhir.

3. Penjelasan Use Case Diagram

Use Case Diagram digunakan untuk menunjukkan hubungan antara aktor dengan fungsi-fungsi yang tersedia dalam sistem.

Aktor dalam Sistem
A. Admin

Admin adalah pengguna yang memiliki hak akses penuh terhadap sistem.

Tugas Admin:
Login ke sistem.
Mengelola data ruangan.
Mengelola data AC.
Mengelola data petugas.
Membuat jadwal pembersihan.
Melakukan verifikasi pekerjaan.
Melihat laporan pembersihan.
B. Petugas

Petugas adalah pengguna yang bertugas melakukan pembersihan AC sesuai jadwal.

Tugas Petugas:
Login ke sistem.
Melihat jadwal pekerjaan.
Mengubah status pekerjaan.
Mengisi catatan hasil pembersihan.
Tujuan Use Case Diagram

Use Case Diagram membantu mengetahui siapa saja pengguna sistem serta aktivitas apa saja yang dapat dilakukan oleh masing-masing pengguna.

4. Penjelasan BRD (Business Requirement Document)

BRD merupakan dokumen yang menjelaskan kebutuhan bisnis yang harus dipenuhi oleh sistem.

Tujuan Sistem

Menyediakan sistem yang dapat membantu sekolah dalam mengelola jadwal pembersihan AC secara efektif dan terdokumentasi.

Permasalahan yang Dihadapi
Jadwal pembersihan masih dilakukan secara manual.
Sering terjadi keterlambatan perawatan AC.
Tidak ada dokumentasi riwayat pembersihan.
Sulit menentukan petugas yang bertanggung jawab.
Solusi yang Ditawarkan

Sistem akan menyediakan fitur:

Pengelolaan data ruangan.
Pengelolaan data AC.
Pengelolaan data petugas.
Pembuatan jadwal pembersihan.
Monitoring status pekerjaan.
Penyimpanan riwayat pembersihan.
Pembuatan laporan.
Manfaat Sistem
Mempermudah pengelolaan jadwal.
Mengurangi risiko AC terlambat dibersihkan.
Meningkatkan kedisiplinan petugas.
Memudahkan proses pengawasan oleh pihak sekolah.
5. Penjelasan ERD (Entity Relationship Diagram)

ERD digunakan untuk menggambarkan struktur database dan hubungan antar tabel.

Entitas User

Menyimpan data pengguna sistem.

Atribut:
id_user : kode unik pengguna.
nama : nama pengguna.
username : nama akun.
password : kata sandi.
role : jenis pengguna (admin atau petugas).
Entitas Ruangan

Menyimpan data ruangan yang memiliki AC.

Atribut:
id_ruangan : kode ruangan.
nama_ruangan : nama ruangan.
lokasi : lokasi ruangan.
Entitas AC

Menyimpan informasi mengenai setiap unit AC.

Atribut:
id_ac : kode AC.
id_ruangan : relasi ke tabel ruangan.
merk : merk AC.
kapasitas_pk : kapasitas AC.
tahun_pemasangan : tahun pemasangan AC.
Relasi

Satu ruangan dapat memiliki banyak AC.

Entitas Petugas

Menyimpan data petugas pembersihan.

Atribut:
id_petugas : kode petugas.
nama_petugas : nama petugas.
no_hp : nomor telepon petugas.
Entitas Jadwal

Menyimpan data jadwal pembersihan.

Atribut:
id_jadwal : kode jadwal.
id_ac : AC yang akan dibersihkan.
id_petugas : petugas yang bertugas.
tanggal : tanggal pembersihan.
status : kondisi pekerjaan (Belum, Proses, Selesai).
catatan : hasil atau keterangan pembersihan.
Hubungan Antar Entitas
Ruangan dengan AC

Hubungan One to Many (1:M).

Artinya, satu ruangan dapat memiliki lebih dari satu AC, tetapi satu AC hanya berada pada satu ruangan.

AC dengan Jadwal

Hubungan One to Many (1:M).

Artinya, satu AC dapat memiliki banyak riwayat jadwal pembersihan.

Petugas dengan Jadwal

Hubungan One to Many (1:M).

Artinya, satu petugas dapat menangani beberapa jadwal pembersihan.

6. Penjelasan Sequence Diagram

Sequence Diagram menjelaskan urutan interaksi antara pengguna dengan sistem.

Proses yang Terjadi:
Admin melakukan login.
Sistem memvalidasi data login ke database.
Setelah berhasil login, admin membuat jadwal pembersihan.
Sistem menyimpan jadwal ke database.
Petugas membuka sistem untuk melihat jadwal tugas.
Sistem mengambil data jadwal dari database.
Petugas melakukan pembersihan AC.
Petugas memperbarui status pekerjaan dan mengisi catatan.
Sistem menyimpan perubahan ke database.
Admin dapat memantau hasil pekerjaan yang telah dilakukan.
Fungsi Sequence Diagram

Untuk memperlihatkan bagaimana objek atau aktor saling berinteraksi berdasarkan urutan waktu.

7. Penjelasan Class Diagram

Class Diagram menggambarkan struktur kelas yang digunakan dalam pengembangan sistem berbasis objek.

Kelas User

Digunakan untuk menyimpan informasi pengguna sistem.

Kelas Ruangan

Digunakan untuk menyimpan data ruangan yang memiliki AC.

Kelas AC

Digunakan untuk menyimpan data unit AC yang dimiliki sekolah.

Kelas Petugas

Digunakan untuk menyimpan data petugas pelaksana pembersihan.

Kelas Jadwal

Digunakan untuk menyimpan informasi jadwal pembersihan, status pekerjaan, dan catatan hasil pembersihan.

Hubungan Kelas
Satu objek Ruangan memiliki banyak objek AC.
Satu objek AC memiliki banyak objek Jadwal.
Satu objek Petugas dapat menangani banyak objek Jadwal.
Kesimpulan

Berdasarkan studi kasus yang telah dibuat, Sistem Jadwal Pembersihan AC di Sekolah dapat menjadi solusi untuk meningkatkan efektivitas perawatan AC. Sistem ini membantu sekolah dalam mengatur jadwal pembersihan secara terstruktur, mendokumentasikan riwayat perawatan, mempermudah pengawasan terhadap petugas, serta menghasilkan laporan yang dapat digunakan sebagai bahan evaluasi. Dengan adanya Activity Diagram, Use Case Diagram, BRD, ERD, Sequence Diagram, dan Class Diagram, proses analisis dan perancangan sistem menjadi lebih jelas sehingga memudahkan tahap pengembangan sistem selanjutnya.