![Booting the Unreachable book cover](https://awdemos.github.io/books/assets/booting-the-unreachable-cover.jpg)

*Remote Encryption, Recovery, and Resilience for Fedora and RHEL*

Full-disk encryption is easy right up until the machine reboots 200 miles away and stops at the passphrase prompt. Suddenly your encrypted root volume is doing its job perfectly, and you are the one locked out, staring at an IPMI session that timed out or a colocation ticket queue that takes four hours.

The usual answer, remote unlocking scripts copied from old forum threads, tends to break the moment a network interface renames, Tang server quorum fails, or an initramfs update quietly drops a binary. Worse, a recovery stack built on one network path or one identity provider has a shared failure mode with the outage you built it to survive.

**Booting the Unreachable** is a 23-chapter field guide to making encrypted remote Linux systems bootable and recoverable without a physical console, built specifically for Fedora and Red Hat Enterprise Linux.

> A recovery mechanism is only as strong as the failures it shares infrastructure with. If unlocking your root disk depends on the exact network, DNS, or identity service that just went down, you have built a single point of failure with extra steps.

## What is inside: highlights from the book

- Network-Bound Disk Encryption done right: Clevis and Tang policies, high-availability unlocking with Shamir Secret Sharing (SSS), and failover designs that survive a Tang host outage (Chapters 1 and 2).
- Hardware-rooted unlocking: TPM2-sealed disk unlocking and FIDO2 hardware-key workflows, including multi-keyslot strategies and break-glass access (Chapters 3, 4, and 17).
- Networking before userspace exists: running WireGuard inside initramfs and issuing short-lived SSH certificates for early boot so remote unlock traffic never crosses untrusted networks in plaintext (Chapters 5 and 6).
- Emergency access when boot breaks halfway: remote Dracut emergency shells, iPXE network-boot rescue environments, kexec-based recovery without a full firmware cycle, and a dedicated rescue partition (Chapters 7 through 10).
- Crash visibility and safe rollback: network kernel crash dumps (kdump), persistent serial-console logging, automatic fallback to known-good kernels, Btrfs/snapshot-based upgrade rollback, and image-based A/B upgrades (Chapters 11 through 15).
- Attestation and out-of-band resilience: remote attestation with Keylime, cellular out-of-band access, and threat modeling for unencrypted `/boot` paths (Chapters 18, 19, and the security scope notes throughout).
- Key management at real scale: YubiKey lifecycle management for LUKS, HSM-backed LUKS and network key release, and advanced LUKS key rotation patterns (Chapters 21 through 23).
- Tested like an engineer, not hoped at like a gamble: a boot-failure chaos laboratory in Chapter 20 plus pre-reboot checklists, minimal incident records, and shared-failure reviews in the appendices.

## Who this book is for

Linux systems engineers, SREs, security engineers, and homelab operators running encrypted Fedora or RHEL servers, edge appliances, and remote workstations where physical console access is slow, expensive, or impossible.

## Get the book

- **Buy on Leanpub (purchase page):** https://leanpub.com/booting-the-unreachable
- **Price:** $19 minimum ($29 suggested). You choose what you pay above the minimum.
- **Formats:** DRM-free PDF and EPUB, plus a free sample you can download right now on the book page.

**[Get Booting the Unreachable on Leanpub ->](https://leanpub.com/booting-the-unreachable)**

---

About the author: **Andrew White** (NVIDIA Certified Professional) writes practical systems and AI engineering books. Find all published titles and free samples linked from [the Andrew White Books index](https://awdemos.github.io/books/).

Legal disclaimer: Red Hat and Fedora are trademarks of Red Hat, Inc. The NVIDIA name is a trademark of NVIDIA Corporation. This independent book is not affiliated with, endorsed by, or sponsored by Red Hat, Inc. or the Fedora Project, and its content was created for educational purposes. The following content was created for educational purposes.