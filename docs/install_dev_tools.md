# Install Essential Development Tools

Install the essential development tools inside the Ubuntu VM. Installation instructions for optional programming languages, runtimes, and database systems required by your projects are provided in separate sections.

## System Packages

Update the package index and install essential command-line utilities:

```bash
sudo apt update
sudo apt install -y \
  git \
  curl \
  wget \
  unzip \
  zip \
  ca-certificates \
  build-essential
```

Verify Git:

```bash
git --version
```

> [!IMPORTANT]
> Git is installed for local repository operations required by development tools. Commits, pushes, and pull requests remain under human control and are performed on the macOS host.

---

<table>
  <tr>
    <td align="left"><a href="verify_network_isolation.md">&larr; Verify Network Isolation</a></td>
    <td align="center"><a href="../README.md#step-by-step-setup-instructions">Back to Table of Contents</a></td>
    <td align="right"><a href="install_php_composer.md">Install PHP and Composer (Optional) &rarr;</a></td>
  </tr>
</table>
