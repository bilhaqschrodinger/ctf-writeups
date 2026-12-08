# 1. amankan dlu le — Ekstraksi Objek HTTP dari PCAP

| | |
|---|---|
| **Kategori** | Network forensics |
| **Berkas** | `inkubasi.pcap` |
| **Tools** | Wireshark |
| **Status** | Selesai |

## Ringkasan

Challenge memberikan satu file capture jaringan. Deskripsi menyebut adanya server
HTTP, jadi jalur tercepat bukan membaca ribuan paket satu per satu, melainkan
meminta Wireshark merekonstruksi file yang pernah lewat di trafik tersebut.

## Langkah

### 1. Baca deskripsi challenge

![Deskripsi challenge](../assets/01-http-pcap/01-challenge.png)

Petunjuk kuncinya: komunikasi memakai **HTTP**, bukan HTTPS. Artinya isi request
dan response masih terbaca.

### 2. Export Objects → HTTP

![Menu Export Objects](../assets/01-http-pcap/02-export-objects.png)

Di Wireshark: **File → Export Objects → HTTP**. Wireshark akan menampilkan daftar
objek yang berhasil direkonstruksi dari stream HTTP.

### 3. Pilih objek yang relevan

![Daftar objek HTTP](../assets/01-http-pcap/03-http-files.png)

Daftar berisi beberapa file. Tiga di antaranya memuat flag. Saya menyimpan
masing-masing objek, lalu membuka yang berformat PNG karena flag terlihat
langsung di dalam gambar.

### 4. Flag

![Flag disensor](../assets/01-http-pcap/04-flag-redacted.jpg)

Flag disensor pada gambar ini. Intinya: flag tertanam di file yang diunduh lewat
HTTP, bukan di body halaman.

## Pelajaran

- **PCAP itu arsip, bukan cuma log.** Kalau ada file yang lewat, rekonstruksi
  objeknya dulu sebelum membaca paket manual.
- **HTTP = teks terbuka.** Satu request bisa membocorkan kredensial, token, atau
  file sensitif.
- Export Objects jauh lebih cepat daripada `Follow TCP Stream` untuk kasus
  "cari file yang diunduh".
