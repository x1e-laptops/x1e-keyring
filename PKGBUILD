pkgname=x1e-keyring
pkgver=20250925
pkgrel=0
pkgdesc='X1E keyring'
arch=('any')
url='https://build.opensuse.org/projects/home:x1e-laptops/signing_keys'
license=('GPL')
install="${pkgname}.install"
source=('Makefile'
        'x1e.gpg'
        'x1e-revoked'
        'x1e-trusted')
makedepends=('cpio')
validpgpkeys=('9EBD06C3374528B1074139BB5576851D54AE92C9')
sha256sums=('ecd83d71b0b3b25ce6ce9627359f3bc4078a07e2a8d9d645a1221928c2a199c6'
            'd19a102fc968f958ee9723b930c8461e55ef216cf1f2262c746507d436b24c2d'
            'e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855'
            '31c9c3af57b538bca91fdf8149b683f4c819c0277de9eb45b995fe6a5b010492')

package() {
	cd "${srcdir}"
	make PREFIX=/usr DESTDIR=${pkgdir} install
}
