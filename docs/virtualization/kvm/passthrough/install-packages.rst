.. meta::
   :description: Install QEMU, KVM, and libvirt on the host for AMD Instinct GPU passthrough.
   :keywords: AMD, Instinct, KVM, QEMU, libvirt, virt-manager, virtinst, host packages

Install libvirt, KVM, and QEMU
==============================

Install the host virtualization packages, then configure libvirt so your user account can manage guests. The following commands use the Ubuntu package names from the MI3xx KVM/QEMU user guide. On RHEL-family hosts, use the equivalent packages from your distribution repositories (for example, ``qemu-kvm``, ``libvirt``, and ``virt-install``).

Install packages
----------------

.. tab-set::

   .. tab-item:: Ubuntu

      .. code-block:: shell-session

         sudo apt update
         sudo apt install qemu-kvm virtinst libvirt-daemon virt-manager \
           libguestfs-tools libosinfo-bin -y

Configure user access
---------------------

Add your account to the ``libvirt`` group so you can use ``virt-manager`` and related tools without root:

.. code-block:: shell-session

   sudo groupadd --system libvirt
   sudo usermod -a -G libvirt $(whoami)
   newgrp libvirt

Edit ``/etc/libvirt/libvirtd.conf`` and set the following values (line numbers may vary):

.. code-block:: text

   unix_sock_group = "libvirt"
   unix_sock_rw_perms = "0770"

Restart the libvirt daemon:

.. code-block:: shell-session

   sudo systemctl restart libvirtd.service

Continue to :doc:`Ubuntu 24.04 guest setup <ubuntu-guest-setup>` or :doc:`RHEL 9.4 guest setup <rhel-guest-setup>`.
