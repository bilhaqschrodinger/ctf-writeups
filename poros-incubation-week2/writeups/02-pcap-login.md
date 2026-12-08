# 2. PCAP Indah — Credential Hunting di HTTP Stream

| | |
|---|---|
| **Kategori** | Network forensics |
| **Berkas** | `inkubasi.pcap` |
| **Tools** | Wireshark, netcat (WSL) |
| **Status** | Selesai |

## Ringkasan

Challenge menyediakan service `netcat` yang mengajukan pertanyaan seputar aktivitas
login pada sebuah capture. Untuk menjawabnya, kredensial harus ditemukan lebih dulu
di dalam PCAP, lalu service akan memverifikasi jawaban satu per satu.

## Langkah

### 1. Hubungi service challenge

![Challenge dan koneksi netcat](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/02-pcap-login/01-challenge.png)

Service dijalankan dari WSL:

```bash
nc 10.34.9.100 4444
```

Service menyapa dengan daftar pertanyaan: siapa yang mencoba masuk, IP pengguna,
IP server, password, dan registration code. Semua pertanyaan mengarah ke satu
sumber: capture jaringan.

### 2. Filter request login

![Hasil filter POST](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/02-pcap-login/02-capture.png)

Form login umumnya mengirim data lewat metode POST. Filter yang dipakai:

```text
http.request.method == "POST"
```

Filter ini mempersempit tampilan ke paket yang membawa data submit form.

### 3. Follow HTTP Stream

![Follow HTTP Stream](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/02-pcap-login/03-follow-stream.png)

Klik kanan pada paket POST → **Follow → HTTP Stream**. Wireshark menampilkan
percakapan utuh antara klien dan server.

### 4. Baca kredensial

![Isi HTTP stream](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/02-pcap-login/04-http-stream.png)

Di body request terlihat field username dan password. Username-nya bukan email,
melainkan `broken`. Password yang dikirim adalah `brokenpassword`.

Dari paket yang sama juga terbaca:

| Pertanyaan | Jawaban | Sumber |
|---|---|---|
| Username | `broken` | Body POST |
| IP pengguna | `10.200.85.199` | IP source |
| IP server | `10.34.9.100` | IP destination |
| Password | `brokenpassword` | Body POST |

### 5. Registration code

![Registration code](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/02-pcap-login/05-registration-code.png)

Pertanyaan terakhir meminta registration code. Nilai yang terlihat di stream
berakhir dengan `%3d`, yang merupakan representasi URL-encoded dari karakter `=`.
Base64 membutuhkan padding `=`, jadi `%3d` harus dikembalikan menjadi `=` lebih
dulu. Setelah padding diperbaiki, service menerima jawaban dan mengeluarkan flag.

Flag disensor pada screenshot.

## Pelajaran

- Login lewat HTTP mengirim kredensial dalam teks biasa. Satu filter POST sudah
  cukup untuk menemukannya.
- Detail kecil seperti `%3d` sering jadi penghalang terakhir. Selalu cek encoding
  sebelum menyimpulkan sebuah nilai "salah".
- Verifikasi berlapis dari service challenge membantu memastikan tiap jawaban
  benar sebelum lanjut.
