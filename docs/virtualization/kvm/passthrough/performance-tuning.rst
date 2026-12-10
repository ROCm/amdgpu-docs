.. meta::
   :description: Optional NUMA affinity, CPU pinning, and hugepage configuration for Instinct GPU guests on KVM.
   :keywords: AMD, Instinct, KVM, NUMA, hugepages, hugetlbfs, CPU pinning, performance

NUMA and hugepage tuning
========================

This optional section describes host hugepage configuration and guest NUMA affinity for better performance on multi-socket Instinct systems. Complete :doc:`GPU passthrough <gpu-passthrough>` and verify basic guest operation before you apply these settings.

Transparent hugepages
---------------------

Static hugepages alone do not yield substantial gains. Also enable transparent hugepages on the host:

.. code-block:: shell-session

   echo always > /sys/kernel/mm/transparent_hugepage/enabled
   echo always > /sys/kernel/mm/transparent_hugepage/defrag

Static hugepages
----------------

#. Add the following parameters to the host kernel command line in GRUB (adjust the page count for your memory size):

   .. code-block:: text

      hugepagesz=1G hugepages=1000 default_hugepagesz=1G

#. Update GRUB and reboot. See :doc:`Host setup <host-setup>` for distribution-specific GRUB update commands.

#. After reboot, verify allocation:

   .. code-block:: shell-session

      grep Huge /proc/meminfo

   Example output (values vary by host):

   .. code-block:: text

      HugePages_Total:    1000
      HugePages_Free:     1000
      HugePages_Rsvd:        0
      HugePages_Surp:        0
      Hugepagesize:     1048576 kB
      Hugetlb:       1048576000 kB

   ``HugePages_Total`` should match the requested count. ``Hugepagesize`` should be ``1048576`` kB (1 GB). Inspect ``/sys/kernel/mm/hugepages/`` for per-size details, including how pages are distributed across NUMA nodes.

Mount hugetlbfs for 1 GB pages
------------------------------

QEMU and KVM need a hugetlbfs mount sized for 1 GB pages:

.. code-block:: shell-session

   sudo mkdir -p /dev/hugepages1G
   sudo mount -t hugetlbfs -o pagesize=1G none /dev/hugepages1G
   mount | grep huge

Expected mount line:

.. code-block:: text

   none on /dev/hugepages1G type hugetlbfs (rw,relatime,pagesize=1G)

To mount automatically at boot, add an ``/etc/fstab`` entry. Match ``gid`` to the KVM group on your host (often ``kvm`` on Ubuntu):

.. code-block:: text

   hugetlbfs   /dev/hugepages1G   hugetlbfs   pagesize=1G,rw,mode=0770,gid=kvm   0 0

Add hugepage backing to the guest domain XML
--------------------------------------------

Example memory backing for 1000 × 1 GB pages:

.. code-block:: xml

   <memory unit='KiB'>1048576000</memory>
   <currentMemory unit='KiB'>1048576000</currentMemory>
   <memoryBacking>
     <hugepages>
       <page size='1048576' unit='KiB'/>
     </hugepages>
     <source type='file'/>
     <access mode='shared'/>
     <allocation mode='immediate'/>
   </memoryBacking>

NUMA configuration and CPU pinning
----------------------------------

Pin guest memory and vCPUs to host NUMA nodes that match GPU locality. Start from host topology:

.. code-block:: shell-session

   lscpu -e

Example ``numatune`` and guest NUMA topology for a two-node host (adjust cell sizes and CPU lists for your system):

.. code-block:: xml

   <numatune>
     <memory mode='strict' nodeset='0-1'/>
     <memnode cellid='0' mode='strict' nodeset='0'/>
     <memnode cellid='1' mode='strict' nodeset='1'/>
   </numatune>

   <cpu mode='host-passthrough' check='none' migratable='off'>
     <topology sockets='2' dies='1' cores='47' threads='2'/>
     <numa>
       <cell id='0' cpus='0-93' memory='524288000' unit='KiB'/>
       <cell id='1' cpus='94-187' memory='524288000' unit='KiB'/>
     </numa>
   </cpu>

CPU pinning goals:

- Pin each guest vCPU to a unique host logical CPU.
- Keep guest simultaneous multithreading (SMT) siblings on the same host physical core.
- Keep guest NUMA cell vCPUs on host CPUs that belong to the matching host NUMA node.

Example ``cputune`` pattern for guest NUMA cell 0 (vCPUs 0–93) on a host where even primary threads map to node 0 and SMT siblings are offset by 94. Repeat the same pattern for cell 1 with odd host CPUs:

.. code-block:: xml

   <cputune>
     <!-- Guest core 0: vCPUs 0 and 1 on host SMT pair 0,94 -->
     <vcpupin vcpu='0' cpuset='0'/>
     <vcpupin vcpu='1' cpuset='94'/>
     <!-- Guest core 1: vCPUs 2 and 3 on host SMT pair 2,96 -->
     <vcpupin vcpu='2' cpuset='2'/>
     <vcpupin vcpu='3' cpuset='96'/>
     <!-- Continue this pattern for all guest cores on the cell -->
     <emulatorpin cpuset='0,94'/>
   </cputune>

.. tip::
   Prefer dedicating a host core for QEMU emulator threads when possible. That requires reducing the guest vCPU count by two and shifting the pinning map so those host CPUs are not used by guest vCPUs.

Build the full ``vcpupin`` list from your ``lscpu -e`` output. Do not copy a pinning map from another platform without verifying topology.
