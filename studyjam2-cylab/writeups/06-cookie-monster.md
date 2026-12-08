# 6. Cookie Monster Secret Recipe

| | |
|---|---|
| **Kategori** | Web Exploitation |
| **Level** | Easy |
| **Konsep** | Base64 di cookie |

## Ringkasan

Halaman login selalu menolak, dan hint-nya bilang: "Cookie Monster nggak butuh
password, dia cuma butuh cookies." Jadi daripada ngulik form, kita periksa cookie
yang dikirim server.

## Langkah

### 1. Baca challenge

![Deskripsi challenge](../assets/06-cookie-monster/01-challenge.png)

Hint 2 menyebut: coba login sekali, lalu lihat apa yang server kirim balik. Cookie
di response itu yang menyimpan "resep rahasia".

### 2. Cek cookie di DevTools

![Cookie secret_recipe](../assets/06-cookie-monster/02-cookies.png)

Buka **DevTools → Application → Cookies**. Setelah percobaan login, muncul cookie
`secret_recipe` dengan nilai Base64 yang panjang.

### 3. Decode Base64

![Hasil decode (disensor)](../assets/06-cookie-monster/03-decode.png)

Nilai cookie di-decode pakai CyberChef (atau `base64 -d`). Hasilnya langsung flag.
Flag disensor di screenshot.

## Pelajaran

- Jangan simpan data sensitif di cookie tanpa proteksi. Base64 itu encoding, bukan
  enkripsi.
- Kalau form selalu gagal, cek response dan cookie — mungkin logikanya bukan di form.
- Cookie harus `HttpOnly` dan ditandatangani server kalau dipakai untuk state.
