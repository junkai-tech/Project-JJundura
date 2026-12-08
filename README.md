# Project-JJundura

**JUDUL PROGRAM : PASSWORD TOOL**

**1. Pendahuluan**

Password Tool merupakan program berbasis Python yang digunakan untuk membantu pengguna memeriksa, membuat, dan memperkuat kata sandi (password). Program ini dijalankan melalui Command Line Interface (CLI) dengan menyediakan menu sederhana sehingga mudah digunakan.

Program ini bertujuan untuk membantu pengguna memahami tingkat kekuatan password serta menghasilkan password dengan kombinasi karakter yang lebih beragam.

**2. Fitur Utama**

Program Password Tool memiliki tiga fitur utama:

2.1 Cek Kekuatan Password

Fitur ini digunakan untuk memeriksa tingkat kekuatan password berdasarkan beberapa kriteria, yaitu:

- Panjang password minimal 8 karakter.
- Panjang password minimal 12 karakter.
- Memiliki huruf besar dan huruf kecil.
- Mengandung angka.
- Mengandung simbol khusus.

Hasil pemeriksaan akan dikategorikan menjadi Lemah, Sedang, atau Kuat.

2.2 Membuat Password

Fitur ini digunakan untuk menghasilkan password secara acak berdasarkan panjang yang dimasukkan pengguna. Password yang dihasilkan memiliki minimal 12 karakter dan mencakup huruf kecil, huruf besar, angka, serta simbol khusus.

2.3 Memperkuat Password
Fitur ini digunakan untuk memodifikasi password agar memiliki kombinasi karakter yang lebih beragam. Program dapat mengubah beberapa huruf menjadi angka atau simbol yang menyerupai huruf tersebut serta menambahkan karakter yang diperlukan.

Fitur ini digunakan untuk memodifikasi password agar memiliki kombinasi karakter yang lebih beragam. Program dapat mengubah beberapa huruf menjadi angka atau simbol yang menyerupai huruf tersebut serta menambahkan karakter yang diperlukan.

**3. Panduan Instalasi**

Untuk menjalankan program Password Tool, pengguna perlu mempersiapkan beberapa hal berikut:

1. Memiliki Python versi 3 atau lebih baru.
2. Mengunduh repository Password Tool dari GitHub.
3. Mengekstrak file ZIP jika repository diunduh dalam bentuk ZIP.
4. Membuka folder tempat file program disimpan.

Program ini menggunakan modul bawaan Python sehingga tidak memerlukan instalasi library tambahan.

**4. Panduan Menjalankan Program**

Program dapat dijalankan melalui Terminal atau Command Prompt.

4.1 Menjalankan Program

1. Buka Terminal atau Command Prompt.
2. Masuk ke folder tempat file program disimpan.
3. Jalankan perintah berikut:

python password_tool.py

Catatan: Sesuaikan "password_tool.py" dengan nama file Python yang terdapat di repository.

4.2 Menggunakan Menu Program

Setelah program dijalankan, pengguna akan melihat menu utama yang menyediakan empat pilihan:

1. Buat Password: Menghasilkan password secara acak berdasarkan panjang yang dimasukkan.
2. Cek Kekuatan Password: Memeriksa kekuatan password yang dimasukkan.
3. Perkuat Password: Memodifikasi password agar memiliki kombinasi karakter yang lebih beragam.
4. Keluar: Mengakhiri program.

4.3 Mengakhiri Program

Untuk mengakhiri program, pengguna dapat memilih menu nomor 4 (Keluar). Program kemudian akan menampilkan pesan perpisahan dan berhenti berjalan.


5. Dokumentasi Teknis

5.1 Bahasa Pemrograman dan Library

Program Password Tool dibuat menggunakan bahasa pemrograman Python. Program ini menggunakan beberapa modul bawaan Python, yaitu:

- "os": Digunakan untuk membersihkan tampilan terminal.
- "random": Digunakan untuk memilih dan mengacak karakter password.
- "string": Digunakan untuk menyediakan kumpulan karakter seperti huruf dan angka.

5.2 Proses Pemeriksaan Kekuatan Password

Pemeriksaan kekuatan password dilakukan berdasarkan lima kriteria:

1. Password memiliki minimal 8 karakter.
2. Password memiliki minimal 12 karakter.
3. Password mengandung huruf besar dan huruf kecil.
4. Password mengandung angka.
5. Password mengandung simbol khusus.

Hasil penilaian ditentukan berdasarkan jumlah kriteria yang terpenuhi:

- Lemah: Memenuhi maksimal 2 kriteria.
- Sedang: Memenuhi 3 sampai 4 kriteria.
- Kuat: Memenuhi seluruh 5 kriteria.

5.3 Alur Kerja Program

Program dimulai dengan menampilkan menu utama. Pengguna kemudian memilih salah satu fitur yang tersedia, yaitu membuat password, memeriksa kekuatan password, memperkuat password, atau keluar dari program.

Setelah proses pada fitur yang dipilih selesai, program akan kembali ke menu utama. Proses tersebut akan terus berulang sampai pengguna memilih menu keluar.

5.4 Flowchart Program
Flowchart berikut menggambarkan alur kerja utama program Password Tool.
```mermaid
flowchart TD
    A([MULAI]) --> B[Membersihkan Layar dan Menampilkan Menu]
    B --> C[/Memasukkan Pilihan Menu/]
    C --> D{Pilihan Menu}

    D -->|1| E[/Memasukkan Panjang Password/]
    E --> F{Input Angka Valid?}
    F -->|Tidak| G[/Menampilkan Pesan Kesalahan/]
    F -->|Ya| H{Panjang Kurang dari 12?}
    H -->|Ya| I[/Menampilkan Peringatan Minimal 12 Karakter/]
    H -->|Tidak| J[Memproses Pembuatan Password]
    I --> J
    J --> K[/Menampilkan Password dan Kekuatan/]

    D -->|2| L[/Memasukkan Password/]
    L --> M{Password Kosong?}
    M -->|Ya| N[/Menampilkan Pesan Kesalahan/]
    M -->|Tidak| O[Menghitung Kekuatan Password]
    O --> P[/Menampilkan Hasil Pemeriksaan/]

    D -->|3| Q[/Memasukkan Password/]
    Q --> R{Password Kosong?}
    R -->|Ya| S[/Menampilkan Pesan Kesalahan/]
    R -->|Tidak| T[Memeriksa Kekuatan Password]
    T --> U{Password Sudah Kuat?}
    U -->|Ya| V[/Menampilkan Pesan Tidak Perlu Diperkuat/]
    U -->|Tidak| W[Memproses Penguatan Password]
    W --> X[/Menampilkan Password Asli dan Hasil Penguatan/]

    D -->|4| Y[/Menampilkan Pesan Perpisahan/]
    D -->|Pilihan Lain| Z[/Menampilkan Pesan Menu Tidak Valid/]

    G --> AA[/Menekan Enter/]
    K --> AA
    N --> AA
    P --> AA
    S --> AA
    V --> AA
    X --> AA
    Z --> AA

    AA --> B
    Y --> AB([SELESAI])
```
6. Daftar Kontributor

No.| Nama Lengkap| NIM| Akun GitHub| Peran
1| JUDIKA IKHSAN PRATAMA| 260211060008| @junkai-tech| Project Maintainer
2| ADITYA GANDURA| 260211060016| @AdityaGandura| Dokumentasi Penggunaan
3| JEHANRO HIZKIA MALIANGKAY| 260211060028| @jehanromaliangkay-commits| Dokumentasi Teknis

