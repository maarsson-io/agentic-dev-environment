# Back Up and Restore the VM

Creating a backup of the configured virtual machine allows the development environment to be restored without repeating the entire installation and configuration process.

## Create a Backup

1. Shut down the Ubuntu VM completely: `utmctl stop UbuntuVM`
2. Check status: `utmctl status UbuntuVM`
3. Reveal the virtual machine's `.utm` package in Finder. (In UTM GUI app, right-click the virtual machine in the sidebar and select Show in Finder.) By default it should be in the `~/Library/Containers/com.utmapp.UTM/Data/Documents/`.
4. Copy the entire package to a dedicated backup location, optionally compressed. Eg: `keka --cli 7z -mx=5 "$HOME/Backup/UbuntuVM-$(date +%F).7z" "/path/to/UbuntuVM.utm"`

It is recommended to create a baseline backup after completing the initial setup, preferably before adding any projects or sensitive credentials.

Additional backups may be created after significant configuration changes or system upgrades.

> [!IMPORTANT]
> Shut down the VM before copying its package. Do not create a file-level backup of a running or suspended virtual machine.

## Restore a Backup

Pause the Mutagen synchronization session before restoring the VM.

1. Copy the backed-up `.utm` package to the desired location, decompressed if needed. Eg: `keka --cli 7z x "$HOME/Backup/UbuntuVM-2026-12-05.7z" -o"$HOME/Restore"`
2. Open the package with UTM.
3. Start the virtual machine.
4. Verify SSH connectivity, network restrictions, file synchronization, and installed development tools.

Avoid running the original and restored virtual machines simultaneously if they use identical SSH port forwarding configurations.

## Security Considerations

- VM backups may contain project files, databases, SSH keys, API credentials, and authentication tokens.
- Store backups in a secure location with appropriate access restrictions and encryption.
- Prefer backups of a clean development environment without active projects or sensitive data.
- Review restored credentials and network configurations before resuming development.

> [!WARNING]
> Mutagen synchronization is not a backup mechanism. Restoring an older VM may introduce synchronization conflicts or propagate outdated files. Pause synchronization before restoring a VM and review both sides before resuming.

---

<table>
  <tr>
    <td align="left"><a href="configure_local_llm.md">&larr; Configure Local LLMs</a></td>
    <td align="center"><a href="../README.md#step-by-step-setup-instructions">Back to Table of Contents</a></td>
    <td align="right"><a href="basic_maintenance.md">Basic Maintenance &rarr;</a></td>
  </tr>
</table>
