# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
# Berdasarkan PKGBUILD cordial-bin resmi upstream (packaging/aur/cordial-bin) oleh:
#   taxin-404 <taxin404@duck.com>, LimesKey <arch@limeskey.com>, luohoa97
# Repack dari .pkg.tar.zst resmi di rilis upstream. Tidak build dari source.

pkgname=cordial-bin
pkgver=0.37.10
pkgrel=1
pkgdesc="Run Roblox's official Android build natively (downloaded on first run)"
arch=('x86_64')
url="https://github.com/luohoa97/cordial"
license=('GPL-3.0-or-later AND MIT AND Apache-2.0 AND 0BSD AND BSD-3-Clause')
depends=(
  # Linked: what readelf -d lists for the two main binaries.
  'cairo'
  'glib2'
  'glibc'
  'graphene'
  'gtk4'
  'libadwaita'
  'libgcc'
  'libsoup3'
  'libstdc++'
  'pango'
  'webkitgtk-6.0'
  # Found with dlopen or dlsym at run time, so namcap cannot see them.
  'fontconfig'
  'libglvnd'
  'libxkbcommon'
  'vulkan-icd-loader'
  'wayland'
  'zlib'
  # Owns the icon directories.
  'hicolor-icon-theme'
)
optdepends=(
  'alsa-lib: sound without a sound server'
  'android-tools: copy the Quest build off a headset for Play in VR'
  'bubblewrap: kernel sandbox for plugins'
  'deno: run plugins, which are all off until you allow one'
  'gamemode: performance CPU governor while playing'
  'libpipewire: sound through PipeWire'
  'libpulse: sound through PulseAudio'
  'libx11: X11 session support'
  'libxinerama: choose a monitor under X11'
  'mangohud: performance overlay'
  'openxr: Play in VR'
  'org.freedesktop.secrets: keep sign-ins in a keyring instead of a file'
  'vkbasalt: sharpening and anti-aliasing'
)
provides=("cordial=$pkgver")
conflicts=('cordial')
install="$pkgname.install"
# CI's makepkg already stripped the binaries.
options=('!strip' '!debug')
source=(
  "https://github.com/luohoa97/cordial/releases/download/v0.37.10/cordial-0.37.10-1-x86_64.pkg.tar.zst"
)
sha256sums=(
  '1ad685cfc1cfcb8971a721797334e67bc2d71c2063a34f5e55d7f5707575c0a1'
)

package() {
  # Only usr/: the artifact's own .PKGINFO, .MTREE and .INSTALL stay behind.
  cp -a "$srcdir/usr" "$pkgdir/"
  mv "$pkgdir/usr/share/licenses/cordial" "$pkgdir/usr/share/licenses/$pkgname"
}
