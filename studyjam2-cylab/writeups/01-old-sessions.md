# 1. Old Sessions

| | |
|---|---|
| **Kategori** | Web Exploitation |
| **Level** | Easy |
| **Konsep** | Session hijacking lewat cookie |

## Ringkasan

Challenge ini soal cookie session. Idenya simpel: kalau cookie admin bocor, siapa pun
yang menempelkan cookie itu ke browser-nya bisa jadi admin. Nggak perlu crack
password apa pun.

## Langkah

### 1. Baca deskripsi

![Deskripsi challenge](../assets/01-old-sessions/01-challenge.png)

Deskripsinya kurang lebih: string di cookie itu yang menyimpan identitas, cookie
dipakai selama session, dan satu user bisa punya banyak session. Intinya kita
disuruh ngulik cookie.

### 2. Daftar akun dan lihat halaman user

![Halaman user dan komentar](../assets/01-old-sessions/02-comments.png)

Setelah register dengan username `aku`, kita masuk ke homepage biasa. Di bagian
komentar ada yang menarik: **mary_jones_8992** bilang *"Hey I found a strange page
at /sessions"*. Itu petunjuk endpoint yang harus dibuka.

### 3. Buka /sessions

![Cookie admin di endpoint sessions](../assets/01-old-sessions/03-sessions-cookie.png)

Di `/sessions` kelihatan daftar session beserta cookie-nya, termasuk punya `admin`.
Nilainya kelihatan seperti Base64. Langsung saja disalin.

### 4. Tempel cookie di DevTools

Buka **DevTools → Application → Cookies**, timpa cookie session punya kita dengan
cookie admin tadi, lalu reload. Halaman langsung berubah jadi tampilan admin dan
flag muncul.

![Flag admin (disensor)](../assets/01-old-sessions/04-admin-flag.png)

Flag disensor di screenshot.

## Pelajaran

- Cookie session itu bearer token. Siapa yang pegang, dia yang punya akses.
- Endpoint debug kayak `/sessions` jangan pernah dibiarkan terbuka di production.
- Session ID harus sulit ditebak dan dirotasi setelah login.
