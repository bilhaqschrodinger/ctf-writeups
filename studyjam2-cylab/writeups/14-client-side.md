# 14. dont-use-client-side

| | |
|---|---|
| **Kategori** | Web Exploitation |
| **Level** | Easy |
| **Konsep** | Validasi password di frontend |

## Ringkasan

Fungsi `verify()` di JavaScript memeriksa password dengan membandingkan potongan
substring. Karena semua potongan ada di source, password bisa disusun ulang tanpa
pernah menebak.

## Langkah

### 1. Buka source

![Source dengan validasi substring](../assets/14-client-side/01-source.png)

Di source ada fungsi `verify()` yang mengecek input per potongan:

```javascript
if (checkpass.substring(0, split) == 'acad') { ... }
if (checkpass.substring(split*6, split*7) == '84e5') { ... }
```

Urutannya diacak, tapi setiap potongan punya indeks. Tinggal disusun sesuai
`substring(split*n, split*(n+1))`.

### 2. Susun potongan

Kumpulkan semua nilai berdasarkan indeks, lalu gabungkan dari indeks 0 sampai
terakhir. Hasilnya password lengkap. Setelah dimasukkan ke form, halaman
menampilkan flag.

## Pelajaran

- Validasi password di client-side selalu bisa dibaca dan dibalik.
- Memecah string jadi beberapa potongan bukan obfuscation yang berarti.
- Autentikasi harus di server, dengan hash dan rate limiting.
