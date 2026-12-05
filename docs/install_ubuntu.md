# Install Ubuntu Server

Start the VM and complete the Ubuntu Server installation.

Recommended installation choices:

- If prompted to update the installer, select Continue without updating.
- Choose option: Ubuntu Server (minimized).
- Keep the default automatic (DHCP) network configuration.
- Server name: `ubuntu-vm`.
- Use a dedicated password for the VM user account. Do not reuse your host user(s) password.
- Enable the OpenSSH server.
- Do not import SSH keys from GitHub during installation.
- Do not install optional server snaps unless needed.

After installation, remove the installation ISO from the virtual drive and reboot.

---

<table>
  <tr>
    <td align="left"><a href="create_vm.md">&larr; Create the Virtual Machine</a></td>
    <td align="center"><a href="../README.md#step-by-step-setup-instructions">Back to Table of Contents</a></td>
    <td align="right"><a href="configure_ssh_forwarding.md">Configure SSH Port Forwarding &rarr;</a></td>
  </tr>
</table>
