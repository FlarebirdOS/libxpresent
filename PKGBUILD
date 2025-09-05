pkgname=libxpresent
pkgver=1.0.1
pkgrel=1
pkgdesc="X Present Extension library"
arch=('x86_64')
url="https://gitlab.freedesktop.org/xorg/lib/libxpresent"
license=('MIT')
depends=(
    'glibc'
    'libx11'
    'libxext'
    'libxfixes'
    'libxrandr'
    'xorgproto'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/lib/libXpresent-${pkgver}.tar.xz)
sha256sums=(b964df9e5a066daa5e08d2dc82692c57ca27d00b8cc257e8e960c9f1cf26231b)

build() {
    cd libXpresent-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        --docdir=/usr/share/doc/libXpresent-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd libXpresent-${pkgver}

    make DESTDIR=${pkgdir} install
}

