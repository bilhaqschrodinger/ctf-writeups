<div align="center">

# POROS CTF — Inkubasi Week 2

<sub><a href="../README.md">← Semua event</a></sub>

Write-up lima challenge: network forensics, incident investigation, dan OSINT.

[![Event](https://img.shields.io/badge/event-POROS%20CTF%20Inkubasi%20Week%202-D4AF37?style=for-the-badge&labelColor=0D1117)](#daftar-challenge)
[![Author](https://img.shields.io/badge/author-Bilhaq%20Zouvary%20Brahmantya%20Jatmiko-FFD700?style=for-the-badge&labelColor=0D1117)](https://github.com/bilhaqschrodinger)

</div>

---

## Tentang

Repositori ini berisi catatan penyelesaian challenge **POROS CTF Inkubasi Week 2**
(Maret 2026). Fokusnya bukan sekadar flag, tetapi alur berpikir: bagaimana bukti
dikumpulkan, divalidasi, lalu diubah menjadi jawaban.

Semua langkah ditulis ulang dari laporan pribadi dan screenshot asli saat
mengerjakan challenge.

## Daftar challenge

| # | Challenge | Kategori | Inti pengerjaan |
|---|---|---|---|
| 1 | [amankan dlu le](writeups/01-http-pcap.md) | Network forensics | Ekstraksi objek HTTP dari file PCAP |
| 2 | [PCAP Indah](writeups/02-pcap-login.md) | Network forensics | Credential hunting di HTTP stream |
| 3 | [investigation](writeups/03-investigation.md) | Digital forensics | Analisis email, URL, dan malware |
| 4 | [rating lapis kukus pahlawan](writeups/04-osint-geolocation.md) | OSINT | Geolokasi foto dan penelusuran petunjuk |
| 5 | [Sakura School Simulator](writeups/05-osint-sakura.md) | OSINT | De-anonimisasi persona dan crypto tracing |

## Tools yang dipakai

| Tool | Kegunaan |
|---|---|
| Wireshark | Inspeksi PCAP, filter HTTP, follow stream |
| `netcat` (WSL) | Menghubungi service challenge |
| `exiftool` | Membaca metadata file |
| `gpg` | Mengimpor public key dan membaca identitas |
| CyberChef | Decode Base64 |
| Etherscan | Menelusuri transaksi wallet |
| Google Maps / Street View | Verifikasi lokasi |
| GitHub search | Menemukan artefak publik persona |

## Catatan redaksi

- **Flag disensor.** Setiap flag yang muncul di screenshot ditutup, dan teks flag
  tidak ditulis di halaman challenge.
- Jawaban non-flag (nama malware, hash, alamat wallet, handle) tetap ditampilkan
  karena merupakan bagian dari proses analisis.
- Challenge 3 memuat lima pertanyaan yang berhasil dijawab dan didokumentasikan.
  Pertanyaan lanjutan tidak diklaim selesai.

## Struktur repositori

```text
poros-incubation-week2/
├── README.md
├── writeups/
│   ├── 01-http-pcap.md
│   ├── 02-pcap-login.md
│   ├── 03-investigation.md
│   ├── 04-osint-geolocation.md
│   └── 05-osint-sakura.md
└── assets/
    ├── 01-http-pcap/
    ├── 02-pcap-login/
    ├── 03-investigation/
    ├── 04-osint-geolocation/
    └── 05-osint-sakura/
```

---

<div align="center">
<sub>Ditulis oleh <a href="https://github.com/bilhaqschrodinger">Bilhaq Schrodinger</a> · Cyber Security Analyst</sub>
</div>
