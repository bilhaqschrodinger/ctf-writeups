# 15. Cookies

| | |
|---|---|
| **Kategori** | Web Exploitation |
| **Level** | Easy |
| **Konsep** | Enumerasi nilai cookie |

## Ringkasan

Halaman pencarian menyimpan input ke cookie. Hint-nya: flag adalah nilai cookie
yang tidak akan pernah diberikan lewat form, karena untuk menampilkannya kita
harus sudah tahu nilainya. Solusinya: kirim cookie itu sendiri, lalu enumerasi.

## Langkah

### 1. Coba pencarian

![Cookie awal](../assets/15-cookies/01-cookies.png)

Cari kata apa saja, lalu buka **DevTools → Application → Cookies**. Ada cookie
dengan nilai `-1` (atau `0` setelah input pertama). Formulir cuma mengubah nilai
itu sesuai kata yang diketik.

### 2. Enumerasi nilai

Karena hint menyebut kita bisa mengirim cookie dengan nilai apa pun, nilainya
diubah manual: `1`, `2`, `3`, dan seterusnya. Nggak perlu semua dicoba — pola
jawabannya muncul saat nilainya mencapai `18`.

### 3. Flag

![Flag (disensor)](../assets/15-cookies/02-flag.png)

Pada nilai tertentu, halaman berhenti menampilkan hasil pencarian dan menampilkan
flag. Flag disensor di screenshot.

## Pelajaran

- Nilai cookie yang bisa diubah user adalah input, bukan state yang aman.
- Enumerasi sederhana sering cukup kalau nilai state-nya kecil dan berurutan.
- Jangan pakai ID/nilai yang bisa ditebak untuk kontrol akses.
