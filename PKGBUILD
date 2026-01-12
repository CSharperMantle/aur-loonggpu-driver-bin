# Maintainer: csmantle <aur at csmantle dot top>
# shellcheck shell=bash
# shellcheck disable=SC2034,SC2154,SC2164

_pkgname=loonggpu-driver
pkgname="${_pkgname}-bin"
_origver='1.0.2-lnd25.1~rc1.7'
_pkgver="$(printf '%s' "${_origver}" | tr -- '-~' '_.')"
pkgver="$_pkgver"
pkgrel=1
pkgdesc='Meta package for LoongGPU drivers'
url="https://pkg.loongnix.cn/"
arch=('loong64')
license=('LicenseRef-Proprietary')
depends=(
    "loonggpu-kernel-dkms-bin=${pkgver}"
    "firmware-loongson-graphics-bin=${pkgver}"
    "libldrm-bin=${pkgver}"
    "libloong-gpucomp-bin=${pkgver}"
    "loonggl-bin=${pkgver}"
    "xserver-xorg-video-loonggpu-bin=${pkgver}"
)
provides=("$_pkgname")
conflicts=("$_pkgname")
source=()
sha256sums=()

package() {
    return 0
}
