# 9. IntroToBurp

| | |
|---|---|
| **Kategori** | Web Exploitation |
| **Level** | Easy |
| **Konsep** | OTP bypass lewat Burp Suite |

## Ringkasan

Alur registrasinya normal sampai muncul halaman 2FA. Di situlah logikanya bocor:
validasi OTP bisa dilewati dengan mengubah request sebelum dikirim.

## Langkah

### 1. Baca challenge

![Deskripsi challenge](../assets/09-intro-to-burp/01-challenge.png)

Hint-nya nyuruh intercept request. Tools utamanya Burp Suite.

### 2. Registrasi akun

![Form registrasi](../assets/09-intro-to-burp/02-register.png)

Isi form registrasi dengan data bebas. Setelah submit, kita diarahkan ke halaman
verifikasi 2FA.

### 3. Intercept request OTP

![Request OTP di Burp](../assets/09-intro-to-burp/03-intercept.png)

Nyalakan intercept, lalu submit kode OTP apa saja. Request yang tertangkap berisi
parameter `otp`.

Di sini saya sempat bingung: menambah parameter lain (`&ls`) tidak berpengaruh,
response tetap `302 Found`. Setelah request diperiksa lebih teliti, ternyata
validasinya cuma mengecek parameter `otp` — jadi nilainya diubah, bukan ditambah.

### 4. Ubah nilai OTP

```
otp=aa  →  otp=ls
```

Kirim ulang request. Server membalas dengan pesan bahwa OTP berhasil dilewati,
disertai flag.

![Response berisi flag (disensor)](../assets/09-intro-to-burp/04-response.png)

Flag disensor di screenshot.

## Pelajaran

- 2FA yang validasinya cuma di satu parameter gampang dilewati.
- Intercept mengajarkan kita melihat request asli, bukan cuma form yang dirender.
- Kalau satu request "tidak berefek", baca ulang parameter yang ada — mungkin
  masalahnya bukan jumlah parameter, tapi nilainya.
