# Maintainer: Adrian <adrian@mxlinux.org>
pkgname=mx-conky-data
pkgver=${PKGVER:-20251102}
pkgrel=1
pkgdesc="Conky themes and startup helper used by MX Conky"
arch=('any')
url="https://github.com/MX-Linux/mx-conky-data"
license=('LGPL3')
depends=('conky')
makedepends=()
source=()
sha256sums=()

build() {
    : # No build step needed; this is a data package
}

package() {
    cd "${startdir}"

    # Install data and scripts
    install -dm755 "${pkgdir}/usr/share/mx-conky-data"
    install -Dm755 bin/conky-startup.sh "${pkgdir}/usr/share/mx-conky-data/conky-startup.sh"

    if [ -d themes ]; then
        cp -r themes "${pkgdir}/usr/share/mx-conky-data/"
    fi

    # Documentation
    install -dm755 "${pkgdir}/usr/share/doc/mx-conky-data"
    install -Dm644 README.md "${pkgdir}/usr/share/doc/mx-conky-data/README.md"
    install -Dm644 README.txt "${pkgdir}/usr/share/doc/mx-conky-data/README.txt"

    # License
    install -dm755 "${pkgdir}/usr/share/licenses/${pkgname}"
    install -Dm644 debian/copyright "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
