# Install PHP and Composer

Choose the PHP installation method corresponding to your Ubuntu version.

> [!NOTE]
> The commands below include PHP extensions for MySQL, PostgreSQL, and SQLite. You may omit any database extensions not required by your projects.

## Option A: Ubuntu 24.04 LTS — PHP 8.4

Install PHP 8.4 using the Ondřej Surý PHP repository, which is also used by the reference Laravel Forge environment.

```bash
sudo apt install -y software-properties-common
sudo add-apt-repository -y ppa:ondrej/php
sudo apt update
```

Install PHP and the extensions commonly required for Laravel development:

```bash
sudo apt install -y \
  php8.4-cli \
  php8.4-mbstring \
  php8.4-xml \
  php8.4-curl \
  php8.4-zip \
  php8.4-mysql \
  php8.4-pgsql \
  php8.4-sqlite3 \
  php8.4-bcmath \
  php8.4-intl
```

## Option B: Ubuntu 26.04 LTS — PHP 8.5

Install PHP 8.5 directly from the official Ubuntu repositories:

```bash
sudo apt install -y \
  php8.5-cli \
  php8.5-mbstring \
  php8.5-xml \
  php8.5-curl \
  php8.5-zip \
  php8.5-mysql \
  php8.5-pgsql \
  php8.5-sqlite3 \
  php8.5-bcmath \
  php8.5-intl
```

## Install Composer

Both Ubuntu versions provide Composer through their package repositories:

```bash
sudo apt install -y composer
```

Verify the installation:

```bash
php -v
composer --version
php -m
```

> [!NOTE]
> The PHP version used inside the VM does not have to match the production environment, but matching versions reduces the risk of compatibility differences. Verify each project's PHP and extension requirements before running its dependencies.

---

<table>
  <tr>
    <td align="left"><a href="install_dev_tools.md">&larr; Install Essential Development Tools</a></td>
    <td align="center"><a href="../README.md#step-by-step-setup-instructions">Back to Table of Contents</a></td>
    <td align="right"><a href="install_go.md">Install Go (Optional) &rarr;</a></td>
  </tr>
</table>
