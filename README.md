# cordial-repo

Repository `pacman` custom untuk Arch Linux yang berisi paket **`cordial-bin`** (rilis stable dari [luohoa97/cordial](https://github.com/luohoa97/cordial), runtime Roblox open source untuk Linux).

Paket ini mengemas ulang `.pkg.tar.zst` resmi dari halaman rilis upstream, tanpa kompilasi ulang. PKGBUILD-nya berdasarkan `cordial-bin` milik upstream.

> Repo ini tidak resmi dan tidak berafiliasi dengan Cordial maupun Roblox. Repo ini **tidak** menyertakan file Roblox; Cordial mengunduhnya sendiri saat pertama kali dibuka.
>
> Upstream memperingatkan bahwa Roblox bisa memblokir akun yang memakai client pihak ketiga. Jangan pakai akun yang penting buat kamu.

## Install

Taruh di bagian bawah `/etc/pacman.conf`:

```ini
[cordial-repo]
SigLevel = Optional TrustAll
Server = https://github.com/adttsonaisse/cordial-repo/releases/download/repo
```

`SigLevel = Optional TrustAll` diperlukan karena database dan paket di repo ini tidak ditandatangani dengan kunci PGP.

Lalu:

```bash
sudo pacman -Syu cordial-bin
cordial
```

Hanya tersedia untuk `x86_64`. Paket ini bentrok dengan `cordial` dan `cordial-git` dari AUR, jadi pilih salah satu.

## Update

GitHub Actions mengecek rilis stable baru setiap 4 jam (bisa juga manual lewat **Actions -> Build & publish cordial-repo -> Run workflow**), lalu memperbarui `PKGBUILD`, membangun paket dan database, dan mengunggahnya ke tag tetap `repo`. Di sistem kamu cukup:

```bash
sudo pacman -Syu
```

## Build lokal

```bash
makepkg -si
```

## Lisensi

Cordial dilisensikan GPL-3.0-or-later beserta komponen pihak ketiganya; teks lisensinya terpasang di `/usr/share/licenses/cordial-bin`. Kode sumbernya ada di [repo upstream](https://github.com/luohoa97/cordial).
