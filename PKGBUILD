# Maintainer: Super Tecno Gym <banana@grrlz.net>
# Contributor: Sam Day <me@samcday.com>

pkgname="qrtr-git"
pkgdesc="Userspace reference for net/qrtr in the Linux kernel"
pkgver=1.2.r6.ga38e9af
pkgrel=1
arch=(aarch64 armv7h x86_64)
url="https://github.com/linux-msm/qrtr"
license=("BSD-3-Clause")
conflicts=("${pkgname%-git}")
groups=(qcom-icnss-wlan)
source=("git+https://gitea.classfun.cn:4443/mirrors/qrtr.git")
md5sums=("SKIP")
makedepends=(meson)

pkgver() {
	cd qrtr
	git describe --long --tags | sed 's/^[vV]//;s/\([^-]*-g\)/r\1/;s/-/./g'
}

build() {
        cd qrtr

        mkdir -p build
        meson setup build --prefix=/usr
        meson compile -C build
}

package() {
        cd qrtr

        meson install -C build --destdir "$pkgdir"
        install -Dm644 LICENSE "$pkgdir"/usr/share/licenses/$pkgname/COPYING
}
