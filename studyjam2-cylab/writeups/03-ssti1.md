# 3. SSTI1

| | |
|---|---|
| **Kategori** | Web Exploitation |
| **Level** | Easy |
| **Konsep** | Server-Side Template Injection (Jinja2) |

## Ringkasan

Situsnya cuma punya satu fitur: kita ngetik apa saja, lalu server menampilkannya
kembali. Kalau input dimasukkan ke template tanpa di-escape, kita bisa menyuruh
template engine mengeksekusi ekspresi — dan dari situ naik ke RCE.

## Langkah

### 1. Baca challenge

![Deskripsi challenge](../assets/03-ssti1/01-challenge.png)

Deskripsi menyebut input dimasukkan langsung ke template. Hint pertama bahkan
nyebut "built-in template object" yang bisa dipakai buat jalanin command.

### 2. Tes ekspresi aritmatika

![Payload {{6*6}}](../assets/03-ssti1/02-expression.png)

Masukkan `{{ 6*6 }}` ke kolom announce. Kalau hasilnya **36**, berarti input
dievaluasi sebagai template expression, bukan sekadar teks.

### 3. Baca konfigurasi

```jinja2
{{ config }}
```

Response membocorkan isi konfigurasi aplikasi, termasuk `SECRET_KEY` yang nilainya
`None`. Ini penting: kalau secret key kosong, cookie bisa ditandatangani sendiri.

### 4. Cari jalur ke objek Python

```jinja2
{{ ''.__class__.__mro__[1].__subclasses__() }}
```

Payload ini menampilkan semua subclass yang bisa diakses dari objek string.
Di daftar itu ada `subprocess.Popen` — artinya jalan ke eksekusi command terbuka.

### 5. Eksekusi command

```jinja2
{{ self.__init__.__globals__.__builtins__.__import__('os').popen('cat ./flag').read() }}
```

Penjelasannya singkat:

- `self` → objek template yang sedang dirender.
- `__init__` → konstruktor objek.
- `__globals__` → semua variabel global di modul tempat fungsi itu didefinisikan.
- `__builtins__` → fungsi inti Python, termasuk `__import__`.
- `os.popen(...)` → menjalankan command shell dan membaca outputnya.

### 6. Flag

![Flag (disensor)](../assets/03-ssti1/04-flag.png)

Flag disensor di screenshot.

## Pelajaran

- `{{ }}` yang dieksekusi server-side adalah tanda bahaya. Escape input, jangan
  render template dari string user.
- `config` bocor itu serius. Secret key kosong bikin session bisa dipalsukan.
- Dari SSTI ke RCE cuma butuh satu rantai objek. Jangan remehkan "cuma template".
