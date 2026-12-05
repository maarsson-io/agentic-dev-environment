# Basic Maintenance

Regular maintenance keeps the development environment up to date and reduces exposure to known security vulnerabilities.

## VM Snapshots

Before significant system updates or configuration changes, optionally create a VM snapshot to provide a quick recovery point.

Run the following commands on the macOS host, preferably with the VM shut down.

Create a snapshot:

```bash
utmctl snapshot create UbuntuVM --name "Before maintenance"
```

List available snapshots:

```bash
utmctl snapshot list UbuntuVM
```

Restore a snapshot if needed:

```bash
utmctl snapshot restore UbuntuVM --snapshot "Before maintenance"
```

Delete the snapshot when it is no longer needed:

```bash
utmctl snapshot delete UbuntuVM --snapshot "Before maintenance"
```

> [!WARNING]
> Restoring a snapshot replaces the current VM state. Pause Mutagen synchronization before restoring and review both sides before resuming.
>
> Snapshots are not a replacement for independent backups and may consume significant disk space.

## Ubuntu Updates

Run the following commands inside the VM:

```bash
sudo apt update
sudo apt upgrade
```

Review the proposed package changes before confirming the upgrade.

Check whether a reboot is required:

```bash
test -f /var/run/reboot-required && cat /var/run/reboot-required
```

If required, restart the VM:

```bash
sudo reboot
```

Optionally, remove unused packages and dependencies.

Preview the proposed removals:

```bash
sudo apt autoremove --dry-run
```

After reviewing the list, proceed with the removal:

```bash
sudo apt autoremove
```

Do not remove packages blindly. Review the proposed changes before confirming.

## Update Go

Go is installed independently of Ubuntu's package manager and must be updated separately.

Check the currently installed version:

```bash
go version
```

Check for newer releases on the [official Go download page](https://go.dev/dl/).

To install a newer version, follow the download, checksum verification, and installation steps described in [Install Go](install_go.md).

Verify the updated version:

```bash
go version
```

> [!NOTE]
> Updating Go does not update project dependencies. These should be managed separately through Go modules.

## Update Rust and Cargo

Rust and Cargo are managed by rustup and must be updated separately from Ubuntu packages.

Update the installed Rust toolchains and rustup itself:

```bash
rustup update
```

Verify the installed versions:

```bash
rustup --version
rustc --version
cargo --version
```

> [!NOTE]
> Updating the Rust toolchain does not update project dependencies. These should be managed separately through Cargo.

## Update Node.js

Node.js is managed by NVM and must be updated separately from Ubuntu packages.

Install the latest release within the configured major version (Node.js 22 in this example):

```bash
nvm install 22
nvm use 22
nvm alias default 22
```

Verify the installed versions:

```bash
node --version
npm --version
```

> [!NOTE]
> Upgrading to a newer major version of Node.js should be a deliberate decision based on project compatibility requirements.

## Update Oh My Pi

Check for available updates:

```bash
omp update --check
```

Install the update:

```bash
omp update
```

Verify the installed version:

```bash
omp --version
```

## Post-Maintenance Verification

After completing maintenance, verify that:

- SSH connectivity works.
- Network restrictions remain effective.
- Mutagen synchronization works without conflicts.
- Development tools and database services remain operational.
- OMP starts and operates as expected.

Remove temporary maintenance snapshots once the environment has been verified.

---

<table>
  <tr>
    <td align="left"><a href="backup_restore.md">&larr; Back Up and Restore the VM</a></td>
    <td align="center"><a href="../README.md#step-by-step-setup-instructions">Back to Table of Contents</a></td>
    <td></td>
  </tr>
</table>
