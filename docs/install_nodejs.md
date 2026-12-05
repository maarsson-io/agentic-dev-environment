# Install Node.js

Install Node.js 22 LTS using [nvm](https://github.com/nvm-sh/nvm) (Node Version Manager).

Using nvm keeps Node.js independent of Ubuntu's system packages and allows different Node.js versions to be installed when required by individual projects.

Install nvm:

```bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

Load nvm into the current shell:

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
```

Install Node.js 22 and set it as the default:

```bash
nvm install 22
nvm alias default 22
```

Verify the installation:

```bash
node --version
npm --version
nvm --version
```

> [!NOTE]
> nvm installs Node.js for the current Linux user without requiring `sudo`. Individual projects may specify their own Node.js version using an `.nvmrc` file.

---

<table>
  <tr>
    <td align="left"><a href="install_rust_cargo.md">&larr; Install Rust and Cargo (Optional)</a></td>
    <td align="center"><a href="../README.md#step-by-step-setup-instructions">Back to Table of Contents</a></td>
    <td align="right"><a href="install_mysql.md">Install MySQL (Optional) &rarr;</a></td>
  </tr>
</table>
