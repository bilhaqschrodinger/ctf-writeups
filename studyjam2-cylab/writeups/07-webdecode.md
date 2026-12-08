# 7. WebDecode

| | |
|---|---|
| **Kategori** | Web Exploitation |
| **Level** | Easy |
| **Konsep** | HTML attribute tersembunyi |

## Ringkasan

Halaman depan bersih. Petunjuknya: halaman pendaratan bukan satu-satunya halaman di
situs, dan salah satu halaman menyimpan atribut non-standar yang tidak dirender —
nilainya di-encode.

## Langkah

### 1. Ikuti navigasi

Klik menu **About**. Di halaman itu, buka source HTML (`Ctrl+U`). Ada atribut aneh
yang bukan atribut HTML standar:

```html
<p notify_true="YWNhZGVteXt3ZWJfc3VjY2Vzc2Z1bGx5X2RlY29kZWQfQ==">
```

Nilai itu kelihatan seperti Base64.

### 2. Decode

![Source dengan atribut ter-encode](../assets/07-webdecode/01-source.png)

Decode string-nya pakai CyberChef, `base64 -d`, atau console:

```javascript
atob("YWNhZGVteXt3ZWJfc3VjY2Vzc2Z1bGx5X2RlY29kZWQfQ==")
```

![Hasil decode (disensor)](../assets/07-webdecode/02-decoded.png)

Hasilnya flag. Flag disensor di screenshot.

## Pelajaran

- "Tidak terlihat di layar" bukan berarti tidak ada di DOM. Selalu cek source.
- Atribut custom sering dipakai untuk menyisipkan data debug atau flag.
- Base64 gampang dikenali: huruf/angka panjang dengan padding `=`.
