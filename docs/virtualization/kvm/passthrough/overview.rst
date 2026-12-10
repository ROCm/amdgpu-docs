.. meta::
   :description: VFIO passthrough concepts and requirements for AMD Instinct GPUs on KVM and QEMU.
   :keywords: AMD, Instinct, KVM, QEMU, VFIO, IOMMU, passthrough, virtualization

KVM passthrough overview
========================

About VFIO passthrough
----------------------

Virtual Function I/O (VFIO) is a user-level driver framework for Linux. By providing direct device access to user space within a secure memory environment protected by an input-output memory management unit (IOMMU), VFIO enables virtual machine guests to interact directly with hardware devices on the host.

For Instinct GPU passthrough with QEMU and Kernel-based Virtual Machine (KVM), VFIO is the required base solution. The host unbinds the GPU from its native ``amdgpu`` driver, binds it to ``vfio-pci``, and libvirt assigns the device to the guest domain.

This workflow differs from VMware ESXi DirectPath I/O. On ESXi, passthrough is configured in the hypervisor UI. On KVM, you configure GRUB, bind devices through sysfs, and edit the libvirt domain XML. For the ESXi workflow, see :doc:`GPU passthrough on VMware ESXi <../../esxi/passthrough/index>`.

VFIO requirements
-----------------

VFIO passthrough requires the following:

- **CPU support for I/O virtualization:** Intel VT-d or AMD-Vi (AMD IOMMU).
- **BIOS or UEFI support for IOMMU:** You must enable IOMMU in system firmware.
- **Host kernel parameters:** Enable IOMMU, allow model-specific register (MSR) writes when needed, and blacklist ``amdgpu`` on the host so the device can bind to ``vfio-pci``.
- **Guest GPU driver support:** The guest must run a supported Linux distribution with the AMDGPU driver and ROCm stack.

.. important::
   For background on IOMMU and how it enables safe device assignment, see :doc:`Input-Output Memory Management Unit (IOMMU) <../../../conceptual/iommu>`.

Passthrough workflow
--------------------

The remaining sections follow the order of operations for a successful KVM GPU passthrough deployment:

#. **Host setup:** Configure BIOS, GRUB, and process resource limits.
#. **Install packages:** Install QEMU, KVM, and libvirt, and configure user permissions.
#. **Guest setup:** Create and customize an Ubuntu 24.04 or RHEL 9.4 guest image.
#. **GPU passthrough:** Bind Instinct GPUs to ``vfio-pci`` and attach them in the domain XML.
#. **Install ROCm and the AMD GPU driver:** Install the stack in the guest after the GPU is detected.
#. **Optional performance tuning:** Configure hugepages, NUMA affinity, and CPU pinning.

Each step includes command examples, configuration parameters, and validation checkpoints.
