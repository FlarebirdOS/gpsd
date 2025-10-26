pkgname=gpsd
pkgver=3.26.1
pkgrel=1
pkgdesc="GPS daemon and library to support USB/serial GPS devices"
arch=('x86_64')
url="https://gpsd.gitlab.io/gpsd/"
license=('BSD-2-Clause')
depends=(
    'bluez'
    'dbus'
    'gcc-libs'
    'glibc'
    'libusb'
    'pps-tools'
    'python'
)
makedepends=(
    'asciidoctor'
    'docbook-xsl'
    'gtk3'
    'python-cairo'
    'python-matplotlib'
    'python-pygobject3'
    'python-pyserial'
    'python-scons'
    'python-setuptools'
    'qt6-qtbase'
)
backup=(etc/default/gpsd)
source=(https://download-mirror.savannah.gnu.org/releases/gpsd/${pkgname}-${pkgver}.tar.gz
    gpsd.conf
    fix-group.patch)
sha256sums=(dc7e465968c1540e61bc57c7586d6a57a0047212a014efdad348f907bc2e0990
    dcfa71c4c730b486269995468bdcfa8e96bf3c282db1dadea9384d32015d277f
    4bf6111d916e541dcf07de4a9a7fccad4a861bc8c69b26039fb8854d63d62561)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -p1 < ${srcdir}/fix-group.patch

    sed -i 's|ret.tv_sec = d.toTime_t();|ret.tv_sec = d.toSecsSinceEpoch();|g' libgps/gpsutils.c
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        prefix=/usr
        libdir=/usr/lib64
        systemd=yes
        gpsd_group=uucp
        python_libdir=$(python3 -c "from sysconfig import get_path; print(get_path('platlib'))")
        qt_versioned=6
    )

    export LINKFLAGS="${LDFLAGS}"

    export CC="${CHOST}-gcc"
    export CXX="${CHOST}-g++"

    scons "${configure_args[@]}"

    scons build
}

package() {
    cd ${pkgname}-${pkgver}

    export DESTDIR=${pkgdir}
    scons install

    install -Dm755 gpsinit -t ${pkgdir}/usr/bin

    install -Dm644 ${srcdir}/gpsd.conf ${pkgdir}/etc/default/gpsd

    install -Dm644 ${pkgname}-${pkgver}/gpsd.rules ${pkgdir}/usr/lib/udev/rules.d/25-gpsd-usb.rules

    install -Dm755 gpsd.hotplug -t ${pkgdir}/usr/lib/udev/

    sed -e 's|/local||' -i packaging/X11/*.desktop
    install -Dm644 packaging/X11/*.desktop -t ${pkgdir}/usr/share/applications/

    install -Dm644 ${pkgname}-${pkgver}/systemd/{gpsd.service,gpsd.socket,gpsdctl@.service} -t ${pkgdir}/usr/lib/systemd/system/
}
