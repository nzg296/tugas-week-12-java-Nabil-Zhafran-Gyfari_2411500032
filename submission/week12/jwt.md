# Week 12: JWT

## Question 1: Mengapa JWT lebih baik daripada session-based authentication?

JWT cocok untuk API stateless karena server tidak perlu menyimpan session login untuk setiap pengguna. Token dikirim oleh client pada setiap request, sehingga beberapa instance backend dapat memvalidasinya tanpa berbagi penyimpanan session. Ini dapat memudahkan scaling dan integrasi dengan client web atau mobile. JWT tidak otomatis lebih aman; token tetap harus dilindungi, diberi masa berlaku yang sesuai, dan dikirim melalui HTTPS.

## Question 2: Mengapa secret key harus disimpan di environment variable, bukan di application.properties?

`application.properties` biasanya menjadi bagian dari source code dan dapat ikut masuk ke Git. Jika secret ditulis di sana, siapa pun yang dapat membaca repository berpotensi menggunakannya untuk membuat atau memvalidasi token. Environment variable memisahkan konfigurasi sensitif dari source code dan memudahkan pengelolaan nilai berbeda untuk tiap lingkungan. Untuk produksi, secret manager lebih tepat; secret tidak boleh dimasukkan ke repository.

## Question 3: Mengapa JwtAuthenticationFilter harus berjalan sebelum UsernamePasswordAuthenticationFilter?

`JwtAuthenticationFilter` perlu memeriksa Bearer token dan memasukkan identitas pengguna ke `SecurityContext` sebelum Spring Security mengevaluasi otorisasi request. Menjalankannya sebelum `UsernamePasswordAuthenticationFilter` memberi mekanisme autentikasi JWT kesempatan untuk mengisi konteks tersebut lebih awal dalam filter chain. Dengan begitu, request ke endpoint yang dilindungi dapat dikenali sebagai sudah terautentikasi.

## Question 4: Mengapa endpoint `/api/auth/**` harus public, sedangkan `/api/products/**` harus authenticated?

Pengguna belum memiliki token sebelum login, jadi endpoint `/api/auth/**` harus dapat diakses untuk mengirim kredensial dan memperoleh token. Endpoint `/api/products/**` berisi data dan operasi katalog, sehingga harus mensyaratkan identitas terautentikasi agar request tanpa token atau dengan token tidak valid ditolak oleh backend.

## Question 5: Mengapa token yang sudah dikirim dari browser masih valid setelah logout di frontend?

JWT pada praktik ini divalidasi secara stateless: server memeriksa signature dan waktu kedaluwarsa, tanpa menyimpan daftar session atau status logout. Tombol logout hanya menghapus token dari `localStorage` browser tersebut. Salinan token lain tetap valid hingga kedaluwarsa, kecuali aplikasi menambahkan mekanisme pencabutan seperti denylist atau rotasi/revokasi kunci.
