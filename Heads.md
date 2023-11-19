## Overview

**Heads** is an open source custom firmware and OS configuration for laptops and servers that aims to provide slightly better physical security and protection for data on the system... It combines physical hardening of specific hardware platforms and flash security features with custom Coreboot firmware and a Linux boot loader in ROM. This moves the root of trust into the write-protected ROM and prevents further modifications to the bootup code. Controlling the first instruction the CPU executes allows Heads to measure every step of the boot process into the TPM, which makes it possible to attest to the user or a remote system that the firmware has not been tampered with... Once the system is in a known good state, the TPM is used as a hardware key storage to decrypt the drive. Additionally, the hypervisor, kernel and initrd images are signed by keys controlled by the user, and the OS uses a signed, immutable root filesystem so that any software exploits that attempt to gain persistence will be detected. While all of these firmware and software changes don't secure the system against every possible attack vector, they address several classes of attacks against the boot process and physical hardware that have been neglected in traditional installations, hopefully raising the difficulty beyond what most attackers are willing to spend. - *[Trammell Hudson](https://trmm.net/Heads/)*

*Please note that this section of the wiki will also cover any forks and derivatives of Heads, such as [PureBoot](https://docs.puri.sm/PureBoot.html).*

## Official Links

- [Website](https://trmm.net/Heads/)
- [Documentation](https://osresearch.net/)
- [Source Code](https://github.com/linuxboot/heads)

## Wiki Pages

- ### [Troubleshooting](Troubleshooting-Heads)
  - #### [USB Boot Fails (Due to Hybrid ISO Format)](USB-Boot-Fails-%28Due-to-Hybrid-ISO-Format%29)
