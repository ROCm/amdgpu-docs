.. meta::
   :description: External documentation and revision history for Instinct GPU passthrough on KVM and QEMU.
   :keywords: AMD, Instinct, KVM, QEMU, VFIO, ROCm, external resources, UG-68029

External resources
==================

This page lists related documentation and the revision history of the source user guide for KVM VFIO passthrough.

Related documentation
---------------------

**ROCm installation for Linux:** :doc:`ROCm installation for Linux <rocm-install-on-linux:install/quick-start>`

Primary guide for installing ROCm on Linux, including quick start, detailed install, and alternative methods such as Docker and Spack. Follow this guide in the guest after the Instinct GPU is exposed through VFIO passthrough, as described in :doc:`Install ROCm and the AMD GPU driver <install-rocm>`.

**Ubuntu native installation (AMD GPU driver):** :doc:`Ubuntu native installation <../../../install/detailed-install/package-manager/package-manager-ubuntu>`

**Red Hat Enterprise Linux native installation (AMD GPU driver):** :doc:`Red Hat Enterprise Linux native installation <../../../install/detailed-install/package-manager/package-manager-rhel>`

**IOMMU concepts:** :doc:`Input-Output Memory Management Unit (IOMMU) <../../../conceptual/iommu>`

**GPU passthrough on VMware ESXi:** :doc:`GPU passthrough on VMware ESXi <../../esxi/passthrough/index>`

**ROCm compatibility matrix (GPU virtualization support):** https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html#gpu-virtualization-support

Supported hypervisor, host OS, guest OS, and configuration combinations for Instinct GPU virtualization.

**AMD Instinct Virtualization Driver (SR-IOV / MxGPU):** https://instinct.docs.amd.com/projects/virt-drv/en/latest/

Use this documentation for SR-IOV shared-GPU deployments with the GIM driver. It is a different workflow from KVM VFIO full-device passthrough.

**libvirt domain format:** https://libvirt.org/formatdomain.html

**Ubuntu cloud images:** https://cloud-images.ubuntu.com/noble/current/

**Red Hat Enterprise Linux downloads:** https://developers.redhat.com/products/rhel/download

Document revision history
-------------------------

The following table summarizes revisions to the source MI3xx KVM/QEMU user guide (UG-68029) from which this documentation was derived.

.. list-table::
   :header-rows: 1
   :widths: 15 10 75

   * - Date
     - Guide version
     - Summary
   * - October 2025
     - 0.8
     - MI3xx passthrough on KVM/QEMU: host GRUB and VFIO binding, Ubuntu 24.04 and RHEL 9.4 guest setup, MMIO sizing, NUMA and hugepage tuning, and known issues (source: UG-68029 v0.8).
