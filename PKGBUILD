pkgname=python-mercurial
pkgver=7.1.1
pkgrel=2
pkgdesc="A scalable distributed SCM tool"
arch=('x86_64')
url="https://www.mercurial-scm.org"
license=('GPL-2.0-or-later')
depends=('python')
makedepends=(
    'python-build'
    'python-docutils'
    'python-installer'
    'python-roman'
    'python-setuptools-scm'
    'python-wheel'
)
backup=(etc/mercurial/hgrc)
source=(https://www.mercurial-scm.org/release/${pkgname#*-}-${pkgver}.tar.gz
    mercurial.profile)
sha256sums=(47cf66ba89c175536faf844c9b4cd962eb432afb516c073e51f436bf3f0bc148
    87427151713e689cd87dc50d50c048e0e58285815e4eb61962b50583532cbde5)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build -wn

    make -C contrib/chg
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl

    # Do not invoke install target because it invokes a soon to be deprecated
    # `setup.py install` and screws with shebang handling in PEP517 install above
    make DESTDIR=${pkgdir} PREFIX=/usr install-doc

    install -Dm644 contrib/zsh_completion ${pkgdir}/usr/share/zsh/site-functions/_hg
    install -Dm644 contrib/bash_completion ${pkgdir}/usr/share/bash-completion/completions/hg

    make -C contrib/chg DESTDIR=${pkgdir} PREFIX=/usr install

    install -Dm755 contrib/hg-ssh ${pkgdir}/usr/bin
    install -Dm755 contrib/hgk ${pkgdir}/usr/bin

    install -Dm644 -t ${pkgdir}/usr/share/emacs/site-lisp/ contrib/{mq.el,mercurial.el}

    install -Dm644 -t ${pkgdir}/usr/share/vim/vimfiles/syntax/ contrib/vim/HGAnnotate.vim

    # set some variables
    install -Dm644 ${srcdir}/mercurial.profile ${pkgdir}/etc/profile.d/mercurial.sh

    # FS#38825 - Add certs config to package
    cat <<-EOF | install -Dm755 /dev/stdin ${pkgdir}/etc/mercurial/hgrc
[web]
cacerts = /etc/pki/tls/certs/ca-bundle.crt
EOF
}
