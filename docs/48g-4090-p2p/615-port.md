# Method 3 port to 615.71.09

Date: 2026-09-16. Branch: `615.71.09-p2p-48g`.

The original September integration below was a source and compile validation.
The October update adds the deployed 610 branch's safety fixes and has also been
loaded and tested on an eight-RTX-3090 24 GB host. The earlier 590/595 logs do not
establish 615 compatibility, and the new 24 GB results do not validate the dynamic
48 GB AD102 path, NCCL, or installation of the custom Debian packages.

## October 2026 safety migration

On 2026-10-25, the existing six commits on top of aikitoria
`615.71.09-p2p` (`c8bff5400e2fc8bda4cb9a141fb596aad607a35f`) were retained.
Eleven safety commits from `610.57.04-p2p-48g` through `e896127` were then replayed
onto this branch, producing driver source commit
`7812dde8eed7b13fbf924bdde4f9cbda33847f87`. The dynamic BAR1 port was already
present as `da77ddd`, so its 610 cherry-pick `d714238` was not duplicated.

The migrated changes include a default-off pre-Hopper BAR1 managed-memory gate,
SYS_NON_COHERENT encoding, DMA-window alignment checks, compressed peer-mapping
handling, sysmem L2 invalidation, dynamic-window cleanup, and no-mailbox capability
checks. `nvidia_uvm.uvm_bar1_p2p_managed=0` is the default: explicit external
P2P mappings remain available, while managed pages stage through sysmem on these
pre-Hopper BAR1 pairs. Static pairs can opt into experimental managed-memory peer
access with `uvm_bar1_p2p_managed=1`; dynamic pairs remain excluded regardless of
the parameter. No opt-in was enabled during the deployment validation.

All five modules compiled for Ubuntu 22.04 kernel `6.8.0-138-generic` on x86_64.
`tests/test-method3-host.py` passed; `tests/test-libcuda-patch.py` ran 13 tests with
two skips. `tests/test-driver-packages.py` was not run against release payloads:
this deployment used Ubuntu's matching 615 userspace and loose patched modules,
not the custom Debian packages or their pinned libcuda payload.

On S4, the OS reboot loaded the patched 615 modules with eight 24 GB RTX 3090s
and 32 GB BAR1 apertures. All 56 directed peer copies of 256 MiB passed complete
buffer SHA-256 validation. The host retained 350 W limits on all cards, had no
failed systemd units or new NVIDIA Xid/assert errors at the check, and had no
gpu-unlock module or opt-in. FP16/BF16 FP32-accumulation and TF32 GEMM baselines
were also collected separately from the correctness tests. These results cover
this static BAR1 configuration; the dynamic 48 GB and mixed-generation paths
still need their own hardware validation.

## Sources

| Layer | Source |
| --- | --- |
| NVIDIA 615.71.09 | `61dcc93722ecb418bb5f2e00923f05b4b8051dd1` |
| aikitoria `615.71.09-p2p` | `c8bff5400e2fc8bda4cb9a141fb596aad607a35f` |
| Local Method 3 source | `f6eb773b17d4c976ab1a4a91c2ed8ee1e2d8cd79`, diff from aikitoria 590 base `b4707703552298557a38e9a046403e7ad501109d` |

The complete aikitoria 615 stack is retained: PCIe/NVLink selection, cross-generation
P2P and its `libcuda` patch, static BAR1 firmware-console sharing, and experimental
hugetlb `cudaHostRegister`. Cross-architecture PCIe atomics remain disabled.

The userspace patcher also has an independently selectable DMA-BUF/GDR capability
patch for the reviewed 615 libcuda layout. Its binary analysis and test scope are
recorded in [libcuda-gdr-615.md](../libcuda-gdr-615.md); it is not applied by the DKMS package.

NVIDIA 615 already releases `session->devicesLock` before `pRmApi->Free` in
`nvGpuOpsRmDeviceDestroy`, fixing the teardown side of the observed session/client
lock inversion. This branch also removes the mapping-side lock acquisition:
`_nvGpuOpsIsBar1P2pAtomicEnabled` reads architecture from the live `OBJGPU` objects
instead of looking up the session device tree. No session lock is needed for that
immutable metadata.

## Method 3 integration

The three driver files changed are `kern_bus_gh100.c`, `p2p_api.c`, and `nv_gpu_ops.c`.
The dynamic path is still scoped to explicit external allocations on homogeneous
48 GB AD102 nodes:

- Each duped allocation owns a contiguous BAR1 VA window on the remote GPU. A
  source-side IOMMU mapping supplies the DMA base, and the duped-handle release
  tears down that window. There is also a subdevice teardown cleanup path.
- The window descriptor belongs to the remote GPU so the OS IOVA mapper selects
  the peer BAR mapping path. GPU framebuffer pages themselves need not be contiguous.
- Static pairs retain the 615 whole-framebuffer IOMMU mappings. Dynamic pairs
  skip those mappings; mixed static/dynamic pairs are rejected.
