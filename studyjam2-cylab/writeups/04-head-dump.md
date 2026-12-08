# 4. head-dump

| | |
|---|---|
| **Kategori** | Web Exploitation |
| **Level** | Easy |
| **Konsep** | Heap snapshot exposure |

## Ringkasan

Challenge ini soal endpoint dokumentasi yang terlalu terbuka. Dari dokumentasi API
kita bisa menemukan endpoint diagnostik yang membagikan heap snapshot — dan isi
memori aplikasi itu ternyata memuat flag.

## Langkah

### 1. Baca challenge

![Deskripsi challenge](../assets/04-head-dump/01-challenge.png)

Judulnya "head-dump", jadi curiga langsung ke heap dump. Deskripsi menyebut ada
artikel dokumentasi API di dalam blog.

### 2. Buka artikel John Doe

![Artikel API Documentation](../assets/04-head-dump/02-api-docs.png)

Di blog ada postingan **John Doe** yang menautkan `#API Documentation`. Tautan itu
redirect ke `/api-docs/`, halaman Swagger yang mendokumentasikan seluruh endpoint.

### 3. Cari endpoint diagnostik

![Endpoint heapdump](../assets/04-head-dump/03-heapdump.png)

Di daftar endpoint ada satu yang mencolok: `/heapdump`. Saat dibuka, server
mengirim file `heapdump-<timestamp>.heapsnapshot` berukuran besar.

Heap snapshot itu rekaman seluruh memori heap aplikasi Node.js pada satu waktu.
Isinya ribuan objek, jadi membaca manual nggak masuk akal.

### 4. Grep flag

```bash
grep "academy{" heapdump-1796393353025.heapsnapshot
```

Karena format flag sudah diketahui, satu `grep` cukup. Flag langsung ketemu di
output.

![Hasil grep (disensor)](../assets/04-head-dump/04-grep-flag.png)

Flag disensor di screenshot.

## Pelajaran

- Dokumentasi API bisa membuka endpoint yang seharusnya internal.
- Heap dump memuat data sensitif: token, kredensial, kadang flag.
- Kalau file besar dan pola jawabannya jelas, `grep` lebih cepat daripada analisis
  manual. Nggak perlu buka di Chrome DevTools.
