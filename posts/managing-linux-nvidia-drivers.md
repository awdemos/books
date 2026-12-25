![Managing Linux NVIDIA Drivers book cover](https://awdemos.github.io/books/assets/managing-linux-nvidia-drivers-cover.jpg)

*25 chapters on kernel modules, akmods, Secure Boot MOK, Wayland, power, CUDA, open-source doctor tools, and OOM-safe AI*

Few things on a Linux workstation raise your heart rate faster than a black screen right after a kernel update. The machine boots. You can hear the disk spin or ping the host over SSH. But the monitor attached to the GPU shows nothing, `nvidia-smi` says it cannot communicate with the driver, and a package manager just told you a module rebuilt cleanly even though it never loaded.

The frustrating part is that NVIDIA problems on Linux almost never fail at a single layer. A GPU issue can start in PCI enumeration, branch into kernel module provenance, trip over Secure Boot module signing, break at a DRM connector or Wayland compositor boundary, and then show up hours later as an application out-of-memory crash that looks like a driver bug.

**Managing Linux NVIDIA Drivers** by Andrew White was written to replace random fix attempts with a repeatable diagnostic sequence. It walks the entire stack from hardware topology and kernel modules up through Wayland, power management, CUDA, containers, AI inference memory pressure, and Xid errors.

> The working stack is a chain: PCI enumeration, kernel module binding, NVML access, CUDA initialization, and framework execution. A good troubleshooting process measures each stage independently instead of blaming the hardware for everything.

## What is inside: highlights from the book

- Know which module actually owns your GPU: read `lspci` driver bindings versus available kernel modules, inspect `/proc/driver/nvidia/gpus`, and check vermagic and loaded-versus-on-disk module mismatches (Chapters 1, 3, and 5).
- Proprietary versus open kernel modules and GSP firmware: understand what changes with GSP-based architectures, and how traditional versus immutable/atomic distributions package and deliver drivers (Chapters 3 and 4).
- DKMS, akmods, and Secure Boot MOK survival: why modules fail to load on locked-down kernels, how to inspect Secure Boot state, and how to build custom module signing pipelines that survive kernel upgrades (Chapters 5 and 6).
- HDMI black screens, KMS, DRM connectors, and Wayland: read connector state directly, untangle GBM and EGLStreams assumptions, and debug hybrid multi-GPU desktops and PRIME offload (Chapters 7, 8, and 9).
- Power management without regressions: diagnose Runtime D3 (RTD3), suspend/resume failures, S0ix issues, platform power profiles, and safe clock and power-limit tuning (Chapters 10, 11, and 12).
- Open-source GPU monitors and telemetry: go beyond `nvidia-smi` with NVML scripting, open-source monitors, and Prometheus metrics so you catch thermal, memory, and throttling problems before users do (Chapters 14 and 15).
- Open-source NVIDIA doctor tools on GitHub: hands-on walkthroughs and audits of community diagnostic projects including `UOElliot54/nvidia-gpu-doctor`, `mzl2233/gpu-doctor`, `joeynyc/spark-doctor`, and `karthikrshet/NVIDIA-Agent-Doctor`, plus how to sanitize diagnostic reports before sharing logs publicly (Chapters 16 and 17).
- CUDA, containers, Flatpak, and OOM-safe AI inference: manage CUDA stack compatibility, isolate GPU access cleanly, and keep inference workloads from triggering Linux OOM killers and memory-pressure crashes (Chapters 18, 19, and 20).
- Xid error field guide, VFIO passthrough, and real field case studies: decode the Xid errors you actually encounter, triage kernel OOM reports, and work through atomic desktop, eGPU, Secure Boot, and black-screen postmortems (Chapters 22, 23, and 24).

## Who this book is for

Linux system administrators, AI/ML engineers running local GPUs, workstation power users tired of reboot roulette after kernel updates, and anyone who has ever stared at a blank HDMI monitor wondering whether the culprit is the cable, the compositor, or a module that never loaded.

## Get the book

- **Buy on Leanpub (purchase page):** https://leanpub.com/managing-linux-nvidia-drivers
- **Price:** $19 minimum ($29 suggested). You choose what you pay above the minimum.
- **Formats:** DRM-free PDF and EPUB, plus a free sample you can download right now on the book page.

**[Get Managing Linux NVIDIA Drivers on Leanpub ->](https://leanpub.com/managing-linux-nvidia-drivers)**

---

About the author: **Andrew White** (NVIDIA Certified Professional) writes practical systems and AI engineering books. Find all published titles and free samples linked from [the Andrew White Books index](https://awdemos.github.io/books/).

Legal disclaimer: The NVIDIA name is a trademark of NVIDIA Corporation. This is an independent educational publication and is not affiliated with, endorsed by, or sponsored by NVIDIA Corporation. The following content was created for educational purposes.