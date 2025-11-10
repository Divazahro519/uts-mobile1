# To-Do List App

## Deskripsi Proyek

Aplikasi **To-Do List** ini dibuat untuk membantu pengguna mencatat, mengelola, dan menyelesaikan tugas harian dengan mudah.


## Storyboard

<img src="/storyboard.png" width="500">

## Mockup

<img src="/mockup.png" width="400">

### 1. Splash Screen (Logo Aplikasi)
## UX (User Experience)

* Menampilkan logo dan nama aplikasi selama beberapa detik.

<img src="/SplashScreen.gif" width="500">

### 2. Halaman Utama 

* Menampilkan pesan **“Belum ada tugas”**.
* Memberi tahu pengguna bahwa daftar masih kosong.

### 3. Form Input Muncul

* Tombol **“+”** ditekan → menampilkan form untuk menambah tugas baru.
* Pengguna bisa mengetik nama tugas, misalnya *“Belajar Matematika”*.

### 4. Menyimpan Tugas

* Setelah mengetik tugas, pengguna menekan tombol **SIMPAN**.
* Tugas baru akan muncul di daftar.

### 5. Menampilkan Daftar Tugas

* Tugas yang disimpan muncul dalam bentuk daftar.
* Setiap tugas memiliki indikator status (belum selesai / selesai).

### 6. Menandai Tugas Selesai

* Ketika pengguna menekan tugas, ikon berubah menjadi **centang (✔)**.
* Status tugas berubah menjadi *selesai*.

### 7. Menghapus Tugas

* Tugas yang selesai bisa dihapus dengan ikon **tempat sampah**.
* Setelah dihapus, daftar diperbarui.

### 8. Kembali ke Pesan Awal

* Jika semua tugas dihapus, aplikasi kembali menampilkan pesan:

  > “Belum ada tugas.”


## Desain UI

<img src="/UI.png" width="500">

### 1. App Launcher

* Ikon aplikasi muncul di layar utama perangkat.
* Saat ditekan, pengguna diarahkan ke layar splash.

### 2. Splash Screen / Logo

* Latar belakang lembut dengan logo bulat dan teks motivasi seperti *“MENGEJARKAN TUJUANMU”*.
* Berfungsi sebagai layar pembuka sebelum masuk ke halaman utama.

### 3. Home Screen 

* Judul **TO-DO LIST** dengan ilustrasi karakter menulis.
* Pesan *“Belum ada tugas, tambahkan tugas pertamamu!”*.
* Tombol **“+”** di kanan bawah untuk menambah tugas baru.

### 4. Add Task (Menambahkan Tugas)

* Form input berisi kolom teks dan tombol **SIMPAN**.
* Pengguna dapat mengetik nama tugas seperti *Belajar Matematika*.

### 5. Task List (Daftar Tugas)

* Setelah tugas disimpan, muncul dalam daftar berbentuk kartu.
* Masing-masing item menampilkan:

  * Nama tugas
  * Status (belum selesai / selesai)
  * Tombol menu “⋮” untuk opsi tambahan.

### 6. Task Menu

* Saat tombol menu ditekan, muncul opsi:

  * **Detail**
  * **Edit**
  * **Hapus**

### 7. Task Detail

* Menampilkan informasi lebih lengkap tentang tugas:

  * Nama tugas
  * Deskripsi
  * Waktu dibuat
  * Status

### 8. Delete Confirmation

* Dialog konfirmasi muncul sebelum tugas dihapus.
* Menampilkan dua tombol: **BATALKAN** dan **HAPUS**.

### 9. Empty State (Daftar Kosong)

* Setelah semua tugas dihapus, aplikasi menampilkan pesan:

  > “Belum ada tugas.”

## Fitur Utama

* Menambah tugas baru
* Menandai tugas selesai
* Melihat detail tugas
* Menghapus tugas
* Menampilkan pesan otomatis ketika daftar kosong
