# Install PostgreSQL

Install [PostgreSQL](https://www.postgresql.org/) using Ubuntu's package manager.

## Install PostgreSQL

```bash
sudo apt install -y postgresql
sudo systemctl enable --now postgresql
```

## Verify the Installation

Check the installed client version and service status:

```bash
psql --version
sudo systemctl is-active postgresql
```

Connect to PostgreSQL using the default administrative account:

```bash
sudo -u postgres psql
```

Verify the server version:

```sql
SELECT version();
```

Exit the PostgreSQL shell:

```sql
\q
```

## Verify Network Binding

```bash
sudo ss -lntp | grep ':5432'
```

PostgreSQL should listen only on loopback interfaces (`127.0.0.1` or `::1`).

Do not expose the PostgreSQL port through UTM port forwarding.

## Create a Project Database and User

Create a dedicated database and user for each project.

Open the PostgreSQL shell:

```bash
sudo -u postgres psql
```

Create the user and database:

```sql
CREATE USER project_name WITH PASSWORD 'UNIQUE_STRONG_PASSWORD';
CREATE DATABASE project_name OWNER project_name;
```

Verify the database and user:

```sql
\l project_name
\du project_name
```

Exit the PostgreSQL shell:

```sql
\q
```

Verify the connection using the newly created user:

```bash
psql -h 127.0.0.1 -U project_name -d project_name
```

Configure the application's database connection accordingly. For example, in a Laravel project:

```dotenv
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=project_name
DB_USERNAME=project_name
DB_PASSWORD=UNIQUE_STRONG_PASSWORD
```

> [!IMPORTANT]
> Use dedicated development credentials for each project. Do not reuse production database credentials or grant administrative privileges to application users.

## Access PostgreSQL from the macOS Host

Database management applications running on the macOS host can connect to PostgreSQL through an SSH tunnel using the existing VM SSH configuration.

No additional UTM port forwarding or changes to PostgreSQL's network binding are required.

---

<table>
  <tr>
    <td align="left"><a href="install_mysql.md">&larr; Install MySQL (Optional)</a></td>
    <td align="center"><a href="../README.md#step-by-step-setup-instructions">Back to Table of Contents</a></td>
    <td align="right"><a href="install_redis.md">Install Redis (Optional) &rarr;</a></td>
  </tr>
</table>
