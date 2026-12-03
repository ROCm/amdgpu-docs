.. meta::
   :description: AMD Instinct GPU passthrough on VMware ESXi using DirectPath I/O
   :keywords: AMD, Instinct, ESXi, passthrough, DirectPath, virtualization, Ubuntu, MI350P, MI350X, MI355X, XGMI

*******************************************
GPU passthrough on VMware ESXi
*******************************************

When you deploy AMD Instinct GPUs under VMware ESXi, you can assign them to guest virtual machines using **DirectPath I/O** (PCI passthrough). The guest operating system then has direct control over the GPU.

This guide documents the validated workflow for Instinct GPU passthrough on **VMware ESXi 9.1**. The procedures also apply to other releases in the ESXi 9.x family, but ESXi 9.1 is the version used and validated throughout this documentation. The guest operating system used in this guide is **Ubuntu 24.04**.

.. _esxi-passthrough-supported-gpus:

Supported GPUs
--------------

The following AMD Instinct GPUs are covered by this ESXi DirectPath I/O guide. The host and guest procedures are the same for these products. Product-specific values, such as VRAM BAR size for MMIO aperture sizing, and GPU assignment rules are listed here and referenced where needed.

.. list-table:: Supported GPUs for ESXi DirectPath I/O
   :header-rows: 1
   :widths: 22 18 60

   * - GPU
     - VRAM BAR size (B)
     - Assignment notes
   * - AMD Instinct MI350P
     - 512 GB
     - Validated with the screenshots and procedures in this guide. You can assign GPUs individually. One or more GPUs can go to a VM. Other GPUs on the host can remain unassigned or be assigned to different VMs.
   * - AMD Instinct MI350X
     - 512 GB
     - GPUs are connected with Infinity Fabric (xGMI) in a hive. Assign **all** GPUs in the system to a single VM for expected operation.
   * - AMD Instinct MI355X
     - 512 GB
     - GPUs are connected with Infinity Fabric (xGMI) in a hive. Assign **all** GPUs in the system to a single VM for expected operation.

.. important::
   On MI350X and MI355X systems, do not split hive GPUs across multiple VMs or leave some hive GPUs unassigned. Assign every GPU in the hive to the same virtual machine. MI350P does not have this limitation.

Size the MMIO aperture for the number of GPUs assigned to **that** VM. See :doc:`Ubuntu 24.04 guest setup <ubuntu-guest-setup>` for the sizing formula.

Guide contents
--------------

The documentation covers the complete lifecycle from hypervisor preparation through guest VM configuration and ROCm stack installation:

- :doc:`Passthrough overview <overview>`: DirectPath I/O concepts, requirements, and how ESXi passthrough differs from Linux VFIO.
- :doc:`ESXi host setup <host-setup>`: Access the ESXi web UI, enable SSH, and toggle passthrough for Instinct GPUs.
- :doc:`Ubuntu 24.04 guest setup <ubuntu-guest-setup>`: Create the VM, size the MMIO aperture, assign GPUs, and pre-configure the guest.
- :doc:`Install ROCm and the AMD GPU driver <install-rocm>`: Install ROCm and the AMDGPU driver in the guest, and resolve Secure Boot issues.
- :doc:`Known issues <known-issues>`: Kernel regression that can prevent PCIe AtomicOp detection in DirectPath I/O guests.
- :doc:`External resources <external-resources>`: Related documentation and support sites cited in this guide.

Whether you are standing up a single-GPU MI350P development VM or assigning a full MI350X or MI355X hive to one compute guest, this guide is your reference for validated ESXi passthrough configuration on supported Instinct GPUs.

For KVM/QEMU VFIO passthrough, see :doc:`GPU passthrough on KVM <../../kvm/passthrough/index>`.
