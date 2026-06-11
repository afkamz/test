# 🎬 Narasi Video: Manajemen Paket Linux (APT & DPKG)

**Durasi target: 5 menit**

---

## 🟦 BLOK 1 — Intro (±30 detik)

> "Halo semuanya, di video kali ini kita akan belajar bagaimana cara mengelola paket atau software di sistem operasi Linux, khususnya menggunakan dua tool utama yaitu **APT** dan **DPKG**.
>
> APT atau *Advanced Package Tool* digunakan untuk menginstall paket dari repositori online secara otomatis beserta dependensinya. Sedangkan DPKG bekerja di level lebih rendah — digunakan untuk menginstall file `.deb` secara manual yang sudah kita unduh sendiri.
>
> Langsung kita praktikkan."

---

## 🟦 BLOK 2 — Update & Upgrade (±30 detik)

```bash
sudo apt update
sudo apt upgrade
```

> "Langkah pertama sebelum menginstall apapun, selalu jalankan `apt update` untuk memperbarui daftar paket dari repositori. Ini bukan mengupgrade sistem, melainkan menyinkronkan informasi paket terbaru.
>
> Setelah itu jalankan `apt upgrade` untuk mengupgrade semua paket yang sudah terinstall ke versi terbaru. Ketika muncul konfirmasi, ketik **Y** lalu Enter."

---

## 🟦 BLOK 3 — Search, Show, Install (±60 detik)

```bash
apt search vlc
apt show vlc
sudo apt install vlc
```

> "Sebelum menginstall, kita bisa mencari paket menggunakan `apt search` diikuti nama paket. Disini kita cari **vlc** — akan muncul daftar paket yang relevan beserta deskripsi singkatnya.
>
> Selanjutnya gunakan `apt show vlc` untuk melihat detail lebih lengkap — mulai dari versi, ukuran, dependensi, hingga deskripsi paket.
>
> Jika sudah yakin, install dengan `sudo apt install vlc`. APT akan otomatis mengunduh dan menginstall vlc beserta semua dependensinya."

---

## 🟦 BLOK 4 — Verifikasi Instalasi (±60 detik)

```bash
vlc --version
apt list --installed
dpkg -l | grep vlc
dpkg --get-selections | grep vlc
```

> "Untuk memastikan VLC berhasil terinstall, jalankan `vlc --version` — jika muncul informasi versi, berarti instalasi sukses.
>
> Kita juga bisa melihat semua paket yang terinstall menggunakan `apt list --installed`. Karena outputnya sangat panjang, biasanya kita kombinasikan dengan grep untuk filter paket tertentu.
>
> Dengan `dpkg -l | grep vlc`, kita bisa melihat status instalasi beserta versi paket secara lebih detail. Huruf **ii** di awal baris menandakan paket berhasil terinstall.
>
> Alternatifnya, `dpkg --get-selections | grep vlc` menampilkan status paket dalam format lebih ringkas — outputnya akan menunjukkan **install** jika paket aktif terpasang."

---

## 🟦 BLOK 5 — Remove via APT (±30 detik)

```bash
sudo apt remove vlc
```

> "Untuk menghapus paket yang sudah tidak diperlukan, gunakan `sudo apt remove` diikuti nama paket. Perintah ini menghapus paket namun **menyisakan file konfigurasi**. Jika ingin menghapus semuanya termasuk konfigurasi, bisa gunakan `apt purge` — tapi untuk sekarang kita gunakan remove saja."

---

## 🟦 BLOK 6 — Install .deb Manual via DPKG (±60 detik)

```bash
sudo dpkg -i discord.deb
sudo apt install -f
```

> "Sekarang kita beralih ke DPKG. Berbeda dengan APT, DPKG digunakan untuk menginstall file `.deb` yang sudah kita unduh secara manual — dalam hal ini file **discord.deb**.
>
> Jalankan `sudo dpkg -i discord.deb`. Proses instalasi akan berjalan, namun terkadang muncul error terkait **dependensi yang belum terpenuhi** — ini hal yang wajar saat menggunakan dpkg secara langsung.
>
> Untuk memperbaikinya, cukup jalankan `sudo apt install -f`. Perintah `-f` atau *fix broken* akan otomatis mengunduh dan melengkapi semua dependensi yang kurang. Setelah selesai, Discord sudah berhasil terinstall."

---

## 🟦 BLOK 7 — Remove via DPKG & Penutup (±30 detik)

```bash
sudo dpkg -r discord
```

> "Terakhir, untuk menghapus paket yang diinstall via DPKG, gunakan `sudo dpkg -r` diikuti nama paket — tanpa ekstensi `.deb`. Perlu diingat, `dpkg -r` hanya menghapus paket tanpa memeriksa dependensi, jadi pastikan tidak ada paket lain yang bergantung padanya.
>
> Oke, itu dia cara manajemen paket di Linux menggunakan APT dan DPKG. Intinya — gunakan **APT** untuk paket dari repositori karena lebih mudah dan otomatis, dan gunakan **DPKG** ketika kamu punya file `.deb` sendiri. Sampai jumpa di video berikutnya!"

---

> 💡 **Tips saat rekam:** Untuk blok 6, jika `dpkg -i` tidak memunculkan error dependency, tetap jalankan `apt install -f` dan jelaskan bahwa perintah ini memastikan semua dependensi lengkap — tidak ada salahnya dijalankan.