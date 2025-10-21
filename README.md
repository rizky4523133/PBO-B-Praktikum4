# 🌀 LaraPress — Instalasi & Konfigurasi Laravel Breeze

Proyek ini menggunakan *Laravel Breeze* sebagai sistem autentikasi dasar dengan dukungan Blade dan Tailwind CSS.  
Dokumen ini memandu Anda melalui proses instalasi, konfigurasi, serta pemahaman struktur yang dihasilkan oleh Breeze.

---

## ⚙️ Bagian 1: Instalasi Laravel Breeze

### 1️⃣ Masuk ke Direktori Proyek
Buka terminal dan masuk ke folder proyek *LaraPress*.

### 2️⃣ Instal Breeze via Composer
Lakukan instalasi paket *Laravel Breeze* untuk menambahkan fitur autentikasi dasar.

<img width="342" height="41" alt="ss4prak4" src="https://github.com/user-attachments/assets/913b729d-67bd-40b6-8fe1-668346836105" />


### 3️⃣ Jalankan Perintah Instalasi Breeze
Setelah instalasi selesai, jalankan proses publikasi file Breeze agar semua komponen (controller, view, dan route) ditambahkan ke dalam proyek.  
Saat proses ini berjalan, pilih opsi berikut:
- Pilih *Blade with Alpine* (opsi nomor 0)  
- Pilih *No* untuk Dark Mode support  
- Pilih *Pest* (opsi nomor 0) sebagai testing framework

<img width="1207" height="346" alt="ss5prak4" src="https://github.com/user-attachments/assets/f3803388-2528-4426-ba33-d00acf57004e" />

### 4️⃣ Instalasi Dependensi Frontend
Breeze menggunakan *Tailwind CSS*, sehingga perlu menginstal dependensi JavaScript agar tampilan dapat dikompilasi dengan benar.

<img width="469" height="233" alt="ss6prak4" src="https://github.com/user-attachments/assets/3a727c5f-708b-4f1b-9ac4-3db925e58d16" />

### 5️⃣ Kompilasi Aset Frontend
Lakukan proses kompilasi untuk menyiapkan file CSS dan JavaScript yang akan digunakan di browser.

<img width="340" height="198" alt="image" src="https://github.com/user-attachments/assets/52220a9d-7fd1-406e-aeb8-53ae367b58bb" />

### 6️⃣ Jalankan Migrasi Database
Migrasi ini menambahkan kolom remember_token pada tabel users dan membuat tabel password_reset_tokens yang dibutuhkan untuk autentikasi.

<img width="1127" height="296" alt="image" src="https://github.com/user-attachments/assets/94ccdffc-8923-4965-b0d6-0f315c47aa7d" />

### 7️⃣ Jalankan Aplikasi
Setelah semua langkah selesai, jalankan server Laravel dan buka proyek di browser.  
Jika berhasil, akan muncul tautan *“Log in”* dan *“Register”* di pojok kanan atas.  
Cobalah membuat akun baru dan login untuk memastikan sistem autentikasi berfungsi.

<img width="1599" height="773" alt="image" src="https://github.com/user-attachments/assets/6abf4c9a-c1af-4843-bf08-d9797e278c3b" />

---

## 🧩 Bagian 2: Membedah Hasil Instalasi Breeze

Bagian ini bertujuan agar Anda memahami apa saja yang telah ditambahkan oleh Breeze ke dalam proyek.

### 🔹 Rute Baru
Buka file routes/web.php dan perhatikan baris pemanggilan require __DIR__.'/auth.php';.  
File routes/auth.php berisi semua rute yang berhubungan dengan autentikasi seperti login, register, logout, dan reset password.

### 🔹 Controller Baru
Masuk ke folder app/Http/Controllers/Auth/.  
Di sini terdapat beberapa controller baru, seperti:
- AuthenticatedSessionController untuk menangani proses login dan logout.  
- RegisteredUserController untuk registrasi pengguna baru.  
- PasswordResetLinkController untuk fitur lupa kata sandi.

Pelajari isi tiap file untuk memahami logika alur autentikasi di Laravel.

### 🔹 View Baru
Lihat folder resources/views/auth/.  
Folder ini berisi semua tampilan form autentikasi, termasuk halaman login, register, dan reset password.

---

## 🔐 Bagian 3: Mengamankan Rute CRUD

Gunakan sistem autentikasi Breeze untuk melindungi fitur-fitur CRUD postingan yang sudah dibuat.

1. Buka file routes/web.php.  
2. Temukan semua rute yang berkaitan dengan pembuatan, penyimpanan, pengeditan, pembaruan, dan penghapusan postingan.  
3. Bungkus semua rute tersebut di dalam *route group* yang menggunakan middleware('auth').  
   Dengan cara ini, hanya pengguna yang sudah login yang dapat mengakses halaman CRUD.  
4. Setelah itu, logout dari aplikasi lalu coba akses halaman pembuatan postingan secara langsung.  
   Laravel akan otomatis mengarahkan Anda ke halaman login, menandakan proteksi berhasil.

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/0c97b1ac-8b30-468e-9c52-1e001ae57855" />

---

## 🧠 Uji Coba Keamanan
1. Logout dari akun Anda.  
2. Coba buka URL pembuatan postingan secara langsung di browser.  
3. Jika sistem mengarahkan Anda ke halaman login, artinya fitur middleware autentikasi sudah berfungsi dengan benar.

---

## 📚 Kesimpulan
Setelah mengikuti seluruh langkah:
- *Laravel Breeze* telah berhasil diinstal dan dikonfigurasi.  
- Proyek *LaraPress* kini memiliki sistem autentikasi lengkap (login, register, logout).  
- Semua fitur CRUD postingan kini dilindungi oleh autentikasi pengguna.

---
