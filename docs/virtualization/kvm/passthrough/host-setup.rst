.. meta::
   :description: Configure a Linux host for AMD Instinct GPU passthrough with KVM, including BIOS, GRUB, and resource limits.
   :keywords: AMD, Instinct, KVM, GRUB, IOMMU, VFIO, blacklist, amdgpu, host setup

Host setup for KVM passthrough
==============================

This section describes the host configuration required before you create a virtual machine with Instinct GPU passthrough. Complete these steps on the Linux host that runs QEMU and KVM.

BIOS and firmware
-----------------

Enable virtualization extensions and IOMMU in the system BIOS or UEFI. Exact menu names vary by vendor. Confirm that VT-d (Intel) or AMD-Vi (AMD) is enabled before you continue.

Kernel command line
-------------------

To assign a device to a QEMU or KVM guest, the device must be managed by a VFIO kernel driver. By default, the host device binds to its native driver. Unbind the device from ``amdgpu`` by blacklisting that driver at boot. Also enable MSR write permission so the guest can use required processor features, and enable IOMMU in passthrough mode.

Edit ``/etc/default/grub`` and set a ``GRUB_CMDLINE_LINUX_DEFAULT`` line that includes the following parameters (adjust console and networking blacklists for your platform):

.. code-block:: text

   panic=0 nowatchdog msr.allow_writes=on nokaslr pci=realloc=off \
   modprobe.blacklist=amdgpu intel_iommu=on amd_iommu=on iommu=pt

Apply the GRUB configuration and reboot:

.. tab-set::

   .. tab-item:: Ubuntu

      .. code-block:: shell-session

         sudo update-grub
         sudo update-grub2
         sudo reboot

   .. tab-item:: RHEL-family

      .. code-block:: shell-session

         sudo grub2-mkconfig -o /boot/grub2/grub.cfg
         sudo reboot

.. note::
   On some platforms you may also blacklist InfiniBand or NIC drivers (for example, ``mlx5_core``) when those devices share IOMMU groups with GPUs. Only blacklist drivers that your passthrough topology requires.

Process resource limits
-----------------------

Memory limit errors can appear when mapping DMA for large GPU BARs. Typical messages include ``vfio_pin_pages_remote: RLIMIT_MEMLOCK (...) exceeded`` or ``VmBoot(...IommuDmaMap(Error(12)))``. File descriptor limits can also be exceeded (``Too many open files``).

Edit ``/etc/security/limits.conf`` to raise the limits, then reboot:

.. code-block:: text

   @user           soft    memlock         unlimited
   @user           hard    memlock         unlimited
   *               soft    nofile          4096
   *               hard    nofile          8192

Replace ``user`` with your host account name or group as appropriate for your site policy.

Verify host readiness
---------------------

After reboot, confirm IOMMU groups exist and that ``amdgpu`` is not bound to the Instinct GPUs you plan to pass through:

.. tab-set::

   .. tab-item:: Commands

      .. code-block:: shell-session

         ls /sys/kernel/iommu_groups/ | head
         lspci -nn -d 1002:
         lsmod | grep amdgpu || echo "amdgpu not loaded"

Continue to :doc:`Install libvirt, KVM, and QEMU <install-packages>` after the host boots successfully with these settings.
