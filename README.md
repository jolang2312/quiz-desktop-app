# Quiz Desktop App

Aplikasi desktop manajemen kuis dan bank soal berbasis C# WinForms & EF6 dilengkapi UserControl modular untuk pengelolaan pertanyaan dan jawaban peserta.

## Fitur Utama
- **Manajemen Kuis & Soal:** Mengelola daftar kuis dan bank pertanyaan (Quiz, Question).
- **Pelacakan Jawaban Peserta:** Menyimpan data peserta dan jawaban tiap soal (ParticipantAnswer).
- **UI Modular UserControl:** Komponen antarmuka terpisah untuk tampilan kuis yang rapi.

## Tech Stack
- **Bahasa & Framework:** C#, .NET Framework WinForms
- **Database / Backend:** SQL Server, Entity Framework 6 & Typed DataSet
- **Autentikasi & Tools:** Visual Studio, Custom UserControls

## Struktur Projek
```text
Dekstop_ _II_ _10/
├── Form1.cs - Form6.cs         # Alur login, manajemen & pelaksanaan kuis
├── UserControl1.cs / 2.cs      # Komponen UI modular
├── Model1.edmx                 # Entitas EF6 (Quiz, Question, Participant, User)
├── App.config                  # Konfigurasi koneksi database
└── Dekstop_ _II_ _10.csproj
```

## Cara Menjalankan / Build
1. Buka file `.sln` / `.slnx` atau `.csproj` menggunakan **Visual Studio** (dengan workload *.NET Desktop Development*).
2. Jika projek terhubung ke SQL Server, siapkan database lokal dan sesuaikan connection string di `App.config` atau kelas koneksi.
3. Jalankan **Restore NuGet Packages** jika diperlukan, lalu tekan **F5** atau klik **Start** untuk mem-build dan menjalankan aplikasi.
