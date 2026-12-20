# https://gitlab.archlinux.org/archlinux/packaging/packages/telegram-desktop
pkgname=telegram-desktop-no-ads
pkgver=7.5.2
_td_commit=d18edaa2992e9caf2968d44b5fb8bec52ebd1e66
_tg_owt_commit=3c0cd50d09e268004a9b83702692760da415e3e4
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
license=('GPL-3.0-or-later WITH OpenSSL-exception')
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
  'libdrm' # libdrm is dynamically loaded via dlopen by tg_owt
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
  'libepoxy'
  'libva'
  'qt6-shadertools'
  'gperf'
  'microsoft-gsl'
  'ninja'
  'protobuf'
  'python'
  'range-v3'
  'tl-expected'
  'vulkan-headers'
  'yasm'
)
conflicts=("telegram-desktop")

# Patches are from feature/remove-ads branch:
# https://github.com/vehlwn/tdesktop/tree/feature/remove-ads
# git format-patch upstream/dev..feature/remove-ads --stdout > remove-ads.patch
source=(
    "remove-ads.patch"
    "https://github.com/telegramdesktop/tdesktop/releases/download/v${pkgver}/tdesktop-${pkgver}-full.tar.gz"
    "git+https://github.com/tdlib/td.git#tag=${_td_commit}"
    "git+https://github.com/desktop-app/tg_owt.git#commit=${_tg_owt_commit}"
    "git+https://gitlab.com/chromiumsrc/libyuv.git"
    "git+https://github.com/cisco/sframe.git"
    "git+https://github.com/dkaraush/tlottie.git#commit=${_tlottie_commit}"
    "git+https://github.com/i582/wallet-engine.git#commit=${_wallet_engine_commit}"
    "git+https://github.com/dkaraush/tinyasr.git#commit=${_tinyasr_commit}"
    "git+https://github.com/dkaraush/tinylid.git#commit=${_tinylid_commit}"
    "git+https://github.com/desktop-app/tmath.git#commit=${_tmath_commit}"
    "git+https://github.com/desktop-app/tmarkdown.git#commit=${_tmarkdown_commit}"
    "tdesktop-rust.lib.rs"
)
sha256sums=(
    "3495933b6afca2e6bdefde9c24cef3ed1b9e42c1805a2a968cad0c84fde046c1"
    "SKIP"
    "SKIP"
    "SKIP"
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
    local patches="$srcdir/tdesktop-$pkgver-full/Telegram/ThirdParty/patches"

    patch -d "$srcdir/tdesktop-$pkgver-full" -Np1 -i "$srcdir/remove-ads.patch"

    cd "$srcdir/tg_owt"
    git rm src/third_party/{abseil-cpp,libsrtp}
    git submodule init
    git submodule set-url src/third_party/libyuv "$srcdir/libyuv"
    git submodule set-url src/third_party/sframe/src "$srcdir/sframe"
    git -c protocol.file.allow=always submodule update

    patch -d "$srcdir/wallet-engine" -Np1 -i "$patches/wallet-engine.patch"
    cargo fetch --locked --manifest-path "$srcdir/wallet-engine/bindgen/cpp/bindgen/Cargo.toml" --target host-tuple

    install -Dm644 "$patches"/tdesktop_rust/Cargo.{toml,lock} -t "$srcdir/tdesktop_rust/"
    install -Dm644 "$srcdir/tdesktop-rust.lib.rs" "$srcdir/tdesktop_rust/src/lib.rs"

    cd "$srcdir/tdesktop_rust"
    cargo fetch --locked --target host-tuple
}

_build_tdesktop_rust() {
    # Build unified tdesktop_rust archive
    # Refer to upstream's tdesktop_rust part in snap/snapcraft.yaml
    cd "$srcdir/tdesktop_rust"
    export CARGO_PROFILE_RELEASE_LTO=true
    export CARGO_PROFILE_RELEASE_CODEGEN_UNITS=1
    cargo rustc --frozen --lib --release --crate-type staticlib,cdylib
    install -Dm644 target/release/libtdesktop_rust.a -t install/lib/
    install -Dm644 "$srcdir"/tlottie/include/tlottie.h -t install/include/tlottie/
    install -Dm644 "$srcdir"/tinyasr/include/tinyasr.h -t install/include/tinyasr/
    install -Dm644 "$srcdir"/tinylid/include/tinylid.h -t install/include/tinylid/
    install -Dm644 "$srcdir"/tmath/include/tmath.h -t install/include/tmath/
    cp -r "$srcdir"/tmath/replay/. install/include/tmath/
    install -Dm644 "$srcdir"/tmarkdown/include/tmarkdown.h -t install/include/tmarkdown/
    install -d install/include/wallet_engine
    cargo run --frozen --manifest-path "$srcdir/wallet-engine/bindgen/cpp/bindgen/Cargo.toml" -- \
        --library --out-dir install/include/wallet_engine \
        target/release/libtdesktop_rust.so
}

_build_td() {
    cmake -S "$srcdir/td" -B "$srcdir/td/build-ninja" -G Ninja \
        -DCMAKE_BUILD_TYPE=None \
        -DCMAKE_INSTALL_PREFIX="$srcdir/td/install" \
        -DCMAKE_INSTALL_LIBDIR=lib \
        -Wno-dev \
        -DTD_E2E_ONLY=ON
    cmake --build "$srcdir/td/build-ninja"
    cmake --install "$srcdir/td/build-ninja"
}

_build_tg_owt() {
    cmake -S "$srcdir/tg_owt" -B "$srcdir/tg_owt/build" -G Ninja \
        -DCMAKE_BUILD_TYPE=None \
        -DCMAKE_INSTALL_PREFIX="$srcdir/tg_owt/install" \
        -DCMAKE_INSTALL_LIBDIR=lib \
        -DBUILD_SHARED_LIBS=OFF
    cmake --build "$srcdir/tg_owt/build"
    cmake --install "$srcdir/tg_owt/build"
}

_build_tdesktop() {
    local linker_flags="${LDFLAGS:-}"
    if [[ "${CXXFLAGS:-} ${LDFLAGS:-}" == *-flto* ]]; then
        # Limit GCC's LTO workers and partitions during the final link.
        linker_flags+=" -flto=1 -flto-partition=balanced --param=lto-partitions=8 -Wl,--no-keep-memory"
    fi

    cmake -S "$srcdir/tdesktop-$pkgver-full" -B "$srcdir/build" -G Ninja \
        -DCMAKE_VERBOSE_MAKEFILE=ON \
        -DCMAKE_EXE_LINKER_FLAGS="$linker_flags" \
        -DCMAKE_INSTALL_PREFIX=/usr \
        -DCMAKE_INSTALL_LIBEXECDIR=lib \
        -Dtde2e_DIR="$srcdir/td/install/lib/cmake/tde2e" \
        -Dtg_owt_DIR="$srcdir/tg_owt/install/lib/cmake/tg_owt" \
        -DCMAKE_PREFIX_PATH="$srcdir/tdesktop_rust/install" \
        -DCMAKE_BUILD_TYPE=None \
        -DDESKTOP_APP_USE_PACKAGED_FONTS=ON \
        -DTDESKTOP_API_ID=611335 \
        -DTDESKTOP_API_HASH=d524b414d21f4d37f08684c1df41ac9c
    cmake --build "$srcdir/build"
}

build() {
    _build_tdesktop_rust
    _build_td
    _build_tg_owt
    _build_tdesktop
}

package() {
    DESTDIR="$pkgdir" cmake --install "$srcdir/build"
}
