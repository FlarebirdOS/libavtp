pkgname=libavtp
pkgver=0.2.0
pkgrel=1
pkgdesc="Open source implementation of Audio Video Transport Protocol"
arch=('x86_64')
url="https://github.com/Avnu/libavtp"
license=('BSD-3-Clause')
makedepends=(
    'cmocka'
    'meson'
)
source=(https://github.com/Avnu/libavtp/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(631f5e704a1b7c8f953ca017a382ad945e75c2952c81813ff355e9ab8071b70e)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}
