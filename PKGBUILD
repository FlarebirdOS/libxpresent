pkgname=libxpresent
pkgver=1.0.2
pkgrel=2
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
sha256sums=(4e5b21b4812206a4b223013606ae31170502c1043038777a1ef8f70c09d37602)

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

