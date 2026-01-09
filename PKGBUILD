# https://gitlab.archlinux.org/archlinux/packaging/packages/telegram-desktop
pkgname=telegram-desktop-no-ads
pkgver=7.5.2
_td_commit=d18edaa2992e9caf2968d44b5fb8bec52ebd1e66
_tlottie_commit=92df98dc209bc39b1e567ec74a8c86a0af5239de
_wallet_engine_commit=e59e0d89d7ee90c388bf36e3334c5b276f396697
_tinyasr_commit=e034289132667fa8e87dd8d474a4dc59d447b2dc
_tinylid_commit=dc720ee2289ff0cbf5959a888294be1b928ac072
_tmath_commit=07d318749f99f6fb876d94191fb816595eb32eb3
_tmarkdown_commit=dd7cf4866be733acc1e22becc257143f4720c198
pkgrel=2
pkgdesc='Patched Telegram Desktop client without ads'
arch=('x86_64')
url="https://desktop.telegram.org/"
license=('GPL3')
options=('!debug')
depends=(
  'abseil-cpp'
  'cairo'
  'ffmpeg'
  'fontconfig'
  'glib2'
  'glibc'
  'hicolor-icon-theme'
  'hunspell'
  'kcoreaddons'
  'libavif'
  'libdispatch'
  'libfido2'
  'libgcc'
  'libheif'
  'libjpeg-turbo'
  'libjxl'
  'libpipewire'
  'libsrtp'
  'libstdc++'
  'libvpx'
  'libx11'
  'libxcb'
  'libxcomposite'
  'libxdamage'
  'libxext'
  'libxfixes'
  'libxkbcommon'
  'libxrandr'
  'libxtst'
  'lz4'
  'minizip'
  'openal'
  'openh264'
  'openssl'
  'opus'
  'pango'
  'pipewire'
  'qrcodegencpp-cmake'
  'qt6-base'
  'qt6-declarative'
  'qt6-imageformats'
  'qt6-svg'
  'qt6-wayland'
  'rnnoise'
  'ttf-opensans'
  'xxhash'
  'zlib'
)
makedepends=(
  'boost'
  'boost-libs'
  'cargo'
  'cmake'
  'git'
  'glib2-devel'
  'gobject-introspection'
  'qt6-shadertools'
  'gperf'
  'libtg_owt'
  'microsoft-gsl'
  'ninja'
  'python'
  'range-v3'
  'tl-expected'
  'vulkan-headers'
)
conflicts=("telegram-desktop")

# Patches are from feature/remove-ads branch:
# https://github.com/vehlwn/tdesktop/tree/feature/remove-ads
# git format-patch upstream/dev..feature/remove-ads --stdout > remove-ads.patch
source=(
    "remove-ads.patch"
    "https://github.com/telegramdesktop/tdesktop/releases/download/v${pkgver}/tdesktop-${pkgver}-full.tar.gz"
    "git+https://github.com/tdlib/td.git#tag=${_td_commit}"
    "git+https://github.com/dkaraush/tlottie.git#commit=${_tlottie_commit}"
    "git+https://github.com/i582/wallet-engine.git#commit=${_wallet_engine_commit}"
    "git+https://github.com/dkaraush/tinyasr.git#commit=${_tinyasr_commit}"
    "git+https://github.com/dkaraush/tinylid.git#commit=${_tinylid_commit}"
    "git+https://github.com/desktop-app/tmath.git#commit=${_tmath_commit}"
    "git+https://github.com/desktop-app/tmarkdown.git#commit=${_tmarkdown_commit}"
    "tdesktop-rust.lib.rs"
)
sha256sums=(
    "c2c912baf269fb3dfdb9fea2058ef306c90c2f387d432e2a14715fee01c0b847"
    "SKIP"
    "SKIP"
    "SKIP"
    "SKIP"
    "SKIP"
    "SKIP"
    "SKIP"
    "SKIP"
    "9c4e9d9a3eea9e0032a4126f289076f8bd3b6b7b350132061c8becbc21a5b228"
)

prepare() {
    pushd tdesktop-$pkgver-full
    patch --forward --strip=1 -i "${srcdir}/remove-ads.patch"
    popd

    local patches="$srcdir/tdesktop-$pkgver-full/Telegram/ThirdParty/patches"

    patch -d wallet-engine -Np1 -i "$patches/wallet-engine.patch"
    cargo fetch --locked --manifest-path wallet-engine/bindgen/cpp/bindgen/Cargo.toml --target host-tuple

    install -Dm644 "$patches"/tdesktop_rust/Cargo.{toml,lock} -t tdesktop_rust/
    install -Dm644 tdesktop-rust.lib.rs tdesktop_rust/src/lib.rs

    cd tdesktop_rust
    cargo fetch --locked --target host-tuple
}

build() {
    # Build unified tdesktop_rust archive
    # Refer to upstream's tdesktop_rust part in snap/snapcraft.yaml
    cd tdesktop_rust
    export CARGO_PROFILE_RELEASE_LTO=true
    export CARGO_PROFILE_RELEASE_CODEGEN_UNITS=1
    cargo rustc --frozen --lib --release --crate-type staticlib,cdylib
    install -Dm644 target/release/libtdesktop_rust.a -t install/lib/
    install -Dm644 ../tlottie/include/tlottie.h -t install/include/tlottie/
    install -Dm644 ../tinyasr/include/tinyasr.h -t install/include/tinyasr/
    install -Dm644 ../tinylid/include/tinylid.h -t install/include/tinylid/
    install -Dm644 ../tmath/include/tmath.h -t install/include/tmath/
    cp -r ../tmath/replay/. install/include/tmath/
    install -Dm644 ../tmarkdown/include/tmarkdown.h -t install/include/tmarkdown/
    install -d install/include/wallet_engine
    cargo run --frozen --manifest-path ../wallet-engine/bindgen/cpp/bindgen/Cargo.toml -- \
        --library --out-dir install/include/wallet_engine \
        target/release/libtdesktop_rust.so
    cd ..

    # Build td
    cmake -S td -B td/build \
        -DCMAKE_BUILD_TYPE=None \
        -DCMAKE_INSTALL_PREFIX="$PWD/td/install" \
        -Wno-dev \
        -DTD_E2E_ONLY=ON
    cmake --build td/build
    cmake --install td/build

    # Build tdesktop
    cmake -B build -S tdesktop-$pkgver-full -G Ninja \
        -DCMAKE_VERBOSE_MAKEFILE=ON \
        -DCMAKE_INSTALL_PREFIX="/usr" \
        -DCMAKE_INSTALL_LIBEXECDIR=lib \
        -Dtde2e_DIR="$PWD/td/install/lib/cmake/tde2e" \
        -DCMAKE_PREFIX_PATH="$PWD/tdesktop_rust/install" \
        -DCMAKE_BUILD_TYPE=None \
        -DDESKTOP_APP_USE_PACKAGED_FONTS=ON \
        -DTDESKTOP_API_ID=611335 \
        -DTDESKTOP_API_HASH=d524b414d21f4d37f08684c1df41ac9c
    cmake --build build
}

package() {
    DESTDIR="$pkgdir" cmake --install build
}
