# Install Go

Install [Go](https://go.dev/) using the official Linux ARM64 distribution.

This installation method keeps Go independent of Ubuntu's system packages and allows the same Go version to be used on both supported Ubuntu releases.

## Download Go

Visit the [official Go download page](https://go.dev/dl/) and identify the latest stable Linux ARM64 release.

Download the archive, replacing the example version number with the selected release:

```bash
GO_VERSION=1.27.4
curl -fLO "https://go.dev/dl/go${GO_VERSION}.linux-arm64.tar.gz"
```

Verify the archive's SHA-256 checksum:

```bash
sha256sum "go${GO_VERSION}.linux-arm64.tar.gz"
```

Compare the result with the checksum published on the official download page.

## Install Go

Remove any previous Go installation from `/usr/local/go` and extract the downloaded archive:

```bash
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf "go${GO_VERSION}.linux-arm64.tar.gz"
```

Add Go and its default executable directory to your `PATH`:

```bash
echo 'export PATH="/usr/local/go/bin:$HOME/go/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

## Verify the Installation

```bash
go version
go env GOPATH
```

Remove the downloaded archive:

```bash
rm "go${GO_VERSION}.linux-arm64.tar.gz"
```

> [!NOTE]
> Go does not require a specific database system. Database drivers and other project-specific dependencies are managed through Go modules.

---

<table>
  <tr>
    <td align="left"><a href="install_php_composer.md">&larr; Install PHP and Composer (Optional)</a></td>
    <td align="center"><a href="../README.md#step-by-step-setup-instructions">Back to Table of Contents</a></td>
    <td align="right"><a href="install_rust_cargo.md">Install Rust and Cargo (Optional) &rarr;</a></td>
  </tr>
</table>
