# Node.js package guidelines

**[Arch package guidelines](/title/Arch_package_guidelines)**

------------------------------------------------------------------------

[32-bit](/title/32-bit_package_guidelines) --
[CLR](/title/CLR_package_guidelines) --
[CMake](/title/CMake_package_guidelines) --
[Cross](/title/Cross-compiling_tools_package_guidelines) --
[DKMS](/title/DKMS_package_guidelines) --
[Eclipse](/title/Eclipse_plugin_package_guidelines) --
[Electron](/title/Electron_package_guidelines) --
[Font](/title/Font_package_guidelines) -- [Free
Pascal](/title/Free_Pascal_package_guidelines) --
[GNOME](/title/GNOME_package_guidelines) --
[Go](/title/Go_package_guidelines) --
[Haskell](/title/Haskell_package_guidelines) --
[Java](/title/Java_package_guidelines) --
[KDE](/title/KDE_package_guidelines) -- [Kernel
modules](/title/Kernel_module_package_guidelines) --
[Lisp](/title/Lisp_package_guidelines) --
[Meson](/title/Meson_package_guidelines) --
[MinGW](/title/MinGW_package_guidelines) -- Node.js --
[Nonfree](/title/Nonfree_applications_package_guidelines) --
[OCaml](/title/OCaml_package_guidelines) --
[Perl](/title/Perl_package_guidelines) --
[PHP](/title/PHP_package_guidelines) --
[Python](/title/Python_package_guidelines) --
[R](/title/R_package_guidelines) --
[Ruby](/title/Ruby_package_guidelines) --
[Rust](/title/Rust_package_guidelines) -
[Security](/title/Arch_package_guidelines/Security) --
[Shell](/title/Shell_package_guidelines) --
[VCS](/title/VCS_package_guidelines) --
[Web](/title/Web_application_package_guidelines) --
[Wine](/title/Wine_package_guidelines)

This document covers standards and guidelines on writing
[PKGBUILDs](/title/PKGBUILD) for [Node.js](/title/Node.js) packages.

## Package naming

**Tip** A custom `_pkgname` variable can be used instead of `pkgname`.
This variable can generically be defined as follows:
`_pkgname=${pkgname#nodejs-}`

Package names for Node.js libraries should start with a `nodejs-`
prefix. For standalone applications, just use the program name.

## Source

[npm](/title/Npm) provides a stable naming scheme for download URLs.
[PKGBUILD#source](/title/PKGBUILD#source) `source=()` array can use the
following URL template:

    https://registry.npmjs.org/$_pkgname/-/$_pkgname-$pkgver.tgz

**Tip** You can also use `npm view` to obtain the location of the
tarball which is useful for more complex package specs, i.e.
`npm view @nestjs/cli@10.1.7 dist.tarball`.

## Using npm

When installing with [npm](/title/Npm), add it as a build dependency:

    makedepends=('npm')

There is also usually no need to extract the tarball:

    noextract=("${_pkgname}-${pkgver}.tgz")

This is a minimal [package](/title/Creating_packages#package())
function:

    package() {
        npm install -g --prefix "${pkgdir}/usr" "${srcdir}/${_pkgname}-${pkgver}.tgz"
    }

### Setting temporary cache

When *npm* processes `package.json` in order to build a package it
downloads dependencies to its default cache folder at `$HOME/.npm`. To
avoid littering user\'s home folder we can temporarily set a different
cache folder with `--cache` flag.

Download dependencies to `${srcdir}/npm-cache` and install them in
package directory:

    npm install --cache "${srcdir}/npm-cache" 

Continue with packaging as usual:

    npm run packager

### Package contains reference to \$srcdir/\$pkgdir

*npm* unfortunately creates references to the source dir and the pkg
dir, this is [a known issue](https://github.com/npm/cli/issues/3828).
However, you may remove those references manually since they are not
used in any way.

All dependencies will contain a reference to `$pkgdir`, in the `_where`
attribute. You can usually remove those attributes with some *sed* magic
as follows:

    find "$pkgdir" -name package.json -print0 | xargs -r -0 sed -i '/_where/d'

Your main package will have some other references too. The easiest way
to remove those is to remove all underscored properties, but that is not
as easy with *sed*. Instead, you can use
[jq](https://archlinux.org/packages/?name=jq) for similar results as
follows:

    local tmppackage="$(mktemp)"
    local pkgjson="$pkgdir/usr/lib/node_modules/$_pkgname/package.json"
    jq '.|=with_entries(select(.key|test("_.+")|not))' "$pkgjson" > "$tmppackage"
    mv "$tmppackage" "$pkgjson"
    chmod 644 "$pkgjson"

Another place where you may find references to `$pkgdir` is the `man`
attributes of packages. If you do not care about man pages (they will
not be installed for dependencies anyway), you may delete them like
this:

    find "$pkgdir" -type f -name package.json | while read pkgjson; do
        local tmppackage="$(mktemp)"
        jq 'del(.man)' "$pkgjson" > "$tmppackage"
        mv "$tmppackage" "$pkgjson"
        chmod 644 "$pkgjson"
    done

An example of all three of these techniques can be seen in
[nodejs-readability-cli\'s
PKGBUILD](https://aur.archlinux.org/cgit/aur.git/tree/PKGBUILD?h=nodejs-readability-cli).

## Using nvm

When a [node.js](/title/Node.js)-based application requires different
version for **building** or **packaging**, then
[nvm](https://archlinux.org/packages/?name=nvm) can be leveraged.

**Warning** This applies only for building/packaging needs of the
application and does not replace runtime dependency

Add it as a build dependency:

    makedepends=('npm' 'nvm')

[nvm](https://archlinux.org/packages/?name=nvm) uses `NVM_DIR`
[environment variable](/title/Environment_variable) to look for its
prefix, which is set to `$HOME/.nvm` if not specified before
[nvm](https://archlinux.org/packages/?name=nvm) initialization.

You can use the following function to create and isolate your custom
prefix from user\'s location:

    _ensure_local_nvm() {
        # let's be sure we are starting clean
        which nvm >/dev/null 2>&1 && nvm deactivate && nvm unload
        export NVM_DIR="${srcdir}/.nvm"

        # The init script returns 3 if version specified
        # in ./.nvmrc is not (yet) installed in $NVM_DIR
        # but nvm itself still gets loaded ok
        source /usr/share/nvm/init-nvm.sh || [[ $? != 1 ]]
    }

This function should be called before interacting with
[nvm](https://archlinux.org/packages/?name=nvm),
[npm](https://archlinux.org/packages/?name=npm) or any other
[Node.js](/title/Node.js) based programs that should use the specified
version.

### Example PKGBUILD usage

    prepare() {
        _ensure_local_nvm
        nvm install 14.15.0
    }

    build() {
        _ensure_local_nvm
        npm install
    }

Alternatively, bare `nvm install` will look for a version string in
`.nvmrc` file in the current directory.

An example of this usage can be seen in
[insomnia](https://aur.archlinux.org/packages/insomnia/)^[AUR]{.small}^.
See [PKGBUILD](/title/PKGBUILD) for more information.

Retrieved from
\"<https://wiki.archlinux.org/index.php?title=Node.js_package_guidelines&oldid=830235>\"

[Category](/title/Special:Categories):

-   [Arch package guidelines](/title/Category:Arch_package_guidelines)
