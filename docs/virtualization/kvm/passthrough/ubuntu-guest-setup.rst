.. meta::
   :description: Create and customize an Ubuntu 24.04 guest for AMD Instinct GPU passthrough on KVM.
   :keywords: AMD, Instinct, KVM, QEMU, Ubuntu, virt-customize, virt-install, guest setup

Ubuntu 24.04 guest setup
========================

Create and customize an Ubuntu 24.04 guest image with QEMU and libvirt before you attach Instinct GPUs. The steps use ``qemu-img``, ``virt-filesystems``, ``virt-resize``, ``virt-customize``, and ``virt-install``.

Create and expand the disk image
--------------------------------

#. Create a destination image with a maximum size of 1000 GB:

   .. code-block:: shell-session

      mkdir vms
      qemu-img create -f qcow2 -o preallocation=metadata vms/ubuntu24.04.qcow2 1000G

#. Obtain a base Ubuntu 24.04 cloud image. Public images are available at https://cloud-images.ubuntu.com/noble/current/. The examples below use a placeholder path ``./ubuntu24.04-x86_64.qcow2`` for that base image.

#. Inspect partitions to identify the root filesystem (``/dev/sda4`` in this example):

   .. code-block:: shell-session

      virt-filesystems -a ./ubuntu24.04-x86_64.qcow2 -l

#. Expand the root partition into the destination image:

   .. code-block:: shell-session

      virt-resize --expand /dev/sda4 ./ubuntu24.04-x86_64.qcow2 vms/ubuntu24.04.qcow2

Configure QEMU user and group
-----------------------------

Edit ``/etc/libvirt/qemu.conf`` and set your user and the ``libvirt`` group:

.. code-block:: text

   user = "<user>"
   group = "libvirt"

Add your account to the ``kvm`` group and restart libvirt:

.. code-block:: shell-session

   sudo usermod -a -G kvm <user>
   sudo systemctl restart libvirtd

Without these steps, permission errors are common when starting guests.

Customize the image
-------------------

Set unique passwords for this guest (do not reuse published example credentials), and optionally prepare an SSH public key. Prefer SSH key authentication when you can:

.. code-block:: shell-session

   export VM_PASSWORD_ROOT="<set-a-strong-root-password>"
   export VM_PASSWORD_CLOUDUSER="<set-a-strong-cloud-user-password>"
   ssh-add -L > <KEY>pub.key

Customize the image. Remove the ``--ssh-inject`` line if you are not injecting a key:

.. code-block:: shell-session

   virt-customize \
     -a vms/ubuntu24.04.qcow2 \
     --root-password password:$VM_PASSWORD_ROOT \
     --run-command 'useradd -m -d /home/cloud-user/ -s /bin/bash -G sudo cloud-user' \
     --run-command 'echo "cloud-user ALL=(root) NOPASSWD:ALL"> /etc/sudoers.d/cloud-user' \
     --run-command 'chmod 0440 /etc/sudoers.d/cloud-user' \
     --password cloud-user:password:$VM_PASSWORD_CLOUDUSER \
     --ssh-inject cloud-user:file:<FULL_PATH_TO_PUB_KEY>.key \
     --uninstall cloud-init \
     --hostname ubuntu2404.amd.com

Create and start the guest
--------------------------

Confirm that the Ubuntu 24.04 OS variant is available:

.. code-block:: shell-session

   osinfo-query os | grep ubuntu24.04

Generate a domain XML file, define the guest, and start it:

.. code-block:: shell-session

   virt-install --import --ram 256109 --vcpus 64 --os-variant ubuntu24.04 \
     --disk path=vms/ubuntu24.04.qcow2,device=disk,bus=virtio,format=qcow2 \
     --graphics vnc,listen=127.0.0.1 \
     --network default \
     --name ubuntu24.04 \
     --dry-run \
     --print-xml > ./vm.xml

   virsh define --file ./vm.xml
   virsh list --all
   virsh start ubuntu24.04

Follow the boot console, obtain the guest IP address, and connect with SSH:

.. code-block:: shell-session

   virsh console ubuntu24.04
   virsh domifaddr ubuntu24.04
   ssh cloud-user@<VM_IP>

.. note::
   VNC listens on the host loopback interface only (``127.0.0.1``). For remote console access, use an SSH tunnel to the host rather than binding VNC to every interface.

.. tip::
   Adjust ``--ram`` and ``--vcpus`` for your host capacity. Large Instinct deployments often use hundreds of gigabytes of guest memory. You refine MMIO sizing and attach GPUs in :doc:`GPU passthrough <gpu-passthrough>`.

Continue to :doc:`GPU passthrough <gpu-passthrough>` after the guest boots successfully.
