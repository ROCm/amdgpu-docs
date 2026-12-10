.. meta::
   :description: GPU virtualization and passthrough on AMD Instinct platforms.
   :keywords: AMD, GPU, virtualization, passthrough, ESXi, DirectPath, KVM, QEMU, VFIO, SR-IOV, MxGPU, Instinct, MI350P, MI350X, MI355X

*****************************
AMD GPU virtualization
*****************************

AMD Instinct GPUs can be deployed in virtualized environments where guest operating systems require direct access to GPU hardware. Choose a path by virtualization technology: full-device **passthrough**, or **SR-IOV** (MxGPU) for shared virtual functions.

Supported host, guest, and configuration combinations are listed under `GPU virtualization support <https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html#gpu-virtualization-support>`_ in the ROCm compatibility matrix.

About GPU virtualization
^^^^^^^^^^^^^^^^^^^^^^^^

**PCI passthrough** assigns a physical PCI or PCIe device to one virtual machine. The hypervisor bypasses mediated I/O for that device. On VMware ESXi this is DirectPath I/O. On Linux hosts with Kernel-based Virtual Machine (KVM) and QEMU, passthrough uses Virtual Function I/O (VFIO). When combined with an input-output memory management unit (IOMMU), passthrough provides near-native GPU performance for compute workloads in the guest.

**SR-IOV (MxGPU)** presents virtual functions (VFs) from a single GPU so multiple VMs can share the device. That workflow uses the GPU-IOV Module (GIM) driver and is documented in the Instinct Virtualization Driver project, not in the passthrough guides below.

Passthrough documentation in this project covers:

- **Hypervisor host configuration:** Prepare ESXi or a KVM/QEMU host for Instinct GPU assignment.
- **Guest operating system setup:** Create and configure Ubuntu or RHEL virtual machines with the memory mapped I/O (MMIO) and PCI parameters required for Instinct GPU passthrough.
- **Install ROCm and the AMD GPU driver:** Install the AMDGPU driver and Radeon Open Compute (ROCm) components in the guest after successful GPU detection. Passthrough guests use the standard guest driver and ROCm stack, not the GIM host driver.

Choose a guide
^^^^^^^^^^^^^^

**Passthrough**

- :doc:`GPU passthrough on VMware ESXi <esxi/passthrough/index>`: Instinct GPU DirectPath I/O on VMware ESXi 9.x with an Ubuntu 24.04 guest. Currently covers MI350P, MI350X, and MI355X.
- :doc:`GPU passthrough on KVM <kvm/passthrough/index>`: Instinct GPU VFIO passthrough on KVM/QEMU with Ubuntu 24.04 and RHEL 9.4 guests. Covers MI210, MI300X, MI325X, MI350P, MI350X, and MI355X.

**SR-IOV (MxGPU)**

- `AMD Instinct Virtualization Driver <https://instinct.docs.amd.com/projects/virt-drv/en/latest/>`_: Host GIM driver, VF creation, and guest assignment for KVM SR-IOV.

Related topics
^^^^^^^^^^^^^^

- :doc:`Compatibility matrix <../compatibility/compatibility-matrix>` — driver and virtualization pointers for this documentation set.
- :doc:`GPU Partitioning <../gpu-partitioning/index>` — bare-metal compute and memory partitioning on Instinct platforms.
