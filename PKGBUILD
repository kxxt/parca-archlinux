# Maintainer: Matthias Loibl <mail@matthiasloibl.com>
# Maintainer: Kemal Akkoyun <kakkoyun@gmail.com>
# Contributor: Levi Zim <i AT kxxt DOT dev>

# Feel free to send a PR to https://github.com/parca-dev/parca-archlinux

pkgname=parca
pkgver=0.25.0
pkgrel=1

pkgdesc='Continuous profiling for analysis of CPU, memory usage over time, and down to the line number.'
url='https://parca.dev'
arch=('x86_64')
license=('Apache-2.0')

makedepends=('go' 'git' 'nodejs' 'pnpm')

backup=('etc/parca/parca.yaml' 'etc/conf.d/parca')

source=("parca-v$pkgver.tar.gz::https://github.com/parca-dev/parca/archive/refs/tags/v${pkgver}.tar.gz"
        parca.service
        parca.sysusers
        parca.tmpfiles
        parca.conf)

sha256sums=('7c7ad9a3c41ad1c81d74f20e07b36703c458fff649fc1d0dfdae4b3f4cd1f56c'
            '973e5ba5af440f7bdb9e502da449b759d94612db166fcbef3d997f9c2388b552'
            '4e3462335427c83919a58c6060f194e4c45b76234b24f330a06b1ecf16789de0'
            '157a9848b6b6669a3911d20d780d4f5c1028290c69d37075a9bb8cb8e3d0b30d'
            'd917730e72fc1db483fc7a64e4ade9c4cebb91df9199b3981a3a107232602e23')

prepare() {
  cd "${pkgname}-${pkgver}"
  export GOPATH="${srcdir}"
  go mod download -modcacherw
}

build() {
  # make ui/build
  cd $srcdir/parca-$pkgver/ui
  pnpm install --frozen-lockfile --prefer-offline
  pnpm run build

  # make go/bin
  cd $srcdir/parca-$pkgver
  go build \
    -trimpath \
    -buildmode=pie \
    -mod=readonly \
    -modcacherw \
    -ldflags "-linkmode external" \
    ./cmd/parca
}

check() {
  cd $srcdir/parca-$pkgver
  go test -short ./...
}

package() {
  install -Dm644 parca.service "$pkgdir"/usr/lib/systemd/system/parca.service
  install -Dm644 parca.sysusers "$pkgdir"/usr/lib/sysusers.d/parca.conf
  install -Dm644 parca.tmpfiles "$pkgdir"/usr/lib/tmpfiles.d/parca.conf
  install -Dm644 parca.conf "${pkgdir}"/etc/conf.d/parca

  cd $srcdir/parca-$pkgver

  install -Dm755 -t "$pkgdir"/usr/bin parca
  install -Dm640 -t "$pkgdir"/etc/parca parca.yaml
}
