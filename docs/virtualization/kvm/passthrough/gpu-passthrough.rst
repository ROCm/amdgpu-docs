.. meta::
   :description: Bind AMD Instinct GPUs to VFIO and attach them to a libvirt guest for KVM passthrough.
   :keywords: AMD, Instinct, KVM, QEMU, VFIO, libvirt, hostdev, MMIO, OVMF, MI300X, MI350X, MI355X

GPU passthrough
===============

To assign an Instinct GPU directly to a guest, bind the device to the ``vfio-pci`` driver on the host, then add a ``hostdev`` entry for each GPU in the libvirt domain XML. The same attachment process applies to Ubuntu 24.04 and RHEL 9.4 guests.

Bind GPUs to vfio-pci
---------------------

Typical steps:

#. Load the VFIO PCI driver: ``sudo modprobe vfio-pci``
#. Bind the vendor and device ID: ``echo <vendor_id> <device_id> > /sys/bus/pci/drivers/vfio-pci/new_id``
#. Grant your user access to the device IOMMU group: ``sudo chown "$UID.$UID" /dev/vfio/<iommu_group>``

The following script loads ``vfio-pci``, binds **MI300X** devices (``1002:74a1``), and adjusts IOMMU group ownership. Run it on the host before you start the guest.

.. code-block:: bash

   #!/bin/bash
   COUNTER=0
   MI300X_DEVICES=""
   LSPCI_OUTPUT=$(lspci -nn -d 1002:74a1)
   while IFS= read -r LINE; do
       VFIO_DRIVER=$(lspci -k -s $(echo "$LINE" | awk '{print $1}') | grep -i vfio-pci | awk '{print $5}')
       VFIO_DEVICE=0000:$(echo "$LINE" | awk '{print $1}')
       if [ "$VFIO_DRIVER" != "vfio-pci" ]; then
           if [ $COUNTER -eq 0 ]; then
               sudo modprobe vfio_iommu_type1
               sudo modprobe vfio_pci disable_idle_d3=1
               sudo bash -c "echo 1002 74a1 > /sys/bus/pci/drivers/vfio-pci/new_id"
           fi
       fi
       IOMMU_GROUP=$(readlink -f /sys/bus/pci/devices/${VFIO_DEVICE}/iommu_group | awk -F '/' '{print $NF}')
       if [ -e "/dev/vfio/$IOMMU_GROUP" ]; then
           sudo chown "$UID.$UID" /dev/vfio/$IOMMU_GROUP
       else
           echo "Error: IOMMU entry not found for device: $VFIO_DEVICE, IOMMU group: $IOMMU_GROUP"
           exit 1
       fi
       MI300X_DEVICES+="path=/sys/bus/pci/devices/$VFIO_DEVICE "
       ((COUNTER++))
       echo "Group_ID=${IOMMU_GROUP}  BUS_ID=${VFIO_DEVICE}"
   done <<< "$LSPCI_OUTPUT"

.. important::
   Change the device ID for your GPU. Use ``1002:74a1`` for MI300X, ``1002:74a5`` for MI325X, ``1002:75a8`` for MI350P, ``1002:75a0`` for MI350X, ``1002:75a3`` for MI355X, and ``1002:740f`` for MI210. Confirm IDs with ``lspci -nn -d 1002:``. See :ref:`kvm-passthrough-supported-gpus`.

List GPU bus and device functions (BDFs) with:

.. code-block:: shell-session

   sudo lspci -d 1002:74a1 -v

Replace the device ID as needed for your product.

Attach devices in the domain XML
--------------------------------

Shut the guest down completely before you edit the domain. ``virsh edit`` updates the persistent definition only; a running guest does not pick up new ``hostdev``, firmware, or MMIO settings until you start it again. An in-guest reboot is not enough.

.. code-block:: shell-session

   virsh shutdown <VM_NAME>
   # If the guest does not stop, use: virsh destroy <VM_NAME>
   virsh list --all

Edit the guest domain:

.. code-block:: shell-session

   sudo virsh edit <VM_NAME>

Add one ``hostdev`` block per GPU:

.. code-block:: xml

   <hostdev mode='subsystem' type='pci' managed='yes'>
     <driver name='vfio'/>
     <source>
       <address domain='0x0000' bus='0x<DEVICE_BUS_ID>' slot='0x<DEVICE_SLOT>' function='0x0'/>
     </source>
     <address type='pci' domain='0x0000' bus='0x<DEVICE_BUS_ID_VM>' slot='0x<DEVICE_SLOT_VM>' function='0x0'/>
   </hostdev>

Use the host BDF from ``lspci`` for the ``source`` address. Choose unused guest PCI addresses for the second ``address`` element.

.. note::
   When the ``amdgpu`` driver is reloaded in the guest, a Mode 1 reset appears in ``dmesg``. This is expected in passthrough mode.

EFI boot and MMIO sizing
------------------------

For EFI boot, add an Open Virtual Machine Firmware (OVMF) loader inside the ``<os>`` element:

.. code-block:: xml

   <loader readonly='yes' type='pflash'>/usr/share/OVMF/OVMF_CODE.fd</loader>

libvirt adds the ``nvram`` tag automatically.

EFI guests can fail to allocate framebuffer BARs for all GPUs. Enable a high MMIO aperture with QEMU command-line arguments. Add the QEMU namespace to the top-level domain element:

.. code-block:: xml

   <domain type='kvm' xmlns:qemu='http://libvirt.org/schemas/domain/qemu/1.0'>

After ``</devices>`` and before ``</domain>``, add:

.. code-block:: xml

   <qemu:commandline>
     <qemu:arg value='-cpu'/>
     <qemu:arg value='host,host-phys-bits=on'/>
     <qemu:arg value='-fw_cfg'/>
     <qemu:arg value='opt/ovmf/X-PciMmio64Mb,string=4194304'/>
   </qemu:commandline>

Size ``X-PciMmio64Mb`` from the GPU **framebuffer PCI BAR aperture** (the 64-bit prefetchable memory BAR), **not** the physical HBM or VRAM capacity. For example, MI300X has 192 GiB of HBM but a **256 GiB** framebuffer BAR; using HBM capacity under-sizes the aperture.

.. code-block:: text

   X-PciMmio64Mb = (number of GPUs) × (framebuffer BAR size in MiB) × 2

The value ``4194304`` matches a typical eight-GPU MI300X configuration (8 × 262144 MiB × 2). For **MI350P**, **MI350X**, and **MI355X**, double that value to ``8388608`` because those products have a larger framebuffer BAR.

After you save the XML, start the guest:

.. code-block:: shell-session

   virsh start <VM_NAME>

.. warning::
   If the guest cannot boot after these XML changes (no bootable drive found, or the guest stops at the EFI menu), reinstall the guest OS with the XML changes already applied.

Continue to :doc:`Install ROCm and the AMD GPU driver <install-rocm>` after the guest sees the assigned GPUs with ``lspci``. On Dell systems with Broadcom PLX PCIe switches, see :doc:`Known issues <known-issues>` for the switch-firmware requirement before you rely on passthrough across guest power cycles.
