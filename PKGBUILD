pkgname=libpfm
pkgver=4.13.0+r83+g91970fe
pkgrel=1
pkgdesc="Library to encode performance events for use by perf tool"
arch=('x86_64')
url="https://perfmon2.sourceforge.net"
license=('MIT')
depends=('glibc')
makedepends=('git')
source=(git+https://git.code.sf.net/p/perfmon2/libpfm4#commit=91970fe6eb4e80b63f77fb54a9592e28a207050c)
sha256sums=(ca869a4aaa4753e8b31a5612b4a81e69fcf18b52f5e1782a8d1dda530e1a3725)

pkgver() {
    cd libpfm4

    git describe --tags | sed 's/^v//;s/[^-]*-g/r&/;s/-/+/g'
}


build() {
    cd libpfm4

    make CC="${CHOST}-gcc" PREFIX=/usr LIBDIR=/usr/lib64
}

package() {
    cd libpfm4

    make DESTDIR=${pkgdir} PREFIX=/usr LIBDIR=/usr/lib64 install
}
