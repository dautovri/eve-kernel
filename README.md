# eve-kernel — `eve-kernel-arm64-v6.14-nvidia-spark`

EVE-OS kernel for the NVIDIA **DGX Spark** desktop (GB10 Grace Blackwell
SoC, e.g. HP ZGX Nano G1n).

## Why a dedicated branch

EVE's other NVIDIA arm64 kernels (`nvidia-jp5`/`jp6`/`jp7`) are based on
the NVIDIA L4T (Linux for Tegra) source tree and a sea of out-of-tree
modules.  Grace Blackwell is **not** a Tegra/Jetson chip — it is a
standard SBSA arm64 server SoC that boots via UEFI+ACPI with PCIe USB
controllers and NVMe storage.  All the support code is upstream in
Linux 6.14+, so this branch is much simpler:

* Plain upstream Linux v6.14.x from kernel.org (fetched at build time)
* No Tegra/Jetson out-of-tree modules
* No L4T device-tree blobs
* `defconfig` + a small `spark_eve_fragment.config` overlay

## Layout

```
Dockerfile.gcc                # cross-build container
Makefile.eve                  # EVE build entrypoint
build.yml                     # linuxkit-pkg metadata
config/
└── spark_eve_fragment.config # EVE-required Kconfig overlay
.github/workflows/            # CI: PR builds + publish on push
```

## Building locally

```sh
make -f Makefile.eve kernel-gcc
```

The container builds an arm64 kernel.  Bind-mount a ccache or use the
default cache mount to speed up iterations.

## Publishing

CI in `.github/workflows/publish.yml` builds and pushes the image to
`lfedge/eve-kernel` whenever the branch is updated.  The commit hash
must then be registered in
[`lf-edge/eve` / `kernel-commits.mk`](https://github.com/lf-edge/eve/blob/master/kernel-commits.mk)
as `KERNEL_COMMIT_arm64_v6.14_nvidia-spark` so that the EVE build
picks up the new kernel when `PLATFORM=nvidia-spark
NVIDIA_SPARK_KERNEL=1` is set.

## Status

Stage 2a — minimum-viable boot.  No NVIDIA GPU/driver work yet; the
goal of this iteration is to get an EVE installer that finishes booting
on a GB10 (i.e. USB host stack initialised, root device mounted).
GPU/CUDA enablement is Stage 2b.
