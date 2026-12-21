---
name: proyek-baru
description: Menyiapkan sebuah folder proyek supaya konteksnya selalu terbawa ke setiap sesi, perangkat, dan agent. Memeriksa rahasia, membuat repo git dengan remote privat, lalu menulis AGENTS.md dari pembacaan kode. Pakai hanya saat pengguna memintanya, misalnya "/proyek-baru" atau "siapkan proyek ini".
---

# Proyek baru

Siapkan folder yang sedang dibuka, baik yang masih kosong maupun yang sudah
berisi. Pengguna boleh menyebut nama repo. Kalau tidak, usulkan dari nama folder
(huruf kecil, spasi menjadi `-`) dan minta persetujuannya.

Kerjakan berurutan. Kalau ada langkah yang gagal, **berhenti dan laporkan**.
Kalau suatu langkah sudah pernah dilakukan, misalnya reponya sudah ada, periksa
hasilnya lalu lanjut. Jangan diulang atau ditimpa.

## 1. Cari rahasia lebih dulu

Sebelum `git init`, cari berkas yang tidak boleh keluar dari perangkat ini:

```
.env  .env.*  *.key  *.pem  *.pfx  *.p12  client_secret*.json
credentials*.json  token*.json  id_rsa  id_ed25519  *.db  *.sqlite*
```

Cari juga sandi atau token yang ditulis langsung di dalam kode, dan berkas berisi
data pribadi orang (daftar pegawai, nomor rekening, dan sejenisnya).

Tunjukkan daftarnya. Sebutkan nama berkasnya saja, jangan isinya. Jangan lanjut
sebelum jelas mana yang masuk `.gitignore`. Rahasia yang tertulis di dalam kode
harus dipindahkan dulu.

## 2. Siapkan repo lokal

- `git init -b main` kalau belum menjadi repo.
- Tulis `.gitignore` sesuai jenis proyek, ditambah `.env`, `.env.*`,
  `!.env.example`, berkas database, dan semua temuan langkah 1. Kalau sudah ada,
  tambahkan yang kurang saja.
- Kalau proyeknya besar (ribuan berkas atau ratusan MB), tanyakan bagian mana
  yang perlu disimpan.

Kalau ini sudah repo lama, periksa juga `git ls-files`. Rahasia yang sudah
pernah di-commit tetap ada di riwayat walau berkasnya dihapus. Laporkan, dan
sarankan rahasianya diganti.

## 3. Tulis berkas konteks

`AGENTS.md` dibaca banyak agent, sedangkan Claude Code membaca `CLAUDE.md`. Isinya
cukup ditulis di satu tempat:

- **Belum ada keduanya:** tulis `AGENTS.md`, lalu buat `CLAUDE.md` yang isinya
  satu baris: `@AGENTS.md`.
- **Sudah ada salah satu:** pertahankan isinya. Buat yang satunya sebagai
  penunjuk: `CLAUDE.md` berisi `@AGENTS.md`, atau `AGENTS.md` berisi "Baca
  `CLAUDE.md` di folder ini sebelum mulai bekerja."
- **Sudah ada keduanya:** jangan ditimpa. Tambahkan yang kurang saja.

Isinya harus berasal dari **membaca kode sungguhan**, bukan templat kosong:

- apa proyek ini, untuk siapa, dan masalah apa yang diselesaikan;
- perintah untuk menjalankan, membangun, dan menguji;
- bagian mana mengerjakan apa, dan keputusan yang tidak terbaca dari kode;
- konvensi: bahasa, gaya, penamaan;
- cara memasang ke server dan hal yang mudah merusak;
- jebakan yang pernah memakan waktu.

Jelaskan *kenapa*, bukan sekadar *apa*. Yang belum diketahui ditulis sebagai
belum diketahui, atau ditanyakan. Kalau foldernya masih kosong, tanyakan tujuan
proyeknya dan tulis seperlunya.

Di bagian atas berkas konteks, sertakan ini persis:

```markdown
## Mulai dan selesai bekerja

- **Mulai:** jalankan `git pull`, lalu baca dua atau tiga berkas terbaru di
  `catatan/`, terutama bagian "Belum selesai".
- **Selesai atau pindah perangkat:** saat pengguna memintanya, jalankan skill
  `simpan`. Kalau tidak tersedia, tulis catatan sesi ke `catatan/`, lalu commit
  dan push.
- Proyek ini mungkin dikerjakan dari beberapa perangkat. Jangan pernah
  `git push --force`.
```

Bagian inilah yang membuat sesi berikutnya paham konteks tanpa diminta.

## 4. Commit pertama

Pastikan `.gitignore` sudah benar, jalankan `git add -A`, tunjukkan `git status`,
dan minta pengguna memeriksanya sebelum commit. Sesudah commit, periksa
`git ls-files` sekali lagi untuk memastikan tidak ada rahasia yang ikut.

## 5. Hubungkan ke repo pusat

Repo pusat adalah penghubung antarperangkat. Kalau `origin` sudah ada, pakai itu.
Kalau belum, tanyakan mau disimpan di mana. Bawaannya GitHub, **privat**:

```
gh repo create <nama> --private --source=. --remote=origin --push
```

Tanpa `gh`, minta pengguna membuat repo privat kosong di situsnya, lalu:

```
git remote add origin <alamat-repo>
git push -u origin main
```

Jangan membuat repo publik kecuali pengguna memintanya dengan jelas. Catatan
sesi ikut tersimpan di repo ini, jadi repo publik berarti catatannya juga
terbaca semua orang.

## 6. Laporkan

Sebutkan apa yang dibuat, alamat reponya, berkas yang sengaja tidak ikut, dan
cara melanjutkan dari perangkat lain: `git clone <alamat-repo>`, lalu jalankan
agent dari dalam folder itu. Berkas yang tidak ikut, seperti `.env`, harus
dipindahkan sendiri lewat jalur yang aman.
