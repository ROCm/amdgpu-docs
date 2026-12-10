.. meta::
   :description: Create and customize a RHEL 9.4 guest for AMD Instinct GPU passthrough on KVM.
   :keywords: AMD, Instinct, KVM, QEMU, RHEL, virt-customize, virt-install, guest setup

RHEL 9.4 guest setup
====================

The RHEL 9.4 guest workflow is similar to Ubuntu 24.04. Unlike Ubuntu, RHEL requires a license to obtain installation media. Register and download media from https://developers.redhat.com/products/rhel/download.

.. note::
   This guide uses **RHEL 9.4**.

Create and expand the disk image
--------------------------------

#. Create a destination image with a maximum size of 1000 GB:

   .. code-block:: shell-session

      mkdir vms
      qemu-img create -f qcow2 -o preallocation=metadata vms/rhel9.4.qcow2 1000G

#. Inspect partitions on the base KVM image to identify the root filesystem:

   .. code-block:: shell-session

      virt-filesystems -a ./rhel-9.4-x86_64-kvm.qcow2 -l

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

Expand the root partition
-------------------------

.. code-block:: shell-session

   virt-resize --expand /dev/sda4 ./rhel-9.4-x86_64-kvm.qcow2 vms/rhel9.4.qcow2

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
     -a vms/rhel9.4.qcow2 \
     --root-password password:$VM_PASSWORD_ROOT \
     --run-command 'useradd cloud-user' \
     --run-command 'usermod -aG wheel cloud-user' \
     --run-command 'echo "cloud-user ALL=(root) NOPASSWD:ALL"> /etc/sudoers.d/cloud-user' \
     --run-command 'chmod 0440 /etc/sudoers.d/cloud-user' \
     --password cloud-user:password:$VM_PASSWORD_CLOUDUSER \
     --ssh-inject cloud-user:file:<FULL_PATH_TO_PUB_KEY>.key \
     --uninstall cloud-init \
     --hostname rhel94.amd.com

Create and start the guest
--------------------------

Confirm that the RHEL 9.4 OS variant is available:

.. code-block:: shell-session

   osinfo-query os | grep rhel9.4

Generate a domain XML file, define the guest, and start it:

.. code-block:: shell-session

   virt-install --import --ram 256109 --vcpus 64 --os-variant rhel9.4 \
     --disk path=vms/rhel9.4.qcow2,device=disk,bus=virtio,format=qcow2 \
     --graphics vnc,listen=127.0.0.1 \
     --network default \
     --name rhel9.4 \
     --dry-run \
     --print-xml > ./vm.xml

   virsh define --file ./vm.xml
   virsh list --all
   virsh start rhel9.4

Follow the boot console, obtain the guest IP address, and connect with SSH:

.. code-block:: shell-session

   virsh console rhel9.4
   virsh domifaddr rhel9.4
   ssh cloud-user@<VM_IP>

.. note::
   VNC listens on the host loopback interface only (``127.0.0.1``). For remote console access, use an SSH tunnel to the host rather than binding VNC to every interface.

Continue to :doc:`GPU passthrough <gpu-passthrough>` after the guest boots successfully.
