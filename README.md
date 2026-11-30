Nama : Jefry Acmal Dzikhrullah

NPM : 2506614795

Kelas : PBP A

[![CI](https://github.com/ujeeje/myportofolio_mobile/actions/workflows/main.yaml/badge.svg)](https://github.com/ujeeje/myportofolio_mobile/actions/workflows/main.yaml)

# My Portofolio - Mobile

My Portofolio adalah aplikasi mobile berisikan portofolio pribadi saya yang dibangun dengan framework Flutter.

## Riwayat perubahan - Tutorial 08 & Tugas 07

1. **Pemisahan Berkas & Refactoring Widget:**
   - Memisahkan kode tata letak antarmuka utama dari `lib/main.dart` ke dalam berkas baru `lib/menu.dart`.
   - Mengubah widget `MyHomePage` menjadi `StatelessWidget`
2. **Implementasi (`InfoCard`):**
   - Menambahkan 3 kartu di bagian profil:
     - Kartu NPM (`2506614795`)
     - Kartu Name (`Jefry Acmal Dzikhrullah`)
     - Kartu Class (`PBP A`)
3. **Implementasi (`ItemCard`):**
   - Membuat 3 tombol dalam bentuk kartu:
     - `Lihat Proyek` (Ikon: `folder`, Warna: `Colors.blue`)
     - `Tambah Proyek` (Ikon: `add_circle`, Warna: `Colors.green`)
     - `Logout` (Ikon: `logout`, Warna: `Colors.red`)
   - Menambahkan fungsi `onTap` menggunakan `InkWell` pada setiap `ItemCard` yang memunculkan `SnackBar` berisi pesan interaktif: `"Kamu telah menekan tombol [Nama Tombol]!"`.

## Tugas 7

1. Widget tree pada Flutter adalah susunan tree yang merepresentasikan seluruh komponen antarmuka pada aplikasi. Di Flutter, hampir segala elemen visual dibangun menggunakan widget yang saling bersarang satu sama lain. parent-child relationship bekerja dengan cara parent-widget membungkus serta mengatur tata letak, ukuran batas, atau konfigurasi properti dari child-widget-nya. Ketika terjadi pembaruan atau perubahan pada parent-widget Flutter akan otomatis rebuild pada chain yang tersambung pada child-widget yang berada di bawahnya.

2. Dalam proyek ini, antarmuka dibangun menggunakan berbagai widget bawaan Flutter. Struktur dasar halaman menggunakan MaterialApp, Scaffold, dan AppBar dengan fondasi StatelessWidget (MyApp dan MyHomePage). Tata letak diatur melalui Column, Row, Padding, Center, SizedBox, dan GridView.count untuk kisi menu, sedangkan komponen visualnya memanfaatkan Card, Container (dengan penyesuaian lebar MediaQuery), Text, dan Icon. Untuk interaktivitas, aplikasi menggunakan Material dan InkWell untuk efek sentuhan tombol, serta ScaffoldMessenger dan SnackBar untuk menampilkan notifikasi pesan.

3. MaterialApp berperan sebagai root widget di puncak hierarki aplikasi untuk menerapkan desain Material Design, tema global, serta navigasi. Penempatannya di level root wajib dilakukan agar widget turunan di bawahnya, seperti Scaffold dan Navigator, dapat mengakses konteks dan konfigurasi tema secara menyeluruh.

4. Perbedaan utama antara keduanya terletak pada ada tidaknya state. StatelessWidget bersifat statis dan tidak memiliki state internal, sehingga tampilannya tetap dan hanya bergantung pada data awal. Sebaliknya, StatefulWidget memiliki objek State terpisah yang memungkinkan antarmuka diperbarui secara dinamis saat terjadi perubahan data atau interaksi pengguna. StatelessWidget digunakan untuk komponen yang tampilannya tetap, seperti teks label atau kartu profil. Sementara itu, pilih StatefulWidget untuk komponen interaktif yang tampilannya perlu berubah langsung, seperti formulir input, animasi, atau fitur pemilihan item.

5. BuildContext adalah objek penanda lokasi untuk suatu widget di dalam widget tree aplikasi. Parameter context di dalam metode build sangat penting karena berfungsi sebagai referensi bagi widget untuk mengambil data dari parent-widget. Sebagai contoh, context digunakan untuk mengambil tema warna melalui Theme.of(context), mengecek ukuran layar dengan MediaQuery.of(context), serta menampilkan SnackBar lewat ScaffoldMessenger.of(context).

6. Hot reload adalah fitur Flutter yang menerapkan perubahan kode terbaru langsung ke dalam Dart Virtual Machine tanpa mereset state atau data yang sedang berjalan. Proses ini berlangsung sangat cepat sehingga ideal saat merapikan tampilan antarmuka. Sebaliknya, hot restart memuat ulang seluruh sistem aplikasi dan menghapus semua state, sehingga aplikasi kembali ke kondisi awal seperti baru dijalankan.
Kita perlu melakukan hot restart saat membuat perubahan yang tidak bisa ditangani hot reload. Contohnya meliputi perubahan pada fungsi main, inisialisasi awal di initState, penambahan aset atau package di berkas pubspec.yaml, serta modifikasi kode native Android atau iOS.

## Riwayat Penggunaan Generative AI - Tugas 7

Untuk pengerjaan tugas kali ini, saya menggunakan generative AI untuk memeriksa checklist pengerjaan tugas yang disesuaikan dengan kondisi projek saya saat ini yang sudah dibuat mengikuti panduan Tutorial 8. Generative AI memeberikan checklist tugas yang belum diselesaikan dan memberi saran perbaikan minor.

- https://claude.ai/share/b10fa2f3-3c4b-4eb3-875b-ba5425d3912e

## Riwayat perubahan - Tutorial 09 & Tugas 08

1. **Implementasi Form Tambah Proyek (Tutorial 09):**
   - Membuat halaman `ProjectFormPage` pada `lib/screens/project_form.dart` menggunakan `StatefulWidget`, `Form`, dan `GlobalKey<FormState>`.
   - Menambahkan input nama proyek, deskripsi, kategori, teknologi, dan tautan proyek.
   - Menambahkan validasi untuk nama serta deskripsi proyek, kemudian menampilkan ringkasan data melalui `AlertDialog` setelah input valid.
2. **Implementasi Form Tambah Pengalaman (Tugas 08):**
   - Membuat halaman baru `ExperienceFormPage` pada `lib/screens/experience_form.dart`.
   - Menambahkan input judul pengalaman, deskripsi, kategori, status pengalaman, tanggal selesai, dan URL thumbnail opsional.
   - Menggunakan `DropdownButtonFormField` untuk kategori, `SwitchListTile` untuk status masih berlangsung, serta `showDatePicker()` untuk memilih tanggal selesai.
3. **Validasi dan Dialog Ringkasan:**
   - Memvalidasi judul dan deskripsi agar tidak kosong atau hanya berisi spasi.
   - Membatasi judul pengalaman hingga 255 karakter dan memvalidasi URL thumbnail jika pengguna mengisinya.
   - Memastikan tanggal selesai dipilih ketika status pengalaman bukan sedang berlangsung.
   - Menampilkan seluruh data pengalaman yang valid dalam `AlertDialog` dengan tombol `Tutup`.
4. **Navigasi dan Drawer:**
   - Menambahkan kartu `Tambah Pengalaman` pada halaman utama dengan ikon `work_outline` dan warna `Colors.orange`.
   - Menggunakan `Navigator.push()` dari kartu aksi untuk membuka `ExperienceFormPage`, sehingga pengguna dapat kembali melalui tombol kembali bawaan.
   - Menambahkan opsi `Add Experience` pada drawer serta menggunakan drawer yang sama pada halaman Home, Add Project, dan Add Experience.
   - Mempertahankan opsi `Home` dan `Add Project` pada drawer untuk mendukung navigasi antarhalaman.

## Tugas 8

1. Navigator.push() menambahkan halaman baru ke atas tumpukan (stack) navigasi, sehingga halaman sebelumnya tetap ada di bawahnya dan pengguna bisa kembali lewat tombol back. Navigator.pushReplacement() mengganti halaman yang sedang tampil dengan halaman baru, jadi halaman lama dibuang dari stack dan pengguna tidak bisa kembali ke halaman tersebut. Navigator.pop() mengeluarkan halaman teratas dari stack sehingga tampilan kembali ke halaman di bawahnya. Untuk membuka formulir dari kartu aksi, metode yang digunakan adalah Navigator.push() (dengan MaterialPageRoute) di dalam onTap pada InkWell kartu, karena pengguna perlu bisa kembali ke halaman utama setelah selesai mengisi atau membatalkan formulir. Opsi Home di drawer membawa pengguna kembali ke halaman utama dengan Navigator.pushReplacement() ke halaman utama (MyHomePage). Dengan begitu halaman yang sedang aktif diganti oleh halaman utama, dan stack tidak menumpuk setiap kali pengguna berpindah lewat drawer.

2. Scaffold berperan sebagai kerangka dasar halaman yang menyediakan slot standar, yaitu appBar di atas, drawer di sisi kiri, dan body untuk isi halaman. AppBar menjaga judul dan gaya bagian atas tetap seragam, sedangkan Drawer menyediakan menu navigasi yang sama di setiap halaman. Karena setiap halaman memakai susunan yang sama, pengguna selalu menemukan navigasi di tempat yang sama dan pengembang tidak perlu menulis ulang struktur dasar. Contoh penggunaan warna tema portofolio di lebih dari satu halaman: warna utama tema diambil lewat Theme.of(context).colorScheme.primary atau didefinisikan di ThemeData pada MaterialApp, lalu dipakai sebagai backgroundColor pada AppBar di halaman utama dan halaman formulir, serta sebagai warna header pada DrawerHeader. Dengan begitu perubahan warna cukup dilakukan di satu tempat dan langsung berlaku di semua halaman tersebut.

3. Formulir dibuat dengan susunan Form yang berisi Column karena kolom cocok untuk menumpuk field input dari atas ke bawah secara berurutan, sehingga mudah dibaca dan diisi, terutama di layar ponsel. Widget pengatur jarak seperti Padding dan SizedBox memberi ruang antarfield dan di sekeliling tombol agar elemen tidak saling menempel dan tetap nyaman disentuh. Ketika ruang layar terbatas, misalnya saat papan ketik muncul atau layar dalam mode landscape, isi Column bisa melebihi tinggi layar dan menyebabkan overflow. Karena itu Column dibungkus SingleChildScrollView sebagai widget penggulir, sehingga seluruh field tetap bisa dijangkau dengan menggulir layar.

4. GlobalKey<FormState> adalah kunci unik yang dipasang pada widget Form agar kita bisa mengakses FormState dari luar, misalnya dari onPressed tombol Simpan. validator adalah fungsi pada setiap TextFormField yang menerima teks yang dimasukkan pengguna, lalu mengembalikan pesan error jika nilainya tidak valid atau null jika valid. validate() adalah metode pada FormState yang dipanggil lewat _formKey.currentState!.validate(), dan ia menjalankan seluruh fungsi validator pada field di dalam form. Jika semuanya mengembalikan null, validate() bernilai true dan data boleh diproses, sedangkan jika ada satu saja yang gagal, pesan error ditampilkan dan data tidak disimpan. Contoh nilai yang ditolak: field harga diisi dengan angka negatif seperti -5000, atau field nama dibiarkan kosong atau hanya berisi spasi. Memilih jenis input atau papan ketik saja (misalnya keyboardType: TextInputType.number) belum cukup karena itu hanya mengatur tampilan papan ketik, bukan memeriksa isi yang sebenarnya. Pengguna masih bisa menempelkan teks (paste), mengisi angka yang tidak masuk akal, atau mengosongkan field, sehingga validasi tetap diperlukan untuk menjamin data yang masuk benar-benar sesuai aturan.

## Riwayat Penggunaan Generative AI - Tugas 8

Untuk pengerjaan tugas kali ini, saya menggunakan generative AI untuk memeriksa checklist pengerjaan tugas yang disesuaikan dengan kondisi projek saya saat ini yang sudah dibuat mengikuti panduan Tutorial 9. Generative AI memeberikan checklist tugas yang belum diselesaikan, memandu dalam mengerjakan checklist pengerjaan tugas, dan memeriksa hasil akhir dari pengerjaan Tugas 8.

- https://chatgpt.com/s/cx_6b046e55255081918db9b0e55c6d6d73

## Riwayat perubahan - Tutorial 10 & Tugas 09

1. **Integrasi REST API Proyek**
   - Menambahkan `ApiClient` pada `lib/services/api_client.dart` untuk mengambil dan menambahkan data proyek melalui Django REST Framework.
   - Membuat model `Project` di `lib/models/project.dart` dengan `json_serializable` agar konversi data JSON API ke objek Dart dilakukan secara konsisten.
   - Menambahkan konfigurasi `API_BASE_URL` pada `lib/config.dart`, yang dapat dioverride melalui `--dart-define`.
2. **Autentikasi Token dan Proteksi Halaman:**
   - Membuat `AuthState`, halaman `LoginScreen`, dan widget `AuthGuard` untuk menyimpan token autentikasi serta membatasi halaman yang memerlukan login.
   - Mengirim token melalui header `Authorization` saat pengguna menambahkan proyek.
3. **Daftar, Detail, dan Form Proyek Terhubung API:**
   - Menambahkan `ProjectListScreen` dengan `FutureBuilder`, indikator pemuatan, penanganan error, dan fitur muat ulang data.
   - Menambahkan `ProjectDetailScreen` untuk menampilkan informasi lengkap proyek.
   - Memperbarui `ProjectFormPage`, kartu proyek, drawer, dan menu agar pengguna dapat membuka daftar proyek, melihat detail, serta menambahkan proyek melalui API.
4. **Integrasi Pengalaman dan Serialisasi JSON**
   - Menambahkan model `Experience`, layar daftar dan detail pengalaman, serta endpoint API untuk mengambil dan menambahkan data pengalaman.
   - Menambahkan navigasi ke daftar pengalaman pada menu, drawer, dan kartu aksi halaman utama.
   - Menjalankan `build_runner` untuk menghasilkan berkas `*.g.dart` dari model JSON; berkas hasil generate tersebut dikecualikan dari Git melalui `.gitignore`.
5. **CI/CD:**
   - Menambahkan GitHub Actions untuk menjalankan format, analisis statis, pengujian, pembuatan kode serialisasi JSON, dan build APK rilis.
   - Mengunggah APK rilis sebagai artifact workflow dan menggunakan GitHub Variables untuk memasok `API_BASE_URL` saat proses build.

## Tugas 9
1. `@JsonSerializable(fieldRename: FieldRename.snake)` membuat nama properti Dart otomatis diubah menjadi nama field Django, sedangkan `@JsonKey(includeToJson: false)` membuat field server seperti `id` dan `startedAt` tidak ikut dikirim saat `toJson()`. Dengan `Map<String, dynamic>`, nama key ditulis sebagai string, sehingga typo atau salah gaya penulisan tidak terdeteksi compiler. Bug yang dicegah jika di widget kita menulis `'techStack': ...` atau `'tech_stak': ...`, DRF tidak menemukan field wajib `tech_stack` dan membalas 400 "This field is required", padahal form sudah terisi dan kodenya tampak benar. Dengan model, nama field dibuat otomatis oleh kode hasil generate, jadi kecocokan dengan serializer Django terjaga.

2. `build()` dapat dipanggil berulang kali, misalnya saat `setState`, rotasi layar, atau papan ketik muncul. Jika `Future` dibuat di dalam `build()`, setiap rebuild akan mengirim request HTTP baru dan `FutureBuilder` kembali ke status loading. Dengan memanggil `getProjects()` di `initState()`, request hanya dijalankan sekali dan hasilnya disimpan di `projectsFuture`, dan request baru hanya dibuat saat disengaja, seperti di `reload()`. Adapun `ApiClient` sebaiknya melempar `ApiException` karena UI tidak bisa membedakan 401 (token tidak valid), 404, atau 500, sehingga error tampak seperti data kosong atau memicu crash null. `ApiException` membawa `statusCode` dan isi response, sehingga error otomatis ditangani lewat `hasError` dan layar bisa menampilkan pesan yang tepat, misalnya "Session expired" pada status 401.

3. SessionAuthentication milik Django menyimpan status login di server. Setelah login, browser diberi cookie `sessionid` yang dikirim otomatis di setiap request. Karena itu request yang mengubah data harus dilapisi CSRF. TokenAuthentication milik DRF bekerja dengan klien login ke `/api/v1/auth/token/`, menerima token, lalu mengirimnya sendiri lewat header `Authorization: Token <token>` di setiap request tanpa cookie dan CSRF. `myportofolio_mobile` memakai TokenAuthentication karena Flutter tidak menyimpan dan mengirim cookie seperti browser. Karena itu, signature login berupa token disimpan di `AuthState` lalu dikirim sendiri lewat header `Authorization` oleh `api_client.dart`. SessionAuthentication tetap diaktifkan karena versi web portofolio masih memakai login berbasis session. Dengan mendaftarkan keduanya di REST framework, satu API yang sama bisa dipakai mobile dengan token dan web dengan session. Token digunakan terlebih dahulu supaya kredensial mobile yang salah menghasilkan error 401 dan bukan 403 (CSRF error).

4. Job `build` menggunakan workflow `very_good_workflows` untuk menjaga kualitas kode. Prosesnya diawali dengan instalasi dependency, lalu `build_runner` dijalankan agar file `*.g.dart` ter-generate. Setelah itu, workflow memeriksa format kode, menjalankan `flutter analyze`, menjalankan test beserta coverage-nya, dan memverifikasi batas minimum coverage. Pada pipeline ini, `min_coverage` diatur ke 0 sehingga pengecekan coverage tidak pernah membuat job failed. Job `build_apk` hanya berjalan apabila job `build` berhasil, dan bertugas membuat APK release. File `*.g.dart` dimasukkan ke `.gitignore` karena merupakan hasil generate dari `project.dart` dan `experience.dart` yang dapat dibuat ulang kapan pun. Dengan begitu, file tersebut tidak perlu di-commit dan tidak memicu conflict atau ketidaksesuaian dengan model aslinya. CI tetap dapat menjalankan analyze dan build karena `build_runner` dieksekusi lebih dulu. Adapun setelah clone repo, `build_runner` perlu dijalankan sekali secara lokal.

## Riwayat Penggunaan Generative AI - Tugas 9
Untuk pengerjaan tugas kali ini, saya menggunakan generative AI untuk memeriksa checklist pengerjaan tugas yang disesuaikan dengan kondisi projek saya saat ini yang sudah dibuat mengikuti panduan Tutorial 10. Generative AI memeberikan checklist tugas yang belum diselesaikan, memandu dalam mengerjakan checklist pengerjaan tugas, dan memeriksa hasil akhir dari pengerjaan Tugas 9.

- https://chatgpt.com/s/cx_6b0cfafdc79881918a89bfc8d0eacb7b

## Panduan Setup

### Prasyarat
- [Flutter SDK](https://docs.flutter.dev/get-started/install) terpasang di sistem.
- Perangkat pengujian (Android Studio / Emulator, Google Chrome untuk Web, atau HP fisik dengan mode USB debugging aktif).

### Langkah Instalasi & Menjalankan Proyek

1. **Clone repositori (jika belum):**
   ```bash
   git clone https://github.com/ujeeje/myportofolio_mobile.git
   ```

2. **Masuk ke direktori proyek:**
   ```bash
   cd myportofolio_mobile
   ```

3. **Unduh dependensi proyek:**
   ```bash
   flutter pub get
   ```

4. **Jalankan analisis kode (opsional, untuk memastikan tidak ada issue):**
   ```bash
   flutter analyze
   ```

5. **Jalankan aplikasi:**
   - Menjalankan di browser (Google Chrome):
     ```bash
     flutter run -d chrome
     ```
   - Menjalankan di emulator / perangkat fisik yang terhubung:
     ```bash
     flutter run
     ```

## Panduan Test

Untuk menjalankan pengujian widget (*widget test*), jalankan perintah berikut:
```bash
flutter test
```
