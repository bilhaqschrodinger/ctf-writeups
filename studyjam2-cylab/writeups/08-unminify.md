# 8. Unminify

| | |
|---|---|
| **Kategori** | Web Exploitation |
| **Level** | Easy |
| **Konsep** | Membaca source yang diminifikasi |

## Ringkasan

Halamannya cuma menampilkan teks "Welcome to my flag distribution website!".
Flag-nya ada di HTML source, tapi seluruh dokumen ditulis dalam satu baris panjang
yang bikin mata perih.

## Langkah

### 1. Buka halaman

![Halaman challenge](../assets/08-unminify/01-challenge.png)

Tampilannya polos: satu kalimat dan ilustrasi. Tidak ada form, tidak ada link.

### 2. Lihat source

Tekan `Ctrl+U`. Hasilnya satu baris HTML sangat panjang. Untuk membaca, pakai
**Pretty print** di DevTools (ikon `{}`) atau tempel ke formatter.

![Source terminifikasi](../assets/08-unminify/02-minified.png)

Di dalam source ada elemen dengan class `"academy{}"` yang berisi flag. Flag
disensor di screenshot.

## Pelajaran

- Minifikasi bukan perlindungan. Ini cuma mempersulit membaca, bukan menyembunyikan.
- `Ctrl+U` dan pretty print cukup untuk kasus seperti ini.
- Jangan taruh rahasia di HTML, walau sudah "disamarkan".
