# 3. investigation — Analisis Email dan Malware

| | |
|---|---|
| **Kategori** | Digital forensics / incident investigation |
| **Berkas** | Arsip email dan file pendukung |
| **Tools** | netcat (WSL), file metadata |
| **Status** | Lima pertanyaan terjawab |

## Ringkasan

Skenario ini meniru investigasi awal insiden phishing. Tersedia kumpulan email dan
file forensik. Tujuannya mengidentifikasi korban, pelaku, vektor serangan, dan
artefak malware yang dipakai.

> Catatan: write-up ini memuat lima pertanyaan yang berhasil dijawab dan
> didokumentasikan. Pertanyaan lanjutan tidak diklaim selesai.

## Langkah

### 1. Ambil daftar pertanyaan

![Daftar pertanyaan investigation](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/03-investigation/01-questions.png)

Service `netcat` memberi lima pertanyaan: alamat korban, alamat pelaku, link yang
dikirim, nama malware, dan SHA-256 malware.

### 2. Telusuri arsip email

![Daftar email](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/03-investigation/02-email-list.png)

Arsip berisi beberapa email. Dua di antaranya bertema klarifikasi dan digital
forensics. Dari header terlihat arah komunikasi:

| Peran | Alamat |
|---|---|
| Korban | `atwoakira@gmail.com` |
| Pelaku | `hengker.poros.pembaik@proton.me` |

Pengirim adalah pelaku, penerima adalah korban. Ini langsung menjawab pertanyaan
nomor 1 dan 2.

### 3. Ekstrak URL berbahaya

![Isi email](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/03-investigation/03-email-body.png)

Di bagian bawah body email terdapat satu URL. URL inilah jawaban pertanyaan ketiga:
`https://filebin.net/hab2zpadaue5j3q2`.

### 4. Identifikasi malware

![Daftar file](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/03-investigation/04-file-listing.png)

Pertanyaan keempat meminta nama malware. Karena malware biasanya masuk lewat file
yang diunduh korban, saya periksa folder Downloads. Di sana ada satu file
executable yang menonjol: `basiate.exe`.

### 5. Ambil SHA-256

![Metadata file](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/03-investigation/05-metadata.png)

Pertanyaan kelima meminta hash executable. Nilainya dibaca dari bagian metadata
file `basiate.exe`:

```text
288ad37531d62180ac134edd3f247973aa776ff60f9c64cf5c52a6c58dfb315a
```

Hash ini yang dipakai untuk verifikasi apakah file sama dengan sampel malware lain.

## Pelajaran

- **Header email adalah bukti utama.** Arah pengirim–penerima menentukan siapa
  korban dan siapa pelaku sebelum isi pesan dianalisis.
- **Folder Downloads adalah lokasi pertama** untuk mencari dropper pada skenario
  phishing.
- Hash adalah identitas file. Nama file bisa diubah, hash tidak.
