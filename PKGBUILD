pkgname=cracklib
pkgver=2.10.3
pkgrel=1
pkgdesc="Password Checking Library"
arch=('x86_64')
url="https://github.com/cracklib/cracklib"
license=('GPL-2.0-or-later')
depends=(
    'glibc'
    'python'
    'zlib'
)
source=(https://github.com/cracklib/cracklib/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.xz
    https://github.com/cracklib/cracklib/releases/download/v${pkgver}/${pkgname}-words-${pkgver}.xz
    cracklib.default.zh_CN.po)
sha256sums=(1d1b83676b5673051b9373e1ca0db81c1fa88faf9a195a3c1af984fd9c250d66
    b3d1e0e0ae9bc7ffed65c0042d7c68bdb903368aa6b918f94572453c6ea874dc
    a976bdb6884fa50244373624f89a143275eac4bf3183e044a9b83521ae3d6c9b)

prepare() {
    cd ${pkgname}-${pkgver}

    install -p -m 644 ${srcdir}/cracklib.default.zh_CN.po po/zh_CN.po

    autoreconf -fiv
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --with-default-dict=/usr/share/cracklib/pw_dict
        ${configure_options}
    )

    CPPFLAGS+=' -I /usr/include/python3.13' ./configure ${configure_args[@]}

    make -C po update-gmo
    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    install -vdm755 ${pkgdir}/usr/share/dict
    xzcat ${srcdir}/${pkgname}-words-${pkgver}.xz > ${pkgdir}/usr/share/dict/cracklib-words

    ln -v -sf cracklib-words ${pkgdir}/usr/share/dict/words

    ln -sf /usr/share/cracklib/cracklib-small ${pkgdir}/usr/share/dict/cracklib-small
    sh ./util/cracklib-format dicts/cracklib-small \
        | sh ./util/cracklib-packer ${pkgdir}/usr/share/cracklib/pw_dict
}
