# 13. where are the robots

| | |
|---|---|
| **Kategori** | Web Exploitation |
| **Level** | Easy |
| **Konsep** | Enumerasi lewat robots.txt |

## Ringkasan

`robots.txt` dipakai untuk memberi tahu crawler halaman mana yang tidak boleh
diindeks. Kadang isinya justru membocorkan halaman yang ingin disembunyikan.

## Langkah

### 1. Baca challenge

![Deskripsi challenge](../assets/13-robots/01-challenge.png)

Judulnya sudah jelas: cari `robots.txt`.

### 2. Buka /robots.txt

```text
User-agent: *
Disallow: /4588b.html
```

Baris `Disallow` memberi tahu kita ada halaman `/4588b.html`. Halaman yang
"dilarang" untuk bot justru jadi petunjuk.

![Isi robots.txt](../assets/13-robots/01-robots.png)

### 3. Buka halaman yang dilarang

Akses `/4588b.html`. Halaman menampilkan teks "Guess you found the robots" dan
flag.

![Halaman flag (disensor)](../assets/13-robots/02-flag.png)

Flag disensor di screenshot.

## Pelajaran

- `robots.txt` bukan kontrol akses. Isinya publik dan bisa dibaca siapa saja.
- Halaman yang "disembunyikan" lewat `Disallow` justru sering jadi target pertama.
- Kalau ada halaman rahasia, lindungi dengan autentikasi, bukan `robots.txt`.
