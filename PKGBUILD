pkgname=ruby-rake
pkgver=13.2.1
pkgrel=1
pkgdesc="Make-like build tool implemented in Ruby"
arch=('x86_64')
url="https://ruby.github.io/rake/"
license=('MIT')
depends=(
    'ruby'
)
makedepends=(
    'git'
)
options=('!emptydirs')
source=(git+https://github.com/ruby/rake#tag=v${pkgver})
sha256sums=(1917e21dd96097b910ec3ea8e69ee4c185c074c7f552785d205a5d906f61094a)

prepare() {
    cd ${pkgname#*-}

    # update gemspec/Gemfile to allow newer version of the dependencies
    sed --in-place --regexp-extended --expression 's|~>|>=|g' ${pkgname#*-}.gemspec
}

build() {
    cd ${pkgname#*-}

    local _gemdir=$(gem env gemdir)

    gem build --verbose ${pkgname#*-}.gemspec

    gem install \
        --local \
        --verbose \
        --ignore-dependencies \
        --no-user-install \
        --install-dir tmp_install${_gemdir} \
        --bindir tmp_install/usr/bin \
        ${pkgname#*-}-${pkgver}.gem

    # remove unreproducible files
    rm --force --recursive --verbose \
        tmp_install${_gemdir}/cache/ \
        tmp_install${_gemdir}/gems/${pkgname#*-}-${pkgver}/vendor/ \
        tmp_install${_gemdir}/doc/${pkgname#*-}-${pkgver}/ri/ext/

    find tmp_install${_gemdir}/gems/ \
        -type f \
        \( \
            -iname "*.o" -o \
            -iname "*.c" -o \
            -iname "*.so" -o \
            -iname "*.time" -o \
            -iname "gem.build_complete" -o \
            -iname "Makefile" \
        \) \
        -delete

    find tmp_install${_gemdir}/extensions/ \
        -type f \
        \( \
            -iname "mkmf.log" -o \
            -iname "gem_make.out" \
        \) \
        -delete
}

package() {
    cd ${pkgname#*-}

    cp --archive --verbose tmp_install/* ${pkgdir}

    install --verbose -D --mode=0644 *.rdoc --target-directory ${pkgdir}/usr/share/doc/${pkgname}
}
