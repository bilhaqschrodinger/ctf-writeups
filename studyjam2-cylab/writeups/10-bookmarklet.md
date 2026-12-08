# 10. BookMarklet

| | |
|---|---|
| **Kategori** | Web Exploitation |
| **Level** | Easy |
| **Konsep** | Menjalankan JavaScript dari console |

## Ringkasan

Halaman menyediakan bookmarklet JavaScript. Kalau browser memblokir bookmarklet,
kode yang sama bisa ditempel langsung ke console DevTools — dan console akan
menjalankan apa pun yang diinstruksikan kode itu.

## Langkah

### 1. Buka halaman challenge

![Halaman bookmarklet](../assets/10-bookmarklet/01-page.png)

Halaman menampilkan teks sambutan dan tautan berbentuk bookmarklet
(`javascript:...`).

### 2. Baca isi script

![Isi script](../assets/10-bookmarklet/02-script.png)

Kodenya melakukan beberapa operasi string lalu menampilkan hasilnya lewat `alert`.
Di dalamnya ada flag yang diacak/di-encode. Karena kita bisa membaca kodenya,
sebenarnya kita nggak wajib menjalankannya — cukup ikuti transformasinya.

### 3. Jalankan di console

Buka **DevTools → Console**, tempel isi script, tekan Enter.

![Alert berisi flag (disensor)](../assets/10-bookmarklet/03-alert.png)

Muncul `alert` berisi flag. Flag disensor di screenshot.

## Pelajaran

- Bookmarklet itu JavaScript biasa. Console bisa menjalankan apa pun yang kita
  tempel, jadi jangan asal copy dari sumber nggak dikenal.
- Kalau bisa membaca kode, jalankan atau analisis — dua-duanya sah.
- `alert()` sering dipakai challenge buat menampilkan hasil.
