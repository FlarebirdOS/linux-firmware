pkgname=(
  linux-firmware
  linux-firmware-other
  amd-ucode
  linux-firmware-amdgpu
  linux-firmware-atheros
  linux-firmware-broadcom
  linux-firmware-cirrus
  linux-firmware-intel
  linux-firmware-liquidio
  linux-firmware-marvell
  linux-firmware-mediatek
  linux-firmware-mellanox
  linux-firmware-nfp
  linux-firmware-nvidia
  linux-firmware-qcom
  linux-firmware-qlogic
  linux-firmware-radeon
  linux-firmware-realtek
)
pkgbase=linux-firmware
pkgver=20251011
pkgrel=2
pkgdesc="Firmware files for Linux"
arch=('x86_64')
url="https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git"
license=('LicenseRef-WHENCE')
makedepends=(
    'parallel'
    'python'
    'rdfind'
)
options=('!strip')
source=(https://cdn.kernel.org/pub/linux/kernel/firmware/${pkgbase}-${pkgver}.tar.xz)
sha256sums=(b6c9a9c112b88417d985b87d6521b677fa2fa0d5d7ee5219c76dc8ca66945ad3)
build() {
    cd ${pkgbase}-${pkgver}

    install -vdm755 kernel/x86/microcode
    cat amd-ucode/microcode_amd*.bin > kernel/x86/microcode/AuthenticAMD.bin

    # Reproducibility: set the timestamp on the bin file
    if [[ -n ${SOURCE_DATE_EPOCH} ]]; then
        touch -d @${SOURCE_DATE_EPOCH} kernel/x86/microcode/AuthenticAMD.bin
    fi

    # Reproducibility: strip the inode and device numbers from the cpio archive
    echo kernel/x86/microcode/AuthenticAMD.bin |
        bsdtar --uid 0 --gid 0 -cnf - -T - |
        bsdtar --null -cf - --format=newc @- > amd-ucode.img
}

package_linux-firmware() {
    pkgdesc+=" - Default set"
    license=('CC0-1.0')
    depends=(
        'linux-firmware-amdgpu'
        'linux-firmware-atheros'
        'linux-firmware-broadcom'
        'linux-firmware-cirrus'
        'linux-firmware-intel'
        'linux-firmware-mediatek'
        'linux-firmware-nvidia'
        'linux-firmware-other'
        'linux-firmware-radeon'
        'linux-firmware-realtek'
    )
}

package_linux-firmware-other() {
    pkgdesc+=" - Unsorted firmware for various devices"

    cd ${pkgbase}-${pkgver}

    local fwdir=${pkgdir}/usr/lib/firmware
    ZSTD_CLEVEL=19 make FIRMWAREDIR=${fwdir} install-zst

    # split
    _pick amd-ucode ${fwdir}/amd-ucode

    _pick amdgpu ${fwdir}/amdgpu

    _pick atheros ${fwdir}/{ar[0-9]*,ath*,carl9170*,htc_*,qca,wil6210*}

    _pick broadcom ${fwdir}/{bnx2*,brcm,cypress,tigon}

    _pick cirrus ${fwdir}/{cirrus,cs42l43*}

    _pick intel ${fwdir}/{e100,hfi1_*,i915,intel,isci,iwlwifi*,ixp4xx,qat_*,xe}

    _pick liquidio ${fwdir}/liquidio

    _pick marvell ${fwdir}/{libertas,mwl8k,mwlwifi,mrvl}

    _pick mediatek ${fwdir}/{mediatek,mt7*,vpu_*,rt[237]*}

    _pick mellanox ${fwdir}/mellanox

    _pick nfp ${fwdir}/netronome

    _pick nvidia ${fwdir}/nvidia

    _pick qcom ${fwdir}/{qcom,a300_*}

    _pick qlogic ${fwdir}/{qlogic,qed,ql2???_*,c{b,t,t2}fw-*}

    _pick radeon ${fwdir}/radeon

    _pick realtek ${fwdir}/{realtek,rtlwifi,rtw8*,rtl_*}

    # dedup after splitting
    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup
}

package_amd-ucode() {
    pkgdesc="Microcode update image for AMD CPUs"
    license=('LicenseRef-amd-ucode')

    mv -v ${pkgname}/* ${pkgdir}

    cd ${pkgbase}-${pkgver}

    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup

    install -Dm644 amd-ucode.img -t "${pkgdir}/boot"
}

package_linux-firmware-amdgpu() {
    pkgdesc+=" - Firmware for AMD Radeon GPUs"
    license+=('LicenseRef-amdgpu' 'MIT')

    mv -v ${pkgname#linux-firmware-}/* ${pkgdir}

    cd ${pkgbase}-${pkgver}

    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup
}

package_linux-firmware-atheros() {
    pkgdesc+=" - Firmware for Qualcomm Atheros WiFi and Bluetooth adapters"
    license+=('GPL-2.0-only' 'LicenseRef-atheros')

    mv -v ${pkgname#linux-firmware-}/* ${pkgdir}

    cd ${pkgbase}-${pkgver}

    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup
}

package_linux-firmware-broadcom() {
    pkgdesc+=" - Firmware for Broadcom and Cypress network adapters"
    license+=('LicenseRef-broadcom')

    mv -v ${pkgname#linux-firmware-}/* ${pkgdir}

    cd ${pkgbase}-${pkgver}

    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup
}

package_linux-firmware-cirrus() {
    pkgdesc+=" - Firmware for Cirrus Logic audio devices"
    license+=('LicenseRef-cirrus')

    mv -v ${pkgname#linux-firmware-}/* ${pkgdir}

    cd ${pkgbase}-${pkgver}

    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup
}

package_linux-firmware-intel() {
    pkgdesc+=" - Firmware for Intel devices"
    license+=('Apache-2.0' 'GPL-2.0-only' 'LicenseRef-intel')

    mv -v ${pkgname#linux-firmware-}/* ${pkgdir}

    cd ${pkgbase}-${pkgver}

    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup
}

package_linux-firmware-liquidio() {
    pkgdesc+=" - Firmware for Cavium LiquidIO server adapters"
    license+=('LicenseRef-liquidio')

    mv -v ${pkgname#linux-firmware-}/* ${pkgdir}

    cd ${pkgbase}-${pkgver}

    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup
}

package_linux-firmware-marvell() {
    pkgdesc+=" - Firmware for Marvell devices"
    license+=('LicenseRef-marvell')

    mv -v ${pkgname#linux-firmware-}/* ${pkgdir}

    cd ${pkgbase}-${pkgver}

    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup
}

package_linux-firmware-mediatek() {
    pkgdesc+=" - Firmware for MediaTek and Ralink devices"
    license+=('LicenseRef-mediatek')

    mv -v ${pkgname#linux-firmware-}/* ${pkgdir}

    cd ${pkgbase}-${pkgver}

    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup
}

package_linux-firmware-mellanox() {
    pkgdesc+=" - Firmware for Mellanox Spectrum switches"

    mv -v ${pkgname#linux-firmware-}/* ${pkgdir}

    cd ${pkgbase}-${pkgver}

    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup
}

package_linux-firmware-nfp() {
    pkgdesc+=" - Firmware for Netronome Flow Processors"
    license+=('LicenseRef-netronome')

    mv -v ${pkgname#linux-firmware-}/* ${pkgdir}

    cd ${pkgbase}-${pkgver}

    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup
}

package_linux-firmware-nvidia() {
    pkgdesc+=" - Firmware for NVIDIA GPUs and SoCs"
    license+=('LicenseRef-nvidia')

    mv -v ${pkgname#linux-firmware-}/* ${pkgdir}

    cd ${pkgbase}-${pkgver}

    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup
}

package_linux-firmware-qcom() {
    pkgdesc+=" - Firmware for Qualcomm SoCs"
    license+=('BSD-3-Clause' 'LicenseRef-qcom')
    depends=('linux-firmware-atheros')

    mv -v ${pkgname#linux-firmware-}/* ${pkgdir}

    cd ${pkgbase}-${pkgver}

    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup
}

package_linux-firmware-qlogic() {
    pkgdesc+=" - Firmware for QLogic devices"
    license+=('LicenseRef-qlogic')

    mv -v ${pkgname#linux-firmware-}/* ${pkgdir}

    cd ${pkgbase}-${pkgver}

    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup
}

package_linux-firmware-radeon() {
    pkgdesc+=" - Firmware for ATI Radeon GPUs"
    license+=('LicenseRef-radeon')

    mv -v ${pkgname#linux-firmware-}/* ${pkgdir}

    cd ${pkgbase}-${pkgver}

    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup
}

package_linux-firmware-realtek() {
    pkgdesc+=" - Firmware for Realtek devices"
    license+=('LicenseRef-realtek')

    mv -v ${pkgname#linux-firmware-}/* ${pkgdir}

    cd ${pkgbase}-${pkgver}

    make FIRMWAREDIR=${pkgdir}/usr/lib/firmware dedup
}
