# 5. Sakura School Simulator — De-anonimisasi Persona

| | |
|---|---|
| **Kategori** | OSINT |
| **Berkas** | Link SVG publik |
| **Tools** | `wget`, `exiftool`, `gpg`, GitHub, Google, Etherscan |
| **Status** | Selesai |

## Ringkasan

Challenge OSINT bertingkat: dari satu file gambar, peserta diminta mengidentifikasi
seorang persona, email, nama asli, wallet cryptocurrency, dan aktivitas transaksinya.
Semua petunjuk tersedia di artefak publik yang ditinggalkan persona tersebut.

## Langkah

### a. Metadata file

#### 1. Unduh file

![Instruksi challenge](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/05-osint-sakura/01-instructions.png)

File diunduh dari URL GitHub yang diberikan:

```bash
wget https://raw.githubusercontent.com/OsintDojo/public/3f178408909bc1aae7ea2f51126984a8813b0901/sakurapwnedletter.svg
```

#### 2. Baca metadata

![Hasil exiftool](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/05-osint-sakura/02-exiftool.png)

```bash
exiftool sakurapwnedletter.svg
```

Field `Export-filename` biasanya menyimpan nama author. Nilai inilah yang menjadi
petunjuk pertama.

### b. Identitas attacker

![Pertanyaan identitas](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/05-osint-sakura/03-questions.png)

Target berikutnya: email dan nama lengkap attacker.

#### 3. Cari akun GitHub

![Pencarian GitHub](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/05-osint-sakura/04-github-search.png)

![Profil GitHub](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/05-osint-sakura/05-github-profile.png)

Dari nama pada metadata, pencarian mengarah ke profil GitHub dengan nama **aiko**.
Profil berisi repository dan sebuah **PGP public key**.

#### 4. Impor public key

![PGP key](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/05-osint-sakura/06-gpg.png)

Public key disalin ke direktori kerja di WSL, lalu diimpor:

```bash
gpg --import aiko.asc
gpg --list-keys
```

Identitas pada key memuat alamat email:

```text
SakuraSnowAngel83@protonmail.com
```

#### 5. Temukan nama lengkap

![Hasil pencarian Twitter](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/05-osint-sakura/07-twitter.png)

Pencarian nama akun di Google memunculkan akun Twitter terkait. Dari sana diperoleh
nama lengkap: **Aiko Abe**.

### c. Cryptocurrency

![Pertanyaan wallet](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/05-osint-sakura/08-wallet-questions.png)

Empat pertanyaan tersisa: jenis cryptocurrency, alamat wallet, mining pool, dan
mata uang lain yang ditukar.

#### 6. Identifikasi jenis wallet

![Repository](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/05-osint-sakura/09-github-repo.png)

Salah satu repository menyebut **Ethereum**. Ini menjawab pertanyaan pertama.

#### 7. Lacak alamat wallet

![Commit history](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/05-osint-sakura/10-commit.png)

Format wallet yang muncul hanya potongan: `stratum://ethwallet.workerid:password@miningpool:port`.
Karena itu saya periksa riwayat commit repository. Di sana terdapat alamat lengkap:

```text
0xa102397dbeeBeFD8cD2F73A89122fCdB53abB6ef
```

#### 8. Cek transaksi di Etherscan

![Etherscan](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/05-osint-sakura/11-etherscan.png)

Alamat tersebut dibuka di Etherscan untuk melihat riwayat transaksi.

![Riwayat transaksi](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/05-osint-sakura/12-transactions.png)

Dari riwayat terlihat pembayaran masuk dari **ethermine**, yang menjawab pertanyaan
mining pool. Selain itu muncul transaksi dengan **Tether (USDT)**, stablecoin yang
dipakai untuk pertukaran.

| Pertanyaan | Jawaban |
|---|---|
| Cryptocurrency wallet | Ethereum |
| Alamat wallet | `0xa102397dbeeBeFD8cD2F73A89122fCdB53abB6ef` |
| Mining pool | ethermine |
| Mata uang lain | Tether (USDT) |

#### 9. Handle Twitter saat ini

![Handle Twitter](https://raw.githubusercontent.com/bilhaqschrodinger/ctf-writeups/main/assets/05-osint-sakura/13-twitter-handle.png)

Handle terbaru yang ditemukan: **SakuraLoverAiko**.

## Pelajaran

- **Metadata adalah titik awal, bukan akhir.** Satu field `Export-filename` cukup
  untuk membuka seluruh rantai identitas.
- **PGP key adalah sumber identitas yang kuat.** Email di dalam key lebih dapat
  dipercaya daripada tebakan dari username.
- **Riwayat commit menyimpan data yang sudah "dihapus".** Nilai yang tidak terlihat
  di file saat ini bisa tetap ada di commit lama.
- **Blockchain bersifat publik.** Alamat wallet menghubungkan aktivitas mining dan
  pertukaran tanpa perlu akses internal.
