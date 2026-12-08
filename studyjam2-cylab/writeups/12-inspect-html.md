# 12. Inspect HTML

| | |
|---|---|
| **Kategori** | Web Exploitation |
| **Level** | Easy |
| **Konsep** | Flag di komentar HTML |

## Ringkasan

Challenge paling langsung di set ini. Halaman menampilkan artikel tentang
Histiaeus, dan flag disimpan sebagai komentar di HTML.

## Langkah

### 1. Baca challenge

![Deskripsi challenge](../assets/12-inspect-html/01-challenge.png)

Hint-nya jelas: lihat source code halaman.

### 2. Lihat source

Tekan `Ctrl+U`. Di dalam `<body>`, setelah paragraf artikel, ada komentar:

```html
<!-- academy{...} -->
```

Flag ada di situ.

![Source dengan flag (disensor)](../assets/12-inspect-html/02-source.png)

Flag disensor di screenshot.

## Pelajaran

- `Ctrl+U` adalah langkah pertama sebelum tool yang lebih berat.
- Komentar di HTML terkirim ke browser. Jangan pernah taruh data sensitif di sana.
- Challenge mudah tetap berguna buat membangun kebiasaan: baca source dulu.
