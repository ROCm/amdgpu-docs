.. meta::
   :description: Install ROCm and the AMD GPU driver in a KVM guest after Instinct GPU passthrough.
   :keywords: AMD, Instinct, ROCm, AMDGPU, KVM, guest install, Ubuntu, RHEL, amd-smi

Install ROCm and the AMD GPU driver in the guest
================================================

After you :doc:`attach Instinct GPUs to the guest <gpu-passthrough>` and confirm detection with ``lspci``, install ROCm and the AMDGPU driver in the guest operating system.

Install ROCm in the guest
-------------------------

The guest needs the Radeon Open Compute (ROCm) software stack for GPU compute workloads. ROCm supports multiple installation methods on Linux, including package manager, container, and Spack-based installs.

Follow the **ROCm installation for Linux** documentation in the guest:

- :doc:`System requirements <rocm-install-on-linux:reference/system-requirements>`
- :doc:`Quick start installation <rocm-install-on-linux:install/quick-start>` (recommended for new users)
- :doc:`Detailed installation <rocm-install-on-linux:install/detailed-install>` (includes explanations and additional options)

For other supported methods, see the ROCm installation guide sections on :doc:`Docker containers <rocm-install-on-linux:how-to/docker>` and :doc:`Spack <rocm-install-on-linux:how-to/spack>`.

.. tip::
   Select the guest OS version that matches your VM (for example, **Ubuntu 24.04** or **RHEL 9.4**) in the ROCm installation instructions.

Install the AMD GPU driver
--------------------------

The AMDGPU kernel-mode driver must be installed in the guest so ROCm can use the passthrough GPU.

.. tab-set::

   .. tab-item:: Ubuntu 24.04

      #. Complete :doc:`Installation prerequisites <../../../install/detailed-install/prerequisites>` in the guest.
      #. Follow :doc:`Ubuntu native installation <../../../install/detailed-install/package-manager/package-manager-ubuntu>` and select the **Ubuntu 24.04** tab when you register repositories and install ``amdgpu-dkms``.

   .. tab-item:: RHEL 9.4

      #. Complete :doc:`Installation prerequisites <../../../install/detailed-install/prerequisites>` in the guest.
      #. Follow :doc:`Red Hat Enterprise Linux native installation <../../../install/detailed-install/package-manager/package-manager-rhel>` for your RHEL 9 release.

.. note::
   The AMDGPU driver install and ROCm install are separate steps. Install the AMDGPU driver first, reboot the guest if prompted, then install ROCm using your preferred method from the ROCm installation guide.

.. important::
   This host-reboot note applies only when the system still uses **older Broadcom PLX firmware** (earlier than 4.16.2) **and** the temporary VFIO host-kernel workaround in :doc:`Known issues <known-issues>` is **not** applied. In that case, the GPU can hang across guest power cycles; reboot the **host** after you finish installing the ROCm software stack. Skip this step if PLX firmware is already 4.16.2 or later.

Verify driver installation
--------------------------

After installation completes, verify that the AMDGPU driver loaded and the assigned Instinct GPU is accessible:

.. tab-set::

   .. tab-item:: Command

      .. code-block:: shell-session

         # Verify GPU is visible to the driver
         amd-smi list

   .. tab-item:: Expected output

      ::

         GPU: 0
            BDF: 0000:XX:00.0
            ...

If ``amd-smi list`` reports the assigned device or devices, the passthrough and driver installation workflow is complete. For optional NUMA and hugepage tuning, see :doc:`NUMA and hugepage tuning <performance-tuning>`.
