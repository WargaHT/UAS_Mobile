# sistem_sekolah

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

## Penjelasan Aplikasi

`sistem_sekolah` adalah aplikasi manajemen sekolah yang dibangun dengan Flutter.
Aplikasi ini menyimpan data secara lokal menggunakan Hive (database key-value ringan) dan menyediakan fitur utama sebagai berikut:

- Autentikasi sederhana (`AuthService`) — login, register, logout, sesi pengguna.
- Manajemen pengguna (admin, guru, siswa) — CRUD user melalui `DatabaseService`.
- Manajemen siswa dan guru — menambah, mengubah, menghapus, dan mengambil data.
- Jadwal pelajaran — menyimpan dan menampilkan jadwal per kelas.
- Nilai siswa — menambah dan mengupdate nilai per mata pelajaran.
- Pengumuman — membuat, mengubah, dan menghapus pengumuman.
- Ekspor / cetak PDF menggunakan paket `pdf` dan `printing`.

Aplikasi dirancang untuk berjalan secara offline tanpa bergantung pada server eksternal.

## Daftar Endpoint API yang digunakan

Catatan: aplikasi ini TIDAK menggunakan API eksternal/HTTP. Semua operasi data dilakukan secara lokal melalui service internal berbasis Hive. Berikut adalah daftar method penting yang bertindak seperti "endpoint" internal (nama method di `lib/services`):

- `AuthService`:
  - `login(username, password)`
  - `registerUser(...)`
  - `getCurrentUser()`
  - `logout()`
  - `isLoggedIn()`
  - `updateUserProfile(...)`
  - `getUsersByRole(role)`

- `DatabaseService` (operasi CRUD utama):
  - Users: `createUser`, `getUserByUsername`, `getAllUsers`, `updateUser`, `deleteUser`
  - Students: `createStudent`, `getStudentByNis`, `getAllStudents`, `updateStudent`, `deleteStudent`
  - Teachers: `createTeacher`, `getTeacherByNip`, `getAllTeachers`, `updateTeacher`, `deleteTeacher`
  - Schedules: `createSchedule`, `getAllSchedules`, `getSchedulesByKelas`, `updateSchedule`, `deleteSchedule`
  - Grades: `createGrade`, `getGradesByStudent`, `getGradesByMataPelajaran`, `getAllGrades`, `deleteGrade`
  - Announcements: `createAnnouncement`, `getAllAnnouncements`, `updateAnnouncement`, `deleteAnnouncement`
  - Current user session: `setCurrentUser`, `getCurrentUser`, `logout`

Jika Anda ingin menambahkan integrasi API eksternal, buat service baru (mis. `api_service.dart`) dan gunakan paket HTTP/Dio, lalu terapkan endpoint remote yang dibutuhkan.

## Cara Instalasi

Prasyarat:

- Install Flutter SDK: https://docs.flutter.dev/get-started/install
- Android SDK / Xcode (untuk build di Android / iOS) jika ingin menjalankan di emulator atau perangkat fisik.
- Pastikan `flutter` tersedia di PATH dan jalankan `flutter doctor` untuk verifikasi.

Langkah instalasi dan menjalankan proyek:

1. Clone repository dan masuk ke folder proyek:

	git clone <repo-url>
	cd sistem_sekolah

2. Install dependencies:

	flutter pub get

3. Generate adapter Hive (jika ada model yang menggunakan generator):

	flutter pub run build_runner build --delete-conflicting-outputs

4. Jalankan aplikasi pada emulator atau perangkat tersambung:

	flutter run

5. (Optional) Build release APK untuk Android:

	flutter build apk --release

