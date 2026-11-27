# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-power-manager
pkgver=0.1
pkgrel=1
pkgdesc='Power manager daemon for ChromiumOS'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/power_manager'
license=('BSD-3-Clause')
provides=('cros-dbus-provider-power')
conflicts=('cros-shim-upower')
optdepends=('cros-fdo-bridge-power: expose org.freedesktop.UPower to standard Linux panels')
depends=(
  'abseil-cpp'
  'cros-config'
  'cros-libbrillo'
  'cros-libchrome'
  'cros-libec'
  'cros-libfeatures'
  'cros-libsar'
  'cros-metrics'
  'cros-mojo-service-manager'
  'cros-system-api'
  'dbus'
  'glibc'
  'libnl'
  'libusb'
  'protobuf'
  're2'
  'systemd-libs'
)
makedepends=(
  'clang'
  'compiler-rt'
  'cros-common-mk'
  'cros-dbus-bindings'
  'cros-dbus-client-headers'
  'cros-iioservice-ipc'
  'git'
  'gn'
  'lld'
  'llvm'
  'ninja'
  'pkgconf'
  'python'
)
options=('!lto')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  if [[ -n "${CROS_LOCAL_SRC:-}" ]]; then
    if [[ -d "${CROS_LOCAL_SRC}/tree/src/platform2/power_manager" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/tree/src/platform2"
    elif [[ -d "${CROS_LOCAL_SRC}/src/platform2/power_manager" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/src/platform2"
    elif [[ -d "${CROS_LOCAL_SRC}/platform2/power_manager" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/platform2"
    elif [[ -d "${CROS_LOCAL_SRC}/power_manager" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}"
    fi
  fi
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=(
    'cros-powerd.service'
    'LICENSE'
    '0001-fix-dbus-wrapper-stub-absl-protobuf.patch'
  )
  sha256sums=(
    'e76949284c6df2f4e5edda723508dfd55d29002c014bafd5d642a30d01adeab1'
    'd20e000b94db73939f262badd4994a6451c7f61ddd192e13c90f48399af2c9c6'
    '7e4276fc747e363d7231b33d141ac368cd9764a06e0053c173f52eb78af47c6a'
  )
else
  source=(
    "platform2::git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main"
    'cros-powerd.service'
    'LICENSE'
    '0001-fix-dbus-wrapper-stub-absl-protobuf.patch'
  )
  sha256sums=(
    'SKIP'
    'e76949284c6df2f4e5edda723508dfd55d29002c014bafd5d642a30d01adeab1'
    'd20e000b94db73939f262badd4994a6451c7f61ddd192e13c90f48399af2c9c6'
    '7e4276fc747e363d7231b33d141ac368cd9764a06e0053c173f52eb78af47c6a'
  )
fi

prepare() {
  local src_dir="${srcdir}/platform2"

  _resolve_local_src
  if [[ -n "${_local_src_dir}" ]]; then
    src_dir="${_local_src_dir}"
  fi

  rm -rf "${srcdir}/work" "${srcdir}/out"
  mkdir -p "${srcdir}/work" "${srcdir}/out"

  install -Dm644 "${src_dir}/LICENSE" "${srcdir}/work/LICENSE"
  tar -C "${src_dir}" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    -cf - power_manager | tar -C "${srcdir}/work" -xf -

  patch -Np1 -d "${srcdir}/work/power_manager" \
    -i "${srcdir}/0001-fix-dbus-wrapper-stub-absl-protobuf.patch"
}

build() {
  umask 000
  export CC=clang
  export CXX=clang++
  export AR=llvm-ar
  export LDFLAGS="${LDFLAGS:-} -lbase-dbus"

  local src_dir="${srcdir}/platform2"
  local extra_args=()
  _resolve_local_src
  if [[ -n "${_local_src_dir}" ]]; then
    src_dir="${_local_src_dir}"
  fi

  if [[ -d "${src_dir}/libec" ]]; then
    extra_args+=(--extra-subdir "libec=${src_dir}/libec")
  fi

  platform2-arch-build \
    --pkg power_manager \
    --src "${srcdir}/work/power_manager" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --action deviterate \
    "${extra_args[@]}"

  platform2-arch-build \
    --pkg power_manager \
    --src "${srcdir}/work/power_manager" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --action install \
    "${extra_args[@]}" > "${srcdir}/install.cmds"
}

package() {
  cros-install-to-pkgdir --pkgdir "${pkgdir}" --usr-merge "${srcdir}/install.cmds"
  rm -rf "${pkgdir}/etc/init"
  chmod 4755 "${pkgdir}/usr/bin/powerd_setuid_helper"
  install -dm755 "${pkgdir}/usr/share/power_manager"
  cp -a "${srcdir}/work/power_manager/default_prefs/." "${pkgdir}/usr/share/power_manager/"
  install -Dm644 "${srcdir}/cros-powerd.service" "${pkgdir}/usr/lib/systemd/system/cros-powerd.service"
  install -Dm644 "${srcdir}/work/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
