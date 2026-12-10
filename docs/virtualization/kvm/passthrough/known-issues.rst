.. meta::
   :description: Known issues for AMD Instinct GPU passthrough on KVM and QEMU.
   :keywords: AMD, Instinct, KVM, QEMU, VFIO, Broadcom, PLX, known issues, BAR

Known issues
============

Third-party and non-AMD issues
------------------------------

Broadcom PLX PCIe switches and VFIO reset
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``vfio-pci`` driver triggers a reset when opening or closing a VFIO device. On some Dell systems that use Broadcom PLX PCIe switches, older switch firmware can make GPU BARs inaccessible after that reset. Loading ``amdgpu`` in the guest then fails.

**Recommended fix:** Update Broadcom PLX PCIe firmware to **4.16.2** or later. After you update firmware, remove any temporary host kernel workaround that skipped PCI config restore optimizations around the switch reset path.

**Temporary workaround:** On older firmware only, some deployments patch the host kernel so PCI config dword restore always rewrites saved values (skipping the early return when the current value already matches). Prefer the firmware update. If you applied such a workaround, revert to an unpatched kernel after the PLX update.

SVM panic on out-of-bounds guest IRQs
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

On host kernels older than **v5.15.33**, a Secure Virtual Machine (SVM) issue in KVM can panic the host when processing out-of-bounds guest IRQs during guest start or while loading ``amdgpu`` in the guest. Upgrade the host kernel, or apply the upstream KVM SVM fix for out-of-bounds guest IRQs on older hosts.

Soft lockup with large BARs on Ubuntu 6.8 kernels
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

On host kernels **6.8.0-48-generic** and newer (for example, 6.8.0-51), starting a VM with a passthrough PCIe device that has large BAR regions can soft-lock the host. The ``vfio_pci`` fault handler prefaults the entire mapped area and can take a long time for Instinct framebuffer sizes.

**Workaround:** Use a host kernel older than 6.8.0-48 until a fixed kernel is available for your distribution.

Long QEMU boot time with large framebuffer BARs
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

During guest startup, QEMU maps PCI BARs and updates those memory regions repeatedly. With large Instinct framebuffer BARs, each GPU can add on the order of two minutes to bring-up time (for example, about 16 minutes for eight GPUs).

**Recommendation:** Try a newer QEMU version. Newer QEMU releases optimize these repeated memory-region updates.

AMD firmware and driver issues
------------------------------

Fail to enter D3hot on Supermicro systems
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

When the guest powers off, the host kernel may issue a secondary bus reset (SBR) and then attempt to put GPUs into D3hot. On some Supermicro platforms, ``dmesg`` reports that the device refused to change power state from D0 to D3hot. This message has no functional impact and cannot be fixed due to platform architecture limits.
