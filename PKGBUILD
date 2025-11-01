pkgname=perl-io-string
pkgver=1.08
pkgrel=1
pkgdesc="IO::File interface for in-core strings"
arch=('x86_64')
url="https://search.cpan.org/dist/IO-String"
license=('GPL-1.0-or-later OR Artistic-1.0-Perl')
depends=('perl')
options=('!emptydirs')
source=(https://www.cpan.org/authors/id/G/GA/GAAS/IO-String-${pkgver}.tar.gz)
sha256sums=(2a3f4ad8442d9070780e58ef43722d19d1ee21a803bf7c8206877a10482de5a0)

build() {
    cd IO-String-${pkgver}

    PERL_MM_USE_DEFAULT=1 perl Makefile.PL

    make
}

package() {
    cd IO-String-${pkgver}

    make DESTDIR=${pkgdir} install
}
