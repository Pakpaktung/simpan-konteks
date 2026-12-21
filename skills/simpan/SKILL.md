---
name: simpan
description: Ritual tutup sesi. Menulis konteks pekerjaan ke berkas di dalam repo, lalu commit dan push, supaya sesi berikutnya bisa melanjutkan dari perangkat atau agent mana pun. Pakai hanya saat pengguna memintanya, misalnya "/simpan", "simpan sesi ini", atau "saya mau pindah komputer".
---

# Simpan

Tujuannya satu: **apa yang baru saja dikerjakan dan diputuskan harus terbaca
oleh sesi berikutnya, di perangkat dan agent mana pun.** Riwayat percakapan
tidak ikut pindah. Hanya berkas di dalam repo yang ikut.

Pengguna boleh menyertakan catatan singkat tentang sesi ini. Kalau ada,
masukkan ke catatan sesi.

Kalau folder ini belum menjadi repo git, berhenti dan sarankan skill
`proyek-baru` lebih dulu.

## 1. Perbarui berkas konteks

Berkas konteks adalah `AGENTS.md` atau `CLAUDE.md` di akar repo. Kalau dua-duanya
ada, sunting yang berisi pengetahuan, bukan yang hanya menunjuk ke berkas lain.

Tambahkan **hanya** hal yang perlu diingat lama:

- keputusan atau konvensi baru, berikut alasannya;
- jebakan yang baru ketahuan;
- perintah menjalankan, menguji, atau memasang yang berubah.

Betulkan juga bagian yang sudah tidak benar. Jangan mencatat hal yang sudah
terbaca dari kode atau riwayat git. Kalau tidak ada yang perlu ditambah, lewati
dan katakan begitu.

## 2. Tulis catatan sesi

Buat berkas baru `catatan/<YYYY-MM-DD>-<JJMM>-<judul-pendek>.md`. Satu berkas
per sesi, supaya dua perangkat yang bekerja pada hari yang sama tidak bentrok.
Ambil tanggal dan jam dari sistem, jangan ditebak.

Ringkas, sekitar sepuluh baris:

```markdown
# <judul singkat>

**Dikerjakan:** apa yang berubah, di berkas mana.
**Diputuskan:** pilihan yang diambil dan alasannya.
**Sudah diuji:** apa yang benar-benar dijalankan dan hasilnya.
**Belum selesai:** yang masih menggantung, beserta langkah berikutnya.
```

**Belum selesai** adalah bagian terpenting, karena dari situ sesi berikutnya
mulai. Tulis untuk pembaca yang tidak tahu apa-apa tentang percakapan ini. Kalau
ada yang gagal atau belum diuji, tulis apa adanya.

Jangan menulis sandi, token, atau data pribadi orang lain ke dalam catatan.

## 3. Commit dan push

1. Jalankan `git status` dan tunjukkan hasilnya.
2. Periksa berkas yang akan ikut. Kalau ada yang tampak seperti rahasia (`.env`,
   kunci, token, kredensial) atau database, jangan di-commit. Tanyakan dulu.
   Kalau ada perubahan yang bukan dari sesi ini, sebutkan ke pengguna dan
   tanyakan apakah ikut disimpan.
3. Commit dengan pesan singkat dalam bahasa yang dipakai proyek.
4. `git pull --no-rebase`, karena perangkat lain mungkin sudah mendorong lebih
   dulu. Kalau ada konflik, gabungkan kedua sisinya. Kalau tidak jelas mana yang
   benar, tanyakan.
5. `git push`.

**Jangan pernah `git push --force`.** Yang tertimpa adalah pekerjaan dari
perangkat lain.

Kalau belum ada remote, commit tetap dibuat dan langkah 4 dan 5 dilewati.
Katakan dengan jelas bahwa pekerjaan ini baru ada di perangkat ini.

## 4. Laporkan

Satu ringkasan pendek: apa yang tersimpan, apakah push berhasil, dan langkah
berikutnya saat pekerjaan dilanjutkan.
