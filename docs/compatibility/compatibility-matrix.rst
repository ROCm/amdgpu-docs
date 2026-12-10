.. meta::
    :description: DC GPU Driver compatibility matrix
    :keywords: GPU, architecture, hardware, compatibility, system, requirements, components, libraries

*********************
Compatibility matrix
*********************

The AMD GPU Driver (amdgpu) is distributed separately from the ROCm software stack and is stored under in its own location ``/amdgpu/`` in the package repository at `repo.radeon.com <https://repo.radeon.com/amdgpu/>`_. Starting from ROCm 6.4.0, forward and backward compatibility between the AMD GPU Driver (amdgpu) and ROCm is provided up to a year apart (assuming hardware support is available in both). For earlier ROCm releases, the compatibility is provided for +/- 2 releases. This table shows the compatibility combinations that are currently supported.

.. note ::

  The supported ROCm versions in the following table are accurate as of the time of publication. For the most up-to-date information about AMD GPU Driver (amdgpu) and supported user space versions, see the latest version of this table at `Compatibility matrix <https://instinct.docs.amd.com/projects/amdgpu-docs/en/latest/compatibility/compatibility-matrix.html>`_.

.. csv-table::
  :widths: 30, 70
  :header: "AMD GPU Driver (amdgpu)", "Supported ROCm versions"

    "31.70.x", "7.1.x, 7.2.x, 7.14.x, 10.0.0, 10.1.0, 10.2.0"
    "31.60.x", "7.0.x, 7.1.x, 7.2.x, 7.14.x, 10.0.0, 10.1.0, 10.2.0"
    "31.50.x", "7.0.x, 7.1.x, 7.2.x, 7.14.x, 10.0.0, 10.1.0, 10.2.0"
    "31.40.x", "7.0.x, 7.1.x, 7.2.x, 7.14.x, 10.0.0, 10.1.0, 10.2.0"
    "30.30.x", "6.3.x, 6.4.x, 7.0.x, 7.1.x, 7.2.x, 7.14.x, 10.0.0, 10.1.0, 10.2.0"
    "30.20.x", "6.3.x, 6.4.x, 7.0.x, 7.1.x, 7.2.x, 7.14.x, 10.0.0, 10.1.0"
    "30.10.2", "6.2.x, 6.3.x, 6.4.x, 7.0.x, 7.1.x, 7.2.x, 7.14.x, 10.0.0, 10.1.0"
    "30.10.1", "6.2.x, 6.3.x, 6.4.x, 7.0.x, 7.1.x, 7.2.x, 7.14.x, 10.0.0"
    "30.10.0", "6.2.x, 6.3.x, 6.4.x, 7.0.x, 7.1.x, 7.2.x, 7.14.x, 10.0.0"
    "6.4.x", "6.1.x, 6.2.x, 6.3.x, 6.4.x, 7.0.x, 7.1.x, 7.2.x"
    "6.3.x", "6.1.x, 6.2.x, 6.3.x, 6.4.x, 7.0.x"
    "6.2.x", "6.0.x, 6.1.x, 6.2.x, 6.3.x, 6.4.x, 7.0.x"
    "6.1.x", "5.7.x, 6.0.x, 6.1.x, 6.2.x, 6.3.x, 6.4.x"
    "6.0.x", "5.6.x, 5.7.x, 6.0.x, 6.1.x, 6.2.x"
    "5.7.x", "5.5.x, 5.6.x, 5.7.x, 6.0.x, 6.1.x"
    "5.6.x", "5.4.x, 5.5.x, 5.6.x, 5.7.x, 6.0.x"
    "5.5.x", "5.3.x, 5.4.x, 5.5.x, 5.6.x, 5.7.x"
    "5.4.x", "5.2.x, 5.3.x, 5.4.x, 5.5.x, 5.6.x"
    "5.3.x", "5.1.x, 5.2.x, 5.3.x, 5.4.x, 5.5.x"

====================================
Operating system and kernel version
====================================

See `Operating system support <https://rocm.docs.amd.com/en/latest/about/release-notes.html#operating-system-support>`_ for ROCm supported operating systems and their kernel versions.

============
GPU support
============

See `Hardware support <https://rocm.docs.amd.com/en/latest/about/release-notes.html#amd-hardware-support>`_ for the list of supported AMD Instinct™, Radeon™ PRO, Radeon, and Ryzen™ AI GPUs.

===============
Virtualization
===============

For supported hypervisor, host OS, guest OS, and SR-IOV configuration combinations, see `GPU virtualization support <https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html#gpu-virtualization-support>`_ in the ROCm compatibility matrix. Use the setup guides below by virtualization technology. Do not use the MxGPU (SR-IOV) driver guides for full-device PCI passthrough, or the reverse.

Passthrough
-----------

Passthrough assigns the physical GPU (or an entire xGMI hive, where required) to a single virtual machine. No GPU-IOV Module (GIM) driver is required on the host for these workflows. After the guest boots and sees the GPU with ``lspci``, install the AMDGPU driver and ROCm in the guest using the standard installation docs for that OS.

- **VMware ESXi (DirectPath I/O):** :doc:`GPU passthrough on VMware ESXi <../virtualization/esxi/passthrough/index>` — MI350P, MI350X, and MI355X on ESXi 9.x (validated on ESXi 9.1) with an Ubuntu 24.04 guest.
- **KVM/QEMU (VFIO):** :doc:`GPU passthrough on KVM <../virtualization/kvm/passthrough/index>` — MI210, MI300X, MI325X, MI350P, MI350X, and MI355X with Ubuntu 24.04 and RHEL 9.4 guest examples.

SR-IOV (MxGPU)
--------------

SR-IOV shares a GPU across virtual machines using virtual functions (VFs). Supported configurations require the GIM driver. See the `AMD Instinct Virtualization Driver <https://instinct.docs.amd.com/projects/virt-drv/en/latest/>`_ documentation to get started.

Related topics
--------------

- :doc:`AMD GPU virtualization <../virtualization/index>` — hub for choosing ESXi passthrough, KVM passthrough, or SR-IOV.
- :doc:`GPU Partitioning <../gpu-partitioning/index>` — bare-metal compute and memory partitioning (also used in some passthrough and SR-IOV deployments; see the ROCm matrix).
