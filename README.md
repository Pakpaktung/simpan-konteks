# Simpan Konteks

Dua skill untuk Claude Code dan agent lain, supaya setiap sesi baru langsung
paham pekerjaan sebelumnya, walau dibuka dari komputer yang berbeda.

| Skill | Kapan dipakai | Yang dikerjakan |
|---|---|---|
| `/proyek-baru` | Sekali untuk tiap proyek | Memeriksa rahasia, membuat repo git privat, menulis `AGENTS.md` dan `CLAUDE.md` dari isi proyek |
| `/simpan` | Setiap selesai bekerja atau mau pindah komputer | Mencatat yang dikerjakan, diputuskan, dan belum selesai, lalu commit dan push |

## Kenapa perlu

Riwayat percakapan dengan agent tersimpan di satu komputer dan tidak ikut
berpindah. Kedua skill ini menyimpan konteksnya sebagai berkas di dalam repo
proyek. Komputer lain, atau agent lain, cukup mengambil repo itu untuk
melanjutkan.

```
Komputer A                    Repo privat                  Komputer B
kerja, lalu /simpan   ----->  kode + AGENTS.md    ----->  git pull, lalu lanjut
                              + catatan/
```

## Yang diperlukan

- [Git](https://git-scm.com)
- Akun GitHub, atau tempat repo git lainnya
- [GitHub CLI](https://cli.github.com) (`gh`), tidak wajib tetapi memudahkan

## Memasang

**Pasang di setiap komputer**, lalu tutup dan buka lagi agentnya.

Claude Code di macOS, Linux, atau Git Bash:

```
git clone https://github.com/Pakpaktung/simpan-konteks.git
mkdir -p ~/.claude/skills
cp -r simpan-konteks/skills/* ~/.claude/skills/
```

Claude Code di Windows (PowerShell):

```powershell
git clone https://github.com/Pakpaktung/simpan-konteks.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force simpan-konteks\skills\* "$HOME\.claude\skills\"
```

Agent lain: salin kedua folder di `skills/` ke folder skill milik agent itu.
Kalau agent Anda belum mendukung skill, minta ia membaca berkas `SKILL.md` yang
sesuai dan mengikutinya.

## Memakai

**Pertama kali.** Buka agent dari dalam folder proyek, lalu ketik:

```
/proyek-baru
```

**Setiap selesai bekerja:**

```
/simpan
```

**Di komputer kedua:**

```
git clone <alamat-repo-proyek>
```

Buka agent dari dalam folder itu. `AGENTS.md` sudah memintanya menjalankan
`git pull` dan membaca catatan terbaru. Kalau ingin memastikan, ketik "lanjutkan
pekerjaan terakhir".

Agent yang tidak mengenal perintah garis miring bisa diminta dengan kalimat
biasa, misalnya "jalankan skill simpan".

## Hasilnya di proyek Anda

```
proyek-anda/
├── AGENTS.md      pengetahuan jangka panjang: cara kerja, keputusan, jebakan
├── CLAUDE.md      penunjuk ke AGENTS.md untuk Claude Code
├── catatan/       satu berkas per sesi
└── ...            kode Anda
```

## Keamanan

- Repo proyek dibuat **privat**. Catatan sesi ikut tersimpan di sana, jadi
  berhati-hatilah kalau mengubahnya menjadi publik.
- `/proyek-baru` mencari sandi, kunci, dan database sebelum ada yang dikirim.
  Pencarian ini bisa meleset, jadi tetap baca daftar berkasnya sebelum menyetujui.
- `.env` dan database tidak ikut berpindah. Pindahkan sendiri lewat jalur yang
  aman.

## Lisensi

[MIT](LICENSE). Silakan dipakai, diubah, dan dibagikan.
