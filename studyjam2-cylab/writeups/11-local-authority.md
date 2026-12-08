# 11. Local Authority

| | |
|---|---|
| **Kategori** | Web Exploitation |
| **Level** | Easy |
| **Konsep** | Client-side authentication |

## Ringkasan

Portal login ini kelihatan aman: "hanya huruf dan angka yang diizinkan". Tapi
pengecekan password-nya dilakukan di JavaScript frontend, bukan di server. Artinya
kredensialnya bisa dibaca siapa saja.

## Langkah

### 1. Lihat halaman login

![Form login](../assets/11-local-authority/01-login.png)

Form-nya sederhana: username dan password, lalu tombol Login. Hint challenge
menyebut ada "error in the browser's code".

### 2. Cek source JavaScript

![Source secure.js](../assets/11-local-authority/02-source.png)

Di source ada file `secure.js` yang memuat fungsi `checkPassword`. Isinya
membandingkan input user dengan kredensial yang ditulis langsung di kode:

```javascript
function checkPassword(username, password) {
  if (username === 'admin' && password === '<password>') {
    return true;
  }
  return false;
}
```

Username `admin` dan password-nya kelihatan plain text. Tinggal dipakai login.

### 3. Login dan ambil flag

![Halaman admin (disensor)](../assets/11-local-authority/03-flag.png)

Setelah login sebagai admin, halaman `admin.php` menampilkan flag. Flag disensor
di screenshot.

## Pelajaran

- Autentikasi harus selalu di server. Logika di frontend cuma kosmetik.
- "Hanya huruf dan angka" itu validasi input, bukan pengamanan kredensial.
- Kalau ada file JS terpisah, baca isinya. Sering ada logika bisnis yang bocor.