- Dynamic capability queries report no global DMA window (`0/0`). Managed-memory
  peer migration and UVM physical peer copies remain outside the supported scope;
  the October migration adds an explicit gate that prevents managed-memory direct
  peer access for these dynamic pairs.
- The 615 GMMU/PTE interfaces and static BAR1 address checks are preserved. A
  separate dynamic encoder converts allocation-relative offsets through those
  checks, rather than treating physical framebuffer offsets as window offsets.

Port-specific hardening:

- An explicit boolean selects dynamic mapping, so IOVA zero is valid.
- The effective mapping size is checked against `memdescGetSize`, including when
  `size == 0` expands to an allocation's padded `ActualSize`.
- Range and budget checks use subtraction to avoid unsigned addition overflow;
  BAR1 physical-base construction uses `portSafeAddU64`.
- The 64 MiB BAR1 reserve remains a source-subdevice heuristic. It is not a global
  reservation across peers or NIC mappings; the aperture allocator is authoritative.

The existing Method 3 mapping cache and teardown model are retained. Host tests do
not validate their concurrency or failure recovery. Hardware testing must include
repeated allocation/free, process termination, BAR1 exhaustion, and concurrent
process startup/exit, in addition to successful data transfers.

## Validation

- `python3 tests/test-method3-host.py` compiles the production address encoders and
  atomic policy with small host stubs and UBSan. It covers static range rejection,
  dynamic high-FB offsets, partial output, IOVA zero, end-of-window boundaries,
  unsigned overflow, and same-/cross-architecture atomic policy. It passes with
  Clang on macOS ARM64 and GCC 14 on Linux ARM64.
- All five modules build for x86_64 against Debian
  `6.12.107+deb13-amd64`, using GCC 14 in an ARM64 Debian Trixie container with the
  native x86_64 cross toolchain. This is a compile check, not module-load validation.
- The build is not warning-free: objtool reports 11,668 `naked return found in
  MITIGATION_RETHUNK build` warnings for `nvidia.o`. NVIDIA's unchanged 615 RM
  Makefile lacks `-mfunction-return=thunk-extern`, while its modeset Makefile includes
  that option. No warnings are suppressed by this port. Assess the return-thunk
  configuration before using these modules on a deployment kernel.
- `modinfo` reports `615.71.09` and the expected `6.12.107+deb13-amd64` vermagic
  for `nvidia`, `nvidia-modeset`, `nvidia-drm`, `nvidia-uvm`, and `nvidia-peermem`.
  The build container has no OFED headers, so the peermem build does not validate
  RDMA integration.
- `nvidia-open-p2p-dkms_615.71.09-1_all.deb` builds successfully. Its build inputs
  match the committed source byte for byte, with only the installer DKMS template
  replaced by the processed five-module configuration. Package metadata, maintainer
  script syntax, root directory permissions, and absence of build artifacts were
  checked. No package installation was attempted.

Reproduction after installing the cross compiler, common headers, native kbuild
tools, and extracting the matching amd64 headers:

```sh
make -j8 TARGET_ARCH=x86_64 ARCH=x86_64 \
  CC=x86_64-linux-gnu-gcc CXX=x86_64-linux-gnu-g++ \
  LD=x86_64-linux-gnu-ld OBJCOPY=x86_64-linux-gnu-objcopy \
  OBJDUMP=x86_64-linux-gnu-objdump HOST_CC=gcc \
  KERNEL_UNAME=6.12.107+deb13-amd64 \
  SYSSRC=/usr/src/linux-headers-6.12.107+deb13-common \
  SYSOUT=/usr/src/linux-headers-6.12.107+deb13-amd64 modules
```

Use `SYSSRC` and `SYSOUT` for Debian's split header layout; setting just
`KERNEL_SOURCES`/`KERNEL_OUTPUT` does not pass the required `KBUILD_OUTPUT` to make.

The offline Debian DKMS packaging is carried forward and reads `615.71.09` from
`version.mk`. It packages committed source and must be used with matching NVIDIA
userspace and GSP firmware. See [the packaging README](../../packaging/dkms/README.md).

## Hardware acceptance work

1. Use a test node with matching 615.71.09 userspace/GSP firmware, `iommu=pt`, and
   the intended PCIe ACS configuration. Record the running modules' version/hash.
2. On static BAR1 cards, check P2P capability, correctness, and bandwidth. Check
   NVLink and cross-generation behavior separately if those configurations are used.
3. On homogeneous 48 GB RTX 4090s, run `p2pcheck.cu` and
   `dist_p2p_bigmem.py`; verify `via P2P/CUMEM`, correct collectives while resident
   memory exceeds 32 GiB, and bounded BAR1 use after allocation/free cycles.
4. Exercise BAR1 exhaustion and interrupted process teardown, then repeat CUDA
   startup/exit concurrently on different GPUs to cover the session-lock scenario.
5. Confirm the inherited hugetlb host-registration path on any workload that uses it.

Legacy whole-device peer access still requires all peer-visible allocations to fit
in BAR1. Managed-memory peer migration is not an acceptance target for Method 3.
