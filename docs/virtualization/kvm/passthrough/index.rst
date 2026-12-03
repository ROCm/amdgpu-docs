.. meta::
   :description: AMD Instinct GPU passthrough on KVM and QEMU using VFIO
   :keywords: AMD, Instinct, KVM, QEMU, libvirt, VFIO, passthrough, virtualization, MI300X, MI350X, MI355X, MI210

*******************************************
GPU passthrough on KVM
*******************************************

When you deploy AMD Instinct GPUs under Kernel-based Virtual Machine (KVM) with QEMU and libvirt, you can assign them to guest virtual machines using Virtual Function I/O (VFIO) PCI passthrough. The guest operating system then has direct control over the GPU.

This guide documents the validated workflow for Instinct GPU passthrough on Linux hosts. The primary procedures are based on the MI3xx KVM/QEMU user guide (UG-68029 v0.8). Guest examples use **Ubuntu 24.04** and **Red Hat Enterprise Linux (RHEL) 9.4**.

.. _kvm-passthrough-supported-gpus:

Supported GPUs
--------------

The following AMD Instinct GPUs are covered by this KVM VFIO passthrough guide. Host and guest procedures are largely shared. Device IDs and product-specific notes are listed here and referenced where needed.

.. list-table:: Supported GPUs for KVM VFIO passthrough
   :header-rows: 1
   :widths: 22 18 60

   * - GPU
     - PCI device ID
     - Notes
   * - AMD Instinct MI210
     - ``1002:740f``
     - Earlier KVM procedures exist for Ubuntu 22.04 hosts. Core VFIO binding steps are the same as for MI3xx.
   * - AMD Instinct MI300X
     - ``1002:74a1``
     - Primary device ID used in the VFIO binding examples in this guide.
   * - AMD Instinct MI325X
     - ``1002:74a5``
     - Use this device ID in the VFIO ``new_id`` binding step. Confirm the ID on your system with ``lspci -nn -d 1002:``.
   * - AMD Instinct MI350P
     - ``1002:75a8``
     - Use this device ID in the VFIO ``new_id`` binding step. For MMIO sizing, double the QEMU ``X-PciMmio64Mb`` value relative to MI300X.
   * - AMD Instinct MI350X
     - ``1002:75a0``
     - Use this device ID in the VFIO ``new_id`` binding step. For MMIO sizing, double the QEMU ``X-PciMmio64Mb`` value relative to MI300X.
   * - AMD Instinct MI355X
     - ``1002:75a3``
     - Use this device ID in the VFIO ``new_id`` binding step. For MMIO sizing, double the QEMU ``X-PciMmio64Mb`` value relative to MI300X.

.. tip::
   Always confirm the vendor and device ID on your host with ``lspci -nn -d 1002:`` before you bind devices to ``vfio-pci``.

Guide contents
--------------

The documentation covers the complete lifecycle from host preparation through guest configuration, GPU assignment, ROCm installation, and performance tuning:

- :doc:`Passthrough overview <overview>`: VFIO concepts and how KVM passthrough differs from ESXi DirectPath I/O.
- :doc:`Host setup <host-setup>`: BIOS, GRUB, resource limits, and host prerequisites.
- :doc:`Install libvirt, KVM, and QEMU <install-packages>`: Host package and permission setup.
- :doc:`Ubuntu 24.04 guest setup <ubuntu-guest-setup>`: Create and customize an Ubuntu guest image.
- :doc:`RHEL 9.4 guest setup <rhel-guest-setup>`: Create and customize a RHEL guest image.
- :doc:`GPU passthrough <gpu-passthrough>`: Bind GPUs to VFIO and attach them in the libvirt domain XML.
- :doc:`Install ROCm and the AMD GPU driver <install-rocm>`: Install the stack in the guest.
- :doc:`NUMA and hugepage tuning <performance-tuning>`: Optional performance configuration.
- :doc:`Known issues <known-issues>`: Third-party, firmware, and driver issues with workarounds.
- :doc:`External resources <external-resources>`: Related documentation and revision history.

For VMware ESXi DirectPath I/O, see :doc:`GPU passthrough on VMware ESXi <../../esxi/passthrough/index>`.
