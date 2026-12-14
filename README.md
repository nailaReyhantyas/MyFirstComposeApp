## Task 3: Colour and Spacing
Colour used: Color.Gray
Padding kept: 48.dp
What changed / what stayed the same: Change, warna background menjadi abu-abu jarak tulisan dan gambar ke tepi layar. Stayed, warna font tetap putih dan ukuran font dan gambar tetap sama.

## Task 4: Build Error
First error message: 'M' is not a valid file-based resource name character: File-based resource names must contain only lowercase a-z, 0-9, or underscore

Cause: Sistem build Android memiliki aturan bahwa semua file resource di dalam folder res/ wajib menggunakan huruf kecil, angka, atau underscore. Penggunaan huruf kapital ('M' pada My_picture.png) melanggar aturan ini sehingga compiler menolak memproses file gambar tersebut.

Why other errors appear: Nama file resource di folder res/drawable dan pemanggilan di kode MainActivity.kt tidak sinkron, dan gagal dibuat sistem akibat error pertama. Karena file gambarnya invalid atau namanya berubah-ubah, compiler Kotlin tidak mengenalinya.

Fix: mengubah nama file gambar menjadi my_picture.png dan menyesuaikan pemanggilan nama file di MainActivity.kt.

## Task 5: Explore the Project
(a) MainActivity: path C:\Users\LENOVO\AndroidStudioProjects\MyFirstComposeApp\app\src\main\java\com\example\myfirstcomposeapp\MainActivity.kt — File utama tempat aplikasi dijalankan (ComponentActivity) yang merender UI menggunakan Jetpack Compose

(b) Gradle file: path C:\Users\LENOVO\AndroidStudioProjects\MyFirstComposeApp\app\build.gradle.kts — File konfigurasi build level modul yang mengatur versi SDK, kompiler, dan dependensi project

(c) Launcher image line: painter = painterResource(id = R.drawable.my_picture) — Baris kode di  MainActivity.kt untuk meload dan menampilkan file gambar resource dari folder drawable.

## Task 6: Preview vs Run
- Preview (@Preview): Untuk merender UI Composable secara instan di dalam panel desain IDE tanpa harus menjalankan emulator atau perangkat fisik. Berguna untuk uji coba visual cepat secara terisolasi.
- Run: Menjalankan aplikasi secara utuh di perangkat nyata/emulator melalui ComponentActivity. Melibatkan siklus hidup aplikasi (app lifecycle), manajemen inset sistem (innerPadding edge-to-edge), dan interaksi sistem operasi secara langsung.

## Task 7: Views vs Compose
1. 
   - Imperatif vs Deklaratif: XML Views bersifat imperatif (harus mencari view secara manual menggunakan findViewById lalu mengubah propertinya satu-satu). Compose bersifat deklaratif (UI otomatis merespons dan memperbarui tampilannya saat state berubah).
   - Bahasa & Struktur: XML memisahkan layout (.xml) dan logika (.kt), sedangkan Compose menulis seluruh struktur UI dan logika langsung di dalam Kotlin, sehingga lebih minim boilerplate.
2.
| Composable | Package | Library layer |
|---|--|--|
| Column |androidx.compose.foundation.layout | Compose Foundation / Layout |
| Text | androidx.material3 | Compose Material 3 |
| Image | androidx.compose.foundation | Compose Foundation |
