.. meta::
   :description: External documentation and support resources for Instinct GPU passthrough on VMware ESXi.
   :keywords: AMD, Instinct, ESXi, external resources, Broadcom, VMware, ROCm installation, documentation, MI350P, MI350X

External resources
==================

This page lists external sites and documentation cited in the ESXi GPU passthrough guide.

Related documentation
---------------------

**Broadcom Support Portal:** https://support.broadcom.com/

Use your entitled account to obtain VMware ESXi installation ISOs and related Broadcom or VMware support content referenced in :doc:`ESXi host setup <host-setup>`.

**ROCm installation for Linux:** :doc:`ROCm installation for Linux <rocm-install-on-linux:install/quick-start>`

Primary guide for installing ROCm on Linux, including quick start, detailed install, and alternative methods such as Docker and Spack. Follow this guide in the guest after the Instinct GPU is exposed through passthrough, as described in :doc:`Install ROCm and the AMD GPU driver <install-rocm>`.

**Ubuntu native installation (AMD GPU driver):** :doc:`Ubuntu native installation <../../../install/detailed-install/package-manager/package-manager-ubuntu>`

Install the AMDGPU kernel-mode driver in the Ubuntu 24.04 guest using the package manager instructions in this documentation set.

**ROCm compatibility matrix (GPU virtualization support):** https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html#gpu-virtualization-support

Supported hypervisor, host OS, guest OS, and configuration combinations for Instinct GPU virtualization.

**AMD Instinct Virtualization Driver (SR-IOV / MxGPU):** https://instinct.docs.amd.com/projects/virt-drv/en/latest/

Use this documentation for SR-IOV shared-GPU deployments with the GIM driver. It is a different workflow from ESXi DirectPath I/O passthrough.

**GPU passthrough on KVM:** :doc:`GPU passthrough on KVM <../../kvm/passthrough/index>`

Document revision history
-------------------------

The following table summarizes revisions to the source user guide from which this documentation was derived.

.. list-table::
   :header-rows: 1
   :widths: 15 10 75

   * - Date
     - Guide version
     - Summary
   * - April 2025
     - 0.1
     - Initial version (source: MI300 Passthrough on ESXi User Manual).
   * - December 2025
     - 0.2
     - Atomic ops parameter and guest configuration update (source manual v0.2).
   * - July 2026
     - 0.3
     - First MI350P passthrough drop: updated host and guest procedures and screenshots for VMware ESXi 9.1, including the two-parameter (``use64bitMMIO`` and ``64bitMMIOSizeGB``) MMIO passthrough configuration with BAR-based sizing.
