# 2. Crack the Gate 1

| | |
|---|---|
| **Kategori** | Web Exploitation |
| **Level** | Easy |
| **Konsep** | Custom HTTP header + obfuscation ROT13 |

## Ringkasan

Ada halaman login yang kelihatannya biasa. Hint-nya bilang: sumber HTML halaman login
menyimpan catatan developer yang di-obfuscate, bukan ditulis plain text. Jadi
langkah pertamanya bukan nyoba password, tapi baca source.

## Langkah

### 1. Baca challenge

![Deskripsi challenge](../assets/02-crack-the-gate/01-challenge.png)

Deskripsinya menyebut ada "unusual route" dan "developer note" yang disembunyikan.

### 2. Lihat source halaman login

![Source dengan komentar ter-obfuscate](../assets/02-crack-the-gate/02-source-comment.png)

Klik kanan → **View page source** (atau `Ctrl+U`). Di komentar HTML ada teks aneh:

```text
Wnpx - grzcbenel olcnff: hfr urnqre "K-Qri-Npprff: lrf"
```

Itu ROT13. Setelah di-decode, hasilnya:

```text
Jack - temporarily bypass: use header "X-Dev-Access: yes"
```

### 3. Decode pakai CyberChef

![ROT13 decode](../assets/02-crack-the-gate/03-rot13.png)

ROT13 itu geser 13 huruf, jadi gampang dibalik. Bisa pakai CyberChef, terminal,
atau situs ROT13. Hasilnya seperti di atas.

### 4. Intercept login di Burp

![Request login](../assets/02-crack-the-gate/03-request.png)

Login pakai kredensial yang dikasih di deskripsi (`ctf-player@cylabacademy.org`,
password bebas). Intercept aktif, lalu request `POST /login` dikirim ke **Repeater**.

Tambah header:

```http
X-Dev-Access: yes
```

### 5. Kirim ulang request

![Response sukses berisi flag (disensor)](../assets/02-crack-the-gate/04-response-flag.png)

Setelah header ditambahkan, response berubah dari `"success": false` jadi
`"success": true` dan flag ikut muncul di JSON. Flag disensor di screenshot.

## Pelajaran

- Komentar HTML sering memuat petunjuk yang nggak boleh ada di production.
- Obfuscation bukan keamanan. ROT13 cuma butuh satu langkah buat dibalik.
- Fitur "dev mode" lewat header harus dimatikan total di environment publik.
