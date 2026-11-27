# AMD GPU Driver (amdgpu) 31.70.1 release notes

The release notes provide release highlights and resolved issues since the previous AMD GPU Driver release (31.70.0).

## Release highlights

AMD GPU Driver 31.70.1 is a maintenance release on the 31.70 branch, aimed at customers using AMD Instinct™ MI300-series and MI350-series compute platforms on supported Linux distributions.

Compared with 31.70.0, this release addresses GPU reset reliability on MI300A, KFD memory-mapping performance on MI325X, memory-allocation stability under heavy stress on MI300/MI350-series GPUs, and a security hardening fix in MI350 platform firmware.

For compatibility between AMD GPU Driver, ROCm, GPUs, and operating systems, see the [Compatibility matrix](../compatibility/compatibility-matrix.rst).

The following are notable new features and improvements in AMD GPU Driver 31.70.1.

### Compute and Instinct improvements

More robust memory allocation under heavy stress on MI100/MI200/MI300/MI350-series GPUs. Memory-clearing work in the kernel driver no longer competes as aggressively with application workloads for DMA engine resources.

### Reliability, serviceability, and RAS

The following firmware has been updated for MI300-series and MI350-series platforms:

- **MI350-series security firmware** (PSP SOS 00.45.00.35): 

    Includes a security hardening fix for SR-IOV virtual-function handling.

- **MI300-series VCN firmware** (152141888.0): 

    Includes a fix for video-engine timeouts seen on MI325X systems running video decode workloads.

## Resolved issues

The following issues have been resolved in this release:

- Resolved Mode 2 GPU reset failures on MI300A. Mode 2 resets now complete successfully, and the GPU management firmware stays responsive afterwards.
- Resolved intermittent `NO_FREE_RESOURCE` allocation failures on GPUs under back-to-back memory stress workloads, as seen in AGFHC `sprites` after `roctwitch`.
- Resolved insufficient validation of a virtual-function identifier in MI350 platform security firmware SR-IOV ring save and restore handling. A privileged host-side caller could previously reach memory outside the intended table.
- Resolved a performance regression on MI325X where every KFD memory map triggered a full compute TLB invalidation. The regression affected pinned-memory workloads such as rocDecode feeding training pipelines. Per-map cost on affected systems roughly halved in internal measurements.
- Resolved a driver load failure on systems using the VAST NFS client. The driver now loads and GPUs initialize correctly.
