# Study Jam 2 — Cylab Academy

| | |
|---|---|
| **Event** | Google Developer Groups × Study Jam 2 — Universitas Brawijaya |
| **Platform** | [CyLab Academy](https://learn.cylabacademy.org/library?page=2&category=1) |
| **Kategori** | Web Exploitation |
| **Challenge** | 15 (semua selesai) |
| **Penyusun** | Bilhaq Zouvary Brahmantya Jatmiko |

## Tentang

Ini catatan pengerjaan problem set web exploitation di CyLab Academy. Soalnya
sebagian besar hasil adaptasi picoCTF, jadi banyak yang kelihatan sederhana — dan
memang sederhana. Yang bikin belajar justru karena semuanya harus dicoba sendiri:
cek source, ubah request, baca cookie, sampai salah dan ulang lagi.

Semua 15 challenge berhasil diselesaikan. Screenshot di setiap halaman diambil
saat mengerjakan, jadi masih ada error dan percobaan yang gagal.

## Daftar challenge

| # | Challenge | Konsep | Level |
|---|---|---|---|
| 1 | [Old Sessions](writeups/01-old-sessions.md) | Session hijacking lewat cookie | Easy |
| 2 | [Crack the Gate 1](writeups/02-crack-the-gate.md) | Custom header + ROT13 | Easy |
| 3 | [SSTI1](writeups/03-ssti1.md) | Server-Side Template Injection | Easy |
| 4 | [head-dump](writeups/04-head-dump.md) | Heap snapshot exposure | Easy |
| 5 | [n0s4n1ty 1](writeups/05-nosanity.md) | Arbitrary file upload → RCE → privesc | Easy |
| 6 | [Cookie Monster Secret Recipe](writeups/06-cookie-monster.md) | Base64 di cookie | Easy |
| 7 | [WebDecode](writeups/07-webdecode.md) | HTML attribute tersembunyi | Easy |
| 8 | [Unminify](writeups/08-unminify.md) | Source code terminifikasi | Easy |
| 9 | [IntroToBurp](writeups/09-intro-to-burp.md) | OTP bypass lewat Burp | Easy |
| 10 | [BookMarklet](writeups/10-bookmarklet.md) | Menjalankan JavaScript di console | Easy |
| 11 | [Local Authority](writeups/11-local-authority.md) | Client-side authentication | Easy |
| 12 | [Inspect HTML](writeups/12-inspect-html.md) | Flag di komentar HTML | Easy |
| 13 | [where are the robots](writeups/13-robots.md) | robots.txt | Easy |
| 14 | [dont-use-client-side](writeups/14-client-side.md) | Validasi password di frontend | Easy |
| 15 | [Cookies](writeups/15-cookies.md) | Enumerasi nilai cookie | Easy |

## Tools

| Tool | Dipakai untuk |
|---|---|
| Chrome DevTools | Inspect element, source, cookie, console |
| Burp Suite | Intercept dan ubah request |
| CyberChef | Decode Base64 dan ROT13 |
| WSL + `curl`/`wget` | Akses endpoint dan unduh file |
| `grep` | Cari string di file besar |
| `exiftool` | (tidak terpakai di set ini, tapi ada di catatan awal) |

## Catatan redaksi

- Flag disensor pada screenshot dan tidak ditulis sebagai teks.
- Nilai turunan flag (Base64, potongan substring) tetap ditampilkan karena
  merupakan bagian dari teknik, bukan jawaban jadi.
- Semua langkah ditulis ulang dari laporan pribadi; tidak ada langkah yang
  ditambahkan setelah kejadian.

## Struktur

```text
studyjam2-cylab/
├── README.md
├── writeups/
│   ├── 01-old-sessions.md
│   ├── ...
│   └── 15-cookies.md
└── assets/
    ├── 01-old-sessions/
    ├── ...
    └── 15-cookies/
```

---

<div align="center">
<sub><a href="../README.md">← Kembali ke daftar event</a></sub>
</div>
