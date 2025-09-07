pkgname=xcb-util-wm
pkgver=0.4.2
pkgrel=1
pkgdesc="Utility libraries for XC Binding - client and window-manager helpers for ICCCM"
arch=('x86_64')
url="https://xcb.freedesktop.org"
license=('X11-distribute-modifications-variant')
depends=(
    'glibc'
    'libxcb'
)
makedepends=(
    'xorgproto'
    'xorg-util-macros'
)
source=(https://xcb.freedesktop.org/dist/${pkgname}-${pkgver}.tar.xz)
sha256sums=(62c34e21d06264687faea7edbf63632c9f04d55e72114aa4a57bb95e4f888a0b)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}

