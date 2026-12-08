# 4. rating lapis kukus pahlawan — Geolokasi Foto

| | |
|---|---|
| **Kategori** | OSINT |
| **Berkas** | Satu foto |
| **Tools** | Google Maps, Street View, CyberChef |
| **Status** | Selesai |

## Ringkasan

Diberikan satu foto tanpa metadata lokasi. Targetnya menentukan lokasi foto, lalu
menemukan petunjuk lanjutan yang disembunyikan di sekitar lokasi tersebut.

## Langkah

### 1. Analisis foto

![Foto target](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/04-osint-geolocation/01-photo.jpg)

Dari komposisi foto terlihat latar berupa kamar dengan jendela besar dan pemandangan
gedung bertingkat. Elemen ini menunjukkan lokasi berada di dalam gedung, bukan di
jalan.

### 2. Cari petunjuk teks pada latar

![Scan latar](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/04-osint-geolocation/02-scan.png)

Pada latar terdapat tulisan yang bisa dibaca. Nama yang terbaca menjadi kata kunci
untuk pencarian peta.

### 3. Identifikasi gedung acuan

![Wyndham Surabaya](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/04-osint-geolocation/03-wyndham.png)

Hasil pencarian mengarah ke **Wyndham Surabaya**. Artinya lokasi foto berada di
sekitar hotel tersebut, bukan di dalamnya.

### 4. Cocokkan bentuk atap

![Street View](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/04-osint-geolocation/04-street-view.png)

![Atap gedung](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/04-osint-geolocation/05-rooftop.png)

Bentuk balkon dan atap pada foto mirip dengan atap **ibis Styles** di sekitarnya.
Dari sini area pencarian menyempit ke beberapa gedung yang berdekatan.

### 5. Uji kandidat lokasi

![Bumi Surabaya City Resort](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/04-osint-geolocation/06-bumi-surabaya.png)

Kandidat pertama adalah **Bumi Surabaya City Resort**. Setelah ditelusuri, tidak ada
petunjuk di sana. Saya lalu mencoba sekitar 20 hotel di sekitar Wyndham dan tetap
tidak menemukan apa pun.

### 6. Ubah asumsi

![Petunjuk tambahan](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/04-osint-geolocation/07-hints.png)

![Peta area](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/04-osint-geolocation/08-map.png)

Petunjuk dari grup mengarahkan untuk memeriksa ulasan. Asumsi "lokasinya hotel"
ternyata menutup opsi lain. Setelah mengganti pendekatan menjadi "bangunan apa pun
di sekitar titik itu", saya memeriksa tempat-tempat di peta satu per satu.

### 7. Temukan base64 di ulasan

Di salah satu tempat, yaitu **Sate Inggil**, tidak ada kata "inkubasi" pada ulasan.
Namun saat urutan ulasan diubah ke **Newest**, muncul string:

```text
aHR0cHM6Ly9wYXN0ZWJpbi5jb20vWjFoYkhRcHk=
```

String tersebut adalah Base64. Setelah di-decode dengan CyberChef, hasilnya:

```text
https://pastebin.com/Z1hbHQpy
```

### 8. Flag

![Pastebin](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/04-osint-geolocation/09-pastebin-redacted.png)

Pastebin berisi flag. Flag disensor pada screenshot ini.

## Pelajaran

- **Jangan terpaku pada satu asumsi.** Selama lokasi dianggap "pasti hotel",
  pencarian mandek. Mengganti asumsi membuka jalan.
- **Ulasan dan konten buatan pengguna** bisa jadi tempat menyembunyikan petunjuk.
  Urutkan ulasan (Newest/Oldest) untuk memastikan tidak ada yang terlewat.
- **Kenali encoding umum.** Base64 dengan padding `=` adalah pola yang sering
  muncul di challenge OSINT.
