# Ga Hing Woo (Jiaxing Hu)

I make Rockchip boards run mainline Linux and Windows: the UEFI firmware, the drivers and the NPU, sent upstream where upstream will take them.

Three things to look at first:

- **Windows on Arm for Rockchip boards**: my firmware and drivers install Windows 11 on three RK3576 boards, the RK3566 TaishanPi 1M and the RK3588 TaishanPi 4M, with a GPU driver of my own ([evidence](https://gahingwoo.com/evidence/#windows-on-arm)).
- **Mainline Linux**: fourteen commits in mainline since v7.3-rc1, five of them in the stable kernels too, and Armbian board maintainer for the ArmSoM CM5-IO and the TaishanPi 3M ([evidence](https://gahingwoo.com/evidence/#mainline-linux)).
- **The RK3576 NPU**: brought up on the mainline rocket driver; PATCH v19 in review, the power-domain patches and three driver fixes in mainline ([evidence](https://gahingwoo.com/evidence/#npu-series)).

## Windows on Arm for Rockchip boards

- [edk2-rk3576](https://github.com/gahingwoo/edk2-rk3576): UEFI firmware for the JLCLab (LCKFB) TaishanPi 3M, ArmSoM CM5-IO and Radxa ROCK 4D. It boots Linux on all three, Windows 11 and Windows 10 on the TaishanPi 3M and CM5-IO, and Windows 11 on the ROCK 4D. The current release is [0.7.3](https://github.com/gahingwoo/edk2-rk3576/releases/tag/0.7.3), with a start list for Windows and Armbian on one board, and on the TaishanPi 3M monitors on USB-C and a USB disk mode. The TaishanPi 4M (RK3588) has its firmware in [my edk2-rk3588 fork](https://github.com/gahingwoo/edk2-rk3588/releases/latest). The TaishanPi 1M (RK3566) runs Windows 11 on my [quartz64_uefi](https://github.com/gahingwoo/quartz64_uefi) build ([how](https://github.com/gahingwoo/woa-rockchip/blob/main/docs/boards/tspi1m-windows.md)).
- [woa-rockchip](https://github.com/gahingwoo/woa-rockchip): Windows 10 and 11 drivers (eMMC, SD, NVMe, USB, Ethernet, Wi-Fi, Bluetooth, audio, GPIO, video decoder) and a WinPE installer. The current release is [0.9.2](https://github.com/gahingwoo/woa-rockchip/releases/tag/0.9.2).
- [rockchip-tools](https://github.com/gahingwoo/rockchip-tools): a native Windows app for these boards, with updates, a desktop monitor and SSH setup.
- [wddm-mali](https://github.com/gahingwoo/wddm-mali): a WDDM 2.0 GPU driver for the RK3588 (Mali-G610) and the RK3576 and RK3566 (Mali-G52), with Mesa Panfrost as the user-mode driver. Direct3D 11 up to feature level 10_1, OpenGL 3.1, and hardware video decode in Edge and Chrome on the RK3576 and RK3588. On the RK3588 (TaishanPi 4M, Windows 11 26H2) FurMark runs without GPU resets, about 3.3 times the RK3576's score. Issues and pull requests for other RK3588 boards are welcome.
- [woa-rockchip-npu](https://github.com/gahingwoo/woa-rockchip-npu): a Windows driver for the NPU. Llama 3.2 1B decodes at about 16 tokens a second, 89% of the same model on Linux.
- [maskrom-studio](https://github.com/gahingwoo/maskrom-studio): a desktop app that installs Windows or Armbian, updates the UEFI firmware and writes images over MaskROM.

## NPU

- [charsiu](https://github.com/gahingwoo/charsiu): an open LLM runtime on the mainline rocket driver, with no vendor userspace. On the CM5-IO with the NPU at 594 MHz it decodes Qwen3-0.6B at 27 to 28 tokens a second, against 18.2 to 18.8 for the vendor runtime at 600 MHz and 23.2 to 23.75 at its 950 MHz maximum, and reaches the first token 10 to 21% sooner than the vendor at 950 MHz. It also runs on Windows.
- [charsiu-desktop](https://github.com/gahingwoo/charsiu-desktop): a chat app for charsiu on Windows and Linux.

## Upstream

Merged:

- Linux 7.3: two Rockchip IOMMU fixes, the ArmSoM CM5 and CM5-IO devicetree and bindings, and a Motorcomm PHY reference clock fix.
- Linux 7.4: a CM5-IO devicetree comment fix, three rocket driver fixes from my RK3576 NPU series, and a Rockchip power domain fix for a hang at start.
- After 7.4: two more power domain patches for the RK3576 NPU, and USB-C VBUS and Bluetooth for the ArmSoM CM5 boards.
- Stable kernels: the three rocket fixes and the power domain fix in 6.18 and 7.3, and an IOMMU fix in every long-term series from 5.10 to 6.18.
- Authored the fix for [CVE-2026-157559](https://nvd.nist.gov/vuln/detail/CVE-2026-157559) in the Linux kernel's rocket NPU driver.
- [Trusted Firmware-A](https://review.trustedfirmware.org/c/TF-A/trusted-firmware-a/+/51089): drops a redundant RK3576 GIC build override.
- [OP-TEE #7821](https://github.com/OP-TEE/optee_os/pull/7821): RK3576 platform support.
- Armbian: an edge kernel with mainline U-Boot for the CM5-IO, the NPU on the CM5-IO and ROCK 4D, the TaishanPi 3M as a new board, and the RK3566 NPU for the TaishanPi 1M ([build #11860](https://github.com/armbian/build/pull/11860)), on by default in its edge images ([build #11947](https://github.com/armbian/build/pull/11947)).
- Armbian, for the JLCLab (LCKFB) TaishanPi 4M (RK3588): its edge kernel and board files ([build #11796](https://github.com/armbian/build/pull/11796)), device tree fixes ([linux-rockchip #641](https://github.com/armbian/linux-rockchip/pull/641)) and a working RESET key ([build #11945](https://github.com/armbian/build/pull/11945)); and USB-C DisplayPort alt mode for the RK3588 and RK3576 on the 7.3 edge kernel ([build #11795](https://github.com/armbian/build/pull/11795)).

In review:

- RK3576 NPU support for the rocket driver, now at v19 (7 patches). Reviewed-by tags from Heiko Stuebner, Krzysztof Kozlowski, Daniel Drake and Igor Paunovic, and Tested-by tags from Sidong Yang on RK3588.
- [OP-TEE #7841](https://github.com/OP-TEE/optee_os/pull/7841): OTP-based hardware unique key and the RK3576 hardware random number generator. A bot closed it as stale; I have asked for it to be reopened.

## Other projects

Firmware and security:

- [sbc-uefi](https://github.com/gahingwoo/sbc-uefi): an index of my UEFI ports by board, with status and downloads.
- [edk2-extras](https://github.com/gahingwoo/edk2-extras): board-independent EDK2 modules (on-screen keyboard, Simplified Chinese font, touch input), being split out of edk2-rk3576.
- [bl32-rk3576](https://github.com/gahingwoo/bl32-rk3576): the OP-TEE platform port for the RK3576.
- [rp2350-tz-tee](https://github.com/gahingwoo/rp2350-tz-tee): a minimal TrustZone-M example on the RP2350's Cortex-M33, and a PMP example on its Hazard3 RISC-V cores, both checked on hardware over SWD.

NPU and AI:

- [kiln](https://github.com/gahingwoo/kiln): runs LLMs and vision models on the RK35xx NPU on a mainline kernel.
- [linux-rk3576-npu](https://github.com/gahingwoo/linux-rk3576-npu): RK3576 NPU mainlining and bring-up for the rocket driver.
- [mesa-rk3576](https://github.com/gahingwoo/mesa-rk3576): RK3576 support in Mesa's Teflon rocket driver.
- [vepu510-rk3576](https://github.com/gahingwoo/vepu510-rk3576): a driver for the RK3576 VEPU510 H.264 encoder.

Tools:

- [RKDevelopTool-GUI](https://github.com/gahingwoo/RKDevelopTool-GUI): Rockchip flashing and partition management on macOS and Linux.
- [SoC-Consistency](https://github.com/gahingwoo/SoC-Consistency): consistency checks for Linux SoC devicetrees.
- [edk2-webflash](https://github.com/gahingwoo/edk2-webflash): flashes edk2-rk3576 from the browser over WebUSB ([flash.gahingwoo.com](https://flash.gahingwoo.com/)).

## Links

[gahingwoo.com](https://gahingwoo.com/) · [evidence](https://gahingwoo.com/evidence/) · [blog](https://blog.gahingwoo.com/) · ORCID [0009-0002-0840-8951](https://orcid.org/0009-0002-0840-8951)

Preprint on the RK3576 NPU bring-up: [doi:10.5281/zenodo.21348016](https://doi.org/10.5281/zenodo.21348016). Version 1 blamed the hardware for a chained-task failure; version 2 withdraws that claim and traces the failure to ordinary faults in register and buffer generation.
